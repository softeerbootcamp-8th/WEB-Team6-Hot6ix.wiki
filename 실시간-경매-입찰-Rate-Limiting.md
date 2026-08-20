# 입찰 Rate Limiting

> 입찰 API에는 사용자 단위 Token Bucket을 적용했습니다. 판정은 Redis Lua에서 처리하며, Redis 장애 시에는 입찰 요청을 허용하는 fail-open 방식으로 동작합니다.
> Rate Limiter는 요청량을 조절하는 보조 장치입니다. 금액·상태·중복 요청과 같은 입찰 규칙은 [Redis Lua 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)에서 별도로 검증합니다.

## 무엇을 막는가

입찰 요청은 Rate Limiting과 유효성 검증을 차례로 거칩니다. 두 단계가 담당하는 역할은 다음과 같습니다.

```text
요청 수를 자른다        Token Bucket 리미터   → 연타, 스크립트 어뷰징, 한 사용자발 폭주
입찰이 유효한지 판정한다  Redis Lua            → 현재가 미달, 입찰 단위, 자기 물품, 미참여, 마감 후
```

Rate Limiter가 동작하지 않더라도 유효하지 않은 입찰은 Lua 검증에서 거절됩니다. 따라서 Rate Limiter는 입찰의 정합성을 보장하기보다, 검증 단계까지 도달하는 요청 수를 줄여 과도한 요청으로부터 시스템을 보호하는 역할에 가깝습니다. 이 역할을 고려해 장애 시에는 입찰 자체를 막지 않도록 했습니다.

## 어디에 걸리나

`BidRateLimitInterceptor`는 입찰 API 경로에만 등록되어 있습니다.

```java
registry.addInterceptor(authInterceptor)
        .addPathPatterns("/api/v1/**")
        .excludePathPatterns("/api/v1/oauth/kakao/callback");

registry.addInterceptor(bidRateLimitInterceptor)
        .addPathPatterns("/api/v1/auction-items/*/bids");
```

현재 이 경로에 해당하는 핸들러는 `POST /api/v1/auction-items/{auctionItemId}/bids` 하나입니다.

```text
요청
  ↓
AuthInterceptor            로그인 확인, userId를 요청 속성에 채운다
  ↓
BidRateLimitInterceptor    요청 속성의 userId로 버킷을 소모한다
  ├─ 거절 → 7009 (HTTP 429)
  └─ 허용
        ↓
     BidController → Redis Lua 입찰 판정
```

인터셉터는 등록된 순서대로 실행됩니다. 먼저 실행되는 `AuthInterceptor`가 `SessionKeys.USER_ID`를 요청 속성에 저장하고, Rate Limiter는 이 값을 재사용합니다. 이 덕분에 Rate Limiter에서 세션을 다시 조회할 필요가 없습니다.

요청 속성에 userId가 없다면 Rate Limiter는 요청을 그대로 통과시킵니다. 비로그인 요청은 앞선 `AuthInterceptor`에서 401로 거절되거나 `@GuestAllowed`에 따라 허용되므로, Rate Limiter가 인증 여부까지 판단하지 않습니다.

## 버킷 키는 사용자 단위다

```text
rate-limit:bid:{userId}
```

버킷은 물품이 아니라 사용자를 기준으로 생성합니다. 한 사용자가 여러 물품에 동시에 입찰하더라도 모든 요청이 같은 버킷을 사용합니다. 특정 물품에 요청이 몰리는 상황보다 한 사용자가 짧은 시간에 반복해서 보내는 요청을 제한하는 것이 목적이기 때문입니다.

## 알고리즘 — Token Bucket

판정 로직은 `backend/src/main/resources/lua/token_bucket.lua`에 구현되어 있습니다. 버킷의 현재 토큰 수(`tokens`)와 마지막 충전 시각(`last_refill`)은 하나의 Redis Hash에 저장합니다.

```text
KEYS[1] 버킷 키
ARGV[1] capacity             버킷 최대 용량
ARGV[2] refill_rate_per_sec  초당 토큰 충전량
ARGV[3] requested_tokens     이번 요청이 소모할 토큰 수 (입찰은 항상 1)

반환: 1(허용) 또는 0(거절)
```

Lua 스크립트는 상태 조회, 토큰 충전과 차감, TTL 설정을 한 번에 처리합니다. 애플리케이션에서 값을 읽고 계산한 뒤 다시 저장하면 동시 요청 사이에 read-modify-write 경쟁이 생길 수 있으므로, 이 과정을 Redis 안에서 원자적으로 수행하도록 했습니다.

키에는 `EXPIRE`가 걸립니다.

```lua
local ttl = math.ceil(capacity / refill_rate)
```

TTL은 빈 버킷이 다시 가득 차는 데 필요한 시간을 기준으로 계산합니다. 그 시간이 지나면 이전 버킷 상태를 유지할 필요가 없기 때문입니다. 기본 설정인 용량 5, 초당 충전량 2를 사용하면 TTL은 3초입니다.

### 시각을 Redis의 `TIME`에서 가져온다

토큰 충전 시각은 애플리케이션 서버가 아니라 Redis의 `TIME` 명령으로 구합니다. 여러 WAS가 각자의 시각을 넘기면 서버 간 clock drift에 따라 충전량이 달라질 수 있습니다. Redis에서 직접 시각을 구하면 모든 요청이 같은 기준을 사용하게 됩니다.

### 채울 토큰이 있을 때만 `last_refill`을 전진시킨다

```lua
local refill = math.floor((elapsed_ms / 1000) * refill_rate)

if refill > 0 then
    tokens = math.min(capacity, tokens + refill)
    last_refill = now
end
```

토큰은 정수 단위로 충전합니다. `refill`이 0인 상황에서 `last_refill`까지 현재 시각으로 바꾸면, 아직 토큰 하나가 되지 못한 경과 시간이 사라집니다. 요청이 자주 들어올수록 이 절삭이 반복되어 실제 충전 속도가 설정값보다 느려질 수 있습니다. 이를 피하기 위해 토큰이 하나 이상 충전될 때만 `last_refill`을 갱신합니다.

### 거절할 때는 아무것도 쓰지 않는다

```lua
-- 거절 시에는 상태를 쓰지 않는다.
return 0
```

거절 시 상태를 저장하지 않아도 다음 요청에서 기존 `last_refill`을 기준으로 전체 경과 시간을 계산하므로 판정 결과는 달라지지 않습니다. 반면 반복 요청이나 DoS 상황에서 거절할 때마다 Redis 쓰기가 발생하는 것은 피할 수 있습니다.

## 설정값

`application.yaml`의 `upbid.rate-limit` 아래입니다.

| 키 | 기본값 | 환경변수 |
| --- | --- | --- |
| `bid.enabled` | `true` | `BID_RATE_LIMIT_ENABLED` |
| `bid.capacity` | `5` | `BID_RATE_LIMIT_CAPACITY` |
| `bid.refill-per-second` | `2` | `BID_RATE_LIMIT_REFILL_PER_SECOND` |
| `redis.command-timeout` | `200ms` | `RATE_LIMIT_REDIS_TIMEOUT` |

현재 버킷 크기와 충전 속도는 운영 로그를 바탕으로 확정한 값이 아니라 초기 설정값입니다. 유효한 입찰은 최고가를 한 건씩 갱신하고, 일반 사용자가 직접 입력할 수 있는 속도도 대체로 초당 1~2건 안쪽이라고 보았습니다. `capacity` 5는 Soft Close 구간에서 발생할 수 있는 짧은 연속 입력을 흡수하기 위한 여유입니다. 추후 사용자별 요청량 분포를 보고 조정할 수 있도록 상수가 아닌 프로퍼티로 관리합니다.

`enabled: false`로 설정하면 Rate Limiter만 비활성화할 수 있습니다. 이때는 Redis를 호출하지 않고 모든 입찰 요청을 허용합니다.

## Redis 연결을 따로 쓴다

Rate Limiter는 마감 예약이나 ShedLock에서 사용하는 기본 Redis 연결과 분리되어 있습니다. `RateLimiterRedisClient`가 별도의 커넥션을 생성해 사용합니다.

| | 기본 연결 | 리미터 전용 |
| --- | --- | --- |
| 커맨드 타임아웃 | `spring.data.redis.timeout` (5s) | `upbid.rate-limit.redis.command-timeout` (200ms) |
| 쓰는 곳 | 마감 예약, ShedLock, Seed 등 | 입찰 리미터 |

두 연결은 같은 Redis 서버를 사용합니다. 호스트, 포트, 인증 정보, TLS Trust Store는 Spring Boot가 `spring.data.redis.*`로 구성한 `DataRedisConnectionDetails`에서 가져옵니다. Testcontainers의 `@ServiceConnection`을 사용할 때도 같은 방식으로 설정됩니다. 연결을 분리한 이유는 Rate Limiter에만 더 짧은 커맨드 타임아웃을 적용하기 위해서입니다.

### 커넥션을 빈으로 노출하지 않는다

`RateLimiterRedisClient`는 `LettuceConnectionFactory`와 `StringRedisTemplate`을 내부 필드로만 관리하고, 외부에는 스크립트 실행을 위한 `execute` 메서드만 제공합니다.

> Spring Boot의 Redis 자동 설정은 `@ConditionalOnMissingBean(RedisConnectionFactory.class)` 조건으로 동작합니다. 애플리케이션에서 같은 타입의 Bean을 직접 등록하면 기본 자동 설정이 적용되지 않습니다. 이 경우 마감 예약과 ShedLock까지 Rate Limiter용 200ms 타임아웃을 사용할 수 있습니다.

SSL 옵션은 Boot의 `LettuceConnectionConfiguration`과 같은 방식으로 `ClientOptions`에 직접 반영합니다. 이 설정이 빠지면 운영 Redis의 자체 서명 인증서를 신뢰하지 못해 TLS Handshake가 실패합니다. 실제로 #294에서 이 문제를 확인했습니다.

## fail-open

Redis가 응답하지 않더라도 입찰 요청은 통과시킵니다.

```java
try {
    Long allowed = redisClient.execute(TOKEN_BUCKET_SCRIPT, List.of(key), ...);
    return allowed != null && allowed == 0L;
} catch (RedisException | DataAccessException e) {
    log.warn("입찰 리미터 Redis 장애, fail-open으로 통과시킨다: {}", e.getMessage());
    return false;
}
```

- 커맨드 타임아웃은 기본 연결의 5초보다 짧은 200ms입니다. Redis가 응답하지 않을 때 입찰 요청이 오래 대기하지 않도록 한 값입니다.
- 정상적인 스크립트 실행에서는 반환되지 않지만, 결과가 `null`인 경우에도 요청을 허용합니다.
- 인터페이스는 허용 여부가 아니라 거절 여부를 `isRateLimited`로 반환합니다. Mock의 기본 boolean 값이 `false`이므로 Rate Limiter를 별도로 Stub하지 않은 테스트도 제한 없는 상태로 동작합니다.

> Rate Limiting 장애가 전체 입찰 장애로 이어지지 않도록 서비스 가용성을 우선했습니다. Rate Limiter를 우회한 요청도 입찰 Lua와 DB 제약을 그대로 거칩니다.

## 거절 응답

```text
HTTP 429  code 7009  "요청이 너무 많습니다. 잠시 후 다시 시도해주세요."
```

거절된 요청에는 `BidErrorType.TOO_MANY_BIDS`를 사용합니다. 인터셉터가 `ApplicationException`을 던지면 `GlobalExceptionHandler`가 공통 에러 응답으로 변환합니다.

## 부하 테스트에서는 꺼 둔다

`application-perf.yaml`에서 기본값이 `false`입니다.

```yaml
upbid:
  rate-limit:
    bid:
      enabled: ${BID_RATE_LIMIT_ENABLED:false}
```

Rate Limit 설정은 실제 사용자가 직접 입찰하는 속도를 기준으로 잡았습니다. 반면 부하 테스트의 VU는 응답을 받자마자 다음 요청을 보내기 때문에, Rate Limiter를 켜 둔 채 측정하면 서버 처리량이 아니라 초당 2개인 토큰 충전 속도를 측정하게 됩니다. 실제 측정에서도 `seed.sh`의 연속 입찰이 7009 응답으로 거절되었습니다.

Rate Limiter 자체를 검증하는 경우에는 `run.sh --bid-rate-limit on` 옵션으로 다시 활성화합니다(#319/#324).

## SMS 발송 제한은 별개다

전화번호 인증의 발송 제한은 입찰 Token Bucket과 별도로 구현되어 있습니다. Redis Lua 대신 `VerificationCodeStore`의 발송 이력을 사용하며, userId가 아닌 전화번호를 기준으로 제한합니다.

| 제한 | 값 | 에러 |
| --- | --- | --- |
| 재발송 쿨다운 | 1분 | `SEND_COOLDOWN` |
| 시간당 발송 | 5회 | `SEND_HOURLY_LIMIT_EXCEEDED` |
| 일당 발송 | 10회 | `SEND_DAILY_LIMIT_EXCEEDED` |
| 서비스 전체 일일 발송 | 500건 | `DAILY_TOTAL_LIMIT_EXCEEDED` |
| 인증번호 입력 실패 | 5회 (초과 시 코드 폐기) | `CODE_MAX_FAIL_EXCEEDED` |

서비스 전체 일일 발송량 제한은 사용자 어뷰징뿐 아니라 SMS 과금이 예상보다 커지는 상황을 막기 위한 장치입니다.

Slack 알림에도 별도의 쿨다운(`SlackRateLimiter`)이 있습니다. 다만 Redis가 아닌 인스턴스 메모리의 `ConcurrentHashMap`을 사용합니다. Logback이 생성하는 `SlackAppender` 내부 객체라 Spring Bean으로 관리하기 어렵기 때문입니다 ([Slack 알림](Monitoring-Slack-알림)).

## 테스트

- 버킷 용량까지는 허용하고 그 다음은 거절한다.
- 리필 시간이 지나면 다시 허용한다.
- Redis 장애 시 예외를 던지지 않고 즉시 허용한다.
- 비로그인 요청은 리미터를 거치지 않고 통과한다.
- 리미터가 제한하면 예외를 던진다.
- 전용 클라이언트가 스크립트를 정상 실행하고 결과를 돌려준다.
- 커맨드 타임아웃이 설정값만큼 짧게 적용된다.

## 주의할 점

### 리미터를 정합성 방어로 쓰지 않는다

fail-open 정책에서는 Redis 장애나 비정상 응답이 발생하면 Rate Limiting이 적용되지 않습니다. 따라서 중복 입찰이나 금액 규칙을 Rate Limiter에 의존해서는 안 됩니다. 해당 검증은 Redis Lua와 `bids` 테이블의 UNIQUE 제약이 담당합니다.

### 버킷은 물품을 구분하지 않는다

같은 사용자가 여러 물품에 입찰하면 모든 요청이 하나의 버킷에서 차감됩니다. 여러 물품이 동시에 Soft Close 구간에 들어가면 정상적인 사용자도 제한될 수 있으므로, 용량과 충전 속도를 조정할 때 이 상황을 함께 고려해야 합니다.

### `refill-per-second`를 0으로 두지 않는다

TTL을 `capacity / refill_rate`로 계산하므로 `refill-per-second`가 0이면 스크립트 실행이 실패합니다. 이후 fail-open 정책에 따라 모든 요청이 허용됩니다. Rate Limiter를 의도적으로 끌 때는 값을 0으로 바꾸지 말고 `enabled: false`를 사용해야 합니다.

### 부하 테스트 결과를 볼 때 리미터 상태를 먼저 확인한다

Rate Limiter가 활성화된 상태에서 측정한 처리량은 서버의 한계가 아니라 버킷 충전 속도에 가까운 값입니다. 요청이 실제 입찰 처리 단계까지 도달하지 않을 수 있으므로 DB 락을 비롯한 후속 지표도 함께 왜곡됩니다.

### 전용 커넥션을 빈으로 꺼내지 않는다

`RateLimiterRedisClient` 내부의 `LettuceConnectionFactory`를 `@Bean`으로 등록하면 Spring Boot의 기본 Redis 자동 설정이 적용되지 않습니다. 그 결과 애플리케이션 전체 Redis 연결에 Rate Limiter용 200ms 타임아웃이 적용될 수 있습니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 무엇 | 파일 |
| --- | --- |
| 인터페이스 | [`domain/bid/ratelimit/BidRateLimiter.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/ratelimit/BidRateLimiter.java) |
| 구현 | [`domain/bid/ratelimit/RedisTokenBucketBidRateLimiter.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/ratelimit/RedisTokenBucketBidRateLimiter.java) |
| 설정 | [`domain/bid/ratelimit/BidRateLimitProperties.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/ratelimit/BidRateLimitProperties.java) |
| 적용 지점 | [`domain/bid/interceptor/BidRateLimitInterceptor.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/interceptor/BidRateLimitInterceptor.java) |
| 인터셉터 등록 | [`global/config/WebMvcConfig.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/config/WebMvcConfig.java) |
| Lua 스크립트 | [`backend/src/main/resources/lua/token_bucket.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/token_bucket.lua) |
| 전용 Redis 클라이언트 | [`global/redis/RateLimiterRedisClient.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/redis/RateLimiterRedisClient.java) |
| 전용 연결 설정 | [`global/redis/RateLimiterRedisProperties.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/redis/RateLimiterRedisProperties.java) |
| 에러 코드 | [`domain/bid/exception/BidErrorType.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/exception/BidErrorType.java) |
| SMS 발송 제한 | [`domain/auth/service/SmsVerificationService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auth/service/SmsVerificationService.java) |
| Slack 알림 쿨다운 | [`global/alert/SlackRateLimiter.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/alert/SlackRateLimiter.java) |

## 관련 문서

- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장)
- [Redis Key 설계](Redis-Key-설계)
- [Redis 도입 배경](Redis-도입-배경)
- [부하 테스트 전략](Performance-부하-테스트-전략)
- [Slack 알림](Monitoring-Slack-알림)

---

[← 위키 홈으로](Home)
