# Redis Key 설계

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

## 키별 TTL

| 키 | 형태 | TTL | 누가 지우나 |
| --- | --- | --- | --- |
| `auction:item:{id}` | Hash | **없음** | 코드가 명시적으로 관리합니다 |
| `auction:room:{id}:participants` | Set | **없음** | 같습니다 |
| `auction:bid:request:{requestId}` | Hash | **없음** | 멱등 판정에 쓰는 값이라 남깁니다 |
| `auction:bid:stream` | Stream | **없음** | ACK와 격리로 관리합니다 |
| `auction:close:due` / `auction:closing-soon:due` | ZSET | **없음** | 실행하면 멤버가 빠집니다 |
| `upbid:sse:{room:id}:seq` / `:events` | String / ZSET | **2일** | 발행마다 갱신합니다. 방이 비정상 종료돼도 키가 남지 않게 하려는 것입니다 |
| `auction:room:public::{shareCode}` | String (Spring Cache) | **`CACHE_TTL` 기본 5분** | 바뀌는 지점마다 직접 지우고, TTL은 그것을 빠뜨렸을 때의 안전망입니다 |
| `upbid:auction:results:{shareCode}` | String | **`RESULT_CACHE_TTL` 기본 60초** | 종료된 방만 담습니다 |
| Rate Limit 버킷 | Hash | `capacity / refill_rate` 초 | `token_bucket.lua`가 매번 `EXPIRE`를 다시 걸어 줍니다 |

**입찰 판정에 쓰는 키에 TTL이 없는 것은 의도입니다.** 만료로 사라지면 판정 기준이 오류 없이 사라지는 것이라, 무엇이 진행 중인지는 DB가 정하고 필요하면 다시 채웁니다. → [Seed와 복구](Redis-Seed와-복구)

## 물품 Hash 필드

`seed-auction.lua`가 넣는 값입니다(`ARGV[1..12]`).

| 필드 | 무엇 |
| --- | --- |
| `roomId`, `sellerUserId` | 판매자 본인 입찰(7007)과 참여 확인에 씁니다 |
| `status` | `IN_PROGRESS`가 아니면 거절(7001) |
| `startingPrice`, `currentPrice`, `bidIncrement` | 최소 금액과 단위 판정(7004, 7005) |
| `endAt` | **epoch millis.** Lua에서 문자열 시각을 비교할 수 없고, `LocalDateTime`에는 오프셋이 없어 그대로 넣으면 어느 시간대인지 알 수 없습니다 |
| `softCloseTriggerSeconds`, `softCloseExtendSeconds` | 연장 판정. 값이 없으면 연장하지 않습니다 |
| `totalExtensionSeconds`, `maxTotalExtensionSeconds` | 누적 연장과 상한 |
| `leaderUserId` | 현재 최고 입찰자. 없을 수 있어 있을 때만 `HSET`합니다 |

**참여자 Set을 먼저 쓰고 물품 Hash를 마지막에 공개합니다.** 실행 전체가 원자적이라 다른 입찰 스크립트는 Hash가 없거나 Set까지 완성된 Hash만 봅니다.

---

[← 위키 홈으로](Home)
