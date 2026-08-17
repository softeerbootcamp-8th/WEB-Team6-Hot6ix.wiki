# Seed와 Cold Start 복구

> **담당**: 기승민
>
> Redis에는 입찰 판정 상태와 마감 예약이 들어 있습니다. 둘 다 **원본은 MySQL**이라, 비어 있으면 DB를 읽어 다시 채웁니다.

## 개요

Redis가 비어 있는 상황이 세 가지입니다. **앱이 새로 뜰 때**, **Redis가 재시작됐을 때**, 그리고 **물품 시작은 커밋됐는데 그 뒤 Redis 쓰기가 실패했을 때**입니다. 셋 다 같은 원칙으로 처리합니다.

> **예약과 판정 상태는 Redis에 두더라도, 무엇이 진행 중인지를 정하는 것은 DB입니다.** 그래서 큐를 통째로 지워도 되돌릴 수 있습니다.

복구 경로가 둘로 나뉘어 있습니다.

| 무엇 | 담당 | 기동 시 | 주기적으로 |
| --- | --- | --- | --- |
| 입찰 판정 상태(물품 Hash, 참여자 Set) | `AuctionRedisSeedRecoveryRunner` | `ApplicationReadyEvent`에 1회 | `@Scheduled` + ShedLock |
| 마감과 알림 예약(ZSET) | `AuctionRecoveryRunner` | `ApplicationReadyEvent`에 1회 | 10초 주기 + ShedLock |

## 구성

| 항목 | 값 / 위치 | 설명 |
| --- | --- | --- |
| Seed 실행 | `auction/store/AuctionRedisInitializer` | `IN_PROGRESS` 물품 하나를 MySQL 스냅샷으로 Redis에 올립니다 |
| Seed 스크립트 | `resources/lua/seed-auction.lua` | 참여자 Set과 물품 Hash를 **한 Lua 실행**으로 준비합니다 |
| 정상 경로 | `auction/store/AuctionRedisSeedListener` | 물품 시작이 **커밋된 뒤** Seed합니다 |
| 누락 복구 | `auction/store/AuctionRedisSeedRecoveryRunner` | 기동 시 1회 + 주기 실행 |
| 예약 복구 | `auction/scheduler/AuctionRecoveryRunner` | 기동 시 1회 + 10초 주기 |
| 분산 락 | ShedLock (`auction-redis-seed-recovery` 등) | 주기 실행만 걸립니다 |

## 동작

```
물품 시작 (MySQL 커밋)
   │
   ├─ 정상 경로 ─► AuctionRedisSeedListener ─► seed-auction.lua
   │                                              참여자 Set 먼저, 물품 Hash 마지막
   └─ 실패했다면
         └─ 기동 / 주기 복구 ─► IN_PROGRESS 물품 전부 다시 seed 시도
                                    Hash가 이미 있으면 아무것도 안 함(false)
```

**Lua가 참여자 Set을 먼저 쓰고 물품 Hash를 마지막에 공개합니다.** 실행 전체가 원자적이므로 다른 입찰 Lua는 **Hash가 없거나, Set까지 완성된 Hash만** 봅니다. 반쯤 준비된 상태를 볼 수 없습니다.

**Hash가 이미 있으면 Seed는 아무것도 하지 않고 `false`를 돌려줍니다.** Redis의 최신 입찰 상태를 과거 DB 스냅샷으로 되돌리면 안 되기 때문입니다. 이것이 이 페이지에서 가장 중요한 규칙입니다.

**예약 쪽은 반대입니다.** 마감 예약은 **덮어씁니다**. 예약 시각이 낡아 있는 경우를 고쳐야 하기 때문이고, 그렇게 정한 경위는 [자동 마감 멈춤](TS-자동-마감-멈춤)에 있습니다. 알림 예약은 앞으로 당겨질 일이 없어서 **없을 때만** 넣습니다.

## 주의할 점

**되는지 실제로 확인했습니다.** 물품 하나를 시작해 예약이 마감과 알림 각각 1건씩 들어간 것을 본 뒤, 큐 키 두 개만 지우고(FLUSHDB가 아닙니다) 두 인스턴스를 재시작했습니다.

```
지우기 전       auction:close:due 1   auction:closing-soon:due 1
DEL 직후        auction:close:due 0   auction:closing-soon:due 0
재시작 25초 뒤   auction:close:due 1   auction:closing-soon:due 1
```

그대로 두었더니 알림(11:59:54)과 마감(12:00:53)이 제 시각에 나갔습니다. **채워진 예약이 진짜 살아 있는 것인지까지 확인해야 복구를 확인한 것입니다.**

**Redis가 죽어 있는 동안에는 아무것도 실행되지 않지만 예약이 사라지지도 않습니다.** 30초를 내렸을 때 폴링이 인스턴스마다 360번 실패했는데 **로그는 인스턴스당 2줄**이었고(상태가 바뀔 때만 찍습니다), 복구되자 밀린 알림이 30.9초 지연으로 곧바로 나갔습니다.

**기동 복구에는 분산 락을 안 겁니다.** 서버마다 뜰 때 한 번씩만 돌고 멱등이라 겹쳐도 결과가 같습니다. **주기 실행에는 겁니다.** 결과는 같아도 진행 중 물품을 전부 읽는 쿼리가 서버 수만큼 도는 것을 막으려는 것입니다.

**`lockAtLeastFor`는 실행 주기보다 짧아야 합니다.** 주기와 같거나 길면 다음 tick이 제 락에 막혀 건너뛰고, 주기를 줄여도 그만큼 안 돕니다. 재동기화를 10초로 당기면서 같이 2초로 내렸습니다.

**복구 쿼리는 한동안 전체 스캔이었습니다.** `IN_PROGRESS` 물품을 status로 찾는데 인덱스가 없었고, 끝난 물품은 지우지 않으니 **몇 건 찾자고 읽는 행이 표와 함께 계속 늘어나는 구조**였습니다. V4에서 `auction_items(status, end_at)` 인덱스를 넣어 최악 6,436ms가 31.1ms가 됐습니다(#335). → [인덱스 설계](Database-인덱스-설계)

관련 문서: [마감 예약 지연 큐](Redis-마감-예약-지연-큐) · [MySQL 정합성](Redis-MySQL-정합성) · [TTL과 장애 대응](Redis-TTL과-장애-대응) · [서버 재시작 복구](실시간-경매-서버-재시작-복구)

---

[← 위키 홈으로](Home)
