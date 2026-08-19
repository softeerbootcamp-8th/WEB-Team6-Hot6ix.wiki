# 인덱스 설계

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

![마감 예약 재동기화 조회 실행 시간 — 인덱스 전후](https://raw.githubusercontent.com/wiki/softeerbootcamp-8th/WEB-Team6-Hot6ix/assets/performance/%EB%A7%88%EA%B0%90%EC%98%88%EC%95%BD-%EC%9E%AC%EB%8F%99%EA%B8%B0%ED%99%94-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%A0%84%ED%9B%84.png)

| | 최악 실행 시간 |
| --- | --- |
| 인덱스 없음 | **6,436 ms** |
| 인덱스 있음 | **31.1 ms** |

200배 차이입니다. 그리고 인덱스가 없을 때는 부하가 이어질수록 실행 시간이 계속 올라갔지만, 인덱스가 있으면 부하와 무관하게 1ms 근처에 머물렀습니다.

### 쓰기 비용은 어땠나

인덱스를 추가하면 INSERT·UPDATE가 느려지므로, 입찰 쪽 지표도 함께 봤습니다.

![인덱스 전후 입찰 처리량과 MySQL CPU](https://raw.githubusercontent.com/wiki/softeerbootcamp-8th/WEB-Team6-Hot6ix/assets/performance/%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%A0%84%ED%9B%84-%EC%9E%85%EC%B0%B0%EC%A7%80%ED%91%9C-MySQL-CPU.png)

| 조건 | 입찰 처리량 | MySQL CPU |
| --- | --- | --- |
| 인덱스 없음 (1쌍) | 404.6 req/s | 95.8% |
| 인덱스 있음 (1쌍) | 336.3 req/s | 85.0% |
| 인덱스 있음 (2쌍) | 287.0 req/s | 78.3% |
| 인덱스 없음 (2쌍) | 347.3 req/s | 78.0% |

입찰 지표는 인덱스 유무로 갈리지 않았습니다. 인덱스 없음이 404.6과 347.3, 인덱스 있음이 336.3과 287.0으로 두 조건의 범위가 겹칩니다. 잰 순서(왼쪽부터)를 보면 뒤로 갈수록 낮아지는 경향이 있어, 인덱스보다 측정 순서에 따른 편차가 커 보입니다.

> 즉 **읽기는 200배 좋아지고 쓰기는 잴 수 있는 차이가 없었습니다.**

## `deal_candidates(auction_item_id, status, candidate_rank)` — 유지

이 인덱스(V2, `idx_dc_auction_status_rank`)가 순위 조회를 실제로 다 받아내는지는 한동안 확인되지 않은 채로 남아 있었습니다. 후보 5,000건을 직접 심어 EXPLAIN으로 검증했습니다.

### 구조적 이득

| | 실행계획 | 시간 |
| --- | --- | --- |
| 인덱스 없음 | `Table scan` → `Filter` → `Sort` | 2.33ms |
| 인덱스 있음 | `Index range scan` (Sort 단계 없음) | 0.43ms (−82%) |

`Sort` 단계가 통째로 없어지는 것은 우연이 아닙니다. 인덱스의 마지막 컬럼인 `candidate_rank`가 이미 정렬된 순서로 값을 내주기 때문이라, 몇 번을 측정해도 같은 구조가 나옵니다.

### 쓰기 비용 (`performance_schema` 30회 반복)

| | 인덱스 없음 | 인덱스 있음 |
| --- | --- | --- |
| `insertCandidatesFromBids` (60행 삽입) | 1.57ms | 2.28ms (+45%, 절대값 +0.71ms) |

### 유지를 고민한 이유

- **쓰기는 물품당 마감 시 단 한 번**입니다. `insertCandidatesFromBids`가 돈 뒤로는 이 인덱스에 다시 쓰지 않습니다.
- **읽기는 거래가 종료될 때까지 반복해서** 이 인덱스를 탑니다. `DealCandidateRepository`에서 같은 접두사(`auction_item_id, status`)를 공유하는 쿼리가 네 개(현재 낙찰자 조회, 거래 완료 여부, 앞 순번 대기 여부, 차순위 승계)입니다. 거절이나 승계가 일어날 때마다 반복해서 호출됩니다.
- **쓰기에서 발생하는 절대 비용이 미미합니다.** +0.71ms는 낙찰 트랜잭션 전체(61.4ms)의 약 1%입니다.

>물품 18개가 **동시에** 마감되는 극단 조건에서, MySQL이 이미 CPU 포화(86 ~ 90%) 상태일 때 이 쓰기 비용이 18배로 겹치며 지연을 키우는 것도 실측했습니다(인덱스 없으면 108.5ms, 있으면 337 ~ 517ms). 인덱스를 빼야 할 근거는 아니지만, 마감이 극단적으로 몰리는 운영 상황이라면 모니터링해볼 가치는 있습니다.

**결론: 인덱스를 유지** 구조적으로 입증된 이득(Sort 제거), 반복 측정된 비용(+1%), 그리고 비용은 한 번만 치르고 이득은 여러 번 보는 구조가 근거입니다.

## 인덱스를 늘리지 않은 이유

`default_batch_fetch_size: 100`이 N+1을 덮고 있어서, 지금 조회가 실제로 몇 번 도는지 안 보이는 상태입니다. 인덱스를 추가하기 전에 실제 쿼리 수를 찍어 보는 것이 먼저라고 봤습니다.

## 남은 것

FK 인덱스가 이미 포함하는 경우를 먼저 구분합니다. MySQL이 외래키마다 인덱스를 자동으로 만들기 때문에, 아래 셋 중 둘은 단일 컬럼 조회라면 이미 인덱스를 탑니다.

| 조회 경로 | 지금 있는 것 | 아직 모르는 것 |
| --- | --- | --- |
| 경매방 물품 목록 | `auction_room_id` FK 인덱스 | `status`까지 묶은 복합 인덱스가 이득인지 |
| 참여 경매방 목록 | `user_id` FK 인덱스 | 정렬과 함께 쓸 때도 충분한지 |

추가 확인 대상은 다음과 같습니다.

- `auction_items(auction_room_id, status)` — 경매방 물품 목록
- `auction_participants(user_id)` — 참여 경매방 목록

N+1 여부는 `default_batch_fetch_size`를 끈 상태의 쿼리 수도 함께 봐야 합니다.

---

[← 위키 홈으로](Home)
