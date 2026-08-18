# Redis와 MySQL 사이의 정합성

> Redis와 MySQL을 하나의 트랜잭션으로 묶지는 않습니다.
> 경매 진행 중에는 Redis를 판정 원본으로 사용하고, Redis가 확정한 사건을 Stream으로 MySQL에 전달한 뒤 마감 커밋이 완료되면 MySQL을 최종 원본으로 전환합니다.

> **이 문서의 책임:** 두 저장소 사이의 성공 의미·실패 시점·멱등성·판정 원본 전환을 설명합니다. Redis 자료구조 자체와 Consumer 구현 세부는 각각의 전문 문서로 넘깁니다.
>
> **대표 구현:** [PR #337 — Redis Lua와 Stream 기반 입찰 처리 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337) · [PR #352 — Stream 재처리 안전장치](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352)

## 목차

- [정합성 모델과 성공 응답의 의미](#정합성-모델)
- [Lua 원자성·requestId·전달 과정](#lua가-묶는-원자성-경계)
- [커밋·ACK 장애와 단조 갱신](#mysql-커밋과-ack-사이의-장애)
- [판정 원본 전환과 Fail-Stop](#판정-원본이-mysql로-전환되는-시점)
- [내구성·복구·Consumer 지연](#redis-내구성과-정합성은-다른-문제다)
- [SSE 정합성과 관측 지표](#sse-정합성과-저장-정합성은-구분한다)
- [보장 범위와 남은 과제](#현재-보장하는-것)
- [고정 코드 링크](#코드-위치)

## 정합성 모델

현재 구조는 Redis와 MySQL의 강한 일관성을 보장하는 분산 트랜잭션이 아닙니다.

```text
Redis
→ 진행 중 입찰·Soft Close·마감 판정

Redis Stream
→ Redis가 확정한 사건 전달

MySQL
→ 입찰 이력과 최종 경매 결과 영속화
```

두 저장소의 역할은 경매 단계에 따라 달라집니다.

| 경매 단계 | 판정 원본 | MySQL의 역할 |
| --- | --- | --- |
| 시작 전 | MySQL | 물품과 경매방의 원본 |
| 시작 준비 | MySQL → Redis Seed | 시작 스냅샷 제공 |
| 입찰 진행 중 | Redis | 비동기로 따라가는 영속 사본 |
| Redis `CLOSING` 이후 DB 반영 전 | Redis | 최종 스냅샷 반영 대기 |
| MySQL 마감 커밋 이후 | MySQL | 입찰 이력·낙찰 결과의 최종 원본 |

따라서 “DB가 항상 Source of Truth”라고 설명하면 현재 구현을 정확히 표현할 수 없습니다.

현재 결정은 다음과 같습니다.

> 경매 진행 중에는 Redis가 판정 원본이고, 마감 결과가 MySQL에 커밋된 이후에는 MySQL이 조회와 후속 처리의 원본입니다.

## 왜 Redis와 MySQL을 하나의 트랜잭션으로 묶지 않았는가

일반적인 MySQL 트랜잭션은 Redis 명령까지 함께 롤백하지 못합니다.

```text
Redis 승인 성공
→ MySQL 저장 실패
```

또는 반대로 다음 상황도 발생할 수 있습니다.

```text
MySQL 저장 성공
→ Redis 갱신 실패
```

두 저장소에 각각 쓰는 것만으로는 원자성이 생기지 않습니다. 이를 강제로 조정하려면 분산 트랜잭션이나 별도의 예약·확정·보상 프로토콜이 필요합니다.

하지만 이 구조를 선택하면 다음 비용이 생깁니다.

- 사용자 응답이 다시 MySQL 커밋에 종속됨
- 구현과 장애 복구 절차가 복잡해짐
- Redis를 도입해 DB Hot Row 경합을 줄이려던 목적이 약해짐
- Redis와 MySQL 사이의 불확실한 중간 상태는 여전히 별도로 처리해야 함

따라서 두 저장소의 동시 커밋을 시도하지 않고 다음 방식으로 문제를 풀었습니다.

```text
Redis에서 상태 변경과 전달 이벤트 생성을 함께 수행
→ Stream으로 최소 한 번 전달
→ MySQL에서 멱등 반영
→ 커밋을 확인한 뒤 ACK
```

이는 강한 일관성이 아니라 내구성 있는 전달과 멱등 처리를 이용한 최종 일관성 모델입니다.

## 입찰 성공 응답의 의미

입찰 API의 성공 응답은 MySQL 커밋 완료를 뜻하지 않습니다.

`bid.lua`가 정상적으로 승인 결과를 반환하려면 다음 작업이 끝나야 합니다.

```text
물품 Hash 갱신
+ BID_ACCEPTED Stream 이벤트 생성
+ requestId 승인 결과 저장
```

이 세 작업은 하나의 Lua 실행 안에서 수행됩니다.

따라서 `201 Created`의 의미는 다음과 같습니다.

> Redis가 입찰을 승인했고, 최신 상태와 MySQL에 전달할 이벤트를 Redis에 기록했습니다.

응답 시점에는 MySQL에 `Bid`가 아직 없을 수 있습니다. Consumer lag가 존재하는 동안 다음 상태는 정상입니다.

```text
Redis currentPrice = 20,000원
MySQL currentPrice = 10,000원
MySQL bids에 20,000원 입찰 없음
```

이때 진행 중 입찰 판정이 MySQL을 읽으면 낡은 값을 보게 됩니다. 따라서 경매 중 판정은 반드시 Redis를 사용해야 합니다.

## Lua가 묶는 원자성 경계

`bid.lua`는 다음 작업을 한 실행에 포함합니다.

```lua
HSET auction:item:{itemId} ...
XADD auction:bid:stream ...
HSET auction:bid:request:{requestId} ...
```

다른 Redis 요청은 Lua 실행 중간에 끼어들 수 없습니다.

정상적으로 `ACCEPTED`가 반환되면 다음 세 상태가 함께 존재합니다.

- 갱신된 현재가와 최고 입찰자
- MySQL에 전달할 `BID_ACCEPTED`
- 동일 요청 재시도에 반환할 승인 결과

Stream 기록을 애플리케이션에서 별도로 실행했다면 다음 유실 구간이 생깁니다.

```text
물품 Hash 갱신 성공
→ 애플리케이션 종료
→ XADD 실행 안 됨
```

현재 구조는 `HSET`과 `XADD`를 Lua에 함께 넣어 이 구간을 제거합니다.

다만 Redis Lua의 원자적 실행은 데이터베이스 트랜잭션의 롤백과 같지 않습니다. 실행 도중 명령 오류가 발생하면 앞에서 수행한 쓰기가 자동으로 취소된다고 보장할 수 없습니다.

현재 `bid.lua`와 `close-auction.lua`는 알려진 실행 오류를 줄이기 위해 쓰기 전에 다음 항목을 먼저 검증합니다.

- Key 자료형
- 필수 Hash 필드
- 숫자 필드 형식
- Stream 자료형
- 물품 상태와 입찰 정책

이 검증은 알려진 부분 쓰기 위험을 줄이지만 Redis 프로세스 종료나 디스크 장애까지 해결하지는 않습니다.

## requestId가 두 저장소를 연결한다

클라이언트는 논리적으로 같은 입찰을 재시도할 때 같은 `Idempotency-Key`를 사용합니다. 이 값이 `requestId`가 됩니다.

Redis에서는 다음 Key로 최초 승인 결과를 보관합니다.

```text
auction:bid:request:{requestId}
```

같은 `requestId`가 다시 들어오면 물품, 입찰자와 금액을 비교합니다.

```text
모두 같음
→ 최초 승인 결과 반환
→ 물품 Hash를 다시 변경하지 않음
→ Stream 이벤트를 다시 만들지 않음

하나라도 다름
→ IDEMPOTENCY_KEY_CONFLICT
```

MySQL의 `bids.request_id`에도 UNIQUE 제약이 있습니다.

```text
uk_bids_request_id
```

Redis는 중복 승인 이벤트 생성을 막고, MySQL은 재전달된 이벤트가 중복 저장되는 것을 막습니다.

## Redis에서 MySQL로 전달하는 과정

```text
bid.lua
  ├─ 현재가 갱신
  ├─ requestId 결과 저장
  └─ XADD BID_ACCEPTED
           │
           ▼
BidStreamConsumer
  ├─ XREADGROUP 또는 XCLAIM
  ├─ MySQL 트랜잭션 실행
  ├─ COMMIT 확인
  ├─ XACK
  └─ XDEL
```

핵심 순서는 다음과 같습니다.

```text
MySQL COMMIT
→ XACK
→ XDEL
```

MySQL 커밋 전에 ACK하면 다음 문제가 발생합니다.

```text
XACK 성공
→ 애플리케이션 종료
→ MySQL 롤백
```

Redis는 이벤트 처리가 끝났다고 판단하지만 MySQL에는 입찰이 없습니다. Consumer Group이 다시 전달할 근거도 사라집니다.

따라서 MySQL 반영에 실패한 이벤트는 ACK하지 않고 PEL에 남깁니다.

## MySQL 커밋과 ACK 사이의 장애

다음 장애 구간도 존재합니다.

```text
MySQL COMMIT 성공
→ 애플리케이션 종료
→ XACK 실행 안 됨
```

이 경우 이벤트는 PEL에 남아 다시 전달됩니다.

Consumer는 `requestId`로 기존 `Bid`를 먼저 조회합니다.

```text
기존 Bid 없음
→ 새 Bid 저장

기존 Bid 있음
  ├─ itemId·bidderUserId·amount 동일
  │    → 정상 재전달
  │    → 다시 저장하지 않고 ACK
  │
  └─ 하나라도 다름
       → IDEMPOTENCY_CONFLICT
       → ACK하지 않음
```

따라서 전달 방식은 정확히 한 번이 아니라 최소 한 번입니다.

MySQL에서는 멱등 처리로 결과적으로 한 번만 반영되도록 만듭니다.

## ACK 이후 XDEL이 실패하는 경우

현재 Consumer는 ACK가 성공한 뒤 원본 Stream 레코드를 삭제합니다.

```text
MySQL COMMIT
→ XACK 성공
→ XDEL 실패
```

이 경우 MySQL 정합성은 깨지지 않습니다. 이미 ACK된 이벤트는 같은 Consumer Group에서 다시 처리되지 않습니다.

다만 원본 레코드가 Stream에 남아 다음 문제가 생길 수 있습니다.

- Stream 크기가 실제 미처리량보다 크게 보임
- `backlog` 지표가 0으로 내려오지 않음
- 장기간 누적되면 Redis 메모리를 사용함

따라서 `ACK 성공·XDEL 실패`는 입찰 유실 문제가 아니라 정리와 관측 문제로 구분해야 합니다.

## MySQL 상태가 과거로 돌아가지 않게 하는 방법

현재 Consumer는 한 번에 한 이벤트씩 순차 처리하지만, 장애 재처리나 향후 병렬화까지 고려하면 DB 커밋 순서가 항상 Redis 승인 순서와 같다고 가정할 수 없습니다.

예를 들어 다음 순서로 커밋될 수 있습니다.

```text
20,000원 입찰 MySQL 반영
→ 10,000원 입찰이 뒤늦게 반영
```

단순 대입하면 현재가가 10,000원으로 내려가는 Lost Update와 유사한 문제가 생깁니다.

`AuctionItem.applyPersistedBid()`는 이를 막기 위해 단조 증가 규칙을 적용합니다.

- 기존 현재가보다 높은 금액만 현재가와 최고 입찰자를 변경
- 더 이른 `endAt`으로 Soft Close 결과를 되돌리지 않음
- 더 작은 누적 연장값으로 덮지 않음
- 판매자 마감 앞당기기 이후의 시각 관계를 확인

MySQL 반영 시 물품 행도 `findByIdForUpdate()`로 잠급니다.

이 락은 입찰 판정을 다시 수행하기 위한 락이 아닙니다. 비동기 이벤트가 같은 물품 행을 동시에 덮어쓰지 않도록 MySQL 반영 구간만 직렬화하는 역할입니다.

## 입찰과 마감을 같은 Stream에 넣은 이유

현재 Stream에는 다음 사건이 함께 들어갑니다.

```text
BID_ACCEPTED
ITEM_CLOSE_ADVANCED
ITEM_CLOSING
```

같은 물품에서 다음 순서가 만들어졌다고 가정합니다.

```text
BID_ACCEPTED 10,000원
BID_ACCEPTED 20,000원
ITEM_CLOSING
```

Consumer는 앞선 입찰을 MySQL에 반영한 뒤 `ITEM_CLOSING`을 처리합니다.

`ITEM_CLOSING`에는 Redis 마감 시점의 최종 스냅샷이 들어 있습니다.

- 최종 현재가
- 최종 최고 입찰자
- 최종 마감 시각
- 누적 연장 시간
- 마감 판정 시각

Consumer는 이 스냅샷으로 MySQL 물품을 `SOLD` 또는 `FAILED`로 최종화합니다.

마감 이벤트가 입찰 이벤트를 앞지르면 Redis에서 승인된 마지막 입찰이 MySQL에 저장되기 전에 물품이 마감될 수 있습니다. 이를 막기 위해 현재는 입찰과 마감을 하나의 Stream에서 순차 처리합니다.

## 판정 원본이 MySQL로 전환되는 시점

자연 마감 시 Redis는 물품 상태를 바로 `SOLD` 또는 `FAILED`로 만들지 않습니다.

```text
IN_PROGRESS
→ close-auction.lua
→ CLOSING
→ ITEM_CLOSING XADD
→ MySQL 트랜잭션
→ SOLD 또는 FAILED
```

Redis의 `CLOSING`은 새로운 입찰을 차단하지만 MySQL 최종화가 아직 끝나지 않았음을 나타내는 전이 상태입니다.

MySQL의 `SOLD` 또는 `FAILED` 커밋이 완료되면 다음 작업은 MySQL을 기준으로 수행합니다.

- 최종 결과 조회
- 낙찰 후보 생성
- 거래 처리
- 경매 이력 조회

따라서 원본 전환 경계는 Lua가 `CLOSING`을 기록한 순간이 아니라 MySQL 마감 트랜잭션이 커밋된 순간입니다.

## 실패 이벤트를 건너뛰지 않는 이유

MySQL에 반영할 수 없는 이벤트는 다음과 같이 분류합니다.

- 이벤트 필드 형식 오류
- 참조 사용자 또는 물품 누락
- Stream의 `roomId` 불일치
- 동일 `requestId`의 fingerprint 불일치
- DB 연결 실패, Deadlock 또는 Timeout
- ACK 실패

영구 실패 또는 재시도 한도 초과 이벤트는 격리 Stream에 복사합니다.

```text
auction:bid:stream:quarantine
```

하지만 격리했다고 원본 이벤트를 ACK하지는 않습니다.

```text
문제 입찰
→ ITEM_CLOSING
```

문제 입찰을 ACK하고 건너뛰면 그 뒤의 마감 이벤트가 먼저 MySQL에 반영될 수 있습니다. 그러면 Redis에서 승인된 입찰이 DB 이력에 없는 상태로 낙찰 결과가 확정됩니다.

따라서 현재 정책은 다음과 같습니다.

```text
가용성보다 순서와 정합성 우선

영구 실패 이벤트
→ 격리 기록
→ 원본은 PEL 유지
→ 뒤 이벤트 처리 중단
```

이 정책은 한 이벤트가 전체 단일 Stream을 멈추게 하는 Head-of-Line Blocking을 만듭니다. 현재는 의도한 Fail-Stop 동작이며, 운영자가 원인을 고치거나 Redis와 MySQL을 대조한 뒤 수동 복구해야 합니다.

## 장애 시점별 결과

| 장애 시점 | 남는 상태 | 복구 방식 |
| --- | --- | --- |
| Lua 실행 전 실패 | 승인 없음 | 새 요청 |
| Lua 성공 후 응답 전 앱 종료 | Hash·Stream·requestId 결과 존재 | 같은 requestId 재시도 |
| Consumer 전달 후 DB 커밋 전 종료 | PEL에 이벤트 존재 | XCLAIM 후 재처리 |
| DB 커밋 후 XACK 전 종료 | DB와 PEL에 모두 존재 | requestId 멱등 확인 후 ACK |
| XACK 후 XDEL 전 종료 | DB 반영 완료, ACK된 원문 잔존 가능 | 정리·관측 대상으로 처리 |
| 영구 실패 | 격리 복사본과 PEL 원본 존재 | 원인 수정 또는 운영자 보정 |
| Consumer 중단 | unread backlog 또는 PEL 증가 | Consumer 복구 후 순차 배출 |
| Redis 쓰기 실패 | 승인 응답 불가 | 입찰 트래픽 차단 및 Redis 복구 |

## Redis 내구성과 정합성은 다른 문제다

Redis Stream이 있더라도 Redis 자체가 데이터를 잃으면 MySQL에 전달할 이벤트도 함께 사라질 수 있습니다.

AOF는 다음 데이터를 Redis 프로세스 재시작 후 복구하기 위한 장치입니다.

- 물품 Hash
- requestId 승인 결과
- Stream 이벤트
- Consumer Group과 PEL

현재 운영 목표 설정은 다음과 같습니다.

```text
appendonly yes
appendfsync always
maxmemory-policy noeviction
영속 EBS 경로 사용
```

역할은 다음과 같이 구분됩니다.

```text
AOF
→ Redis 내부 데이터 복구

Stream
→ Redis에서 MySQL로 사건 전달

requestId UNIQUE
→ MySQL 중복 반영 방지
```

AOF 자체를 MySQL Consumer 로그로 사용할 수는 없습니다. AOF는 Redis 내부 상태를 재구축하기 위한 명령 로그이고, 애플리케이션 이벤트 계약이나 ACK 상태를 제공하는 큐가 아니기 때문입니다.

또한 AOF 설정과 파일 생성을 확인하는 것만으로 장애 복구가 완전히 검증되지는 않습니다. 다음 실험은 별도로 필요합니다.

- Redis 정상 재시작
- Redis 프로세스 강제 종료
- EC2 재부팅
- Hash·Stream·PEL 복구
- 복구된 Pending의 MySQL 재전달
- 같은 requestId의 중복 저장 방지

## Seed 복구가 해결하는 범위

물품 시작 트랜잭션은 먼저 MySQL에 커밋됩니다. 이후 `AFTER_COMMIT` 리스너가 Redis 물품 Hash와 참여자 정보를 준비합니다.

```text
MySQL 물품 시작 커밋
→ Redis Seed
```

Seed가 실패하면 MySQL에는 진행 중 물품이 있지만 Redis에는 입찰 상태가 없을 수 있습니다.

이때 입찰을 MySQL로 우회 승인하지 않습니다.

```text
Redis 물품 Hash 없음
→ KEY_MISSING
→ 입찰 거절
```

기동 시와 주기적으로 실행되는 `AuctionRedisSeedRecoveryRunner`가 MySQL의 진행 중 물품을 확인해 누락된 Seed를 다시 생성합니다.

이 방식은 잘못된 값을 기준으로 입찰을 승인하는 것보다 일시적인 입찰 불가를 선택합니다.

다만 Seed 복구는 임의의 Redis 데이터 손실을 모두 해결하는 재조정 기능이 아닙니다.

Redis에서 이미 승인됐지만 아직 MySQL에 반영되지 않은 입찰과 Stream까지 함께 사라졌다면, MySQL 스냅샷만으로 그 입찰을 복구할 수 없습니다. 이를 막는 일은 Seed가 아니라 AOF와 영속 디스크의 책임입니다.

## Consumer가 느리거나 중단된 경우

Redis Lua는 MySQL Consumer를 기다리지 않습니다.

따라서 승인 유입량이 DB 반영량보다 크면 다음 값이 증가합니다.

```text
Stream backlog
Pending
delivery lag
```

짧은 지연은 비동기 구조의 정상 범위지만, backlog가 계속 증가하면 다음 문제가 발생합니다.

- 마감 후 MySQL 원본 전환이 늦어짐
- 최종 결과 조회가 늦어짐
- Redis 메모리 사용량 증가
- 장애 복구 시간이 길어짐

Consumer가 중단된 상태에서도 Redis 입찰 승인은 계속될 수 있습니다. 따라서 backlog와 lag가 지속해서 증가하면 Consumer만 복구 대상으로 볼 것이 아니라 신규 입찰 트래픽도 차단해야 합니다.

## SSE 정합성과 저장 정합성은 구분한다

입찰 승인 SSE는 Redis Lua 승인 직후 best-effort로 발행합니다.

```text
Lua 승인
→ HTTP 성공
→ SSE 발행 시도
```

SSE 발행이 실패하더라도 Redis 승인과 Stream 이벤트는 이미 유효합니다. SSE 실패가 입찰 실패로 바뀌지는 않습니다.

따라서 다음 상태가 발생할 수 있습니다.

```text
Redis 입찰 승인
+ MySQL 영속화 예정
+ HTTP 성공
+ SSE 화면 이벤트 누락
```

이는 Redis–MySQL 저장 정합성 문제가 아니라 실시간 화면 전달 문제입니다.

현재 구조가 보장하는 것은 입찰 사건의 MySQL 반영 경로이며 SSE의 정확히 한 번 전달은 보장하지 않습니다.

## 관측해야 할 지표

| 지표 | 판단 |
| --- | --- |
| `upbid_bid_stream_backlog` | XDEL되지 않은 전체 레코드 |
| `upbid_bid_stream_pending` | ACK되지 않은 PEL 이벤트 |
| `upbid_bid_stream_lag_milliseconds` | 현재 처리 이벤트의 지연 |
| `upbid_bid_stream_persist_seconds` | MySQL 반영 시간 |
| `upbid_bid_stream_ack_failures_total` | 커밋 후 ACK 실패 |
| `upbid_bid_stream_retries_total` | 재처리 발생 |
| `upbid_bid_stream_quarantined_total` | 격리 이벤트 발생 |
| `upbid_bid_stream_oldest_pending_age_seconds` | 가장 오래 막힌 이벤트 |
| `upbid_bid_stream_halted` | Fail-Stop 상태 |
| `upbid_auction_redis_seed_failures_total` | 시작 상태 준비 실패 |

`requestId`, `itemId`, `userId`는 메트릭 label에 넣지 않습니다. 구체적인 이벤트는 구조화 로그, Stream record ID와 격리 원문으로 추적합니다.

## 현재 보장하는 것

- 같은 물품의 입찰 판정은 Redis Lua 안에서 순차 실행됨
- 승인된 정상 경로에서 상태 변경과 Stream 이벤트가 함께 기록됨
- MySQL 실패 이벤트는 ACK되지 않고 재전달됨
- 동일 입찰 이벤트는 MySQL에 중복 저장되지 않음
- 낮은 입찰의 늦은 반영이 현재가를 내리지 않음
- 입찰과 마감 이벤트가 같은 Stream 순서를 따름
- `ITEM_CLOSING` 최종 스냅샷으로 MySQL 상태를 최종화함
- 문제가 있는 이벤트를 조용히 버리지 않고 파이프라인을 중단함

## 현재 보장하지 않는 것

- Redis와 MySQL의 동시 커밋
- Redis와 MySQL이 모든 순간 같은 값인 것
- Stream 이벤트의 정확히 한 번 전달
- Redis 저장 장치까지 손실됐을 때 승인 입찰 복구
- 격리된 이벤트의 자동 해결
- SSE 이벤트의 정확히 한 번 전달
- 무제한 backlog를 감당하는 것
- 향후 병렬 Consumer에서도 자동으로 순서가 유지되는 것
- Redis Cluster에서 현재 Key 설계를 그대로 사용하는 것

## 검증한 항목

현재 코드와 테스트에서 다음 항목을 검증합니다.

- Lua 승인 뒤 Consumer가 새로 생성돼도 Stream 이벤트 반영
- MySQL 커밋 후 ACK 전 종료 상황의 멱등 재처리
- 동일 requestId 동시 재전송 시 승인 결과·Stream·DB 각각 한 건
- 높은 입찰이 먼저 반영된 뒤 낮은 입찰이 와도 현재가 유지
- 두 입찰과 마감을 Stream 순서대로 반영
- MySQL 반영 실패 시 ACK·XDEL하지 않음
- ACK 실패 시 원본을 삭제하지 않음
- Pending을 새 이벤트보다 먼저 처리
- 영구 실패 격리 후 원본 PEL 유지
- 잘못된 이벤트 뒤의 입찰과 마감을 앞질러 처리하지 않음

## 남은 과제

- Redis 재시작·강제 종료·EC2 재부팅 복구 실험
- AOF에서 Hash·Stream·PEL이 함께 복구되는지 검증
- 배포 환경에서 승인 유입량과 Consumer 처리량 비교
- backlog와 lag를 기준으로 한 입찰 차단 임계값 결정
- 영구 실패 이벤트 운영 복구 절차 훈련
- `ACK 성공·XDEL 실패` 레코드 정리 정책
- Stream 파티셔닝 시 `itemId` 단위 순서 보장
- 마감 후 Redis Key 정리 유예 시간 실측
- SSE 전달 누락과 재연결 정책 별도 검증
- 저장소의 `CLAUDE.md`에 남은 “DB가 항상 Source of Truth” 규칙을 현재 단계별 원본 계약과 맞추기

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| 입찰 판정과 Stream 생성 | [`backend/src/main/resources/lua/bid.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/bid.lua) |
| 마감 판정과 Stream 생성 | [`backend/src/main/resources/lua/close-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/close-auction.lua) |
| Redis 입찰 호출 | [`domain/auction/store/AuctionRedisStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisStore.java) |
| 입찰 API 흐름 | [`domain/bid/service/BidService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidService.java) |
| Stream 이벤트 계약 | [`domain/bid/stream/BidStreamEvent.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamEvent.java) |
| Stream Consumer | [`domain/bid/stream/BidStreamConsumer.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamConsumer.java) |
| MySQL 멱등 반영 | [`domain/bid/service/BidStreamPersistenceService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidStreamPersistenceService.java) |
| 실패 분류 | [`domain/bid/stream/BidStreamFailureClassifier.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamFailureClassifier.java) |
| 격리 저장 | [`domain/bid/stream/BidStreamQuarantineStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamQuarantineStore.java) |
| Bid requestId 제약 | [`domain/bid/entity/Bid.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/entity/Bid.java) |
| 물품 단조 갱신 | [`domain/auction/entity/AuctionItem.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/entity/AuctionItem.java) |
| Seed 복구 | [`domain/auction/store/AuctionRedisSeedRecoveryRunner.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisSeedRecoveryRunner.java) |

## 관련 문서

- [Redis 도입 배경](Redis-도입-배경)
- [Redis 자료구조 선택](Redis-자료구조-선택)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)
- [입찰 데이터베이스 설계](Database-입찰)
- [Redis Seed와 복구](Redis-Seed와-복구)
- [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)
- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)

---

[← 위키 홈으로](Home)
