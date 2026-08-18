# Redis Stream 기반 입찰 영속화

> Redis Lua가 승인한 입찰은 사용자 응답과 분리해 Redis Stream으로 MySQL에 전달합니다.
> Stream은 Redis와 MySQL을 하나의 트랜잭션으로 만들지는 않지만, 이벤트 유실 방지와 재전달을 통해 최종 반영 경로를 제공합니다.

> **이 문서의 책임:** Stream 이벤트의 소비·재처리·ACK·격리 규칙을 설명합니다. 자료구조 선택은 [Redis 자료구조 선택](Redis-자료구조-선택), 저장소 사이의 정합성 모델은 [Redis와 MySQL 사이의 정합성](Redis-MySQL-정합성)에서 다룹니다.
>
> **대표 구현:** [PR #337 — Redis Lua와 Stream 기반 입찰 처리 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337) · [PR #352 — Stream 재처리 안전장치](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352)

## 목차

- [배경과 전체 흐름](#배경)
- [Stream 이벤트와 Consumer Group](#stream-이벤트)
- [Pending 우선 처리와 MySQL 반영](#pending을-먼저-처리하는-이유)
- [ACK·재처리·멱등 저장](#ack와-delete-순서)
- [격리와 Head-of-Line Blocking](#격리-stream)
- [처리량·관측·검증](#처리량과-backlog)
- [보장 범위와 남은 과제](#보장하는-것과-보장하지-않는-것)
- [고정 코드 링크](#코드-위치)

## 배경

Redis Lua 도입 후 진행 중인 경매의 판정 원본은 Redis가 됐습니다.

```text
입찰 요청
  ↓
Redis Lua 판정
  ↓
Redis 현재가 갱신
  ↓
사용자 성공 응답
```

하지만 경매가 끝난 뒤 결과 조회, 낙찰 후보 계산과 거래 처리는 MySQL 데이터를 사용합니다. 따라서 Redis에서 승인한 모든 입찰을 결국 MySQL에 기록해야 합니다.

가장 단순한 방법은 Lua 성공 후 애플리케이션에서 MySQL을 호출하는 것입니다.

```text
Lua 승인
  ↓
애플리케이션에서 MySQL INSERT
```

이 구조에서는 다음 문제가 발생합니다.

```text
Lua 승인 성공
  ↓
애플리케이션 종료
  ↓
MySQL 저장 호출이 실행되지 않음
```

Redis에는 최고가가 반영됐지만 MySQL에 저장할 입찰 이력이 사라집니다. 애플리케이션 메모리에는 복구할 이벤트가 남지 않습니다.

따라서 입찰 상태 변경과 MySQL에 전달할 이벤트 생성을 Redis 안에서 원자적으로 묶을 저장소가 필요했습니다.

## 검토한 방법

| 방법 | 장점 | 한계 |
| --- | --- | --- |
| Lua 성공 후 MySQL 동기 저장 | 사용자 응답 전에 DB 반영을 확인할 수 있다 | Redis와 MySQL 사이에서 앱이 종료되면 불일치가 발생하고 응답이 DB 커밋에 종속된다 |
| 애플리케이션 메모리 큐 | 구현이 단순하다 | 앱 재시작과 재배포 시 이벤트가 유실될 수 있다 |
| Kafka | 처리량, 파티셔닝과 내구성이 강하다 | 현재 규모에 비해 인프라와 운영 복잡도가 크다 |
| SQS | 관리형 큐와 재시도·DLQ를 제공한다 | Redis 상태 변경과 SQS 발행을 원자적으로 묶을 수 없다 |
| Redis Pub/Sub | 실시간 전달이 간단하다 | 구독자가 없거나 종료되면 메시지가 사라진다 |
| Redis Stream | Redis 상태 갱신과 이벤트 생성을 Lua 하나로 묶을 수 있고 Pending 재전달을 제공한다 | Consumer, 멱등 저장, 실패 격리와 backlog 운영이 필요하다 |

현재 Redis를 경매 판정에 사용하고 있고, `HSET`과 `XADD`를 하나의 Lua에서 실행할 수 있다는 점을 고려해 Redis Stream을 선택했습니다.

## 전체 흐름

```text
클라이언트
  │
  │ POST /bids
  ▼
BidService
  │
  │ bid.lua
  ▼
Redis
  ├─ 물품 Hash 갱신
  ├─ requestId 승인 결과 저장
  └─ Stream에 BID_ACCEPTED XADD
         │
         │ 사용자 응답과 분리
         ▼
BidStreamConsumer
  │
  │ XREADGROUP 또는 XCLAIM
  ▼
BidStreamPersistenceService
  │
  │ MySQL 트랜잭션
  ├─ Bid INSERT
  ├─ AuctionItem 조회 상태 갱신
  └─ 내부 DomainEvent 발행
         │
         │ COMMIT 성공
         ▼
Consumer
  ├─ XACK
  └─ XDEL
```

사용자는 Redis Lua가 승인되면 MySQL 저장을 기다리지 않고 응답을 받습니다.

따라서 정상 상황에서도 Redis와 MySQL 사이에는 짧은 반영 지연이 존재합니다. 이는 오류가 아니라 비동기 영속화 구조의 특성입니다.

## 왜 Stream 이벤트 생성까지 Lua에 포함하는가

다음 두 작업을 애플리케이션에서 분리하면 이벤트가 유실될 수 있습니다.

```text
1. HSET으로 현재가 갱신
2. XADD로 승인 이벤트 생성
```

예를 들어 현재가를 갱신한 직후 애플리케이션 또는 Redis 연결이 종료되면 Stream 이벤트가 생성되지 않을 수 있습니다.

현재 `bid.lua`는 다음 작업을 하나의 실행으로 처리합니다.

```lua
redis.call('HSET', KEYS[1],
    'currentPrice', amount,
    'leaderUserId', bidderId,
    'endAt', endAt,
    'totalExtensionSeconds', total)

redis.call('XADD', KEYS[3], '*',
    'type', 'BID_ACCEPTED',
    'requestId', requestId,
    'itemId', itemId,
    'roomId', roomId,
    'bidderUserId', bidderId,
    'amount', amount,
    'acceptedAt', acceptedAt,
    'endAt', endAt,
    'extendedSeconds', extendedSeconds,
    'totalExtensionSeconds', total)

redis.call('HSET', KEYS[2],
    'itemId', itemId,
    'bidderUserId', bidderId,
    'amount', amount,
    ...)
```

다른 Redis 요청은 이 작업 중간에 끼어들 수 없습니다.

정상적인 Lua 실행 경로에서는 다음 상태만 외부에 공개됩니다.

```text
승인 전 상태

또는

물품 갱신
+ Stream 이벤트 생성
+ requestId 결과 저장
```

물품 상태만 갱신되고 MySQL에 전달할 이벤트가 만들어지지 않는 중간 상태를 방지합니다.

## Stream 이벤트

현재 `auction:bid:stream`에는 세 가지 이벤트가 들어갑니다.

| 이벤트 | 역할 |
| --- | --- |
| `BID_ACCEPTED` | 승인된 입찰을 MySQL에 저장 |
| `ITEM_CLOSE_ADVANCED` | 판매자의 마감 앞당기기를 MySQL에 반영 |
| `ITEM_CLOSING` | Redis 최종 스냅샷으로 물품을 낙찰 또는 유찰 처리 |

입찰과 마감 이벤트를 같은 Stream에 넣은 이유는 순서를 보존하기 위해서입니다.

```text
BID_ACCEPTED 11,000원
BID_ACCEPTED 20,000원
ITEM_CLOSING
```

Consumer가 이 순서대로 MySQL에 반영하면 마감 전에 Redis에서 승인된 입찰이 DB에 저장된 후 물품이 최종화됩니다.

마감 이벤트를 별도 Consumer가 먼저 처리하면 MySQL에는 마지막 입찰이 반영되지 않은 상태로 물품이 마감될 수 있습니다.

## Consumer Group 준비

애플리케이션 기동 시 다음 Consumer Group을 생성합니다.

```text
Stream: auction:bid:stream
Group:  bid-mysql-writers
Consumer: {HOSTNAME}-bid-writer
```

그룹 생성 시 시작 위치는 `0-0`입니다.

```java
xGroupCreate(
    streamKey,
    groupName,
    ReadOffset.from("0-0"),
    true
);
```

`MKSTREAM`에 해당하는 옵션을 사용하므로 Stream이 아직 없어도 Consumer Group을 준비할 수 있습니다.

여러 애플리케이션이 동시에 기동해 이미 그룹이 존재하면 Redis가 `BUSYGROUP`을 반환합니다. 이 경우에만 정상적인 멱등 초기화로 보고 무시합니다.

기존 이벤트가 있는 상태에서 그룹을 처음 생성하면 `0-0` 이후의 과거 이벤트부터 읽습니다.

## 현재 Consumer 실행 구조

Consumer는 기본적으로 100ms의 `fixedDelay`로 실행됩니다.

```java
@Scheduled(fixedDelayString =
    "${upbid.bid-stream.poll-delay:100ms}")
@SchedulerLock(
    name = "bid-stream-consumer",
    lockAtMostFor =
        "${upbid.bid-stream.lock-at-most-for:60s}")
```

ShedLock을 사용하므로 애플리케이션 서버가 여러 대여도 한 시점에는 하나의 Consumer만 poll을 수행합니다.

현재 기본 설정은 다음과 같습니다.

| 설정 | 기본값 | 역할 |
| --- | ---: | --- |
| `poll-delay` | 100ms | 한 poll 종료 후 다음 실행까지 대기 |
| `block-timeout` | 50ms | 새 이벤트 읽기 대기 |
| `retry-delay` | 5초 | 일반 Pending 이벤트 재시도 간격 |
| `max-fast-attempts` | 5회 | 빠른 재시도 상한 |
| `halted-retry-delay` | 60초 | 격리된 이벤트 재시도 간격 |
| `transaction-timeout-seconds` | 20초 | DB 트랜잭션 제한 시간 |
| `max-records-per-poll` | 50건 | 한 poll의 최대 처리 건수 |
| `max-drain-duration` | 1초 | 한 poll의 최대 연속 처리 시간 |
| `lock-at-most-for` | 60초 | ShedLock 최대 보유 시간 |

과거처럼 poll 한 번에 한 건만 처리하지 않고, 다음 조건 중 하나에 도달할 때까지 Stream을 연속해서 비웁니다.

```text
Stream이 비어 있음
OR
50건 처리
OR
1초 동안 처리
OR
이벤트 한 건 처리 실패
```

이 때문에 현재 처리량을 단순히 `100ms당 1건 = 초당 10건`으로 계산하면 안 됩니다.

다만 DB 트랜잭션 자체는 여전히 한 건씩 순차 처리합니다.

## Pending을 먼저 처리하는 이유

Consumer Group으로 새 이벤트를 읽으면 해당 이벤트는 Consumer Group의 PEL에 들어갑니다.

PEL은 `Pending Entries List`의 약자입니다.

```text
새 이벤트
  ↓
XREADGROUP으로 Consumer에게 전달
  ↓
PEL에 등록
  ↓
처리 성공 후 XACK
  ↓
PEL에서 제거
```

Consumer가 이벤트를 받은 뒤 종료되면 이벤트는 Stream에서 사라지지 않고 PEL에 남습니다.

현재 Consumer는 새 이벤트보다 그룹 전체에서 가장 오래된 Pending 이벤트를 먼저 확인합니다.

```text
PEL에 이벤트가 있음
→ 가장 오래된 Pending 조회
→ XCLAIM으로 현재 Consumer가 회수
→ 다시 MySQL 반영

PEL이 비어 있음
→ XREADGROUP으로 새 이벤트 조회
```

Consumer 이름은 컨테이너의 `HOSTNAME`을 사용합니다. 재배포 후 Consumer 이름이 달라져도 그룹 전체 PEL에서 가장 오래된 이벤트를 `XCLAIM`하므로 이전 Consumer의 Pending이 고립되지 않습니다.

## MySQL 반영 트랜잭션

Stream 이벤트 한 건은 하나의 MySQL 트랜잭션으로 처리됩니다.

```java
@Transactional(
    timeoutString =
        "${upbid.bid-stream.transaction-timeout-seconds:20}")
public void persist(BidStreamEvent event)
```

트랜잭션은 별도의 `BidStreamPersistenceService`에 선언되어 있습니다.

Consumer가 이 서비스를 호출하고 메서드가 정상 반환될 때 Spring 트랜잭션 커밋까지 완료됩니다. 따라서 Consumer는 서비스 반환 이후에만 ACK를 수행할 수 있습니다.

## BID_ACCEPTED 반영

승인 이벤트는 다음 순서로 MySQL에 반영됩니다.

```text
requestId로 기존 Bid 조회
  ↓
이미 존재하면 fingerprint 비교
  ├─ 동일 → 정상 재전달, 아무 작업 없이 반환
  └─ 다름 → 영구 실패
  ↓
입찰자 조회
  ↓
AuctionItem SELECT ... FOR UPDATE
  ↓
roomId 일치 여부 확인
  ↓
Bid INSERT
  ↓
AuctionItem 현재가·최고 입찰자·마감 시각 반영
  ↓
DomainEvent 발행
  ↓
트랜잭션 COMMIT
```

비동기 영속화 과정에서 사용하는 `SELECT ... FOR UPDATE`는 과거 입찰 API의 비관적 락과 목적이 다릅니다.

| 구분 | 과거 입찰 비관적 락 | Stream 영속화 락 |
| --- | --- | --- |
| 판정 원본 | MySQL | Redis |
| 목적 | 입찰 검증과 승인 | DB 반영 순서와 동시 UPDATE 보호 |
| 사용자 응답 경로 | 포함 | 제외 |
| 락 대기가 API 응답에 미치는 영향 | 직접 영향 | 직접 영향 없음 |

Stream 영속화의 행 락은 여러 DB 반영 작업이나 판매자 마감 변경이 같은 물품을 동시에 덮어쓰지 않도록 보호합니다.

Redis에서 내린 입찰 판정을 MySQL에서 다시 수행하는 용도는 아닙니다.

## 낮은 입찰의 늦은 커밋 방어

예상하지 못한 순서로 높은 입찰이 먼저 DB에 반영되고 낮은 입찰이 나중에 도착하더라도 MySQL 현재가가 내려가면 안 됩니다.

```text
Redis 승인 순서
11,000원 → 20,000원

비정상적인 DB 처리 순서
20,000원 → 11,000원
```

`AuctionItem.applyPersistedBid()`는 기존 DB 현재가보다 높은 상태만 적용하도록 방어합니다.

따라서 낮은 입찰 이력은 보존하더라도 물품의 현재가와 최고 입찰자가 과거 상태로 되돌아가지 않습니다.

정상 구조에서는 단일 Stream Consumer가 순서대로 처리하지만, 재처리나 향후 병렬화에도 대비한 추가 방어입니다.

## 마감 이벤트 반영

### ITEM_CLOSE_ADVANCED

판매자가 마감을 앞당기면 Redis에서 계산한 새로운 `endAt`을 MySQL에 반영합니다.

```text
AuctionItem 행 락
→ roomId 검증
→ 아직 IN_PROGRESS인지 확인
→ Redis의 endAt 반영
→ 마감 앞당기기 DomainEvent 발행
```

이미 물품이 마감된 경우에는 아무 작업 없이 멱등하게 종료합니다.

### ITEM_CLOSING

Redis에서 물품을 `CLOSING`으로 전환하면서 생성한 최종 스냅샷을 MySQL에 반영합니다.

```text
currentPrice
leaderUserId
endAt
totalExtensionSeconds
closedAt
closeReason
```

최고 입찰자가 있으면 낙찰, 없으면 유찰로 최종화합니다.

```text
leaderUserId 있음
→ ItemEnded 발행

leaderUserId 없음
→ ItemPassed 발행
```

MySQL의 오래된 현재가로 낙찰 결과를 다시 계산하지 않고 Redis가 결정한 마감 스냅샷을 사용합니다.

## ACK와 DELETE 순서

Consumer는 다음 순서를 반드시 지킵니다.

```text
1. MySQL 트랜잭션 커밋
2. XACK
3. XDEL
```

### XACK

`XACK`는 Consumer Group에 다음 사실을 알립니다.

> 이 이벤트의 처리가 완료됐으며 더 이상 Pending으로 관리할 필요가 없다.

ACK 성공 전에는 Stream 원문을 삭제하지 않습니다.

ACK 결과가 `1`이 아니거나 ACK 호출이 실패하면 이벤트를 미확인 상태로 보고 `XDEL`을 수행하지 않습니다.

### XDEL

`XDEL`은 성공적으로 처리한 원본 레코드를 Stream에서 물리적으로 삭제합니다.

ACK는 PEL에서 제거하는 작업이고, DELETE는 Stream 본문을 제거하는 작업입니다.

```text
XACK만 실행
→ PEL에서는 제거됨
→ Stream 원문은 남아 있음

XDEL만 실행
→ 원문은 제거됨
→ Consumer Group에는 Pending 정보가 남을 수 있음
```

따라서 DB 커밋과 ACK가 정확성의 핵심이고, XDEL은 처리 완료 레코드를 정리하는 단계입니다.

## MySQL 실패 시 ACK하지 않는 이유

MySQL 트랜잭션이 실패했는데 ACK하면 Redis는 해당 이벤트가 성공적으로 반영됐다고 판단합니다.

```text
MySQL INSERT 실패
  ↓
XACK 실행
  ↓
PEL에서 제거
  ↓
재전달 불가능
```

현재 Consumer는 영속화 중 예외가 발생하면 ACK와 DELETE를 모두 수행하지 않습니다.

```text
MySQL 실패
  ↓
이벤트는 PEL에 유지
  ↓
다음 poll에서 XCLAIM
  ↓
MySQL 재처리
```

Stream이 MySQL 상태를 직접 확인해 재전달하는 것은 아닙니다. Consumer가 MySQL 트랜잭션 성공 여부를 확인하고 ACK 호출 여부를 결정합니다.

## At-least-once와 멱등 저장

Redis Stream은 동일 이벤트가 한 번 이상 전달될 수 있는 At-least-once 구조입니다.

특히 다음 상황에서 중복 전달이 발생합니다.

```text
MySQL COMMIT 성공
  ↓
애플리케이션 종료
  ↓
XACK 실행되지 않음
  ↓
이벤트는 PEL에 남음
  ↓
재시작 후 다시 전달
```

두 번째 처리에서 동일 Bid를 다시 INSERT하면 중복 입찰 이력이 생깁니다.

이를 막기 위해 `bids.request_id`에 UNIQUE 제약을 둡니다.

```text
UNIQUE (request_id)
```

처리 시작 시에도 `requestId`로 기존 Bid를 조회합니다.

```text
기존 requestId 없음
→ 새 Bid 저장

기존 requestId 있음
  ├─ itemId·bidderUserId·amount 동일
  │    → 정상 재전달, 아무 작업 없이 성공
  └─ 하나라도 다름
       → IDEMPOTENCY_CONFLICT
```

선조회 직후 여러 트랜잭션이 동시에 같은 입찰을 저장하더라도 DB UNIQUE 제약이 최종적으로 중복 INSERT를 막습니다.

해당 트랜잭션은 한 번 롤백될 수 있지만, 다음 재전달에서는 먼저 커밋된 Bid를 조회해 정상 중복으로 처리한 후 ACK합니다.

따라서 구분은 다음과 같습니다.

```text
Stream 전달
→ At-least-once

MySQL에 나타나는 입찰 효과
→ requestId 멱등 처리로 한 번
```

Redis Stream 자체가 Exactly-once를 제공하는 것은 아닙니다.

## 장애 시점별 결과

| 장애 시점 | Redis 상태 | MySQL 상태 | 복구 |
| --- | --- | --- | --- |
| Lua의 XADD 이후 Consumer가 읽기 전 종료 | 읽히지 않은 Stream 레코드 | 미반영 | 재기동 Consumer가 새 이벤트로 읽음 |
| XREADGROUP 이후 DB 커밋 전 종료 | PEL에 존재 | 미반영 또는 롤백 | XCLAIM 후 재처리 |
| DB 커밋 후 XACK 전 종료 | PEL에 존재 | 반영 완료 | 재처리 시 requestId로 중복 감지 후 ACK |
| XACK 후 XDEL 전 종료 | PEL에서 제거, 원문은 남을 수 있음 | 반영 완료 | 재전달은 필요하지 않으며 원문 정리만 남음 |
| MySQL 일시 장애 | PEL에 존재 | 미반영 | 재시도 간격 후 재처리 |
| Redis 재시작 | AOF 복구 범위에 따름 | 이전 반영분 유지 | Stream 복구 여부는 Redis 내구성 설정에 의존 |

Stream은 앱 재시작에 대한 복구 경로를 제공하지만, Redis 프로세스와 디스크 자체의 데이터 유실까지 해결하지는 않습니다.

Redis 재시작 후 Stream과 PEL을 복구하려면 AOF와 영속 디스크 설정이 실제 운영 Redis에 적용돼 있어야 합니다.

## 실패 분류

Consumer는 실패를 세 종류로 분류합니다.

| 종류 | 의미 | 처리 |
| --- | --- | --- |
| `TRANSIENT` | 재시도로 복구될 가능성이 있는 실패 | 5초 간격으로 빠른 재시도 |
| `PERMANENT` | 같은 원문을 다시 처리해도 해결되지 않는 실패 | 즉시 격리 기록 |
| `RETRY_EXHAUSTED` | 일반 실패가 최대 빠른 재시도 횟수에 도달 | 격리 기록 |

영구 실패 코드에는 다음 항목이 있습니다.

| 코드 | 의미 |
| --- | --- |
| `EVENT_FORMAT_INVALID` | 필수 필드 누락, 숫자 변환 실패, 지원하지 않는 이벤트 |
| `REFERENCED_RESOURCE_MISSING` | MySQL에 물품, 입찰자 또는 최고 입찰자가 없음 |
| `ROOM_MISMATCH` | Stream의 roomId와 물품의 경매방이 다름 |
| `IDEMPOTENCY_CONFLICT` | 동일 requestId가 다른 입찰 내용으로 이미 저장됨 |
| `RETRY_EXHAUSTED` | 일반 실패가 기본 5회에 도달 |

명시적인 영구 실패는 첫 처리에서 즉시 격리하고, 일반 실패는 기본 5회까지 빠르게 재시도한 뒤 격리합니다.

## 격리 Stream

실패 이벤트는 다음 Redis 자료구조에 기록됩니다.

```text
auction:bid:stream:quarantine
auction:bid:stream:quarantine:index
```

격리 Stream에는 다음 정보가 저장됩니다.

```text
원본 Stream Key
원본 recordId
이벤트 유형
원본 필드 JSON
실패 종류와 실패 코드
예외 클래스와 메시지
전달 횟수
격리 시각
Consumer 이름
```

Index Hash는 같은 원본 이벤트가 반복 실패해도 격리 Stream에 한 번만 기록되도록 합니다.

격리 기록과 Index 갱신은 별도의 Lua로 원자적으로 수행됩니다.

## 현재 격리는 ACK를 의미하지 않는다

현재 격리 정책에서 가장 중요한 점은 다음과 같습니다.

> 영구 실패 이벤트를 격리 Stream에 복사하더라도 원본 이벤트를 ACK하거나 삭제하지 않습니다.

격리는 실패 원문과 원인을 보존하는 작업이지, 해당 이벤트를 처리 완료로 간주하는 작업이 아닙니다.

```text
영구 실패
  ↓
격리 Stream에 원문 기록
  ↓
원본은 PEL에 유지
  ↓
뒤의 새 이벤트는 처리하지 않음
  ↓
기본 60초 간격으로 다시 시도
```

이 정책은 다음과 같은 순서 손상을 막기 위해 선택했습니다.

```text
BID_ACCEPTED
→ 영구 실패

ITEM_CLOSING
→ 뒤에서 대기
```

실패한 입찰을 건너뛰고 `ITEM_CLOSING`을 처리하면 Redis에서 승인된 입찰이 MySQL에 없는 상태로 물품을 마감할 수 있습니다.

경매 진행 중에는 Redis가 판정 원본이므로 낡은 MySQL 상태만으로 누락된 입찰을 재구성하기도 어렵습니다.

따라서 현재는 정합성을 알 수 없는 상태에서 계속 진행하기보다 전체 파이프라인을 중단하고 운영자 조치를 기다리는 정책입니다.

## Head-of-Line Blocking

현재 Consumer는 가장 오래된 Pending 이벤트가 해결될 때까지 새 이벤트를 읽지 않습니다.

```text
event-1 정상 처리
event-2 영구 실패 및 PEL 유지
event-3 정상 입찰
event-4 ITEM_CLOSING
```

실제 처리 결과는 다음과 같습니다.

```text
event-1 처리
event-2 실패 및 격리
event-3 대기
event-4 대기
```

이는 이벤트 순서를 지키는 대신 하나의 실패가 뒤의 모든 처리를 막는 Head-of-Line Blocking입니다.

현재는 모든 경매방과 물품이 하나의 `auction:bid:stream`을 공유합니다. 따라서 영구 실패 한 건의 영향이 해당 물품에만 머물지 않고 전체 경매방으로 전파될 수 있습니다.

격리 후 ACK하고 계속 진행하면 가용성은 높아지지만, 누락된 입찰 뒤의 마감 결과를 신뢰하기 어렵습니다. 파티셔닝은 장애 범위를 줄일 수 있지만 실패한 파티션 내부의 순서 문제까지 해결하지는 못합니다.

현재 남은 운영 과제는 다음과 같습니다.

- 격리 이벤트 발생 즉시 알림
- 원문 수정 또는 데이터 복구 절차
- 운영자 승인 후 재처리하는 방법
- 해결된 원본 이벤트를 ACK·DELETE하는 절차
- 장시간 `halted=1` 상태에 대한 장애 대응
- Stream 파티셔닝 여부와 파티션 수 측정

## 순서 보장 범위

현재 Stream과 Consumer 구조는 전역 순차 처리입니다.

```text
하나의 Stream
+ 하나의 Consumer Group
+ ShedLock으로 한 번에 하나의 poll
+ DB 트랜잭션 단건 처리
```

따라서 같은 물품의 입찰과 마감 순서는 보존하기 쉽지만, 서로 관련 없는 경매방도 같은 처리 순서를 공유합니다.

향후 고정 파티션을 도입하면 다음 구조를 만들 수 있습니다.

```text
itemId 또는 roomId
  ↓ hash
고정 Stream 파티션
  ↓
파티션별 Consumer
```

같은 물품의 이벤트는 같은 파티션에 보내 순서를 유지하고, 서로 다른 파티션은 병렬 처리할 수 있습니다.

다만 현재 코드에는 Stream 파티셔닝과 병렬 Consumer가 구현되어 있지 않습니다. 파티션 수는 로컬 추정만으로 확정하지 않고, 배포 환경에서 승인 이벤트 유입량과 Consumer DB 처리량을 측정한 뒤 결정해야 합니다.

## 처리량과 Backlog

현재 Consumer는 한 poll에서 최대 50건 또는 1초 동안 순차 처리합니다.

처리량은 다음 값에 따라 결정됩니다.

- 이벤트 한 건의 MySQL 트랜잭션 시간
- RDS 응답 시간
- AuctionItem 행 락 대기
- poll 사이의 100ms fixedDelay
- Pending 재처리 여부
- ShedLock으로 활성화된 Consumer 수
- 입찰과 마감 이벤트 유입량

Redis Lua 승인량이 Consumer의 MySQL 반영량보다 많으면 Stream backlog가 증가합니다.

```text
Redis 승인 유입량
>
Consumer DB 반영량

→ backlog 증가
→ MySQL 반영 지연 증가
→ ITEM_CLOSING 도달 지연 증가
```

이는 단순한 성능 문제가 아닙니다. Redis에서 MySQL로 판정 원본을 전환할 수 있는 시간이 늦어지는 정확성 문제이기도 합니다.

## 관측 지표

현재 다음 Micrometer 지표가 구현되어 있습니다.

| 지표 | 의미 |
| --- | --- |
| `upbid.bid.stream.processed` | 이벤트 유형별 성공·실패 수 |
| `upbid.bid.stream.persist` | MySQL 영속화 시간 |
| `upbid.bid.stream.backlog` | Stream에 남아 있는 레코드 수 |
| `upbid.bid.stream.pending` | Consumer Group PEL 크기 |
| `upbid.bid.stream.lag` | 최근 처리 이벤트의 생성 후 경과 시간 |
| `upbid.bid.stream.delivery.lag` | 이벤트별 전달 지연 분포 |
| `upbid.bid.stream.oldest.pending.age` | 가장 오래된 Pending 체류 시간 |
| `upbid.bid.stream.drain.records` | poll 한 번에 처리한 레코드 수 |
| `upbid.bid.stream.drain.duration` | poll 한 번의 연속 처리 시간 |
| `upbid.bid.stream.drain.limited` | 건수·시간 상한 도달 횟수 |
| `upbid.bid.stream.retries` | 실패 종류별 재시도 수 |
| `upbid.bid.stream.quarantined` | 이벤트·실패 코드별 격리 수 |
| `upbid.bid.stream.quarantine.write.failures` | 격리 저장 실패 수 |
| `upbid.bid.stream.ack.failures` | ACK 실패 수 |
| `upbid.bid.stream.halted` | 격리된 Pending으로 파이프라인이 멈췄는지 |

Prometheus에서는 점이 밑줄로 변환됩니다.

```text
upbid_bid_stream_backlog
upbid_bid_stream_pending
upbid_bid_stream_lag_milliseconds
upbid_bid_stream_oldest_pending_age_seconds
upbid_bid_stream_halted
```

특히 다음 조건을 함께 관측해야 합니다.

```text
backlog 지속 증가
oldest pending age 지속 증가
halted = 1
ACK failure 증가
quarantine 증가
```

## 검증한 항목

현재 단위·통합 테스트에서 다음 동작을 검증합니다.

- MySQL 반영이 끝난 후에만 ACK하고 원문을 삭제한다.
- MySQL 반영 실패 시 ACK와 DELETE를 수행하지 않는다.
- ACK 실패 또는 ACK 결과 0이면 원문을 삭제하지 않는다.
- Pending이 있으면 새 이벤트보다 먼저 XCLAIM한다.
- Pending의 재시도 대기시간 전에는 새 이벤트도 읽지 않는다.
- Consumer 재시작 후 Stream 이벤트를 MySQL에 저장한다.
- MySQL 커밋 후 ACK 전에 종료돼도 중복 저장하지 않는다.
- 동일 requestId 동시 재전송도 Redis, Stream과 DB에 각각 한 번 반영한다.
- 높은 입찰이 먼저 DB에 저장돼도 뒤의 낮은 입찰이 현재가를 내리지 않는다.
- 여러 입찰과 마감을 한 poll에서 Stream 순서대로 반영한다.
- 파싱 불가능한 Pending 이벤트를 ACK하지 않고 뒤의 이벤트도 처리하지 않는다.
- 명시적인 영구 실패를 첫 처리에서 격리한다.
- 일반 실패가 최대 시도 횟수에 도달하면 격리한다.
- 동일 원본을 반복 격리해도 격리 Stream에는 한 번만 기록한다.
- poll의 최대 레코드 수와 최대 실행시간을 지킨다.
- 두 번째 이벤트가 실패하면 세 번째 이벤트를 처리하지 않는다.

## 보장하는 것과 보장하지 않는 것

### 보장하는 것

- Lua 승인과 Stream 이벤트 생성은 Redis 안에서 원자적으로 수행된다.
- Consumer가 종료돼도 읽은 이벤트는 PEL에 남는다.
- DB 커밋 전에는 ACK하지 않는다.
- DB 커밋 후 ACK 전에 종료돼도 멱등하게 재처리한다.
- 같은 requestId의 입찰은 MySQL에 중복 저장하지 않는다.
- 입찰과 마감 이벤트를 동일 Stream 순서로 반영한다.
- 실패 원문과 실패 이유를 격리 저장소에 보존한다.

### 보장하지 않는 것

- Redis와 MySQL을 하나의 트랜잭션으로 커밋하지 않는다.
- 사용자 성공 응답 시점에 MySQL 반영이 끝났음을 보장하지 않는다.
- Redis AOF가 설정되지 않은 환경에서 프로세스 장애 후 Stream 복구를 보장하지 않는다.
- SSE 화면 이벤트 전달을 Stream Consumer가 보장하지 않는다.
- 영구 실패 이벤트를 자동으로 복구하지 않는다.
- 하나의 Stream으로 경매방별 장애 격리를 제공하지 않는다.
- 현재 Consumer 처리량이 최대 입찰 승인량을 감당한다고 아직 실 서버에서 검증하지 않았다.

## 현재 결과와 남은 과제

구현과 통합 테스트를 통해 앱 종료, Pending 재처리와 중복 전달에 대한 기본 경로는 검증했습니다.

아직 배포 환경에서는 다음 검증이 필요합니다.

- 초당 승인 이벤트 최대 유입량
- Consumer의 초당 MySQL 반영량
- 입찰 승인부터 MySQL 커밋까지 p95·p99
- backlog가 없는 안정 처리 구간
- backlog 증가 후 회복하는 drain 속도
- `ITEM_CLOSING`의 최대 대기시간
- RDS 장애 후 Pending 자동 복구
- 영구 실패 발생 시 알림과 운영자 복구
- Redis 재시작 후 Stream·PEL 복구
- 단일 Stream과 파티션 구조의 처리량 비교
- 적절한 `max-records-per-poll`과 `max-drain-duration`
- 파티션 수와 병렬 Consumer 수

현재 구조는 Redis 승인 이벤트를 MySQL에 유실 없이 전달하기 위한 기본 토대를 제공합니다. 다만 실제 처리량, Redis 내구성과 영구 실패 복구는 운영 측정과 장애 실험을 통해 추가로 검증해야 합니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| Consumer Group 초기화 | [`domain/bid/config/BidStreamConfig.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/config/BidStreamConfig.java) |
| 운영 설정 | [`domain/bid/config/BidStreamProperties.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/config/BidStreamProperties.java) |
| Stream 이벤트 계약 | [`domain/bid/stream/BidStreamEvent.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamEvent.java) |
| Stream 소비·ACK·재처리 | [`domain/bid/stream/BidStreamConsumer.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamConsumer.java) |
| MySQL 트랜잭션 반영 | [`domain/bid/service/BidStreamPersistenceService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidStreamPersistenceService.java) |
| 실패 분류 | [`domain/bid/stream/BidStreamFailureClassifier.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamFailureClassifier.java) |
| 격리 저장 | [`domain/bid/stream/BidStreamQuarantineStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamQuarantineStore.java) |
| 격리 Lua | [`backend/src/main/resources/lua/quarantine-bid-stream.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/quarantine-bid-stream.lua) |
| Stream 계측 | [`domain/bid/stream/BidStreamMetrics.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamMetrics.java) |
| 파이프라인 통합 테스트 | [`domain/bid/stream/BidPipelineIntegrationTest.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/test/java/com/hot6ix/upbid/domain/bid/stream/BidPipelineIntegrationTest.java) |

## 관련 문서

- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [Redis와 MySQL 정합성](Redis-MySQL-정합성)
- [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)
- [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)
- [낙찰과 차순위 이전](실시간-경매-낙찰과-차순위-이전)
- [Prometheus 지표](Monitoring-Prometheus-지표)
- [운영 대응 절차](Monitoring-운영-대응-절차)

---

[← 위키 홈으로](Home)
