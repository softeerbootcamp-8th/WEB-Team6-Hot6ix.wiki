# 주요 데이터 흐름

> **담당**: 기승민
>
> 입찰 한 건과 마감 한 건이 Redis, MySQL, SSE를 어떻게 지나가는지 적습니다. **판정은 Redis, 확정 저장은 MySQL, 화면 반영은 저장 뒤**가 이 구조의 한 줄 요약입니다.

## 개요

입찰은 원래 물품 행에 비관적 락을 잡고 한 트랜잭션 안에서 판정과 저장을 같이 했는데, 물품 하나에 몰릴 때 그 락이 한계였습니다([물품 행 락 병목](Performance-물품-행-락-병목)). 지금은 **판정을 Redis Lua로 옮기고 저장을 Stream Consumer로 미룹니다.**

가장 중요한 규칙은 **"실시간 성공 상태를 서버 커밋 전에 확정하지 않는다"**입니다. 입찰 API는 Redis 판정 결과로 즉시 응답하지만, **다른 사람 화면에 나가는 SSE 이벤트는 MySQL 저장이 끝난 뒤에 발행**됩니다.

## 구성

| 항목 | 값 / 위치 | 설명 |
| --- | --- | --- |
| 입찰 판정 | `resources/lua/bid.lua` | 상태와 판매자, 참여 여부, 마감, 금액 검증과 Soft Close 연장, Stream 기록을 한 번에 |
| 요청 진입 | `bid/service/BidService.place` | Lua를 부르고 결과를 그대로 응답으로 바꿉니다 |
| 영속화 | `bid/stream/BidStreamConsumer` → `BidStreamPersistenceService` | Stream을 읽어 MySQL에 쓰고 **도메인 이벤트를 발행합니다** |
| 마감 판정 | `resources/lua/close-auction.lua` | 마감 시각을 다시 보고 `ITEM_CLOSING`을 **같은 Stream**에 넣습니다 |
| 마감 예약 | Redis ZSET + `AuctionClosePoller` | 제 시각이 된 물품을 집습니다 |
| 실시간 전파 | 도메인 이벤트 → Redis Pub/Sub → 각 인스턴스 SSE | [멀티 인스턴스 전파](실시간-통신-멀티-인스턴스-전파) |

## 동작

**입찰 한 건**

```
① 브라우저 ─POST /bids (Idempotency-Key)─► 앱
② 앱 ─► Redis: bid.lua
        · 상태와 판매자, 참여, 마감, 금액 검증        (arrivedAt 기준)
        · Soft Close 연장 판정                  (Redis TIME 기준)
        · HSET 현재가와 리더, 마감 시각
        · XADD BID_ACCEPTED                     ← 여기까지 원자적
③ 앱 ─► 브라우저: 201 (내 입찰이 성공했다)
④ BidStreamConsumer ─► MySQL INSERT ─► XACK
⑤ BidStreamPersistenceService ─► BidPlaced / SoftCloseExtended 발행
⑥ 도메인 이벤트 ─► Redis Pub/Sub ─► 각 인스턴스 SSE ─► 방에 있는 모든 브라우저
```

②에서 **두 시각을 쓰는 이유**는 [Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장)에 있습니다. 요청이 도착한 시각으로 "받을지"를, 판정하는 시각으로 "연장할지"를 정합니다.

**마감 한 건**

```
① AuctionClosePoller ─► Redis ZSET에서 시각이 지난 물품을 집음
② close-auction.lua ─► 마감 시각을 다시 확인하고 XADD ITEM_CLOSING
③ BidStreamConsumer ─► MySQL: 물품 상태 확정, 낙찰 후보 생성
④ ItemEnded / ItemPassed 발행 ─► SSE
```

**마감이 입찰과 같은 Stream을 탑니다.** 그래서 마감 순간에 아직 DB에 안 들어간 입찰이 낙찰 후보에서 빠지는 일이 **구조적으로 막혀 있습니다.** 순서로 정합성을 지키는 설계입니다.

## 주의할 점

**응답이 성공이어도 아직 DB에는 없습니다.** 입찰 API 응답과 MySQL 저장 사이에 지연이 있습니다. 화면이 "내 입찰이 최고가"를 판단할 때는 **Redis가 돌려준 값**을 쓰고, 남의 화면은 SSE로 받습니다. **결과 조회처럼 DB를 읽는 경로는 그 지연만큼 늦게 반영됩니다.**

**같은 Stream이 정합성을 지키는 대신 컨슈머가 직렬입니다.** 마감 한 건이 낙찰 후보 생성까지 하느라 무거워서, 그동안 뒤에 줄 선 입찰 영속화가 전부 멈춰 섭니다. 실측 처리율이 **초당 2.5건**입니다. → [Redis 전환 후 재측정](Performance-Redis-전환-후-재측정)

**적체는 `XPENDING`으로 안 보입니다.** 그 값은 집었는데 ACK 안 한 건수만 세는데 컨슈머가 한 건씩 처리해서 언제나 0이나 1입니다. **아직 안 집은 적체는 `lag`를 봐야 합니다.**

**`Idempotency-Key`는 공용 계약입니다.** 입찰 POST에 필수이고, 없으면 400으로 거절됩니다. 입찰을 보내는 도구를 새로 만들면 이 헤더가 필요합니다. → [측정 멱등키 누락](TS-측정-멱등키-누락)

**Redis 데이터가 비어도 DB를 기준으로 복구합니다.** 진행 중 물품 Seed와 마감 예약을 기동 시와 주기적으로 다시 채웁니다. 단 **Seed는 이미 있는 Hash를 덮지 않고**(최신 상태를 과거로 되돌리지 않기 위해), **마감 예약은 덮습니다**(낡은 시각을 고쳐야 하므로). → [Seed와 복구](Redis-Seed와-복구) · [Redis ↔ MySQL 정합성](Redis-MySQL-정합성)

---

[← 위키 홈으로](Home)
