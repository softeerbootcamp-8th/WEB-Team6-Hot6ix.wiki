# MySQL 스키마

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


MySQL 8.4 (RDS). 스키마는 Hibernate가 아니라 **Flyway**가 만듭니다 ([Flyway 마이그레이션](Database-Flyway-마이그레이션)).

- ERD: <https://www.erdcloud.com/d/4FRa83M5MbkZsMeYY>
- 원본: `backend/src/main/resources/db/migration/`

## 테이블 8개

| 테이블 | 역할 |
| --- | --- |
| `users` | 회원 |
| `seller_profiles` | 판매자 프로필 (회원당 하나) |
| `products` | 판매자가 등록해 둔 상품 |
| `auction_rooms` | 경매방 |
| `auction_items` | 경매방에 편성된 경매물품 |
| `auction_participants` | 경매방 참여 기록과 약관 동의 |
| `bids` | 입찰 |
| `deal_candidates` | 낙찰 후보 |

## 공통 컬럼

`BaseEntity`를 상속하는 테이블은 `created_at`, `updated_at`, `deleted_at`을 갖습니다. **`deleted_at`이 soft delete 표시**입니다 ([Soft Delete 정책](Database-Soft-Delete-정책)).

`bids`, `auction_participants`, `deal_candidates`는 상속하지 않습니다. 기록 자체가 불변이라 수정·삭제 개념이 없기 때문입니다.

## 컬럼

### `users`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `user_id` | bigint | PK |
| `nickname` | varchar(20) | |
| `phone_number` | varchar(20) | 탈퇴 후 30일까지 보존 |
| `provider` | enum(`DEV`, `KAKAO`) | |
| `provider_id` | varchar(100) | `(provider, provider_id)` UNIQUE |
| `email` | varchar(254) | |
| `password` | varchar(255) | |
| `profile_image_url` | text | |

### `seller_profiles`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `seller_profile_id` | bigint | PK |
| `user_id` | bigint | FK. **UNIQUE** — 회원당 프로필 하나 |
| `store_name` | varchar(30) | |
| `store_phone_number` | varchar(30) | |
| `store_description` | varchar(100) | |
| `sns_url`, `store_image_url` | text | URL이 길어질 수 있어 TEXT ([데일리 스크럼 — 2026.07.23](스크럼-2026-07-23)) |

### `products`

| 컬럼 | 타입 |
| --- | --- |
| `product_id` | bigint (PK) |
| `seller_profile_id` | bigint (FK) |
| `name` | varchar(30) |
| `description` | varchar(100) |
| `image_url`, `reference_url` | text |

### `auction_rooms`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `auction_room_id` | bigint | PK |
| `seller_profile_id` | bigint | FK |
| `share_code` | varchar(32) | **UNIQUE.** 공개 URL·QR 식별자 |
| `name` | varchar(100) | |
| `status` | enum(`BEFORE`, `OPEN`, `CLOSED`) | |
| `bid_increment` | bigint | 방 공통 입찰 단위 |
| `soft_close_trigger_seconds` | int | 마감 몇 초 전 입찰부터 연장하는가 |
| `soft_close_extend_seconds` | int | 한 번에 몇 초 연장하는가 |
| `closed_at` | datetime(6) | |
| `cover_image_url`, `description`, `live_url` | text | |

> **공개 URL은 숫자 PK가 아니라 `share_code`를 씁니다.** 숫자 PK를 그대로 노출하면 남의 경매방을 순서대로 열어 볼 수 있기 때문입니다 (이슈 #167 / PR #196).

### `auction_items`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `auction_item_id` | bigint | PK |
| `auction_room_id`, `product_id` | bigint | FK |
| `status` | enum(`READY`, `IN_PROGRESS`, `SOLD`, `FAILED`) | |
| `starting_price`, `current_price` | bigint | |
| `bid_increment` | bigint | |
| `leader_user_id` | bigint | 현재 최고 입찰자 |
| `started_at` | datetime(6) | |
| `end_at` | datetime(6) | 연장이 반영된 현재 마감 시각 |
| `original_end_at` | datetime(6) | 연장 전 원래 마감 시각 |
| `total_extension_seconds` | int | Soft Close 누적 연장 초. 무한 연장 상한 판정에 씁니다 |
| `notified_at` | datetime(6) | 마감 임박 알림 발송 시각 (V2에서 추가) |

### `auction_participants`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `auction_participant_id` | bigint | PK |
| `auction_room_id`, `user_id` | bigint | FK. **`(room, user)` UNIQUE** |
| `agreed_at` | datetime(6) | 약관 동의 시각 |
| `terms_version` | varchar(20) | 동의한 약관 버전 |

> UNIQUE 제약이 없으면 입장할 때마다 행이 쌓여 **참여자 수가 부풀고 참여 목록에 같은 방이 여러 번 나옵니다.** 그래서 참여자 기록을 넣은 PR에서 함께 잡았습니다 (이슈 #117 / PR #146).

### `bids`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `bid_id` | bigint | PK |
| `auction_item_id`, `bidder_user_id` | bigint | FK |
| `amount` | bigint | |
| `accepted_at` | datetime(6) | |
| `request_id` | — | 멱등 키 (V3에서 추가) |

**`(auction_item_id, amount)` UNIQUE**입니다. 같은 물품에 같은 금액이 두 번 들어갈 수 없어, Redis 판정과 별개로 DB에서도 한 번 더 막힙니다.

### `deal_candidates`

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| `deal_candidate_id` | bigint | PK |
| `auction_item_id`, `bidder_user_id` | bigint | FK |
| `candidate_rank` | int | 순위 (1이 최고가) |
| `bid_amount` | bigint | |
| `status` | enum(`WAITING`, `COMPLETED`, `FAILED`) | |
| `completed_at`, `failed_at` | datetime(6) | |

> 화면에 보이는 `IN_PROGRESS`는 **컬럼이 아니라 `(status, candidate_rank)`에서 계산**합니다 ([경매 상태와 전이 규칙](실시간-경매-상태와-전이-규칙)).

## 없는 테이블

기획 문서에는 있었지만 만들지 않은 것입니다.

| 테이블 | 왜 없나 |
| --- | --- |
| `outbox_events` | Outbox 패턴을 도입하지 않았습니다. Redis Stream의 최소 한 번 전달과 `request_id` 멱등 저장으로 대신합니다 |
| `user_sessions` | 세션은 Redis(Spring Session)에 있습니다 |
| `phone_verifications` | 인증 코드는 Redis에 TTL과 함께 둡니다 |
| `notifications` | 알림은 저장하지 않기로 했습니다 ([데일리 스크럼 — 2026.07.29](스크럼-2026-07-29)) |

---

[← 위키 홈으로](Home)
