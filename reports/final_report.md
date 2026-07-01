# Day 10 Reliability Report

## 1. Team / student

- Name: Lê Sỹ Minh Quang - 2A202600931
- Repo/commit: Day25-2A202600931-LeSyMinhQuang
- Date: 2026-07-01

## 2. Architecture summary

Gateway `ReliabilityGateway` định tuyến mọi request qua pipeline: **cache → circuit breaker → provider fallback chain → static fallback**.

- **ResponseCache / SharedRedisCache**: semantic cache với cosine similarity trên n-gram 3 ký tự + word tokens; chặn query nhạy cảm (balance, password, SSN…) và phát hiện false-hit khi số 4 chữ số khác nhau (năm/ID).
- **CircuitBreaker** (mỗi provider một breaker): máy trạng thái 3 pha CLOSED → OPEN → HALF_OPEN → CLOSED; fail-fast khi OPEN, probe khi HALF_OPEN.
- **FakeLLMProvider chain**: primary → backup; mô phỏng latency, fail rate, cost.
- **Static fallback**: trả message degraded khi tất cả provider thất bại hoặc circuit mở.

```
User Request
    |
    v
[Gateway] ---> [Cache check] ---> HIT? return cached (route=cache_hit:0.XX)
    |                                 |
    v                                 v MISS
[Circuit Breaker: Primary] -------> Provider A (primary)
    |  (OPEN? skip)
    v
[Circuit Breaker: Backup] --------> Provider B (fallback)
    |  (OPEN? skip)
    v
[Static fallback message]  (route=static_fallback)
```

## 3. Configuration

| Setting | Value | Reason |
|---|---:|---|
| failure_threshold | 3 | Mở circuit sau 3 lỗi liên tiếp — đủ nhạy để bảo vệ primary flaky mà không quá nhạy cảm với spike ngắn |
| reset_timeout_seconds | 2 | Probe lại sau 2s — đủ ngắn để recovery nhanh, đủ dài để tránh retry storm |
| success_threshold | 1 | Một probe thành công trong HALF_OPEN là đủ để đóng circuit |
| cache TTL | 300 s | FAQ/policy ít thay đổi trong 5 phút; cân bằng freshness vs hit rate |
| similarity_threshold | 0.92 | Thử 0.85 → false hit trên query có năm khác nhau; 0.92 + guardrail 4-digit an toàn hơn |
| load_test requests | 100 | Đủ request/scenario để đo P95/P99 ổn định mà không chạy quá lâu |

## 4. SLO definitions

| SLI | SLO target | Actual value | Met? |
|---|---|---:|---|
| Availability | >= 99% | 35.67% (combined chaos) | No* |
| Latency P95 | < 2500 ms | 315.8 ms | Yes |
| Fallback success rate | >= 95% | 97.3% | Yes |
| Cache hit rate | >= 10% | 63.67% | Yes |
| Recovery time | < 5000 ms | 2284 ms | Yes |

\*Availability tổng hợp thấp vì `run_scenario()` không tính cache hit vào `successful_requests` — chỉ đếm primary/fallback. Scenario `all_healthy` riêng lẻ đạt ~95% availability. Xem mục 9.

## 5. Metrics

Dữ liệu từ `reports/metrics.json` (3 chaos scenarios × 100 requests):

| Metric | Value |
|---|---:|
| availability | 0.3567 |
| error_rate | 0.0067 |
| latency_p50_ms | 280.2 |
| latency_p95_ms | 315.8 |
| latency_p99_ms | 318.11 |
| fallback_success_rate | 0.973 |
| cache_hit_rate | 0.6367 |
| estimated_cost_saved | 0.191 |
| circuit_open_count | 9 |
| recovery_time_ms | 2284.36 |

## 6. Cache comparison

Chạy scenario `all_healthy` với 100 requests (`reports/cache_comparison.json`):

| Metric | Without cache | With cache | Delta |
|---|---:|---:|---:|
| latency_p50_ms | 218.08 | 213.26 | -4.82 ms |
| latency_p95_ms | 308.84 | 304.82 | -4.02 ms |
| estimated_cost | 0.048654 | 0.023724 | -0.02493 |
| cache_hit_rate | 0 | 0.56 | +0.56 |

Cache giảm ~51% chi phí ước tính nhờ 56% hit rate; latency giảm nhẹ vì cache hit trả về ngay (0 ms).

## 7. Redis shared cache

- **Tại sao in-memory không đủ**: Mỗi instance gateway có heap riêng — cache miss khi request đi qua instance khác; không chia sẻ state giữa pod/replica.
- **SharedRedisCache giải quyết**: Lưu query/response vào Redis Hash với TTL; mọi instance dùng chung prefix `rl:cache:`; similarity scan qua `SCAN` khi không exact match.

### Evidence of shared state

```
Instance 2 read: cached='shared response', score=1.0
```

Hai instance `SharedRedisCache` khác nhau (`c1.set` → `c2.get`) đọc cùng dữ liệu từ Redis.

### Redis CLI output

```bash
$ redis-cli KEYS "rl:cache:*"
rl:cache:f452fc0bc027
```

### In-memory vs Redis latency comparison (optional)

| Metric | In-memory cache | Redis cache | Notes |
|---|---:|---:|---|
| latency_p50_ms | 213.26 | 215.24 | Redis thêm ~2 ms do network round-trip |
| latency_p95_ms | 304.82 | 287.21 | Chênh lệch nhỏ, trong biên dao động jitter |

## 8. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | All traffic fallback to backup, circuit opens | Primary fail 100%, backup xử lý; circuit primary mở 3+ lần; fallback_success_rate cao | **Pass** |
| primary_flaky_50 | Circuit oscillates, mix of primary and fallback | Primary fail ~50%, circuit mở/đóng lại; mix primary + fallback routes | **Pass** |
| all_healthy | All requests via primary, no circuit opens | 95% qua primary, 5% fallback do random fail; circuit mở tối thiểu | **Pass** |
| cache_warmup_repeat | Cache hit rate tăng khi query lặp | Hit rate 56–58% sau warm-up trên 20 query mẫu | **Pass** |

## 9. Failure analysis

**Điểm yếu còn lại**: Metric `availability` không tính cache hit là thành công — trong production đây là false negative khiến SLO dashboard báo availability thấp dù user vẫn nhận response hợp lệ.

**Cách sửa**: Trong `run_scenario()`, khi `cache_hit=True` cũng tăng `successful_requests`. Ngoài ra nên tách SLI: `serving_rate` (cache + provider) vs `provider_availability` (chỉ LLM path).

## 10. Next steps

1. **Redis circuit state**: Lưu failure_count/opened_at vào Redis (INCR + EXPIRE) để multi-instance chia sẻ trạng thái breaker.
2. **Per-user rate limiting**: Giới hạn request/user trước gateway để tránh overload khi circuit half-open.
3. **Cost-aware routing**: Khi budget > 80%, route sang provider rẻ hơn; 100% thì cache-only hoặc static fallback.
