# Redis Lua 기반 원자적 입찰

> 진행 중인 경매에서는 Redis를 입찰 판정 원본으로 사용합니다.
> `bid.lua`는 입찰 검증, 최고가 갱신, Soft Close, 멱등 결과 저장과 MySQL 영속화 이벤트 생성을 하나의 Redis 실행으로 처리합니다.

> **이 문서의 책임:** 한 입찰이 Lua 안에서 어떤 순서로 검증·변경되고 어디까지 원자적인지 설명합니다. Stream의 소비와 장애 복구는 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에서 다룹니다.
>
> **대표 구현:** [PR #337 — Redis Lua와 Stream 기반 입찰 처리 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337)

## 목차

- [배경과 대안 비교](#배경)
- [판정 원본과 Redis 자료구조](#판정-원본)
- [입력과 판정 순서](#lua-입력)
- [승인 시 원자적 변경](#승인-시-원자적으로-변경되는-값)
- [requestId·Redis 시각·Soft Close](#requestid-멱등성)
- [반환값과 원자성의 한계](#애플리케이션-반환값)
- [검증과 남은 과제](#검증한-항목)
- [고정 코드 링크](#코드-위치)

## 배경

기존 비관적 락은 MySQL 정합성을 보장했지만, 동일 물품에 입찰이 집중되면 행 락을 기다리는 요청들이 DB 커넥션을 점유했습니다.

```text
Hot Item 입찰 집중
  ↓
SELECT ... FOR UPDATE 대기
  ↓
HikariCP 커넥션 점유
  ↓
Pending과 Acquire Latency 증가
  ↓
API p95·p99 증가
```

이를 개선하려면 DB 커넥션을 획득하기 전에 입찰을 판정하고, 거절될 요청이 MySQL까지 진입하지 않도록 해야 했습니다.

Redis의 각 명령은 원자적으로 실행되지만, 여러 명령을 애플리케이션에서 나누어 호출하면 전체 입찰 판정은 원자적이지 않습니다.

```text
A: HGET currentPrice → 10,000
B: HGET currentPrice → 10,000

A: 11,000원 입찰 가능
B: 20,000원 입찰 가능

B: HSET currentPrice 20,000
A: HSET currentPrice 11,000
```

`HGET`과 `HSET` 각각은 원자적이지만, 두 명령 사이에 다른 요청이 끼어들 수 있으므로 현재가가 역전될 수 있습니다.

필요한 것은 개별 명령의 원자성이 아니라 다음 작업 묶음의 원자성이었습니다.

```text
최신 상태 조회
→ 입찰 규칙 검증
→ 현재가·최고 입찰자 갱신
→ Soft Close 판정
→ 승인 이벤트 기록
→ 멱등 결과 저장
```

## 검토한 방법

| 방법 | 장점 | 한계 |
| --- | --- | --- |
| MySQL 비관적 락 | DB 트랜잭션 하나로 정합성을 보장하기 쉽다 | 행 락 대기 중 DB 커넥션을 점유한다 |
| Redis 분산 락 | 여러 앱 서버의 접근을 직렬화할 수 있다 | lease, timeout, 소유권, 장애 복구가 필요하며 Redis와 MySQL을 하나의 트랜잭션으로 만들지는 못한다 |
| WATCH + MULTI/EXEC | Redis에서 낙관적 충돌 감지가 가능하다 | 충돌 시 EXEC가 취소되므로 앱에서 전체 판정을 다시 시도해야 한다 |
| Redis Lua + MySQL 동기 저장 | Redis 판정은 빠르고 사용자 응답 전에 DB 저장을 보장한다 | Redis와 MySQL 사이의 원자성을 보장할 수 없고 응답이 다시 MySQL 커밋에 종속된다 |
| Redis Lua + Stream 비동기 저장 | Redis 안에서 판정과 이벤트 생성을 원자적으로 묶고 DB 저장을 응답 경로에서 분리한다 | Redis 내구성, Stream 재처리, MySQL 멱등성이 추가로 필요하다 |

최종적으로 Redis Lua에서 입찰을 판정하고, 승인 이벤트를 Redis Stream에 기록한 뒤 MySQL에는 비동기로 반영하는 구조를 선택했습니다.

## 왜 WATCH가 아니라 Lua인가

`WATCH`는 감시한 Key가 `EXEC` 전에 변경되면 트랜잭션을 취소합니다.

```text
A: WATCH item
B: WATCH item

A: 현재가 조회
B: 현재가 조회

A: MULTI → 갱신 → EXEC 성공
B: EXEC 취소
```

B의 입찰가가 A보다 높더라도 B의 `EXEC`는 취소됩니다. 따라서 애플리케이션으로 돌아가 최신 값을 다시 읽고 전체 입찰 판정을 재시도해야 합니다.

Lua에서는 조회, 비교, 검증과 갱신이 하나의 스크립트 실행 안에서 완료됩니다.

```text
A의 Lua 실행
  ↓
조회 → 검증 → 갱신
  ↓
B의 Lua 실행
  ↓
A가 갱신한 최신 값 조회 → 검증 → 갱신 또는 거절
```

Lua 실행 중에는 다른 Redis 명령이 끼어들 수 없습니다. 충돌을 애플리케이션 재시도로 해결하지 않고 Redis 안에서 최신 상태를 기준으로 순차 판정할 수 있습니다.

## 판정 원본

경매 진행 중에는 Redis의 물품 Hash를 입찰 판정 원본으로 사용합니다.

```text
경매 시작
  ↓
MySQL 물품·참여자 정보를 Redis에 Seed
  ↓
경매 진행 중
  Redis = 입찰 판정 원본
  MySQL = 승인 이벤트가 비동기로 반영되는 영속 저장소
  ↓
경매 마감 및 비동기 반영 완료
  ↓
MySQL = 최종 조회 원본
```

따라서 `BidService`는 입찰을 판정하기 위해 MySQL의 현재가를 다시 조회하지 않습니다.

Redis 물품 Hash가 없으면 MySQL로 우회하지 않고 내부적으로 `KEY_MISSING`을 반환합니다. 서비스에서는 이를 진행 중이지 않은 물품으로 처리합니다.

Redis 상태가 없는 상황에서 낡은 MySQL 현재가로 입찰을 승인하면 Redis와 MySQL 중 어느 쪽이 최신 상태인지 판단할 수 없기 때문입니다.

## 사용하는 Redis 자료구조

| Key | 자료구조 | 역할 |
| --- | --- | --- |
| `auction:item:{itemId}` | Hash | 물품 상태, 현재가, 최고 입찰자, 마감 시각과 Soft Close 정보 |
| `auction:room:{roomId}:participants` | Set | 약관 동의를 완료한 참여자 ID |
| `auction:room:{roomId}:participant-nicknames` | Hash | 참여자 ID와 화면 표시용 닉네임 |
| `auction:bid:request:{requestId}` | Hash | 요청 fingerprint와 최초 승인 결과 |
| `auction:bid:stream` | Stream | MySQL에 비동기로 반영할 승인 이벤트 |

물품 Hash에는 다음과 같은 필드가 저장됩니다.

```text
status
roomId
itemName
sellerUserId
startingPrice
currentPrice
leaderUserId
bidIncrement
endAt
softCloseTriggerSeconds
softCloseExtendSeconds
totalExtensionSeconds
maxTotalExtensionSeconds
```

참여자 검증에는 전체 참여자 목록을 읽지 않고 `SISMEMBER`를 사용합니다.

```redis
SISMEMBER auction:room:{roomId}:participants {bidderUserId}
```

참여자 수에 따라 Lua 반복 횟수가 증가하지 않기 때문에 스크립트 실행시간을 짧고 예측 가능하게 유지할 수 있습니다.

## Lua 입력

애플리케이션은 다음 Key와 인자를 `bid.lua`에 전달합니다.

```text
KEYS[1] auction:item:{itemId}
KEYS[2] auction:bid:request:{requestId}
KEYS[3] auction:bid:stream

ARGV[1] requestId
ARGV[2] bidderUserId
ARGV[3] amount
```

Spring Data Redis의 `DefaultRedisScript`를 사용합니다.

스크립트는 애플리케이션 기동 시 한 번 읽어두고, 실행할 때 `EVALSHA`를 우선 사용합니다. Redis 재시작 등으로 Script Cache가 사라져 `NOSCRIPT`가 발생하면 Spring Data Redis가 `EVAL`로 다시 실행합니다.

Script Cache 유실은 Lua 코드가 Redis에서 사라졌다는 의미일 뿐, 물품 Hash나 Stream 데이터가 유실됐다는 의미는 아닙니다.

## 입찰 판정 순서

`bid.lua`는 다음 순서로 입찰을 판정합니다.

```text
1. requestId 승인 결과가 이미 존재하는지 확인
2. 동일 requestId의 fingerprint 검증
3. 물품 Hash 존재 여부 확인
4. 관련 Redis Key의 자료형 검증
5. 물품 Hash의 필수 필드와 숫자 형식 검증
6. 물품 진행 상태 검증
7. 판매자 본인 입찰 검증
8. 경매방 참여자 여부 검증
9. Redis 시각으로 마감 여부 검증
10. 현재 최고 입찰자 여부 검증
11. 최소 입찰 금액 검증
12. 입찰 단위 검증
13. Soft Close 적용 여부 계산
14. 물품 Hash 갱신
15. Stream 승인 이벤트 생성
16. requestId 승인 결과 저장
17. 승인 결과 반환
```

### 거절 사유

| 내부 결과 | 의미 |
| --- | --- |
| `KEY_MISSING` | 입찰 판정에 필요한 물품 Hash가 없음 |
| `ITEM_NOT_IN_PROGRESS` | 물품이 진행 중 상태가 아님 |
| `ITEM_CLOSED` | Redis 시각 기준 마감 시각이 지남 |
| `ALREADY_TOP_BIDDER` | 현재 최고 입찰자가 다시 입찰함 |
| `BID_AMOUNT_TOO_LOW` | 최소 입찰 금액보다 낮음 |
| `INVALID_BID_UNIT` | 시작가 기준 입찰 단위가 맞지 않음 |
| `SELLER_CANNOT_BID` | 판매자가 자신의 물품에 입찰함 |
| `TERMS_NOT_AGREED` | 참여 약관에 동의하지 않음 |
| `IDEMPOTENCY_KEY_CONFLICT` | 같은 requestId가 다른 요청 내용에 재사용됨 |

거절된 입찰은 물품 Hash, 승인 결과 Hash와 Stream을 변경하지 않습니다.

## 승인 시 원자적으로 변경되는 값

입찰이 승인되면 하나의 Lua 실행 안에서 다음 세 작업을 수행합니다.

### 1. 물품 상태 갱신

```redis
HSET auction:item:{itemId}
  currentPrice {amount}
  leaderUserId {bidderUserId}
  endAt {endAt}
  totalExtensionSeconds {totalExtensionSeconds}
```

### 2. MySQL 영속화 이벤트 생성

```redis
XADD auction:bid:stream *
  type BID_ACCEPTED
  requestId {requestId}
  itemId {itemId}
  roomId {roomId}
  bidderUserId {bidderUserId}
  amount {amount}
  acceptedAt {acceptedAt}
  endAt {endAt}
  extendedSeconds {extendedSeconds}
  totalExtensionSeconds {totalExtensionSeconds}
```

### 3. 최초 승인 결과 저장

```redis
HSET auction:bid:request:{requestId}
  itemId {itemId}
  roomId {roomId}
  itemName {itemName}
  bidderUserId {bidderUserId}
  bidderNickname {bidderNickname}
  amount {amount}
  acceptedAt {acceptedAt}
  endAt {endAt}
  extendedSeconds {extendedSeconds}
```

다른 입찰 Lua는 이 세 작업 중간의 상태를 볼 수 없습니다.

```text
변경 전 상태
  ↓
bid.lua 전체 실행
  ↓
물품 갱신 + Stream 이벤트 + 승인 결과가 모두 만들어진 상태
```

이 구조를 통해 물품 최고가는 갱신됐지만 정상적인 실행 경로에서 MySQL로 전달할 Stream 이벤트가 생성되지 않는 문제를 방지합니다.

## requestId 멱등성

`requestId`는 한 번의 사용자 입찰 동작을 식별하는 전역 멱등키입니다.

같은 요청이 네트워크 재시도 등으로 다시 들어오면 최초 승인 결과를 반환합니다.

```text
첫 번째 request-1
→ 입찰 승인
→ 물품 Hash 갱신
→ Stream 이벤트 1건 생성
→ 승인 결과 저장

동일한 request-1 재시도
→ 기존 승인 결과 반환
→ 물품 Hash 변경 없음
→ Stream 이벤트 추가 없음
→ duplicate = true
```

동일한 requestId가 다음 중 하나라도 다른 요청에 사용되면 재시도가 아니라 충돌로 처리합니다.

- 물품 ID
- 입찰자 ID
- 입찰 금액

```text
request-1 / item 10 / user 3 / 20,000원
request-1 / item 10 / user 3 / 30,000원
→ IDEMPOTENCY_KEY_CONFLICT
```

동일한 requestId를 다른 물품이나 다른 사용자가 재사용해도 충돌로 거절합니다.

거절 결과는 캐시하지 않습니다. 승인된 요청에 대해서만 최초 승인 결과를 저장합니다.

## Redis 시각을 사용하는 이유

마감 판정과 `acceptedAt`은 애플리케이션 서버 시각이 아니라 Redis의 `TIME` 명령을 기준으로 계산합니다.

```lua
local redisTime = redis.call('TIME')
local decisionAt =
    tonumber(redisTime[1]) * 1000
    + math.floor(tonumber(redisTime[2]) / 1000)
```

애플리케이션 서버가 여러 대이면 각 서버의 시각이 조금씩 다를 수 있습니다. 판정 원본인 Redis에서 시간을 결정해야 모든 요청이 동일한 시계를 사용합니다.

```text
decisionAt >= endAt
→ ITEM_CLOSED
```

입찰 요청이 클라이언트나 애플리케이션에서 생성된 시점이 아니라 Redis Lua가 실제로 실행된 시점을 접수 시각으로 봅니다.

네트워크 지연으로 Redis에 늦게 도착한 요청을 인정할지는 기술적인 사실이 아니라 도메인 정책의 문제이며, 현재 정책은 Redis 도착 시점을 기준으로 합니다.

## Soft Close도 같은 Lua에서 처리하는 이유

입찰 승인과 Soft Close를 서로 다른 명령이나 이벤트로 처리하면 다음 경쟁 상태가 발생할 수 있습니다.

```text
입찰 승인
→ 현재가 갱신

그 사이 마감 처리 실행
→ 물품 마감

뒤늦게 Soft Close 실행
→ 이미 마감된 물품의 마감 시각 변경
```

현재 구현은 입찰 승인 시각이 Soft Close 구간에 포함되는지 같은 Lua 안에서 확인합니다.

```text
acceptedAt >= endAt - trigger
AND
totalExtensionSeconds + extendSeconds
    <= maxTotalExtensionSeconds
```

조건을 만족하면 다음 값을 입찰 승인과 함께 갱신합니다.

- `endAt`
- `totalExtensionSeconds`
- 이번 입찰의 `extendedSeconds`

입찰 Lua와 마감 Lua는 Redis에서 동시에 실행되지 않습니다.

- 입찰 Lua가 먼저 실행되면 마감 시각이 연장된 상태를 마감 Lua가 확인합니다.
- 마감 Lua가 먼저 물품을 `CLOSING`으로 변경하면 이후 입찰은 `ITEM_NOT_IN_PROGRESS`로 거절됩니다.

## 애플리케이션 반환값

Lua의 결과는 `AuctionRedisStore`에서 `RedisBidDecision`으로 변환됩니다.

```java
sealed interface RedisBidDecision {

    record Accepted(
        String requestId,
        long roomId,
        String itemName,
        long bidderUserId,
        String bidderNickname,
        long amount,
        long acceptedAtMillis,
        long endAtMillis,
        int extendedSeconds,
        boolean duplicate
    ) implements RedisBidDecision {}

    record Rejected(Reason reason)
        implements RedisBidDecision {}
}
```

`BidService`는 Redis의 결과를 다시 판정하지 않습니다.

```text
Accepted
→ HTTP 성공 응답 생성
→ 최초 승인인 경우 실시간 SSE 발행 시도

Rejected
→ 사유에 대응하는 비즈니스 예외 반환
```

동일 requestId 재시도로 `duplicate=true`가 반환되면 Stream 이벤트와 SSE를 다시 생성하지 않습니다.

## 원자성이 보장되는 범위

Lua의 원자성은 Redis 내부에 한정됩니다.

| 작업 | Lua와 원자적인가 |
| --- | --- |
| 물품 Hash 검증과 갱신 | 예 |
| Soft Close 판정과 갱신 | 예 |
| 승인 Stream 이벤트 생성 | 예 |
| requestId 승인 결과 저장 | 예 |
| MySQL 입찰 이력 저장 | 아니요 |
| MySQL 물품 상태 갱신 | 아니요 |
| SSE 화면 이벤트 전달 | 아니요 |
| Redis 디스크 영속화 | 별도의 AOF 설정에 따름 |

따라서 다음 표현들은 서로 같은 의미가 아닙니다.

```text
Redis Lua 원자 처리
≠ Redis와 MySQL의 원자 처리
≠ SSE 전달 보장
≠ Redis 장애에도 입찰이 보존된다는 보장
```

MySQL 영속화는 Redis Stream Consumer가 담당하며, 중복 전달은 `requestId` UNIQUE 제약을 이용해 멱등하게 처리합니다.

SSE는 Lua 성공 직후 best-effort로 발행합니다. SSE 발행에 실패해도 Redis의 입찰 승인을 실패로 되돌리지 않습니다.

## Lua는 롤백을 보장하지 않는다

Redis Lua는 실행 중 다른 요청이 끼어들지 않는다는 원자성을 제공합니다. 하지만 스크립트 실행 도중 오류가 발생했을 때 이미 수행한 쓰기를 트랜잭션처럼 롤백하지는 않습니다.

```lua
redis.call('HSET', itemKey, ...)
redis.call('XADD', wrongTypeKey, ...)
```

두 번째 명령이 `WRONGTYPE`으로 실패하면 첫 번째 `HSET`이 자동으로 취소되지 않을 수 있습니다.

현재 스크립트는 예측 가능한 오류가 쓰기 이후에 발생하지 않도록 변경 전에 다음 내용을 검사합니다.

- 물품 Key가 Hash인지
- requestId 결과 Key가 Hash인지
- Stream Key가 Stream인지
- 참여자 Key가 Set인지
- 닉네임 Key가 Hash인지
- 필수 필드가 존재하는지
- 숫자 필드가 올바른 정수인지
- `bidIncrement`가 양수인지

모든 검증이 끝난 후에 `HSET → XADD → HSET`을 실행합니다.

이는 `WRONGTYPE`이나 손상된 필드처럼 예측 가능한 실패로 인한 부분 변경 위험을 줄입니다. Redis 프로세스 종료, OOM이나 디스크 장애까지 Lua가 해결하는 것은 아닙니다.

## 긴 Lua 스크립트의 위험

Lua가 실행되는 동안 Redis는 다른 명령을 처리할 수 없습니다. 따라서 스크립트 실행시간은 짧고 예측 가능해야 합니다.

현재 입찰 Lua는 다음 원칙을 따릅니다.

- 전체 참여자 목록을 읽거나 순회하지 않는다.
- `SISMEMBER`로 한 명의 참여 여부만 확인한다.
- Hash의 필요한 필드만 조회한다.
- 외부 네트워크나 MySQL을 호출하지 않는다.
- 입력 크기에 따라 반복 횟수가 증가하는 로직을 두지 않는다.
- 승인 또는 거절을 한 번의 실행으로 끝낸다.

현재 구조는 단일 Redis 인스턴스를 전제로 합니다. Redis Cluster를 도입하면 Lua가 접근하는 모든 Key의 Hash Slot을 맞춰야 하므로 Key 설계를 다시 검토해야 합니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| 입찰 Lua | [`backend/src/main/resources/lua/bid.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/bid.lua) |
| Lua 실행과 결과 변환 | [`domain/auction/store/AuctionRedisStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisStore.java) |
| 승인·거절 결과 계약 | [`domain/bid/store/RedisBidDecision.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/store/RedisBidDecision.java) |
| 입찰 애플리케이션 서비스 | [`domain/bid/service/BidService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidService.java) |
| Redis 통합 테스트 | [`domain/bid/store/RedisBidLuaIntegrationTest.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/test/java/com/hot6ix/upbid/domain/bid/store/RedisBidLuaIntegrationTest.java) |
| 전체 영속화 파이프라인 테스트 | [`domain/bid/stream/BidPipelineIntegrationTest.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/test/java/com/hot6ix/upbid/domain/bid/stream/BidPipelineIntegrationTest.java) |

## 검증한 항목

Testcontainers 기반 Redis 통합 테스트에서 다음 동작을 검증합니다.

- 승인 시 물품 Hash, 결과 캐시와 Stream 이벤트가 함께 생성된다.
- 동일 requestId와 동일 요청의 재시도는 최초 결과를 반환한다.
- 멱등 재시도는 Stream 이벤트를 추가하지 않는다.
- requestId를 다른 금액, 사용자 또는 물품에 재사용하면 거절한다.
- 거절된 요청은 Redis 상태를 변경하지 않는다.
- Stream Key 자료형이 잘못된 경우 물품 상태 변경 전에 실패한다.
- 숫자 필드가 손상된 경우 상태 변경 전에 실패한다.
- Redis 시각을 기준으로 마감 이후 입찰을 거절한다.
- Soft Close 구간이면 마감 시각을 연장한다.
- 누적 연장 상한을 넘으면 연장하지 않는다.
- 상한에 정확히 도달하는 연장은 허용한다.
- Soft Close 설정이 없어도 일반 입찰은 승인한다.
- 동시 요청에서도 하나의 최신 상태를 기준으로 순차 판정한다.

## 현재 결과와 남은 과제

현재 코드와 통합 테스트를 통해 Redis 내부의 원자적 판정과 멱등 재시도는 검증했습니다.

다만 아직 비관적 락과 동일한 배포 환경·부하 조건으로 Redis 전환 후 성능을 재측정하지 않았습니다. 따라서 다음 항목은 아직 검증이 필요합니다.

- Hot Item 승인 처리량
- API p50·p95·p99
- Redis Lua 실행 지연
- Redis CPU와 메모리 사용량
- Stream 유입량과 MySQL 반영 처리량
- Stream backlog와 oldest pending age
- 입찰 승인부터 MySQL 반영까지의 지연
- SSE 전달 실패 및 화면 반영 지연
- Redis 재시작 후 AOF 복구
- 장애 중 승인 이벤트 유실 여부

Redis Lua를 사용했다는 사실만으로 성능과 장애 복구가 자동으로 개선됐다고 볼 수는 없습니다. 동일 조건에서 재측정하고, Redis 내구성과 Stream 복구 경로를 별도로 검증해야 합니다.

## 관련 문서

- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [입찰 동시성 — 비관적 락](실시간-경매-입찰-동시성-비관적-락)
- [입찰을 MySQL에 남기기](실시간-경매-Redis-Stream-입찰-영속화)
- [Redis 도입 배경](Redis-도입-배경)
- [Redis 자료구조 선택](Redis-자료구조-선택)
- [Redis Seed와 복구](Redis-Seed와-복구)
- [Redis와 MySQL 정합성](Redis-MySQL-정합성)
- [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)

---

[← 위키 홈으로](Home)
