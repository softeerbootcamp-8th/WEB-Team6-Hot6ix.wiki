## 개요

도메인이 다섯입니다. 담당자가 나뉘어 있어서 **경계에서 무엇을 주고받는지가 곧 협업 계약**이었습니다.

| 도메인 | 테이블 | 무엇을 정하나 |
| --- | --- | --- |
| 회원과 인증 | `users` | 로그인, 전화번호 인증, 탈퇴 |
| 판매자 | `seller_profiles`, `products` | 가게 정보와 미리 등록해 둔 상품 |
| 경매 운영 | `auction_rooms`, `auction_items`, `auction_participants` | 방과 물품의 상태, 시작과 마감 |
| 입찰 | `bids` | 입찰 판정과 현재가, 리더보드 |
| 낙찰과 거래 | `deal_candidates` | 마감 뒤 후보 생성과 차순위 이전 |

![ERD](https://github.com/user-attachments/assets/da9e92ab-a424-4625-ba80-852f8491a217)

[← 위키 홈으로](Home)
