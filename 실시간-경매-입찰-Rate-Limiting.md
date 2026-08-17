# 3.6 입찰 Rate Limiting

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 알고리즘 — Token Bucket

`backend/src/main/resources/lua/token_bucket.lua`에 있습니다. 버킷 상태(`tokens`, `last_refill`)를 Redis 해시 하나에 담습니다.

```
KEYS[1] 버킷 키
ARGV[1] capacity             버킷 최대 용량
ARGV[2] refill_rate_per_sec  초당 토큰 충전량
ARGV[3] requested_tokens     이번 요청이 소모할 토큰 수

반환: 1(허용) 또는 0(거절)
```

## 시각을 Redis의 `TIME`에서 가져오는 이유

**애플리케이션 서버 시각을 쓰지 않습니다.** 여러 WAS가 각자의 시계로 `now`를 계산해 넘기면 서버 간 clock drift만큼 토큰이 과다·과소 충전됩니다. 스크립트를 실행하는 Redis 노드는 항상 하나이므로 `TIME`을 기준으로 삼으면 그 문제가 사라집니다.

## 설정값

`application.yaml`의 `upbid.rate-limit` 아래입니다.

| 키 | 기본값 | 환경변수 |
| --- | --- | --- |
| `bid.enabled` | `true` | `BID_RATE_LIMIT_ENABLED` |
| `bid.capacity` | `5` | `BID_RATE_LIMIT_CAPACITY` |
| `bid.refill-per-second` | `2` | `BID_RATE_LIMIT_REFILL_PER_SECOND` |
| `redis.command-timeout` | `200ms` | `RATE_LIMIT_REDIS_TIMEOUT` |

**이 값들은 확정값이 아니라 제안값입니다.** 유효 입찰은 최고가를 1건씩 갱신하므로 사람 손으로 낼 수 있는 것은 초당 1~2건이 상한이고, `capacity` 5는 소프트클로즈 구간의 연타를 흡수하는 여유분입니다. 실사용 로그의 사용자별 req/s 분포로 재조정할 값입니다.

## fail-open

`command-timeout`을 기본 Redis 연결(`spring.data.redis.timeout`, 5초)보다 훨씬 짧은 **200ms**로 잡았습니다. Redis가 응답 없이 멈췄을 때 입찰 요청이 이 값만큼만 붙들렸다가 **통과**해야 하기 때문입니다.

> Rate Limiter가 죽었다고 입찰 자체를 막지 않습니다. 어뷰징 방어보다 서비스 가용성이 우선이라고 본 것입니다.

## 코드 위치

| 무엇 | 파일 |
| --- | --- |
| 인터페이스 | `domain/bid/ratelimit/BidRateLimiter.java` |
| 구현 | `domain/bid/ratelimit/RedisTokenBucketBidRateLimiter.java` |
| 설정 | `domain/bid/ratelimit/BidRateLimitProperties.java` |
| 적용 지점 | `domain/bid/interceptor/BidRateLimitInterceptor.java` |
| Redis 클라이언트 | `global/redis/RateLimiterRedisClient.java` |

거절되면 `BidErrorType.TOO_MANY_BIDS`(7009, HTTP 429)가 나갑니다.

## 남은 것

> **TODO(담당자)**: 버킷 키를 무엇으로 잡았는지(사용자별인지 사용자+물품별인지), 그리고 SMS 발송에도 같은 제한을 걸었는지 적어 주세요.

---

[← 위키 홈으로](Home)
