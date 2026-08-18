# 입찰 데이터베이스 설계

> `bids`는 Redis에서 승인된 입찰의 영속 이력입니다.
> 진행 중인 경매의 실시간 판정 원본은 Redis이지만, 경매 종료 후 결과 조회와 낙찰 후보 계산에는 MySQL의 입찰 이력을 사용합니다.

> **이 문서의 책임:** `bids` 스키마·제약·조회와 MySQL에서 지켜야 할 불변식을 설명합니다. Redis 승인 과정과 전달 실패 처리는 [Lua 입찰](실시간-경매-Redis-Lua-원자적-입찰)·[Stream 영속화](실시간-경매-Redis-Stream-입찰-영속화) 문서에서 다룹니다.
>
> **대표 구현:** [PR #46 — 입찰 등록 API](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/46) · [PR #337 — Redis Lua·Stream 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337)

## 목차

- [저장 모델과 테이블 구조](#개요)
- [승인 입찰과 requestId](#승인된-입찰만-저장한다)
- [중복·금액 제약](#requestid-중복-처리)
- [입찰 이력과 현재가](#입찰-이력과-현재가의-관계)
- [리더보드와 조회](#리더보드-조회)
- [낙찰 후보·마이그레이션·테스트](#낙찰-후보-생성)
- [주의 사항](#주의할-점)
- [고정 코드 링크](#코드-위치)

## 개요

입찰 시스템에서는 다음 두 종류의 상태를 구분합니다.

```text
진행 중인 경매의 최신 상태
→ Redis 물품 Hash

승인된 입찰의 영속 이력
→ MySQL bids
```

Redis Lua가 입찰을 승인하면 물품 Hash를 갱신하고 `BID_ACCEPTED` Stream 이벤트를 생성합니다. Stream Consumer는 이벤트를 비동기로 읽어 `bids`에 입찰 이력을 저장합니다.

```text
Redis Lua 승인
  ↓
BID_ACCEPTED XADD
  ↓
Stream Consumer
  ↓
bids INSERT
  ↓
AuctionItem 조회 상태 갱신
```

따라서 사용자에게 입찰 성공 응답을 반환한 시점과 `bids`에 실제 행이 생성되는 시점 사이에는 짧은 차이가 있을 수 있습니다.

## 테이블 구조

```sql
CREATE TABLE bids (
    bid_id           BIGINT      NOT NULL AUTO_INCREMENT,
    request_id       VARCHAR(64) NULL,
    auction_item_id  BIGINT      NOT NULL,
    bidder_user_id   BIGINT      NOT NULL,
    amount            BIGINT      NOT NULL,
    accepted_at       DATETIME(6) NOT NULL,

    PRIMARY KEY (bid_id),

    CONSTRAINT uk_bids_item_amount
        UNIQUE (auction_item_id, amount),

    CONSTRAINT uk_bids_request_id
        UNIQUE (request_id),

    INDEX idx_bids_item_bidder_amount
        (auction_item_id, bidder_user_id, amount),

    FOREIGN KEY (auction_item_id)
        REFERENCES auction_items (auction_item_id),

    FOREIGN KEY (bidder_user_id)
        REFERENCES users (user_id)
);
```

## 컬럼 의미

| 컬럼 | 타입 | Null | 의미 |
| --- | --- | --- | --- |
| `bid_id` | `BIGINT` | 불가 | MySQL에서 생성하는 입찰 PK |
| `request_id` | `VARCHAR(64)` | 허용 | Redis 승인 요청의 전역 멱등키 |
| `auction_item_id` | `BIGINT` | 불가 | 입찰 대상 물품 |
| `bidder_user_id` | `BIGINT` | 불가 | 입찰자 |
| `amount` | `BIGINT` | 불가 | Redis에서 승인한 입찰 금액 |
| `accepted_at` | `DATETIME(6)` | 불가 | Redis Lua가 입찰을 승인한 시각 |

`Bid`는 승인된 입찰 한 건을 나타냅니다.

거절된 요청은 `bids`에 저장하지 않으므로 다음과 같은 컬럼은 없습니다.

- 입찰 성공 여부
- 거절 사유
- 재시도 횟수
- 현재가 미달 여부
- 약관 동의 여부

거절 사유는 입찰 요청 처리 결과로만 반환하며 영속 입찰 이력에는 포함하지 않습니다.

## 엔티티 관계

```text
AuctionItem 1 ─── N Bid N ─── 1 User
```

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "auction_item_id", nullable = false)
private AuctionItem auctionItem;

@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "bidder_user_id", nullable = false)
private User bidder;
```

한 물품에는 여러 입찰이 존재할 수 있고, 한 사용자는 여러 물품에 여러 번 입찰할 수 있습니다.

두 연관관계 모두 지연 로딩을 사용합니다. 입찰 행만 필요한 쿼리에서 물품과 사용자까지 자동 조회하지 않기 위해서입니다.

## 승인된 입찰만 저장한다

`bids`는 모든 입찰 시도를 기록하는 감사 로그가 아닙니다.

```text
입찰 요청
  ↓
Redis Lua 판정
  ├─ 거절 → HTTP 거절 응답, DB 저장 없음
  └─ 승인 → Stream 이벤트 생성
                 ↓
              bids 저장
```

따라서 `bids`의 행 수는 전체 요청 수가 아니라 Redis에서 승인된 입찰 수에 대응합니다.

다음 요청은 `bids`에 남지 않습니다.

- 현재가보다 낮은 입찰
- 입찰 단위가 맞지 않는 입찰
- 판매자의 자기 물품 입찰
- 미참여자의 입찰
- 마감 이후 입찰
- 현재 최고 입찰자의 추가 입찰
- 멱등키 충돌 요청

## requestId

`request_id`는 Redis Stream의 At-least-once 전달로 같은 이벤트가 재전달되더라도 MySQL에 입찰을 한 번만 저장하기 위한 멱등키입니다.

```text
MySQL COMMIT 성공
  ↓
Consumer가 XACK 전에 종료
  ↓
같은 Stream 이벤트 재전달
  ↓
requestId로 기존 Bid 확인
  ↓
중복 INSERT 없이 ACK
```

DB에는 다음 UNIQUE 제약이 있습니다.

```sql
UNIQUE (request_id)
```

이 제약은 물품이나 사용자에 종속되지 않는 전역 제약입니다.

```text
request-1 / item 10 / user 3
request-1 / item 20 / user 3

→ 두 번째 저장 불가
```

Redis에서도 같은 requestId를 다른 물품, 사용자 또는 금액에 재사용하면 `IDEMPOTENCY_KEY_CONFLICT`로 거절합니다.

### requestId가 nullable인 이유

`request_id`는 현재 nullable입니다.

Redis Stream 구조를 도입하기 전에 동기 방식으로 저장한 기존 입찰 행에는 requestId가 없었습니다. 마이그레이션과 롤링 배포 과정에서 기존 행을 유지하기 위해 nullable로 추가했습니다.

```sql
ALTER TABLE bids
    ADD COLUMN request_id VARCHAR(64) NULL AFTER bid_id,
    ADD CONSTRAINT uk_bids_request_id UNIQUE (request_id);
```

MySQL UNIQUE 제약은 여러 개의 `NULL`을 허용하므로 기존 입찰 행을 유지하면서 새로운 Stream 입찰에만 requestId를 적용할 수 있습니다.

현재 Redis Stream 경로로 생성하는 입찰은 반드시 requestId를 저장해야 합니다.

## requestId 중복 처리

Consumer는 저장 전에 requestId를 조회합니다.

```java
Optional<Bid> findByRequestId(String requestId);
```

이미 존재하는 경우 requestId만 같다고 무조건 정상 중복으로 처리하지 않습니다.

다음 fingerprint를 함께 비교합니다.

- `auctionItemId`
- `bidderUserId`
- `amount`

```text
requestId와 fingerprint 모두 동일
→ 정상 재전달
→ INSERT와 상태 갱신 생략

requestId는 같지만 fingerprint가 다름
→ IDEMPOTENCY_CONFLICT
→ Stream 이벤트 ACK하지 않음
```

선조회와 INSERT 사이에 동일 요청을 처리하는 다른 트랜잭션이 끼어들더라도 `uk_bids_request_id`가 최종적으로 중복 저장을 막습니다.

Stream Consumer는 `saveAndFlush()`를 사용해 UNIQUE 위반을 트랜잭션 안에서 확인합니다.

## 동일 물품·금액 UNIQUE

한 물품에는 같은 금액의 입찰이 한 번만 저장될 수 있습니다.

```sql
UNIQUE (auction_item_id, amount)
```

예를 들면 다음 두 입찰은 함께 저장할 수 없습니다.

```text
item 10 / user A / 20,000원
item 10 / user B / 20,000원
```

반면 물품이 다르면 같은 금액을 저장할 수 있습니다.

```text
item 10 / 20,000원
item 20 / 20,000원
→ 허용
```

현재 입찰 정책에서는 승인될 때마다 현재가가 올라가므로 같은 물품에 동일 금액의 입찰 두 건이 정상적으로 승인될 수 없습니다.

Redis Lua가 최신 현재가를 기준으로 두 번째 요청을 거절하지만, DB UNIQUE 제약을 최후 방어선으로 유지합니다.

## 금액 UNIQUE가 동시성 제어를 대신하지 않는다

`(auction_item_id, amount)` UNIQUE 제약은 동일한 금액의 중복만 막습니다.

```text
A: 11,000원
B: 20,000원
```

금액이 다른 두 입찰은 UNIQUE 제약을 모두 통과합니다. 따라서 이 제약만으로는 낮은 금액이 높은 금액을 덮어쓰는 Lost Update를 막을 수 없습니다.

동시성 제어 책임은 별도로 존재합니다.

```text
과거 구조
→ MySQL SELECT ... FOR UPDATE

현재 구조
→ Redis bid.lua 원자적 판정
```

DB UNIQUE 제약은 Redis Lua를 대체하지 않습니다.

## acceptedAt

`accepted_at`은 MySQL INSERT 시각이 아니라 Redis가 입찰을 승인한 시각입니다.

```text
Redis 승인 시각: 10:00:00.123
Stream Consumer 처리: 10:00:01.500

accepted_at
→ 10:00:00.123
```

비동기 처리에서는 Stream backlog나 재시도로 MySQL 저장이 늦어질 수 있습니다. MySQL 저장 시각을 입찰 시각으로 사용하면 실제 승인 순서와 다른 시간이 기록될 수 있습니다.

따라서 Stream의 epoch milliseconds를 애플리케이션 시간대로 변환해 저장합니다.

```java
LocalDateTime acceptedAt =
    LocalDateTime.ofInstant(
        Instant.ofEpochMilli(event.acceptedAtMillis()),
        clock.getZone()
    );
```

`accepted_at`에는 `updatable = false`를 적용합니다.

```java
@Column(name = "accepted_at",
        updatable = false,
        nullable = false)
private LocalDateTime acceptedAt;
```

입찰 승인 시각은 생성 후 변경하지 않는 값입니다.

### PrePersist 기본값

엔티티에는 기존 코드와 테스트를 위한 기본값이 남아 있습니다.

```java
@PrePersist
private void assignAcceptedAt() {
    if (acceptedAt == null) {
        acceptedAt = LocalDateTime.now();
    }
}
```

Redis Stream 경로에서는 이 기본값에 의존하면 안 됩니다. 반드시 Redis에서 전달된 승인 시각을 지정해야 합니다.

기본값이 사용되면 Consumer 처리 시각이 입찰 승인 시각으로 저장돼 의미가 달라집니다.

## 입찰 금액 검증은 DB 제약이 아니다

DB는 `amount`가 `NOT NULL`인지와 동일 물품·금액 중복만 검사합니다.

다음 규칙은 DB 제약으로 구현되어 있지 않습니다.

- 시작가 이상인지
- 현재가와 입찰 단위를 만족하는지
- 현재가보다 충분히 높은지
- 물품이 진행 중인지
- 입찰자가 현재 최고 입찰자인지
- 판매자 본인인지
- 약관 동의 참여자인지
- 마감 시각 전인지

이 규칙들은 Redis Lua에서 판정합니다.

따라서 Repository나 SQL로 `Bid`를 직접 생성하면 도메인 규칙을 우회할 수 있습니다. 테스트 Fixture를 만들 때도 실제로 발생할 수 없는 데이터를 생성하지 않도록 주의해야 합니다.

## 입찰 이력과 현재가의 관계

`bids`는 승인 입찰의 전체 이력을 저장하고, `auction_items`에는 조회를 위한 현재 상태를 저장합니다.

```text
bids
- 10,000원 / user A
- 20,000원 / user B
- 30,000원 / user A

auction_items
- current_price: 30,000원
- leader_user_id: user A
```

Stream Consumer는 Bid를 INSERT한 뒤 AuctionItem 상태도 갱신합니다.

두 작업은 하나의 MySQL 트랜잭션에서 처리됩니다.

```text
Bid INSERT 성공
+ AuctionItem 갱신 성공
→ COMMIT

둘 중 하나라도 실패
→ 전체 ROLLBACK
→ Stream ACK하지 않음
```

다만 진행 중인 경매의 최신 상태 원본은 Redis입니다. Consumer backlog가 존재하면 MySQL의 `bids`와 `auction_items`는 Redis보다 늦을 수 있습니다.

## 늦게 도착한 낮은 입찰

정상적으로는 단일 Stream Consumer가 Redis 이벤트 순서대로 MySQL에 반영합니다.

하지만 재처리 또는 향후 병렬 Consumer를 고려하면 낮은 입찰이 높은 입찰보다 늦게 커밋될 가능성도 방어해야 합니다.

```text
DB 현재가: 20,000원
뒤늦게 도착한 이력: 11,000원
```

낮은 입찰의 이력은 `bids`에 저장하지만 AuctionItem 현재가를 11,000원으로 되돌리지는 않습니다.

```text
Bid 11,000원 INSERT
→ 이력은 보존

AuctionItem.applyPersistedBid()
→ 기존 현재가보다 낮으면 상태 변경 생략
```

`bids`의 이력 저장과 `auction_items`의 현재 상태 갱신은 서로 다른 역할을 가집니다.

## 리더보드 조회

입찰 이력은 물품 상세와 목록의 리더보드를 만드는 데 사용됩니다.

리더보드에서는 한 사용자가 여러 번 입찰했더라도 그 사용자의 최고 금액만 사용합니다.

```sql
SELECT
    auction_item_id,
    bidder_user_id,
    nickname,
    MAX(amount) AS amount,
    ROW_NUMBER() OVER (
        PARTITION BY auction_item_id
        ORDER BY MAX(amount) DESC,
                 bidder_user_id ASC
    ) AS rank_no
FROM bids
JOIN users
  ON users.user_id = bids.bidder_user_id
 AND users.deleted_at IS NULL
GROUP BY
    auction_item_id,
    bidder_user_id,
    nickname;
```

예를 들어 다음 입찰 이력이 있으면:

```text
A: 11,000원
B: 12,000원
A: 15,000원
C: 13,000원
```

리더보드는 다음과 같습니다.

```text
1위 A 15,000원
2위 C 13,000원
3위 B 12,000원
```

한 물품에서 같은 금액은 UNIQUE 제약으로 존재할 수 없지만, 결과가 항상 하나로 결정되도록 마지막 정렬 기준으로 `bidder_user_id`를 사용합니다.

## 탈퇴 회원 제외

리더보드 조회에서는 탈퇴한 사용자를 순위 계산 전에 제외합니다.

```sql
JOIN users u
  ON u.user_id = b.bidder_user_id
 AND u.deleted_at IS NULL
```

순위를 계산한 뒤 탈퇴 회원을 제거하면 순위 번호에 빈자리가 생길 수 있습니다.

```text
잘못된 순서

1. 전체 사용자 순위 계산
2. 탈퇴 사용자 제거

→ 1위, 3위처럼 순위에 구멍이 생김
```

현재 쿼리는 탈퇴 사용자를 먼저 제외한 후 `ROW_NUMBER()`를 계산합니다.

입찰 이력 자체는 삭제하지 않습니다. 사용자는 Soft Delete되지만 기존 입찰 기록은 결과 계산 정책에 따라 조회에서 제외됩니다.

## 여러 물품 일괄 조회

한 경매방에는 여러 물품이 있을 수 있으므로 물품마다 리더보드 쿼리를 실행하면 N개의 추가 쿼리가 발생합니다.

현재 Repository는 여러 물품 ID를 한 번에 받아 물품별 순위를 계산합니다.

```java
List<TopBidderProjection> findTopBidders(
    List<Long> auctionItemIds,
    int limit
);
```

SQL에서는 다음과 같이 물품별로 순위를 나눕니다.

```sql
ROW_NUMBER() OVER (
    PARTITION BY auction_item_id
    ORDER BY MAX(amount) DESC
)
```

애플리케이션에서는 결과를 물품 ID로 그룹화합니다.

물품 ID 목록이 비어 있으면 MySQL의 잘못된 `IN ()` 쿼리를 실행하지 않고 빈 목록을 즉시 반환합니다.

## 리더보드 인덱스

리더보드 쿼리를 위해 다음 인덱스를 사용합니다.

```sql
INDEX idx_bids_item_bidder_amount
    (auction_item_id, bidder_user_id, amount)
```

리더보드는 다음 조건으로 데이터를 처리합니다.

```text
auction_item_id로 대상 물품 필터링
→ bidder_user_id로 사용자별 그룹화
→ MAX(amount) 계산
```

`uk_bids_item_amount`에는 `bidder_user_id`가 포함되지 않으므로 사용자별 최고가 조회를 충분히 지원하지 못합니다.

별도의 복합 인덱스에 세 컬럼을 순서대로 포함해 리더보드 조회가 테이블 본문을 반복해서 읽는 비용을 줄입니다.

## 낙찰 후보 생성

물품 마감 후에는 `bids`의 전체 승인 이력을 기반으로 낙찰 후보를 생성합니다.

```text
물품별 Bid 이력
  ↓
입찰자별 MAX(amount)
  ↓
금액 내림차순 정렬
  ↓
DealCandidate 생성
```

낙찰 후보 생성에서도 한 사용자의 가장 높은 입찰만 사용합니다.

```sql
SELECT
    bidder_user_id,
    MAX(amount) AS amount
FROM bids
WHERE auction_item_id = :auctionItemId
GROUP BY bidder_user_id;
```

탈퇴 사용자는 후보 순위를 매기기 전에 제외합니다.

따라서 `bids`는 단순한 화면 표시용 기록이 아니라 다음 거래 후보를 결정하는 근거 데이터입니다.

## 주요 제약조건의 역할

| 장치 | 막는 문제 | 막지 못하는 문제 |
| --- | --- | --- |
| `uk_bids_request_id` | 같은 승인 요청의 중복 저장 | 서로 다른 requestId의 잘못된 입찰 |
| `uk_bids_item_amount` | 같은 물품·금액 중복 저장 | 서로 다른 금액의 Lost Update |
| Redis Lua | 최신 상태 기준 입찰 원자 판정 | Redis와 MySQL의 원자적 커밋 |
| Stream PEL | Consumer 종료 후 이벤트 유실 | Redis 저장소 자체의 유실 |
| MySQL 트랜잭션 | Bid와 AuctionItem의 부분 커밋 | Redis와 MySQL 간 즉시 일치 |
| `idx_bids_item_bidder_amount` | 리더보드 조회 비용 감소 | 데이터 정합성 자체 |

각 장치는 서로 다른 실패를 막습니다. 하나의 제약조건이 다른 동시성·내구성 장치를 대체하지 않습니다.

## 마이그레이션

기본 `bids` 테이블은 다음 마이그레이션에서 생성합니다.

```text
V1__baseline_schema.sql
```

Redis Stream 멱등 처리를 위한 `request_id`는 다음 마이그레이션에서 추가합니다.

```text
V3__add_bid_request_id.sql
```

운영 DB에서는 JPA 엔티티 변경만으로 스키마가 자동 갱신된다고 가정하면 안 됩니다. 새로운 컬럼, UNIQUE와 인덱스는 Flyway 마이그레이션을 통해 추가해야 합니다.

## 테스트

MySQL Testcontainers 기반 Repository 테스트에서 다음 내용을 검증합니다.

- 같은 물품과 같은 금액의 중복 저장이 실패한다.
- 다른 물품에는 같은 금액을 저장할 수 있다.
- 같은 requestId는 물품과 금액이 달라도 중복 저장이 실패한다.
- requestId로 기존 Bid를 조회할 수 있다.
- Redis 승인 시각이 `accepted_at`에 그대로 저장된다.
- 한 사용자의 여러 입찰은 최고가 한 줄로 조회된다.
- 리더보드는 금액 내림차순으로 제한된 수만 조회된다.
- 탈퇴 회원을 제외한 후 순위를 다시 계산한다.
- 여러 물품을 한 번에 조회해 각 물품의 순위를 따로 계산한다.
- 빈 물품 목록은 쿼리 없이 빈 결과를 반환한다.

## 주의할 점

### bidId는 승인 순서가 아니다

Redis Stream Consumer가 비동기로 저장하므로 `bid_id`는 Redis의 승인 순서를 의미하지 않습니다.

입찰 승인 시각이 필요하면 `accepted_at`을 사용해야 합니다.

### MySQL은 진행 중 경매의 최신 판정 원본이 아니다

Stream backlog가 있으면 `bids`와 `auction_items`가 Redis보다 늦을 수 있습니다.

진행 중 입찰의 현재가와 최고 입찰자는 Redis를 기준으로 판단해야 합니다.

### Repository 테스트는 도메인 규칙을 우회한다

Repository 테스트는 Redis Lua를 거치지 않고 Bid를 직접 저장할 수 있습니다. 따라서 실제 서비스에서는 생성될 수 없는 금액이나 순서도 테스트 데이터로 만들 수 있습니다.

테스트를 작성할 때 검증하려는 상태가 실제 입찰 규칙에서 도달 가능한지 확인해야 합니다.

### requestId 없는 신규 입찰을 만들지 않는다

`request_id`가 nullable인 것은 기존 데이터와 롤링 배포를 위한 호환성입니다.

새로운 Redis Stream 입찰에 requestId가 없어도 된다는 의미가 아닙니다.

### DB UNIQUE 위반을 정상적인 동시성 제어로 사용하지 않는다

UNIQUE 위반은 마지막 방어선입니다. 정상적인 입찰 경쟁은 Redis Lua에서 판정해야 합니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| Bid 엔티티 | [`domain/bid/entity/Bid.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/entity/Bid.java) |
| Bid Repository | [`domain/bid/repository/BidRepository.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/repository/BidRepository.java) |
| 리더보드 Projection | [`domain/bid/repository/TopBidderProjection.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/repository/TopBidderProjection.java) |
| Stream DB 반영 | [`domain/bid/service/BidStreamPersistenceService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidStreamPersistenceService.java) |
| 기본 스키마 | [`backend/src/main/resources/db/migration/V1__baseline_schema.sql`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/db/migration/V1__baseline_schema.sql) |
| requestId 마이그레이션 | [`backend/src/main/resources/db/migration/V3__add_bid_request_id.sql`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/db/migration/V3__add_bid_request_id.sql) |
| Repository 테스트 | [`domain/bid/repository/BidRepositoryTest.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/test/java/com/hot6ix/upbid/domain/bid/repository/BidRepositoryTest.java) |

## 관련 문서

- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [입찰을 MySQL에 남기기](실시간-경매-Redis-Stream-입찰-영속화)
- [MySQL 스키마](Database-MySQL-스키마)
- [낙찰 후보와 거래](Database-낙찰-후보와-거래)
- [인덱스 설계](Database-인덱스-설계)
- [Flyway 마이그레이션](Database-Flyway-마이그레이션)
- [Redis와 MySQL 정합성](Redis-MySQL-정합성)

---

[← 위키 홈으로](Home)
