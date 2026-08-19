# 주요 데이터 흐름

> 입찰과 마감이 Redis, MySQL, SSE를 어떤 순서로 지나는지 정리합니다. 현재 구조의 핵심은 **경매 단계에 따라 판정 원본이 바뀌고, Redis-first 이벤트는 MySQL 커밋을 기다리지 않고 화면에 전달된다**는 점입니다.

<br>

## 한눈에

| 경매 단계 | 판정 원본 | 성공이 의미하는 것 | 화면 반영 |
| --- | --- | --- | --- |
| 시작 전 | MySQL | DB 트랜잭션 커밋 | 커밋 후 SSE |
| 진행 중 (`IN_PROGRESS`) | Redis Lua | 상태 변경·멱등 결과·Stream 기록이 한 Lua 실행에서 성공 | Redis 승인 직후 best-effort SSE |
| 마감 영속화 대기 (`CLOSING`) | Redis Lua의 최종 스냅샷 | 마감 이벤트가 Stream에 기록됨 | Redis 판정 직후 best-effort SSE |
| 마감 영속화 완료 후 | MySQL | 입찰·낙찰 결과가 DB에 반영됨 | 조회 API와 내부 후속 처리의 기준 |

따라서 “DB가 언제나 판정 원본” 또는 “모든 SSE가 DB 커밋 뒤에 발행된다”라고 설명하면 현재 구현과 맞지 않습니다. 진행 중 상태의 판정은 Redis가 맡고, MySQL은 Stream Consumer가 그 결과를 비동기로 영속화한 뒤 다시 조회와 낙찰 기록의 원본이 됩니다.

<br>

## 입찰 한 건의 흐름

```mermaid
sequenceDiagram
  participant U as 브라우저
  participant A as Spring Boot
  participant R as Redis Lua
  participant S as Redis Stream
  participant C as Stream Consumer
  participant M as MySQL

  U->>A: POST /bids + Idempotency-Key
  A->>R: 입찰 판정 요청
  R->>R: 상태·권한·마감·금액 검증
  R->>R: 현재가·리더·종료 시각 갱신
  R->>S: BID_ACCEPTED 기록
  R-->>A: 승인 결과
  A-->>U: 201 Created
  A-->>U: BID_PLACED / SOFT_CLOSE_EXTENDED SSE
  C->>S: 이벤트 소비
  C->>M: 입찰과 물품 상태 영속화
  M-->>C: COMMIT
  C->>S: XACK
```

Lua 안에서는 다음 세 작업이 함께 성공해야 승인입니다.

1. Redis의 진행 중 물품 상태 변경
2. 동일 `requestId` 재시도를 위한 멱등 결과 저장
3. MySQL 영속화를 위한 Stream 이벤트 기록

Lua 성공 뒤 애플리케이션은 입찰 응답을 반환하고 `BID_PLACED`, 필요한 경우 `SOFT_CLOSE_EXTENDED`를 SSE로 발행합니다. 이 SSE는 **best-effort**입니다. SSE 발행이 실패해도 이미 끝난 Redis 승인과 Stream 기록을 되돌리거나 성공 응답을 실패로 바꾸지 않습니다.

MySQL 저장은 `BidStreamConsumer`가 비동기로 처리합니다. Consumer는 DB 커밋 뒤에 Stream 이벤트를 ACK하지만, Redis-first 화면 이벤트를 다시 발행하지 않습니다. 같은 입찰이 화면에 두 번 전달되는 것을 막기 위한 구분입니다.

<br>

## 마감 한 건의 흐름

```mermaid
sequenceDiagram
  participant P as AuctionClosePoller
  participant Z as Redis ZSET
  participant R as Redis Lua
  participant S as Redis Stream
  participant U as 브라우저
  participant C as Stream Consumer
  participant M as MySQL

  P->>Z: 만기 예약 claim
  P->>R: close-auction.lua
  R->>R: 최신 종료 시각 재검증
  R->>R: IN_PROGRESS → CLOSING
  R->>S: ITEM_CLOSING 기록
  R-->>U: ITEM_ENDED SSE
  C->>S: 앞선 입찰 뒤 마감 이벤트 소비
  C->>M: 물품 상태·낙찰 후보 영속화
  M-->>C: COMMIT
  C->>S: XACK
```

마감 Lua는 예약 시각만 믿지 않고 Redis의 최신 `endAt`을 다시 확인합니다. Soft Close로 시간이 연장됐다면 오래된 예약이 물품을 닫지 못합니다.

입찰과 마감은 같은 Stream에서 순서대로 처리합니다. 마감 이벤트보다 먼저 승인된 입찰이 MySQL에 반영된 뒤 낙찰 후보를 만들기 때문에, Redis에서 승인된 입찰이 낙찰 계산에서 빠지는 일을 구조적으로 막습니다.

이 선택에는 비용이 있습니다. 무거운 마감 이벤트 하나가 뒤의 입찰 영속화를 막는 Head-of-Line Blocking이 생깁니다. 현재 측정에서는 마감이 섞일 때 Consumer 처리율이 약 2.5건/s까지 낮아졌습니다. → [Redis 전환 후 재측정](Performance-Redis-전환-후-재측정)

<br>

## SSE 발행 시점은 이벤트마다 다르다

| 이벤트 | 발행 기준 |
| --- | --- |
| `BID_PLACED` | Redis Lua 승인 직후 |
| `SOFT_CLOSE_EXTENDED` | Redis Lua 승인 직후 |
| `ITEM_CLOSE_ADVANCED` | Redis Lua 판정 직후 |
| `ITEM_ENDED` | Redis가 `CLOSING`으로 전환한 직후 |
| 물품 시작·추가·제외, 방 수정·종료 등 | MySQL 트랜잭션 커밋 후 |

Redis-first 이벤트의 MySQL `DomainEvent`는 낙찰 후보 생성과 같은 내부 후속 작업을 위해 남아 있습니다. 다만 `DomainEventSseListener`는 이미 즉시 발행된 이벤트를 식별해 SSE로 다시 내보내지 않습니다.

<br>

## 클라이언트가 보는 일관성

입찰 응답이 성공한 직후 해당 입찰이 아직 MySQL에 없을 수 있습니다.

- 진행 화면의 현재가·리더·종료 시각은 Redis 승인 결과와 SSE를 따라갑니다.
- DB를 읽는 입찰 이력·결과 조회는 Stream Consumer 지연만큼 늦을 수 있습니다.
- SSE 이벤트 한 건이 누락돼도 다음 이벤트, 최근 이벤트 replay, 최신 상태 재조회로 보정합니다.
- 클라이언트 카운트다운은 표시 수단일 뿐 마감 판정 원본이 아닙니다.

Redis 장애 때 MySQL로 자동 우회하지 않습니다. Consumer backlog가 남은 상태에서 두 저장소가 동시에 판정하면 더 위험하기 때문입니다. 잘못된 값으로 입찰을 받는 대신 진행 중 입찰을 명시적으로 실패시키고 Redis를 복구합니다. → [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)

<br>

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 위치 |
| --- | --- |
| 입찰 요청과 Redis-first SSE | [`domain/bid/service/BidService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidService.java) |
| 진행 중 상태의 실시간 SSE | [`domain/auction/realtime/AuctionRealtimeSsePublisher.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/realtime/AuctionRealtimeSsePublisher.java) |
| Lua 입찰 판정 | [`resources/lua/bid.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/bid.lua) |
| Lua 마감 판정 | [`resources/lua/close-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/close-auction.lua) |
| Stream 소비 | [`domain/bid/stream/BidStreamConsumer.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamConsumer.java) |
| MySQL 반영 | [`domain/bid/service/BidStreamPersistenceService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidStreamPersistenceService.java) |
| 커밋 후 SSE 구분 | [`global/event/listener/DomainEventSseListener.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/event/listener/DomainEventSseListener.java) |

<br>

## 현재 보장하지 않는 것

- Redis-first SSE의 정확히 한 번 전달
- 입찰 응답 시점의 MySQL 반영 완료
- Redis 데이터와 Stream까지 함께 소실된 경우 MySQL만으로 미영속 입찰 복구
- 영구 실패 이벤트의 자동 운영 복구
- 하나의 Stream에서 발생한 영구 실패가 다른 경매방에 미치는 영향 격리

자세한 장애 시점별 보장은 [Redis와 MySQL 사이의 정합성](Redis-MySQL-정합성), Lua 원자성 범위는 [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰), Stream 처리 규칙은 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에 있습니다.

---

[← 위키 홈으로](Home)
