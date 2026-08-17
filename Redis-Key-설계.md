# 5.2 Redis Key 설계

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 키 목록

키 이름은 코드에서 한곳에 모아 만듭니다. `AuctionRedisKeys`와 `SseRedisKeys`입니다.

### 경매·입찰 — `domain/auction/store/AuctionRedisKeys.java`

| 키 | 자료구조 | 용도 |
| --- | --- | --- |
| `auction:item:{itemId}` | Hash | 물품의 실시간 상태 (현재가, 최고 입찰자, `endAt`, `status`) |
| `auction:room:{roomId}:participants` | Set | 약관에 동의한 참여자 userId |
| `auction:bid:request:{requestId}` | Hash | 멱등 키별 입찰 승인 결과 캐시 |
| `auction:bid:stream` | Stream | MySQL 영속화 대기열 |

### SSE — `domain/sse/event/SseRedisKeys.java`

| 키 | 자료구조 | 용도 |
| --- | --- | --- |
| `upbid:sse:{room:<id>}:seq` | String (INCR) | 방별 순차 이벤트 ID 카운터 |
| `upbid:sse:{room:<id>}:events` | ZSET (score = 이벤트 ID) | 재연결 replay용 이벤트 버퍼 |

## 해시 태그를 쓴 이유

SSE 키에 `{room:<id>}` 형태로 **해시 태그**가 걸려 있습니다. 코드 주석 그대로입니다.

> 발행 스크립트가 두 키를 함께 만지기 때문이다. **Redis Cluster는 스크립트가 건드리는 키가 모두 같은 슬롯에 있어야 한다.**

지금은 단일 노드지만 Cluster로 갈 때 깨지지 않게 미리 맞춰 둔 것입니다.

## 네임스페이스

| 접두사 | 소유 |
| --- | --- |
| `auction:` | 경매·입찰 도메인 |
| `upbid:sse:` | 실시간 통신 |
| (Spring Session 기본) | 로그인 세션 |
| (ShedLock 기본) | 분산 락 |

## 스크립트가 만지는 키

| 스크립트 | 만지는 키 |
| --- | --- |
| `bid.lua` | `auction:item:*`, `auction:bid:request:*`, `auction:bid:stream` |
| `close-auction.lua` | `auction:item:*`, Stream |
| `seed-auction.lua` | `auction:item:*`, `auction:room:*:participants` |
| `sse-publish.lua` | `upbid:sse:{room}:seq`, `upbid:sse:{room}:events` |
| `token_bucket.lua` | 버킷 키 |
| `quarantine-bid-stream.lua` | 격리 Stream, 인덱스 Hash |

## 남은 것

> **TODO(담당자)**: 각 키의 TTL과, 물품 Hash의 필드 목록(어떤 필드가 들어 있는지)을 표로 채워 주세요. `seed-auction.lua`의 `ARGV[1..12]`가 그 필드입니다.

---

[← 위키 홈으로](Home)
