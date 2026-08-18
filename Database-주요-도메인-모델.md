# 주요 도메인 모델

> **담당**: 기승민 (코드에서 확인한 사실만 적었습니다. 개인 담당 영역이 아니라 비어 있던 페이지입니다)
>
> 엔티티가 서로를 어떻게 참조하는지와, 연관관계를 객체 참조로 정한 이유를 적습니다. **컬럼 목록은 [MySQL 스키마](Database-MySQL-스키마)에 있고 여기서 반복하지 않습니다.**

## 개요

엔티티는 여덟 개이고 두 갈래로 나뉩니다. **판매자가 미리 준비해 두는 것**(회원, 판매자 프로필, 상품)과 **경매가 돌아가는 동안 생기는 것**(경매방, 경매물품, 참여 기록, 입찰, 낙찰 후보)입니다. 앞의 셋은 오래 남고 뒤의 다섯은 한 경매의 수명을 따릅니다.

## 구성

| 관계 | 형태 | 왜 |
| --- | --- | --- |
| `users` → `seller_profiles` | 1:1 (`user_id` UNIQUE) | 한 회원이 여러 가게를 운영하는 것은 범위에서 뺐습니다 ([데일리 스크럼 — 2026.07.21](스크럼-2026-07-21)) |
| `seller_profiles` → `products` | 1:N | 상품은 경매와 무관하게 미리 등록해 둡니다 |
| `seller_profiles` → `auction_rooms` | 1:N | 방을 만든 주체는 회원이 아니라 판매자 프로필입니다 |
| `auction_rooms` → `auction_items` | 1:N | 방에 편성된 물품입니다. 방당 최대 100개 |
| `products` → `auction_items` | 1:N | **상품 하나가 여러 번 경매에 올라갈 수 있습니다** → [경매방과 경매물품](Database-경매방과-경매물품) |
| `auction_items` → `users` (`leader_user_id`) | N:1 | 현재 최고 입찰자를 물품 행이 직접 들고 있습니다 |
| `auction_rooms` + `users` → `auction_participants` | N:M 해소 | `(auction_room_id, user_id)` UNIQUE로 입장마다 행이 쌓이는 것을 막습니다 |
| `auction_items` → `bids` | 1:N | → [입찰](Database-입찰) |
| `auction_items` → `deal_candidates` | 1:N | 순위를 가진 낙찰 후보 → [낙찰 후보와 거래](Database-낙찰-후보와-거래) |

## 동작

**연관관계는 객체 참조로 정했습니다.** 2026년 7월 27일에 id 참조와 놓고 비교했고, 결정 근거는 "판단할 근거가 아직 없다"였습니다.

- 객체 참조는 프록시를 만들어야 하고 부모와 자식에 락이 함께 걸릴 수 있다는 단점이 있습니다
- 다만 팀 전원이 객체 참조만 써 봐서 **어떤 경우에 id 참조가 유리한지 설계 단계에서 가를 수 없었습니다.** 일단 객체 참조로 가고 문제가 생기면 리팩터링하기로 했습니다 ([데일리 스크럼 — 2026.07.27](스크럼-2026-07-27))
- **전부 `FetchType.LAZY`이고 OSIV는 껐습니다.** 컨트롤러가 DTO만 반환하고 트랜잭션이 서비스에서 끝나므로 OSIV로 얻을 것이 없습니다

실제로 이 문제를 겪었습니다. **입찰이 물품 행 락을 쥔 채로 지연 로딩을 하고 있어서** 두 번에 걸쳐 락 앞으로 옮겼습니다. → [물품 행 락 병목](Performance-물품-행-락-병목)

**상속이 두 갈래입니다.** 소프트 삭제가 필요한 엔티티만 `BaseEntity`를 상속합니다.

| 상위 | 주는 컬럼 | 상속하는 엔티티 |
| --- | --- | --- |
| `BaseTimeEntity` | `created_at`, `updated_at` | `AuctionItem` 등 경매 진행 중 생기는 것 |
| `BaseEntity` (`BaseTimeEntity` 상속) | `+ deleted_at` | `User`, `SellerProfile`, `Product`, `AuctionRoom` |

→ [Soft Delete 정책](Database-Soft-Delete-정책)

## 주의할 점

**상품의 상태는 컬럼이 아닙니다.** `products`에 상태 컬럼이 없고, `ProductListingStatus`(`UNREGISTERED`, `READY`, `IN_PROGRESS`, `ENDED`)를 **편성된 경매물품에서 파생해서** 계산합니다(`ProductRepositoryCustom.findListingStatus`). 상품 화면의 상태가 이상하면 상품 행이 아니라 그 상품을 참조하는 `auction_items`를 봐야 합니다.

**`leader_user_id`는 캐시가 아니라 판정에 쓰는 값입니다.** 최고 입찰자를 `bids`에서 매번 집계하지 않고 물품 행에 들고 있습니다. 입찰 판정이 Redis로 옮겨간 뒤에도 같은 값을 Redis 물품 Hash가 들고 있어서, 두 값이 불일치하면 DB를 기준으로 복구합니다. → [Redis ↔ MySQL 정합성](Redis-MySQL-정합성)

**다른 도메인 엔티티를 조회해 연관관계에 붙일 때는 `deleted_at IS NULL`을 함께 걸어야 합니다.** 단순 `findById`로 찾으면 탈퇴한 회원의 행도 걸립니다.

**`auction_participants`의 UNIQUE 제약이 참여자 수의 근거입니다.** 이 제약이 없으면 입장마다 행이 쌓여 참여자 수가 부풀어 오릅니다.

---

[← 위키 홈으로](Home)
