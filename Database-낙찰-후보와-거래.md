# 낙찰 후보와 거래

> `deal_candidates`는 **마감 시점에 확정한 낙찰 후보 스냅샷**입니다.
> 경매가 끝난 뒤의 거래는 이 테이블 하나로 굴러갑니다. 거래가 깨지면 차순위에게 권한이 넘어가는데, 그 이전을 **UPDATE로 하지 않고 상태와 순위에서 계산**하는 것이 이 설계의 핵심입니다.

> **대표 구현:** [PR #43 — 낙찰자 선정과 거래 상태 변경](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/43) · [PR #257 — 낙찰 후보 생성 복구](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/257)

## 목차

- [경매 결과와 거래 결과](#개요)
- [테이블 구조와 엔티티 관계](#테이블-구조)
- [후보 생성과 멱등성](#후보는-언제-만들어지나)
- [현재 권한자 계산](#현재-낙찰-권한자는-저장하지-않는다)
- [상태 전이와 이벤트](#상태-전이)
- [조회·복구·계측](#조회-경로)
- [테스트와 주의 사항](#테스트)
- [고정 코드 링크](#코드-위치)

## 개요

경매 결과와 거래 결과는 다릅니다.

```text
경매 결과   auction_items.status   SOLD / FAILED   → 마감 시점에 확정되고 바뀌지 않는다
거래 결과   deal_candidates.status WAITING / COMPLETED / FAILED → 마감 이후에 움직인다
```

낙찰(`SOLD`)됐다고 거래가 성사된 것은 아닙니다. 판매자와 1순위 낙찰자가 실제로 만나 거래를 마쳐야 성사이고, 연락이 닿지 않거나 거래가 깨지면 판매자가 실패로 처리한 뒤 **차순위**에게 기회가 넘어갑니다. 물품은 그동안 계속 `SOLD`로 남습니다 — 경매는 이미 끝났기 때문입니다.

한 물품의 거래 흐름은 다음과 같습니다.

```text
마감(SOLD)
  ↓
입찰 이력을 후보로 옮긴다 (입찰자 1명당 1행, 최고가 기준)
  ↓
1순위가 낙찰 권한을 갖는다
  ↓
판매자가 성사 → COMPLETED, 거래 종료
판매자가 실패 → FAILED, 2순위가 자동으로 낙찰 권한을 갖는다
  ↓
후보가 전원 실패하면 상대 없이 끝난다 (물품은 SOLD 그대로)
```

## 테이블 구조

```sql
CREATE TABLE deal_candidates (
    deal_candidate_id BIGINT      NOT NULL AUTO_INCREMENT,
    auction_item_id   BIGINT      NOT NULL,
    bidder_user_id    BIGINT      NOT NULL,
    candidate_rank    INT         NOT NULL,
    bid_amount        BIGINT      NOT NULL,
    status            ENUM('WAITING','COMPLETED','FAILED') DEFAULT NULL,
    completed_at      DATETIME(6) DEFAULT NULL,
    failed_at         DATETIME(6) DEFAULT NULL,

    PRIMARY KEY (deal_candidate_id),

    KEY idx_dc_auction_status_rank
        (auction_item_id, status, candidate_rank),   -- V2에서 추가 (#313)

    FOREIGN KEY (auction_item_id) REFERENCES auction_items (auction_item_id),
    FOREIGN KEY (bidder_user_id)  REFERENCES users (user_id)
);
```

## 컬럼 의미

| 컬럼 | 타입 | Null | 의미 |
| --- | --- | --- | --- |
| `deal_candidate_id` | `BIGINT` | 불가 | 후보 PK |
| `auction_item_id` | `BIGINT` | 불가 | 후보가 속한 물품 |
| `bidder_user_id` | `BIGINT` | 불가 | 입찰자 |
| `candidate_rank` | `INT` | 불가 | 낙찰 순위. 1이 최초 낙찰자 |
| `bid_amount` | `BIGINT` | 불가 | 이 후보의 최고 입찰가 스냅샷 |
| `status` | `ENUM` | 허용 | `WAITING` / `COMPLETED` / `FAILED` |
| `completed_at` | `DATETIME(6)` | 허용 | 성사 확정 시각 |
| `failed_at` | `DATETIME(6)` | 허용 | 실패 확정 시각 |

### `candidate_rank`라는 이름

`rank`는 MySQL 8.0+ 예약어(윈도우 함수)라 컬럼명으로 쓸 수 없어 이름을 바꿨습니다. 엔티티 필드명도 같습니다.

### `bid_amount`를 따로 들고 있는 이유

이 값은 후보가 그 물품에서 부른 **최고가의 스냅샷**입니다. `bids`를 다시 조회하면 되는 값을 복제한 것이지만, 차순위로 권한이 넘어갈 때마다 실제 거래 금액도 그 후보의 입찰가로 바뀝니다. 스냅샷이 없으면 이전할 때마다 입찰 이력을 다시 훑어야 합니다.

> **`amount`는 낙찰가가 아니라 "지금 상대가 부른 금액"입니다.** 1순위 100,000원이 실패하고 2순위로 넘어가면 거래 금액은 90,000원이 됩니다. 응답 DTO(`AuctionItemDealStatusResponseDto.amount`)도 같은 의미입니다.

### `BaseTimeEntity`를 상속하지 않는다

`DealCandidate`에는 `created_at`, `updated_at`이 없습니다.

- 상태 전이가 한 번뿐이고, 그 시각은 `completed_at`·`failed_at`이 이미 기록합니다. 수정 시각에 담을 정보가 없습니다.
- 생성 시각은 마감 시각(`auction_items.end_at`)과 사실상 같습니다.

`bids`, `auction_participants`와 같은 판단입니다 ([MySQL 스키마](Database-MySQL-스키마)).

## 엔티티 관계

```text
AuctionItem 1 ─── N DealCandidate N ─── 1 User
```

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "auction_item_id", nullable = false)
private AuctionItem auctionItem;

@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "bidder_user_id", nullable = false)
private User bidder;
```

양쪽 모두 지연 로딩입니다. 닉네임·연락처가 필요한 조회에서만 `join fetch`로 입찰자를 함께 읽습니다.

## 후보는 언제 만들어지나

마감이 DB에 반영되고 **커밋된 뒤**에 만들어집니다.

```text
Redis Lua 마감 판정 (물품 Hash → CLOSING, Stream 기록)
  ↓
Stream Consumer — BidStreamPersistenceService.persistClosing
  ↓
AuctionItem.closeFromRedis()  → leader 있으면 SOLD, 없으면 FAILED
  ↓
ItemEnded 발행 (유찰이면 ItemPassed)
  ↓  COMMIT
  ↓
DealCandidateAwardListener  @TransactionalEventListener(AFTER_COMMIT)
  ↓
DealCandidateService.award(roomId, itemId)   REQUIRES_NEW / READ_COMMITTED
  ↓
deal_candidates INSERT ... SELECT
  ↓
DealRightAssigned 발행 (1순위에게)
```

커밋 후에만 도는 것은 **롤백된 마감으로 낙찰자가 생기면 안 되기 때문**입니다. 리스너는 예외를 삼키고 로그만 남깁니다 — 이미 커밋된 마감을 되돌릴 수 없는데 예외를 전파하면 성공한 마감이 실패로 보입니다. 실패한 건은 [복구 러너](#후보-생성-실패-복구)가 맡습니다.

`award`는 `REQUIRES_NEW`라 마감 트랜잭션과 커넥션·트랜잭션이 분리되어 있고, 격리 수준은 `READ_COMMITTED`입니다.

### 왜 READ COMMITTED인가

`award`가 `READ_COMMITTED`를 쓰는 이유는 정확성이 아니라 **락 크기**입니다. 후보를 만드는 `INSERT ... SELECT`가 REPEATABLE READ(MySQL 기본값)에서 읽는 쪽 테이블(`bids`, `users`)에 공유 넥스트키 락을 걸기 때문입니다. 이 락은 입찰자 수에 비례해 늘고 커밋까지 유지되며, 경매와 무관한 회원의 프로필 수정·신규 가입까지 대기시킵니다.

**`INSERT ... SELECT`는 MVCC의 예외입니다.** 평범한 `SELECT`라면 REPEATABLE READ에서 스냅샷으로 처리되어 락이 전혀 없습니다. 그러나 쓰기 문장에 포함된 `SELECT`는 다릅니다 — 바이너리 로그 복제 순서를 보장해야 하므로, 읽은 행이 트랜잭션 도중 바뀌지 않도록 InnoDB가 읽는 행 전부에 공유 넥스트키 락(레코드 + 갭)을 겁니다. `FOR SHARE`를 명시적으로 쓴 것과 같은 효과입니다.

**실측(mysql:8.4.9, 입찰 5건 기준)** — 트랜잭션 도중 `performance_schema.data_locks`:

| 격리 수준 | `bids` | `users` | `deal_candidates` |
| --- | --- | --- | --- |
| REPEATABLE READ | RECORD S × 6 | RECORD S × 6 | TABLE IX만 |
| READ COMMITTED | 0 | 0 | TABLE IX만 |

`users`는 PRIMARY 키 위에 잠깁니다. 이 물품에 입찰한 회원 전원의 행이 통째로 잠기고, supremum 갭 락 때문에 **아직 존재하지 않는 회원까지** 범위에 들어갑니다. 입찰자 수에 비례해서도 늘어납니다.

| 입찰자 수 | `bids` 레코드 락 | `users` 레코드 락 |
| --- | --- | --- |
| 5 | 6 | 6 |
| 20 | 26 | 21 |
| 50 | 71 | 50 |

**실제로 무엇이 막히는가** — `award` 트랜잭션을 열어둔 채 다른 세션에서 시도한 결과입니다.

| 다른 세션의 작업 | REPEATABLE READ | READ COMMITTED |
| --- | --- | --- |
| 입찰자 3번의 프로필 수정 | 차단 | 통과 |
| 신규 회원 가입 (`INSERT INTO users`) | 차단 | 통과 |
| 다른 물품에 새 입찰 | 통과 | 통과 |

두 번째 줄이 결정적입니다. **경매와 아무 상관 없는 신규 가입이 낙찰 후보 생성 때문에 막힙니다.** `users` PRIMARY의 supremum 갭 락이 "가장 큰 user_id보다 큰 모든 값"을 덮기 때문이고, auto_increment PK라 신규 가입은 항상 그 갭에 떨어집니다. 마감은 경매방 단위로 몰아서 일어나고 마감 직후가 사람이 가장 많이 붙어 있는 순간이라, 하필 그 구간에서 회원 테이블 전역에 공유 락이 깔리는 셈입니다.

**격리 수준을 낮춰도 안전한 이유**는 멱등성과 순위 정합성을 지키는 장치가 격리 수준이 아니기 때문입니다.

- **멱등성은 물품 행의 배타 락이 지킵니다.** `findByIdForUpdate`가 먼저 X 락을 잡으므로 같은 물품에 대한 `award`는 무조건 한 줄로 직렬화됩니다. 락은 격리 수준과 무관하게 동작합니다.
- **REPEATABLE READ였어도 멱등 검사는 어차피 최신 값을 봤습니다.** InnoDB의 읽기 뷰는 트랜잭션 시작이 아니라 첫 일반 조회 시점에 고정됩니다. `award`의 첫 문장은 잠금 읽기(`FOR UPDATE`)이므로, 락을 기다리는 동안 앞 트랜잭션이 커밋한 내용이 읽기 뷰에 그대로 반영됩니다. 즉 REPEATABLE READ는 정확성 면에서 문제가 없었고, 순수하게 락 비용만 물리고 있었습니다.
- **순위 산정은 단일 문장 안에서 끝납니다.** `INSERT ... SELECT` 한 문장이므로 문장 내부의 읽기 일관성은 격리 수준과 무관하게 보장됩니다.
- **마감 자체는 이미 커밋됐습니다.** `DealCandidateAwardListener`가 `AFTER_COMMIT`으로 호출하고 `award`는 `REQUIRES_NEW`입니다. 물품 상태는 이미 확정된 `SOLD`라, 진행 중 상태를 읽고 판단하는 경합이 없습니다.

> `AuctionItemService.start`도 같은 `REQUIRES_NEW`/`READ_COMMITTED`를 쓰지만 이유가 반대입니다. `start`는 REPEATABLE READ가 **오답을 냈던** 경우입니다 — 첫 일반 조회(판매자 프로필)가 락보다 먼저 실행돼 읽기 뷰가 고정되면서, 락을 기다리는 동안 커밋된 진행 중 물품을 못 봐 시작 개수 제한이 조용히 뚫렸습니다. `award`는 REPEATABLE READ가 정답은 냈지만 **과도하게 잠갔던** 경우입니다. 같은 애노테이션을 보고 같은 이유라고 넘겨짚지 않아야 합니다.

**다른 방법으로는 왜 안 되는가**

- **상위 N명만 후보로 제한:** 안 됩니다. `ROW_NUMBER()`로 순위를 매기려면 `LIMIT`을 걸어도 입찰 전체를 스캔해야 하고, 락은 스캔한 행에 걸립니다.
- **`users` 조인 제거:** 안 됩니다. 탈퇴 회원을 순위 산정 전에 걸러야 순위 번호에 구멍이 안 생깁니다. 삽입 후 삭제하면 순위가 어긋납니다.
- **애플리케이션에서 읽고 조립:** 왕복이 입찰자 수만큼 늘고 부분 삽입 상태가 생깁니다.
- **`deal_candidates`에 유니크 제약:** 멱등성을 락 대신 제약으로 옮기는 것은 가능하지만(#49), 원천 테이블 읽기 락과는 무관한 문제입니다. 제약을 걸어도 `bids`·`users` 락은 그대로 남습니다.

`DealCandidateServiceIsolationTest`가 이 결정의 회귀 방어선입니다. 애노테이션이 아니라 `DataSourceUtils`로 실제 JDBC 커넥션의 격리 수준을 트랜잭션 안에서 읽어 검증합니다 — Spring이 격리 수준을 커넥션에 반영하지 못하는 구성이면 애노테이션만 봐서는 통과 여부를 알 수 없기 때문입니다. 바깥 트랜잭션이 REPEATABLE READ 그대로인지도 함께 확인해서 `REQUIRES_NEW`가 격리 수준을 전역으로 흘리지 않는다는 것까지 검증합니다.

### 후보 생성 쿼리

```sql
INSERT INTO deal_candidates
    (auction_item_id, bidder_user_id, candidate_rank, bid_amount, status)
SELECT :auctionItemId,
       t.bidder_user_id,
       ROW_NUMBER() OVER (ORDER BY t.amount DESC, t.bidder_user_id ASC),
       t.amount,
       'WAITING'
  FROM (SELECT bidder_user_id,
               MAX(amount) AS amount
          FROM bids
         WHERE auction_item_id = :auctionItemId
         GROUP BY bidder_user_id) t
  JOIN users u
    ON u.user_id = t.bidder_user_id
   AND u.deleted_at IS NULL
```

한 문장으로 후보 전체를 만듭니다. 규칙은 세 가지입니다.

**입찰자 1명당 1행.** 같은 사람이 여러 번 입찰했으면 최고가 한 행만 남습니다. 그래서 한 사람은 한 물품에서 순위를 하나만 갖습니다.

**순위는 금액만으로 정합니다.** 한 물품에서 같은 금액은 한 번만 입찰될 수 있으므로(`uk_bids_item_amount`) **금액 내림차순 = 입찰 시각 순서**입니다. 시각 컬럼으로 다시 정렬할 필요가 없습니다. 마지막 정렬 키인 `bidder_user_id`는 데이터가 어떻든 결과가 하나로 정해지게 하는 보험입니다.

**탈퇴 회원은 순위를 매기기 전에 조인으로 뺍니다.** 순위를 매긴 뒤에 거르면 1, 3, 4처럼 번호에 구멍이 생깁니다.

`insertCandidatesFromBids`의 반환값이 **0이면 순위에 들 입찰이 없었다**는 뜻입니다. 이때는 낙찰 권한 이벤트도 나가지 않습니다.

### 두 번 불러도 후보는 한 번만 생긴다

```java
auctionItemRepository.findByIdForUpdate(itemId)      // 물품 행 비관적 락
        .orElseThrow(...);

if (dealCandidateRepository.existsCandidate(itemId)) {
    return;                                          // 멱등 검사
}

int inserted = dealCandidateRepository.insertCandidatesFromBids(itemId);
```

`(auction_item_id, candidate_rank)`에 UNIQUE 제약이 없으므로, 같은 물품에 대해 `award`가 동시에 두 번 실행되면 순위가 통째로 중복될 수 있습니다. **물품 행 락을 먼저 잡고 존재 검사를 하는 것이 그 방어선입니다.** 마감 이벤트 재전달, 복구 러너, 수동 재실행이 모두 같은 경로를 지납니다.

## 현재 낙찰 권한자는 저장하지 않는다

이 테이블에는 "지금 누구 차례인가"를 나타내는 플래그가 없습니다. 대신 이렇게 정의합니다.

> **현재 낙찰 권한자 = `WAITING` 후보 중 `candidate_rank`가 가장 낮은 1행.**
> 단, `COMPLETED` 후보가 있으면 거래가 끝난 것이므로 남은 `WAITING`은 무시한다.

그래서 차순위 이전에 **승격 UPDATE가 없습니다.** 1순위를 `FAILED`로 바꾸는 순간 2순위가 자동으로 현재 권한자가 됩니다.

```text
rank 1  WAITING     ← 지금 차례
rank 2  WAITING
rank 3  WAITING

1순위 실패 처리 후

rank 1  FAILED
rank 2  WAITING     ← 지금 차례 (아무것도 UPDATE하지 않았다)
rank 3  WAITING
```

컬럼으로 두지 않은 이유는 **둘째 진실이 생기기 때문**입니다. "지금 차례"는 다른 후보들과의 관계에서 정해지는 값이라, 저장해 두면 상태와 어긋난 행이 나올 수 있고 그때 어느 쪽이 맞는지 알 수 없습니다.

### 화면에 보이는 상태는 계산값이다

| enum | 저장 여부 | 값 |
| --- | --- | --- |
| `DealCandidateStatus` | DB 컬럼 | `WAITING`, `COMPLETED`, `FAILED` |
| `DealStatus` | 계산 | `WAITING`, `IN_PROGRESS`, `COMPLETED`, `FAILED` |

DB의 `WAITING`은 "아직 처리되지 않음"이고, 그중 지금 권한을 가진 한 명만 `IN_PROGRESS`입니다.

```java
return switch (candidate.getStatus()) {
    case COMPLETED -> DealStatus.COMPLETED;
    case FAILED    -> DealStatus.FAILED;
    case WAITING   -> candidate.getDealCandidateId().equals(currentWinnerId)
            ? DealStatus.IN_PROGRESS : DealStatus.WAITING;
};
```

### 같은 규칙을 두 경로가 쓴다

같은 정의를 쓰지만 접근 방식이 다릅니다.

| | 쓰기 경로 (성사·실패 처리) | 읽기 경로 (조회) |
| --- | --- | --- |
| 어디 | `DealCandidateService.fail` / `complete` | `DealProgress` (자바 record) |
| 어떻게 | 물품 행에 락을 걸고 필요한 것만 쿼리로 확인 | 후보 목록 전체를 받아 메모리에서 계산 |
| 왜 | 후보 수가 입찰자 수만큼 늘 수 있어 전체를 읽지 않는다 | 여러 물품의 후보 수·실패 수·상대를 한 번에 계산해야 한다 |

`DealProgress`는 원래 SQL 서브쿼리 두 곳과 주석, 서비스 메서드에 흩어져 있던 규칙을 한 곳에 모은 것입니다. 상대를 고르는 순서는 다음과 같습니다.

```java
COMPLETED 먼저 → candidate_rank 낮은 순 → deal_candidate_id 낮은 순
```

마지막 키는 순위가 겹쳐도 상대가 하나로 정해지게 합니다 — `(auction_item_id, candidate_rank)`에 UNIQUE 제약이 없어 이론상 중복이 가능하기 때문입니다.

## 상태 전이

```mermaid
stateDiagram-v2
    [*] --> WAITING : 마감 직후 후보 생성 (INSERT ... SELECT)
    WAITING --> COMPLETED : 판매자가 거래 성사 확정
    WAITING --> FAILED : 판매자가 거래 실패 처리
    COMPLETED --> [*]
    FAILED --> [*]
```

전이는 **한 번뿐이고 되돌릴 수 없습니다.** `COMPLETED`나 `FAILED`가 된 후보는 다시 `WAITING`이 되지 않습니다. 물품 하나에서 `COMPLETED`는 최대 한 행입니다.

전이를 일으키는 것은 판매자의 API 호출 둘뿐입니다.

| 동작 | Method / Path |
| --- | --- |
| 거래 성사 | `POST /api/v1/auction-items/{auctionItemId}/deal-candidates/{candidateId}/complete` |
| 거래 실패 | `POST /api/v1/auction-items/{auctionItemId}/deal-candidates/{candidateId}/fail` |

### 검증 순서

두 API가 같은 순서로 검사합니다. **락을 먼저 잡아야 뒤따르는 검증과 상태 변경이 동시 요청에 대해 직렬화됩니다.**

```text
1. auction_items 행 비관적 락 (findByIdForUpdate)   없으면 4001
2. 요청자가 그 방의 판매자인가                        아니면 6001
3. 물품이 SOLD인가                                  아니면 6002
4. 이미 COMPLETED 후보가 있는가                      있으면 6006
5. 그 물품에 속한 후보인가 (탈퇴자 제외)              아니면 6003
6. 후보가 WAITING인가                               아니면 6004
7. 자기보다 앞 순위에 WAITING이 남아 있는가           있으면 6005
  ↓
complete() → status=COMPLETED, completed_at=now  → WinnerDecided 발행
fail()     → status=FAILED,    failed_at=now     → 차순위에게 DealRightAssigned 발행
```

### 에러 코드

거래 도메인은 **6xxx** 블록입니다.

| 코드 | HTTP | 이름 | 언제 |
| --- | --- | --- | --- |
| 4001 | 404 | `AUCTION_ITEM_NOT_FOUND` | 물품이 없을 때 (경매 도메인 코드를 재사용) |
| 6001 | 403 | `NOT_DEAL_OWNER` | 판매자가 아닌데 상태를 바꾸려 할 때 |
| 6002 | 409 | `ITEM_NOT_SOLD` | 낙찰이 확정되지 않은 물품 |
| 6003 | 404 | `DEAL_CANDIDATE_NOT_FOUND` | 그 물품의 후보가 아닌 ID |
| 6004 | 409 | `DEAL_CANDIDATE_ALREADY_RESOLVED` | 이미 처리된 후보 |
| 6005 | 409 | `DEAL_CANDIDATE_NOT_ACTIVE` | 앞 순위가 아직 대기 중 |
| 6006 | 409 | `DEAL_ALREADY_COMPLETED` | 이미 성사된 거래 |
| 6007 | 403 | `NOT_DEAL_VIEWER` | 판매자도 후보도 아닌 사람이 후보 목록을 조회할 때 |

### 발행되는 이벤트

| 이벤트 | 언제 | 횟수 |
| --- | --- | --- |
| `DealRightAssigned` | 마감 직후 1순위에게, 이후 실패할 때마다 차순위에게 | 물품당 여러 번 |
| `WinnerDecided` | 거래 성사가 확정될 때 | 물품당 한 번 |

`ItemEnded`로 `DealRightAssigned`를 대신할 수 없습니다. `ItemEnded`에는 회원 ID가 없고 마감 시점에 한 번만 발행되기 때문입니다.

## 거래 내역에 보이는 상태

`DealItemStatus`는 물품 단위 결과이고, 판매 건과 구매 건이 **같은 enum에서 서로 다른 값 집합**을 씁니다.

| 값 | 판매 건 | 구매 건 |
| --- | --- | --- |
| `IN_PROGRESS` | 물품 거래 진행 중 | 지금 내 차례 |
| `COMPLETED` | 거래를 성사시킴 | 거래를 성사시킴 |
| `UNSOLD` | 입찰이 없어 유찰 | - |
| `ALL_FAILED` | 후보가 있었는데 전원 실패 | - |
| `WAITING` | - | 앞 순위가 진행 중이라 아직 내 차례가 아님 |
| `FAILED` | - | 내 후보가 실패했거나, 앞 순위가 성사해 기회가 없음 |

**판매 건 판정 순서**

```text
1. 물품이 FAILED  → UNSOLD        (유찰. 거래가 시작된 적이 없다)
2. COMPLETED 후보 → COMPLETED
3. 거래 상대 있음 → IN_PROGRESS
4. 그 외          → ALL_FAILED    (후보가 있었는데 전원 실패)
```

유찰(`UNSOLD`)과 전원 실패(`ALL_FAILED`)를 한 값으로 묶지 않은 이유는, 둘 다 "상대 없이 끝났다"지만 **판매자가 취할 조치가 다르기 때문**입니다. 전원 실패를 `IN_PROGRESS`에 섞으면 화면이 "거래 중"으로 보여 오지 않을 상대를 기다리게 됩니다.

성사 여부를 대기 후보 여부보다 **먼저** 봐야 합니다. 거래가 끝난 뒤에도 하위 순위는 `WAITING`으로 남기 때문입니다.

> `AuctionItemDealStatusResponseDto`도 같은 enum을 쓰므로 springdoc 스키마에는 6값이 모두 뜹니다. 그 응답은 판매자 전용이라 `WAITING`·`FAILED`가 실제로 나오지는 않습니다.

## 탈퇴 회원

**탈퇴한 회원은 낙찰 후보로 취급하지 않습니다.** 후보 생성 시점에는 INSERT 쿼리가 걸러내지만, **후보가 된 뒤에 탈퇴하는 경로**가 남아 있습니다. 그래서 다음 네 곳에 모두 같은 조건을 겁니다.

| 조회 | 탈퇴자 |
| --- | --- |
| 후보 생성 (`insertCandidatesFromBids`) | 제외 |
| 후보 목록 (`findCandidates`) | 제외 |
| 현재 권한자 판정 (`findCurrentWinner`, `existsWaitingCandidateBefore`) | 제외 |
| 차순위 승계 (`findNextWaitingCandidate`) | 제외 |
| 후보 ID 단건 조회 (`findCandidate`) | 제외 |
| **여러 물품 후보 일괄 조회 (`findByAuctionItemIds`)** | **포함** |
| `existsCompletedCandidate` | 조건 없음 |

목록에서만 숨기면 **보이지 않는 후보가 낙찰 권한을 쥔 채로 남아 판매자가 거래를 진행할 수 없습니다.** 그래서 판정 경로에도 같은 조건이 필요합니다.

반대로 `findByAuctionItemIds`는 일부러 거르지 않습니다. 이 목록 하나로 거래 상대와 후보 수를 동시에 계산하는데, **상대에서는 탈퇴자를 빼야 하고 후보 수에는 넣어야 하기 때문**입니다(몇 명이 후보였는지는 지나간 사실입니다). SQL에 필터를 걸면 두 값의 모집단이 갈리므로, `DealProgress`가 자바에서 나눕니다.

`existsCompletedCandidate`에 조건이 없는 것도 의도입니다. **화면에 무엇을 보일지와 상태를 바꿔도 되는지는 다른 문제**이고, 후자는 사실대로 봐야 합니다.

### 거래 내역은 상대가 사라져도 남는다

판매자가 탈퇴하거나 경매방·상품·판매자 프로필을 지워도 구매자의 거래 내역에서 그 거래가 빠지지 않습니다. 거래 내역은 지금의 상태가 아니라 **지나간 사실**이기 때문입니다. 그래서 `DealRepository.findDeals`의 경로에 놓인 조인에는 `deleted_at` 조건을 걸지 않고, **거래 상대를 고를 때만** 예외로 탈퇴 회원을 뺍니다.

## 조회 경로

| API | 무엇을 | 특징 |
| --- | --- | --- |
| `GET /api/v1/auction-items/{id}/deal-candidates` | 물품의 후보 목록 | 판매자·후보 공용. 역할은 서버가 판정 |
| `GET /api/v1/deals` | 내 거래 내역(판매+구매) | 네이티브 `UNION ALL`, 최대 100건 |
| `GET /api/v1/auction-rooms/{roomId}/deals` | 판매자의 방별 거래 현황 | 마감된 물품만 |

### 후보 목록

판매자와 입찰자가 **같은 endpoint**를 쓰고 역할(`viewerRole`)은 서버가 판정합니다. 화면 제어가 아니라 이 값으로 무엇을 내릴지 정합니다.

- **마감 여부를 역할 판정보다 먼저** 봅니다. 순서가 반대면 진행 중인 물품에 대해 판매자는 빈 목록(200)을, 입찰자는 6007을 받아 같은 상황에 응답이 갈립니다.
- 유찰(`FAILED`)도 통과시킵니다. "낙찰 후보 없음"이 화면이 보여줄 결과이기 때문입니다.
- **연락처는 판매자가 볼 때, 거래 상대인 후보(`IN_PROGRESS`·`COMPLETED`)에만** 실립니다. 구매자에게는 한 건도 주지 않습니다. `null`인 필드는 `@JsonInclude(NON_NULL)`에 걸려 응답에서 아예 빠집니다.
- 페이지 크기는 **서버가 5로 고정**합니다. 클라이언트가 정하게 두면 한 번에 전부 긁어갈 수 있습니다.
- `myRank`는 목록 바깥에 둡니다. 7위인 사람이 1페이지를 보고 있어도 값이 나와야 자기 페이지로 이동할 수 있습니다.

offset 페이지네이션을 쓰는 이유는 화면이 "총 N명"과 페이지 번호를 그리고 구매자를 자기 순위가 있는 페이지로 보내기 때문입니다. cursor로는 이 셋을 낼 수 없습니다.

### 거래 내역

판매 쪽(`auction_items`)과 구매 쪽(`deal_candidates`)이 원천이 달라 `UNION ALL`이 필요하고, JPQL이 UNION을 지원하지 않아 네이티브 쿼리입니다.

```text
판매 쪽: 내 경매방의 마감된 물품 (SOLD, FAILED)
구매 쪽: 내가 후보로 오른 물품 (후보가 있으면 유찰일 수 없어 UNSOLD가 없다)
정렬:   closedAt DESC, auctionItemId DESC, sellerRow DESC
상한:   100건 (DealRepository.MAX_DEAL_SIZE)
```

정렬 키를 셋까지 두는 이유는 순서가 하나로 정해지게 하기 위해서입니다. 같은 시각에 마감된 물품이 흔하고, 그때 순서가 흔들리면 화면이 요청마다 다르게 보입니다.

쿼리는 **사실만 내보내고 판정은 서비스가 합니다.** `sellerRow`, `itemStatus`, `dealCompleted`, `myTurn` 같은 원재료를 프로젝션으로 받아 `DealService`가 `DealRole`과 `DealItemStatus`로 옮깁니다. enum 이름을 SQL에 문자열로 박으면 상수명이 바뀌어도 컴파일러가 잡지 못하기 때문입니다.

구매 건의 `partnerNickname`은 판매자의 개인 닉네임이 아니라 **상점명**(`seller_profiles.store_name`)입니다. 구매자는 판매자를 사람이 아니라 상점으로 알아봅니다.

## 후보 생성 실패 복구

마감 이벤트가 리스너까지 닿지 못하면 **낙찰됐는데 후보가 없는 물품**이 남습니다. `DealAwardRecoveryRunner`가 5분마다(`AWARD_RECOVERY_INTERVAL_MS`, 기본 300000) 이런 물품을 찾아 `award`를 다시 부릅니다.

```sql
-- 복구 대상
status = 'SOLD'
AND NOT EXISTS (후보)
AND EXISTS (탈퇴하지 않은 입찰자의 입찰)     -- ← 이 조건이 중요하다
ORDER BY auction_item_id ASC
```

마지막 조건이 없으면 **입찰자가 전원 탈퇴한 물품이 영원히 복구 대상으로 잡힙니다.** 후보 생성 쿼리가 탈퇴자를 거르므로 그런 물품은 후보 0건인 게 정상인데, 대상에 넣으면 복구가 돌 때마다 물품 행 락을 잡고 아무것도 하지 않는 헛일이 반복됩니다. 그래서 **삽입 쿼리와 같은 조건**으로 "후보가 있어야 하는데 없는 물품"만 남깁니다.

동작 규칙은 다음과 같습니다.

- 물품마다 별개 트랜잭션(`REQUIRES_NEW`)이라 **항목별로 예외를 잡습니다.** 전체를 하나의 `try`로 감싸면 한 건이 실패했을 때 나머지가 전부 건너뛰어집니다.
- 조회 자체가 실패해도 예외를 삼킵니다. 복구 실패로 기동까지 막으면 그 서버는 경매를 아예 받지 못합니다.
- 서버가 여러 대여도 `@SchedulerLock`(ShedLock, Redis)이 한 tick에 한 인스턴스만 실행되게 합니다 ([분산 락과 ShedLock](Redis-분산-락-ShedLock)).
- `ORDER BY auction_item_id`로 순서를 고정합니다. 복구 로그가 실행마다 같은 순서로 남아야 재현할 수 있습니다.
- `AWARD_RECOVERY_ENABLED=false`로 끌 수 있습니다.

## 인덱스와 계측

### `idx_dc_auction_status_rank`

```sql
CREATE INDEX idx_dc_auction_status_rank
    ON deal_candidates (auction_item_id, status, candidate_rank);  -- V2 (#313)
```

거래 경로의 조회가 거의 모두 이 모양입니다.

```text
WHERE auction_item_id = ? AND status = 'WAITING' ORDER BY candidate_rank LIMIT 1
```

`findCurrentWinner`, `findNextWaitingCandidate`, `existsWaitingCandidateBefore`, `existsCompletedCandidate`가 이 인덱스를 씁니다. 자세한 내용은 [인덱스 설계](Database-인덱스-설계)를 참고합니다.

### 지표

| 지표 | 무엇을 |
| --- | --- |
| `upbid.deal.award` | 후보 생성 트랜잭션 전체 (커넥션 획득, 락 대기, 삽입, 이벤트 발행, 커밋) |
| `upbid.deal.candidate.insert` | `insertCandidatesFromBids` 쿼리 하나 |

둘로 나눈 것은 **트랜잭션 전체를 재는 지표로는 그 안의 쿼리 하나가 좋아졌는지 알 수 없기 때문**입니다. 후보 삽입 쿼리의 조인 순서를 바꾼 뒤 k6 부하테스트 물품 1건 표본으로 200ms → 88ms(2.3배)를 관측한 적이 있지만, **이 수치는 폐기했습니다.** 낙찰 1건만 재는 표본이라 p95라는 이름 자체가 무의미하고, 같은 조건에서 10건 표본 p95가 235~1611ms로 6.8배 흔들린 실측 기록이 이미 있어 2.3배 차이는 그 노이즈 범위 안이었습니다.

전용 타이머(`upbid.deal.candidate.insert`)를 붙이고 나서야 정확한 비중이 나왔습니다 — 삽입 쿼리는 `award` 전체(평균 61.4ms)의 약 19%(11.4ms)를 차지합니다. 이전에는 SELECT만 EXPLAIN으로 재고 쓰기 비용을 빼먹어 "0.1%도 안 되는 조각"으로 잘못 판단했습니다. `insertCandidatesFromBids`의 조인 순서 변경 자체는 현재 규모(물품당 입찰자 수십 명)에서 개선 전후 차이가 측정되지 않았고(100회 반복, 차이 <3%), **성능 개선이 아니라 입찰자가 수백~수천 명으로 몰릴 때를 대비한 방어적 리팩토링**으로 남아 있습니다.

후보 생성 시간은 **마감 소요 시간에 그대로 들어갑니다.** 리스너가 커밋 뒤에 같은 스레드에서 부르기 때문에, 여기 걸린 시간만큼 스케줄러 스레드가 더 묶입니다(#198).

## 테스트

MySQL Testcontainers 기반 Repository 테스트와 서비스·컨트롤러 테스트에서 다음을 검증합니다.

**후보 생성**
- 같은 입찰자가 여러 번 입찰해도 최고가로 후보 한 행만 만든다.
- 순위는 금액 내림차순으로 1부터 연속해 매겨진다.
- 탈퇴 회원은 후보에서 빠지고 남은 사람으로 순위가 이어진다.
- 입찰이 없으면 0을 반환하고 후보를 만들지 않는다.
- 후보는 `WAITING` 상태로, 처리 시각은 비워진 채 저장된다.
- `award`는 `READ COMMITTED` 트랜잭션에서 실행되고 바깥 트랜잭션은 그대로다.

**권한 판정과 승계**
- 현재 낙찰자는 `WAITING` 중 순위가 가장 낮은 후보다.
- 다음 차례는 실패한 순위보다 뒤의 `WAITING` 후보다.
- 탈퇴한 후보는 낙찰 권한을 붙잡지 않고 차례가 다음 후보로 넘어간다.
- 순위가 겹치면 후보 ID가 작은 쪽이 상대로 정해진다.
- 성사된 후보가 있으면 대기 후보가 남아도 그 후보가 상대다.
- 상대에서 빠진 탈퇴자도 후보 수에는 들어간다.

**거래 내역**
- 판 것과 산 것이 한 목록에 최근 마감 순으로 모인다.
- 경매방을 지워도, 판매자가 탈퇴하고 프로필을 지워도 내역과 상점명은 남는다.
- 거래 상대가 탈퇴하면 다음 순위가 상대로 올라온다.
- 거래 내역 응답에는 연락처가 없다.

**복구**
- 낙찰됐는데 후보가 없는 물품을 물품 ID 순서로 찾는다.
- 입찰이 없거나 입찰자가 전원 탈퇴한 물품은 복구 대상이 아니다.
- 한 물품의 복구가 실패해도 나머지 물품은 계속 처리한다.

## 주의할 점

### 순위 UNIQUE 제약이 없다

`(auction_item_id, candidate_rank)`에 UNIQUE가 없습니다. 중복을 막는 것은 **후보 생성 시 잡는 물품 행 비관적 락**이고, 그래도 겹쳤을 때 상대가 하나로 정해지게 하는 것은 `DealProgress`의 마지막 정렬 키(`deal_candidate_id`)입니다. 후보 생성 경로를 고칠 때 이 락을 빼면 안 됩니다.

> 유니크 제약을 마이그레이션으로 추가하고, 그 뒤에 후보 생성 경로의 락을 정리하는 안이 논의되어 있습니다(#49). **제약이 먼저 들어간 다음에야** 락을 손댈 수 있습니다.

### `SOLD`인데 거래는 실패일 수 있다

거래가 전원 실패해도 물품은 `SOLD`로 남습니다. **경매 결과와 거래 결과는 별개**입니다. `auction_items.status`만 보고 "거래가 끝났다"고 판단하면 안 됩니다.

### 하위 순위는 성사 뒤에도 `WAITING`으로 남는다

거래가 성사돼도 남은 후보를 `FAILED`로 정리하지 않습니다. 그래서 `findCurrentWinner`를 그냥 부르면 **끝난 거래에 진행 중인 후보가 있는 것처럼 보입니다.** 조회든 판정이든 `existsCompletedCandidate`를 먼저 확인해야 합니다.

### `amount`를 낙찰가로 쓰지 않는다

차순위로 넘어가면 실제 거래 금액도 그 후보의 입찰가로 바뀝니다. 경매의 최종 낙찰가는 `auction_items.current_price`이고, 거래 응답의 `amount`는 **지금 상대가 부른 금액**입니다.

### 방별 거래 현황은 후보 행 전체를 서버로 가져온다

`DealService.getRoomDeals`는 마감된 물품 전체의 후보를 한 번에 읽어 자바에서 계산합니다. 물품 수는 `MAX_SUMMARY_SIZE`로 막혀 있지만 물품당 후보 수는 입찰자 수만큼이라, 넘어오는 행이 **물품 수 × 입찰자 수**로 늘어납니다.

지금 규모(방당 물품 수십, 물품당 입찰자 수 명)에서는 규칙이 SQL과 자바로 갈리지 않는 값이 더 크다고 판단했습니다. **물품당 입찰자가 수십을 넘기 시작하면 다시 봐야 합니다** — 후보 수만 `GROUP BY`로 DB에서 세고 상대 선정만 `LATERAL`로 내리는 중간 형태가 있습니다.

### 연락처를 목록 API에 싣지 않는다

`GET /api/v1/deals`와 `GET /api/v1/auction-rooms/{roomId}/deals`에는 연락처가 없습니다. 방 전체를 훑는 목록이라 물품 수만큼 개인정보를 들고 다니게 되기 때문입니다. 판매자가 실제로 연락할 때는 그 물품의 후보 조회로 들어옵니다.

### READ COMMITTED의 `INSERT ... SELECT`는 ROW 포맷 binlog를 요구한다

READ COMMITTED에서 쓰기 문장에 포함된 `SELECT`(`insertCandidatesFromBids`)는 `binlog_format=ROW`를 요구합니다. MySQL 8.x 기본값이 ROW이고 Testcontainers 기본 설정도 그렇지만, 운영 DB(RDS 파라미터 그룹)에서 `STATEMENT`나 `MIXED`로 바뀌면 이 쿼리가 런타임 에러로 실패합니다. **코드나 설정에 이 의존성을 고정하는 장치는 지금 없습니다** — RDS 파라미터 그룹을 만질 때 확인이 필요합니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| 후보 엔티티 | [`domain/deal/entity/DealCandidate.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/entity/DealCandidate.java) |
| DB 상태 / 화면 상태 | [`domain/deal/entity/DealCandidateStatus.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/entity/DealCandidateStatus.java), [`DealStatus.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/entity/DealStatus.java) |
| 물품 단위 거래 결과 | [`domain/deal/entity/DealItemStatus.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/entity/DealItemStatus.java) |
| 거래 진행 계산 | [`domain/deal/entity/DealProgress.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/entity/DealProgress.java) |
| 후보 생성·성사·실패 | [`domain/deal/service/DealCandidateService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/service/DealCandidateService.java) |
| 거래 내역·방별 현황 | [`domain/deal/service/DealService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/service/DealService.java) |
| 후보 Repository | [`domain/deal/repository/DealCandidateRepository.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/repository/DealCandidateRepository.java) |
| 거래 내역 Repository | [`domain/deal/repository/DealRepository.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/repository/DealRepository.java) |
| 마감 이벤트 수신 | [`domain/deal/listener/DealCandidateAwardListener.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/listener/DealCandidateAwardListener.java) |
| 후보 생성 복구 | [`domain/deal/recovery/DealAwardRecoveryRunner.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/recovery/DealAwardRecoveryRunner.java) |
| 계측 | [`domain/deal/service/DealMetrics.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/service/DealMetrics.java) |
| 에러 코드 | [`domain/deal/exception/DealErrorType.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/deal/exception/DealErrorType.java) |
| 기본 스키마 | [`backend/src/main/resources/db/migration/V1__baseline_schema.sql`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/db/migration/V1__baseline_schema.sql) |
| 후보 인덱스 | [`backend/src/main/resources/db/migration/V2__add_notified_at_and_deal_candidate_rank_index.sql`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/db/migration/V2__add_notified_at_and_deal_candidate_rank_index.sql) |

## 관련 문서

- [낙찰과 차순위 이전](실시간-경매-낙찰과-차순위-이전)
- [경매 상태와 전이 규칙](실시간-경매-상태와-전이-규칙)
- [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)
- [입찰 데이터베이스 설계](Database-입찰)
- [MySQL 스키마](Database-MySQL-스키마)
- [인덱스 설계](Database-인덱스-설계)
- [Flyway 마이그레이션](Database-Flyway-마이그레이션)
- [Soft Delete 정책](Database-Soft-Delete-정책)
- [분산 락과 ShedLock](Redis-분산-락-ShedLock)

---

[← 위키 홈으로](Home)
