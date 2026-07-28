# DB 설계

ERD: https://www.erdcloud.com/d/4FRa83M5MbkZsMeYY ("UpBid_ERD")

현재 실제로 존재하는 테이블은 8개입니다. 노션 기획 문서에 등장했던 `outbox_events`,
`user_sessions`, `phone_verifications`는 아직 ERD에도 코드(Entity)에도 없습니다.
셋 다 "예정" 단계일 뿐 확정된 스키마가 아니라서, 구현되기 전까지는 이 문서에도
올리지 않습니다.

## 공통 설계 원칙

- PK는 모두 `BIGINT`.
- 시간 컬럼은 UTC 기준 `DATETIME(6)`.
- 금액 컬럼(`starting_price`, `bid_increment`, `current_price`, `amount`)은 `BIGINT`,
  원 단위 정수로 저장합니다.
- 대부분의 테이블에 soft delete(`deleted_at`)가 적용되어 있습니다. 다만 `auction_items`,
  `auction_participants`, `bids`, `deal_candidates`는 삭제되지 않는 이력성 데이터라
  `deleted_at`이 없습니다.
- `bids`는 `accepted_at`만 있고 `updated_at`이 없습니다. 입찰 기록은 생성 후 값이
  바뀌지 않는다는 설계 의도가 반영된 것으로 보입니다.

## 테이블

### users (사용자)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| email | VARCHAR(254) | |
| password | VARCHAR(255) | |
| nickname | VARCHAR(10) | |
| phone_number | VARCHAR(20) | |
| profile_image_url | TEXT | |
| created_at / updated_at / deleted_at | DATETIME(6) | soft delete |

### seller_profiles (판매자 프로필)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK → users, UNIQUE (1인 1프로필) |
| store_name | VARCHAR(30) | |
| store_image_url | TEXT | nullable — 온보딩 마찰을 줄이기 위해 필수에서 선택으로 변경 |
| sns_url | TEXT | nullable — 위와 동일한 이유로 선택 |
| store_phone_number | VARCHAR(30) | nullable |
| store_description | VARCHAR(100) | nullable |
| created_at / updated_at / deleted_at | DATETIME(6) | soft delete |

### products (상품)

판매자가 미리 등록해두는 상품 카탈로그입니다. 하나의 상품을 여러 경매방에 재사용할 수
있습니다 (`auction_items`가 상품과 경매방을 잇는 편성 테이블).

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| seller_profile_id | BIGINT | FK → seller_profiles |
| name | VARCHAR(30) | |
| description | VARCHAR(100) | nullable |
| image_url | TEXT | nullable |
| reference_url | TEXT | nullable |
| created_at / updated_at / deleted_at | DATETIME(6) | soft delete |

### auction_rooms (경매방)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| seller_profile_id | BIGINT | FK → seller_profiles |
| name | VARCHAR(100) | |
| cover_image_url | TEXT | nullable |
| description | TEXT | nullable |
| live_url | TEXT | nullable |
| share_code | VARCHAR(32) | 공유 링크/QR용 코드 |
| status | VARCHAR(20) | `BEFORE` / `OPEN` / `CLOSED` (기본값 `BEFORE`) |
| soft_close_trigger_seconds | INT | Soft Close 적용 기준 시간(초) |
| soft_close_extend_seconds | INT | Soft Close 연장 시간(초) |
| created_at / updated_at | DATETIME(6) | |
| closed_at | DATETIME(6) | nullable |

> `status` 기본값은 `BEFORE`이며, 코드(`AuctionRoomStatus`, 커밋 `b69f5b4`)와
> 일치합니다.

### auction_items (경매물품)

상품이 실제 경매방에 편성된 단위이며, 시작부터 마감까지의 상태 전이를 이 테이블이
가집니다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| auction_room_id | BIGINT | FK → auction_rooms |
| leader_user_id | BIGINT | FK → users, nullable — 현재 최고 입찰자 |
| product_id | BIGINT | FK → products |
| starting_price | BIGINT | 시작가 |
| bid_increment | BIGINT | 최소 입찰 단위 |
| current_price | BIGINT | nullable, 현재가 |
| status | VARCHAR(20) | `READY` / `IN_PROGRESS` / `SOLD` / `FAILED` (기본값 `READY`) |
| started_at | DATETIME(6) | nullable |
| original_end_at | DATETIME(6) | nullable, Soft Close 반영 전 최초 종료 예정 시각 |
| end_at | DATETIME(6) | nullable, Soft Close가 반영된 실제 종료 예정 시각 |
| total_extension_seconds | INT | 기본값 0, Soft Close 누적 연장 시간 |
| created_at / updated_at | DATETIME(6) | |

### auction_participants (입찰참여자)

경매방에 참여한 사용자를 나타내는 연결 테이블입니다.

| 컬럼 | 설명 |
| --- | --- |
| id | PK |
| auction_room_id | FK → auction_rooms |
| user_id | FK → users |

### bids (입찰)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| auction_item_id | BIGINT | FK → auction_items |
| bidder_user_id | BIGINT | FK → users |
| amount | BIGINT | 입찰 금액 |
| accepted_at | DATETIME(6) | 입찰 승인 시각 |

### deal_candidates (거래후보)

낙찰자 응답 지연·거래 실패 시 차순위 입찰자에게 기회를 넘기기 위한 테이블입니다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT | PK |
| auction_item_id | BIGINT | FK → auction_items |
| bidder_user_id | BIGINT | FK → users |
| status | VARCHAR(20) | `WAITING` / `COMPLETED` / `FAILED` (기본값 `WAITING`) |
| completed_at | DATETIME(6) | nullable |
| failed_at | DATETIME(6) | nullable |
| created_at / updated_at | DATETIME(6) | |

## 제약조건·인덱스 — 아직 없음

현재 Entity 코드에는 컬럼 매핑만 있고, 아래 제약조건·인덱스는 하나도 구현되어
있지 않다. 실시간 경매 서비스 특성상 컬럼 목록보다 이 부분이 더 중요한데, 아직
설계·논의가 필요한 상태다.

- `auction_rooms.share_code` UNIQUE — 공유 링크/QR로 방을 찾는 키이므로 필요해 보인다.
- `(auction_room_id, user_id)` — 참여자 중복 참여를 막으려면 복합 UNIQUE가 필요해 보인다.
- 입찰 조회용 인덱스 — 예: `(auction_item_id, accepted_at, id)`.
- 금액·시간 컬럼에 대한 CHECK 조건 (예: 입찰 금액이 현재가+최소단위 이상인지).
- 중복 입찰 요청 방지를 위한 멱등키 — 노션 API 명세 초안에 `Idempotency-Key` 헤더
  아이디어가 있다 ([API 명세](API-명세) 참고, 아직 구현 전).
- `deal_candidates`(차순위 후보)의 우선순위를 나타내는 컬럼 — 현재 스키마에는
  순번 개념이 없어, 여러 후보 중 다음 순서를 어떻게 판단할지 정해야 한다.
- 탈퇴(soft delete)된 사용자의 이메일·닉네임을 재사용 가능하게 할지 — [ADR](ADR)의
  미결 항목과 같은 문제로, UNIQUE 제약을 살아있는 행에만 걸지 결정이 필요하다.
- FK 삭제·변경 정책(ON DELETE/ON UPDATE) — 아직 명시되어 있지 않다.
- 동시 입찰 정합성 관련 락/버전 컬럼 — [ADR](ADR)에서 검토 중.

## 아직 없는 테이블 (기획 문서에만 존재)

- `outbox_events` — Transactional Outbox 이벤트 기록용. [ADR](ADR)의 Outbox 항목이
  확정되면 추가됩니다.
- `user_sessions` — 세션 저장소를 MySQL로 할지 Redis로 할지 미결이라 보류 중입니다.
- `phone_verifications` — 휴대폰 인증 코드 저장용.
