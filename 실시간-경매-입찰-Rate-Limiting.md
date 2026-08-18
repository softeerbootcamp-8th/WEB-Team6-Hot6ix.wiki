# 입찰 Rate Limiting

> 입찰 API에 **사용자 단위 Token Bucket**을 겁니다. Redis + Lua로 판정하고, Redis가 죽으면 **통과시킵니다(fail-open)**.
> 리미터는 보조 방어선입니다. 입찰의 실제 규칙(금액·상태·중복)은 [Redis Lua 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)이 지킵니다.

## 무엇을 막는가

두 층을 구분합니다.

```text
요청 수를 자른다        Token Bucket 리미터   → 연타, 스크립트 어뷰징, 한 사용자발 폭주
입찰이 유효한지 판정한다  Redis Lua            → 현재가 미달, 입찰 단위, 자기 물품, 미참여, 마감 후
```

리미터가 없어도 잘못된 입찰은 통과하지 못합니다. 리미터는 **거기까지 가는 요청의 수 자체를 줄이는 장치**입니다. 그래서 리미터가 죽었다고 입찰을 막지 않습니다.

## 어디에 걸리나

`BidRateLimitInterceptor`가 입찰 경로 하나에만 붙습니다.

```java
registry.addInterceptor(authInterceptor)
        .addPathPatterns("/api/v1/**")
        .excludePathPatterns("/api/v1/oauth/kakao/callback");

registry.addInterceptor(bidRateLimitInterceptor)
        .addPathPatterns("/api/v1/auction-items/*/bids");
```

이 경로에 있는 핸들러는 `POST /api/v1/auction-items/{auctionItemId}/bids` 하나뿐입니다.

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

**등록 순서가 곧 실행 순서입니다.** `AuthInterceptor`가 먼저 돌아 `SessionKeys.USER_ID`를 요청 속성에 채워두므로, 리미터는 세션을 다시 열지 않고 그 값을 재사용합니다.

요청 속성에 userId가 없으면 리미터는 그냥 통과시킵니다. 비로그인 요청은 `AuthInterceptor`가 이미 401로 막았거나 `@GuestAllowed`로 허용한 대상이라 리미터가 판단할 몫이 아니기 때문입니다.

## 버킷 키는 사용자 단위다

```text
rate-limit:bid:{userId}
```

**물품별이 아니라 사용자별입니다.** 한 사람이 여러 물품에 동시에 입찰하면 그 요청들이 **하나의 버킷을 함께 소모**합니다. 제한하려는 대상이 "특정 물품에 몰리는 트래픽"이 아니라 "한 사용자가 쏟아내는 요청 수"이기 때문입니다.

## 알고리즘 — Token Bucket

`backend/src/main/resources/lua/token_bucket.lua` 하나로 판정합니다. 버킷 상태(`tokens`, `last_refill`)를 Redis 해시 하나에 담습니다.

```text
KEYS[1] 버킷 키
ARGV[1] capacity             버킷 최대 용량
ARGV[2] refill_rate_per_sec  초당 토큰 충전량
ARGV[3] requested_tokens     이번 요청이 소모할 토큰 수 (입찰은 항상 1)

반환: 1(허용) 또는 0(거절)
```

읽기·충전·차감·TTL 설정이 **한 스크립트 안에서 원자적으로** 끝납니다. 애플리케이션이 상태를 읽어와 계산한 뒤 다시 쓰는 방식이면 동시 요청 사이에 read-modify-write 경합이 생깁니다.

키에는 `EXPIRE`가 걸립니다.

```lua
local ttl = math.ceil(capacity / refill_rate)
```

버킷이 가득 차는 데 걸리는 시간이 지나면 그 뒤로는 상태를 들고 있을 이유가 없습니다. 기본값(용량 5, 초당 2)이면 3초입니다.

### 시각을 Redis의 `TIME`에서 가져온다

애플리케이션 서버 시각을 쓰지 않습니다. 여러 WAS가 각자의 시계로 `now`를 계산해 넘기면 서버 간 clock drift만큼 토큰이 과다·과소 충전됩니다. 스크립트를 실행하는 Redis 노드는 항상 하나이므로 `TIME`을 기준으로 삼으면 그 문제가 사라집니다.

### 채울 토큰이 있을 때만 `last_refill`을 전진시킨다

```lua
local refill = math.floor((elapsed_ms / 1000) * refill_rate)

if refill > 0 then
    tokens = math.min(capacity, tokens + refill)
    last_refill = now
end
```

토큰은 정수 단위로만 채웁니다. 이때 `refill`이 0인데도 `last_refill`을 지금으로 옮기면, 그 사이에 쌓인 **소수점 이하 토큰이 매번 버려집니다.** 요청이 잦을수록 이 절삭이 반복되어 장기적으로 리필이 느려집니다. 그래서 실제로 채울 토큰이 있을 때만 시각을 갱신합니다.

### 거절할 때는 아무것도 쓰지 않는다

```lua
-- 거절 시에는 상태를 쓰지 않는다.
return 0
```

다음 요청이 `last_refill` 기준으로 경과 시간을 다시 계산하면 이번에 놓친 리필까지 포함되므로 **결과는 같습니다.** 대신 연타나 DoS 상황에서 매 거절마다 Redis 쓰기가 발생하는 것을 막을 수 있습니다. 거절이 폭주할 때가 정확히 Redis를 아껴야 하는 상황입니다.

## 설정값

`application.yaml`의 `upbid.rate-limit` 아래입니다.

| 키 | 기본값 | 환경변수 |
| --- | --- | --- |
| `bid.enabled` | `true` | `BID_RATE_LIMIT_ENABLED` |
| `bid.capacity` | `5` | `BID_RATE_LIMIT_CAPACITY` |
| `bid.refill-per-second` | `2` | `BID_RATE_LIMIT_REFILL_PER_SECOND` |
| `redis.command-timeout` | `200ms` | `RATE_LIMIT_REDIS_TIMEOUT` |

**버킷 크기와 리필 속도는 확정값이 아니라 제안값입니다.** 유효 입찰은 최고가를 1건씩 갱신하므로 사람 손으로 낼 수 있는 것은 초당 1~2건이 상한이고, `capacity` 5는 소프트클로즈 구간의 연타를 흡수하는 여유분입니다. 실사용 로그의 사용자별 req/s 분포로 재조정할 값이라 상수가 아니라 프로퍼티로 두었습니다.

`enabled: false`는 운영 중 리미터만 급히 내려야 할 때를 위한 스위치입니다. 이 경우 Redis를 아예 호출하지 않고 항상 허용합니다.

## Redis 연결을 따로 쓴다

리미터는 마감 예약·ShedLock이 쓰는 기본 Redis 연결을 쓰지 않고, `RateLimiterRedisClient`가 만든 **전용 커넥션**을 씁니다.

| | 기본 연결 | 리미터 전용 |
| --- | --- | --- |
| 커맨드 타임아웃 | `spring.data.redis.timeout` (5s) | `upbid.rate-limit.redis.command-timeout` (200ms) |
| 쓰는 곳 | 마감 예약, ShedLock, Seed 등 | 입찰 리미터 |

같은 Redis 서버를 봅니다. 호스트·포트·인증정보·TLS 트러스트스토어는 Boot가 `spring.data.redis.*`로 구성한 `DataRedisConnectionDetails`에서 그대로 읽습니다(Testcontainers `@ServiceConnection`에서도 동일하게 채워집니다). **커맨드 타임아웃만 짧게** 가져가는 것이 분리의 목적입니다.

### 커넥션을 빈으로 노출하지 않는다

`RateLimiterRedisClient`는 `LettuceConnectionFactory`와 `StringRedisTemplate`을 **private 필드로만** 들고 있고, 밖에는 `execute`만 노출합니다.

> Boot의 Redis 자동설정은 `@ConditionalOnMissingBean(RedisConnectionFactory.class)`로 동작합니다. 같은 타입의 빈을 애플리케이션이 하나라도 직접 등록하면 **기본 자동설정이 통째로 물러납니다.** 그러면 마감 예약과 ShedLock이 의도치 않게 리미터 전용 설정(200ms 타임아웃)으로 갈아타 버립니다.

SSL 옵션도 Boot의 `LettuceConnectionConfiguration`이 하는 것과 같은 방식으로 직접 `ClientOptions`에 반영합니다. 이걸 빠뜨리면 운영 Redis의 자체 서명 인증서를 신뢰하지 못해 TLS 핸드셰이크가 실패합니다(#294에서 겪은 함정).

## fail-open

Redis가 응답하지 않아도 입찰은 통과합니다.

```java
try {
    Long allowed = redisClient.execute(TOKEN_BUCKET_SCRIPT, List.of(key), ...);
    return allowed != null && allowed == 0L;
} catch (RedisException | DataAccessException e) {
    log.warn("입찰 리미터 Redis 장애, fail-open으로 통과시킨다: {}", e.getMessage());
    return false;
}
```

- **200ms만 붙들립니다.** 커맨드 타임아웃을 기본 연결(5초)보다 훨씬 짧게 잡은 이유가 이것입니다. Redis가 응답 없이 멈춰도 입찰 요청이 오래 붙들리지 않습니다.
- **`null`도 허용 방향으로 처리합니다.** 정상 실행에서는 나오지 않는 값이지만, 나오더라도 fail-open과 같은 방향으로 둡니다.
- 인터페이스가 "허용 여부"가 아니라 **"거절 여부"(`isRateLimited`)를 묻습니다.** 목(mock)의 기본 boolean 반환값이 `false`이므로, 이 방향으로 두면 리미터를 스텁하지 않은 테스트가 자동으로 "제한 없음"을 뜻해 그대로 통과합니다.

> 어뷰징 방어보다 서비스 가용성이 우선이라고 본 것입니다. 리미터가 죽어도 입찰의 실제 규칙은 Redis Lua와 DB가 그대로 지킵니다.

## 거절 응답

```text
HTTP 429  code 7009  "요청이 너무 많습니다. 잠시 후 다시 시도해주세요."
```

`BidErrorType.TOO_MANY_BIDS`이고, 인터셉터가 `ApplicationException`으로 던져 `GlobalExceptionHandler`가 공통 형식으로 내보냅니다.

## 부하 테스트에서는 꺼 둔다

`application-perf.yaml`에서 기본값이 `false`입니다.

```yaml
upbid:
  rate-limit:
    bid:
      enabled: ${BID_RATE_LIMIT_ENABLED:false}
```

서비스 규칙(초당 1~2건 상한)은 **실사용자 손 속도** 기준입니다. 부하 테스트 VU는 응답을 받는 즉시 다음 요청을 쏘므로, 켜 두면 서버 처리량이 아니라 **버킷의 재충전 속도(초당 2건)를 재게 됩니다.** 실측에서는 `seed.sh`의 연속 입찰조차 7009로 거절됐습니다.

리미터 자체를 검증하려면 `run.sh --bid-rate-limit on`으로 되돌립니다(#319/#324).

## SMS 발송 제한은 별개다

전화번호 인증의 발송 제한은 이 Token Bucket과 **다른 구조**입니다. Redis Lua가 아니라 `VerificationCodeStore`의 발송 이력으로 세고, 키는 userId가 아니라 **전화번호**입니다.

| 제한 | 값 | 에러 |
| --- | --- | --- |
| 재발송 쿨다운 | 1분 | `SEND_COOLDOWN` |
| 시간당 발송 | 5회 | `SEND_HOURLY_LIMIT_EXCEEDED` |
| 일당 발송 | 10회 | `SEND_DAILY_LIMIT_EXCEEDED` |
| 서비스 전체 일일 발송 | 500건 | `DAILY_TOTAL_LIMIT_EXCEEDED` |
| 인증번호 입력 실패 | 5회 (초과 시 코드 폐기) | `CODE_MAX_FAIL_EXCEEDED` |

마지막 총량 제한은 어뷰징 방어가 아니라 **과금 방어**입니다.

Slack 알림도 자체 쿨다운(`SlackRateLimiter`)을 갖고 있지만, 이쪽은 Redis가 아니라 인스턴스 메모리(`ConcurrentHashMap`) 기반입니다. logback이 만드는 `SlackAppender`가 쓰는 객체라 Spring 빈이 될 수 없기 때문입니다 ([Slack 알림](Monitoring-Slack-알림)).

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

fail-open이므로 **리미터는 언제든 통째로 무력화될 수 있습니다.** 중복 입찰이나 금액 규칙을 리미터가 막아 줄 것으로 기대하면 안 됩니다. 그건 Redis Lua와 `bids`의 UNIQUE 제약이 하는 일입니다.

### 버킷은 물품을 구분하지 않는다

같은 사용자가 여러 물품에 동시에 입찰하면 **합산되어 하나의 버킷을 소모합니다.** 여러 물품이 동시에 소프트클로즈에 들어가는 상황에서 정상 사용자가 걸릴 수 있습니다. 값을 조정할 때 이 점을 함께 봐야 합니다.

### `refill-per-second`를 0으로 두지 않는다

TTL을 `capacity / refill_rate`로 계산하므로 0이면 이 식이 성립하지 않아 스크립트가 실패하고, fail-open 규칙에 따라 리미터가 통째로 무력화됩니다. 리미터를 끄려면 `enabled: false`를 씁니다.

### 부하 테스트 결과를 볼 때 리미터 상태를 먼저 확인한다

리미터가 켜진 채로 잰 처리량은 서버 한계가 아니라 버킷 재충전 속도입니다. 요청이 물품 행 락까지 도달하지 않으므로 락 지표도 의미가 없습니다.

### 전용 커넥션을 빈으로 꺼내지 않는다

`RateLimiterRedisClient` 안의 `LettuceConnectionFactory`를 `@Bean`으로 노출하는 순간 Boot의 Redis 자동설정이 물러나고, 애플리케이션 전체가 200ms 타임아웃을 쓰게 됩니다.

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
