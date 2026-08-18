# 인덱스 설계

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 지금 있는 인덱스

| 테이블 | 인덱스 | 어떤 조회 때문에 | 추가 시점 |
| --- | --- | --- | --- |
| `users` | `(provider, provider_id)` UNIQUE | OAuth 로그인 시 회원 식별 | V1 |
| `seller_profiles` | `user_id` UNIQUE | 회원당 프로필 하나 보장 | V1 |
| `auction_rooms` | `share_code` UNIQUE | 공개 URL 조회 | V1 |
| `auction_items` | `idx_auction_items_product_id` | 상품별 편성 이력 | V1 |
| `auction_participants` | `(auction_room_id, user_id)` UNIQUE | 중복 입장 방지, 약관 동의 확인 | V1 |
| `bids` | `(auction_item_id, amount)` UNIQUE | 같은 금액 중복 입찰 차단 | V1 |
| `bids` | `idx_bids_item_bidder_amount` | 리더보드와 내 순위 조회 | V1 |
| `deal_candidates` | `idx_dc_auction_status_rank` | 낙찰 후보를 순위대로 조회 (#313) | V2 |
| `auction_items` | `(status, end_at)` | 마감 예약 재동기화 (#335) | V4 |

## `auction_items(status, end_at)` — 왜 넣었나

마이그레이션 V4 주석 그대로입니다.

> `AuctionRecoveryRunner`가 10초마다(#327) 도는데 `status`에 인덱스가 없어서 테이블 전체를 스캔하고 있었다. **진행 중 물품은 항상 몇 건뿐인데 끝난 물품(SOLD, FAILED)은 지우지 않아 계속 쌓이므로, 몇 건 찾자고 읽는 행이 표와 함께 계속 늘어나는 구조**였다.
>
> `end_at`을 두 번째 열로 둔 것은 같은 조회의 `order by end_at`까지 받아내기 위해서다. 인덱스를 `status` 하나로만 만들면 진행 중 물품을 찾은 뒤 정렬을 따로 하게 된다.

### 측정

물품 100만 건, 입찰 부하 중, 10초마다 실행한 재동기화 조회 한 번의 실행 시간입니다. 같은 조건으로 두 쌍을 쟀습니다.

![마감 예약 재동기화 조회 실행 시간 — 인덱스 전후](assets/performance/마감예약-재동기화-인덱스-전후.png)

| | 최악 실행 시간 |
| --- | --- |
| 인덱스 없음 | **6,436 ms** |
| 인덱스 있음 | **31.1 ms** |

**200배 차이입니다.** 그리고 인덱스가 없을 때는 부하가 이어질수록 실행 시간이 계속 올라갔지만, 인덱스가 있으면 부하와 무관하게 1ms 근처에 머물렀습니다.

### 쓰기 비용은 어땠나

인덱스를 추가하면 INSERT·UPDATE가 느려지므로, 입찰 쪽 지표도 함께 봤습니다.

![인덱스 전후 입찰 처리량과 MySQL CPU](assets/performance/인덱스-전후-입찰지표-MySQL-CPU.png)

| 조건 | 입찰 처리량 | MySQL CPU |
| --- | --- | --- |
| 인덱스 없음 (1쌍) | 404.6 req/s | 95.8% |
| 인덱스 있음 (1쌍) | 336.3 req/s | 85.0% |
| 인덱스 있음 (2쌍) | 287.0 req/s | 78.3% |
| 인덱스 없음 (2쌍) | 347.3 req/s | 78.0% |

**입찰 지표는 인덱스 유무로 갈리지 않았습니다.** 인덱스 없음이 404.6과 347.3, 인덱스 있음이 336.3과 287.0으로 두 조건의 범위가 겹칩니다. 잰 순서(왼쪽부터)를 보면 뒤로 갈수록 낮아지는 경향이 있어, 인덱스보다 측정 순서에 따른 편차가 커 보입니다.

> 즉 **읽기는 200배 좋아지고 쓰기는 잴 수 있는 차이가 없었습니다.**

## 인덱스를 늘리지 않은 이유

`default_batch_fetch_size: 100`이 N+1을 덮고 있어서, 지금 조회가 실제로 몇 번 도는지 안 보이는 상태입니다. 인덱스를 추가하기 전에 실제 쿼리 수를 찍어 보는 것이 먼저라고 봤습니다.

## 남은 것

**FK 인덱스가 이미 포함하는 경우를 먼저 구분합니다.** MySQL이 외래키마다 인덱스를 자동으로 만들기 때문에, 아래 셋 중 둘은 단일 컬럼 조회라면 이미 인덱스를 탑니다.

| 조회 경로 | 지금 있는 것 | 아직 모르는 것 |
| --- | --- | --- |
| 경매방 물품 목록 | `auction_room_id` FK 인덱스 | `status`까지 묶은 복합 인덱스가 이득인지 |
| 참여 경매방 목록 | `user_id` FK 인덱스 | 정렬과 함께 쓸 때도 충분한지 |
| 낙찰 후보 순위 | `auction_item_id` FK 인덱스 + V2 `idx_dc_auction_status_rank` | V2 인덱스가 순위 조회를 다 받아내는지 |

> **TODO(담당자)**: 위 "아직 모르는 것"을 EXPLAIN으로 확인하고 결과를 적어 주세요.
>
> - `auction_items(auction_room_id, status)` — 경매방 물품 목록
> - `deal_candidates(auction_item_id, candidate_rank)` — V2 인덱스로 충분한지
> - `auction_participants(user_id)` — 참여 경매방 목록
>
> 그리고 N+1 실측(`default_batch_fetch_size`를 끄고 쿼리 수 세기)도 같이 하면 좋겠습니다.

---

[← 위키 홈으로](Home)
