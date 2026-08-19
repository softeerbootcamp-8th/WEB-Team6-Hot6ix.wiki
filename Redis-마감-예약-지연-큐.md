# 마감 예약 지연 큐

> 이 페이지는 Redis 지연 큐의 구현을 찾을 때 보는 참조 문서입니다. JVM 타이머에서 시작해 Redis ZSET을 고른 과정과 로컬 2인스턴스 검증은 [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)에 있습니다.

<br>

## 무엇인가

"몇 시 몇 분에 이 물품을 마감해라"는 예약을 Redis ZSET에 담아 두고, 폴러가 만기된 것을 집어 가는 구조입니다. `global/redis/RedisDelayQueue.java` 하나가 마감과 마감 임박 알림 양쪽에 쓰입니다.

<br>

## API

| 메서드 | 하는 일 |
| --- | --- |
| `schedule(id, runAt)` | 예약 등록 (있으면 시각 갱신) |
| `scheduleIfAbsent(id, runAt)` | 없을 때만 등록 |
| `cancel(id)` | 예약 취소 |
| `cancelIfDeferred(id, claimedAt, visibility)` | 집어 간 뒤 미뤄 둔 예약만 취소 |
| `claimDue(now, limit, visibility)` | 만기된 예약을 집고 `visibility`만큼 뒤로 미룸 |
| `backlogSize(now)` | 밀린 예약 수 |

`claimDue`와 `cancelIfDeferred`는 Lua 스크립트로 구현돼 있습니다 (`CLAIM_LUA`, `CANCEL_IF_DEFERRED_LUA`). 여러 인스턴스가 동시에 집어도 같은 예약이 두 번 나가지 않아야 하기 때문입니다.

<br>

## visibility timeout 방식

집어 갈 때 지우지 않고 **`visibility`만큼 뒤로 미룹니다.**

```
claimDue(now, 50, 30s)
  → 만기된 예약 최대 50건을 돌려주고
  → 그 예약들의 score 를 now + 30s 로 밀어 둔다
  → 처리에 성공하면 cancelIfDeferred 로 지운다
  → 처리 중 서버가 죽으면 30초 뒤 다시 떠올라 다른 서버가 집는다
```

처리 도중 서버가 죽어도 예약이 사라지지 않습니다. 대신 `visibility`가 너무 짧으면 처리 중에 다시 떠올라 다른 서버가 같은 물품에 달라붙습니다. 그래서 마감 한 건의 실측(배포 389~492ms)보다 충분히 큰 **30초**로 잡았습니다.

마감 임박 알림은 **10초**입니다. 중복이 나가도 `notified_at`이 막아 주므로 길게 잡아 얻는 것이 없고, 죽은 서버가 쥔 알림만 늦어지기 때문입니다.

<br>

## 왜 Redis인가

예약이 JVM 메모리(`ConcurrentHashMap`)에 있던 구조에서는 둘 다 깨졌습니다.

1. **재시작하면 예약이 모두 사라져 물품이 마감되지 않는다**
2. **서버가 2대면 같은 물품을 중복 마감한다**

예약을 서버 밖으로 꺼내야 서버가 내려가도 물품이 마감됩니다. 그래도 Redis가 비는 경우가 남아서, DB를 보고 다시 채우는 재동기화를 안전망으로 뒀습니다 ([서버 재시작 복구](실시간-경매-서버-재시작-복구)).

<br>

## 지표

| 지표 | 무엇 |
| --- | --- |
| `upbid.auction.close.backlog` | 큐에 밀린 예약 수 |
| `upbid.auction.close.delay` | 예정 시각과 실제 실행 사이의 지연 |

<br>

## 큐가 둘인 이유

키를 나눠 쓰고 이름은 `AuctionSchedulingConfig`에 상수로 있습니다.

| 큐 | 키 | score | 폴링 주기 | 가시성 유예 |
| --- | --- | --- | --- | --- |
| 마감 | `auction:close:due` | 마감 시각 (epoch millis) | `CLOSE_POLL_INTERVAL_MS` 기본 100ms | `CLOSE_VISIBILITY_TIMEOUT` 기본 30s |
| 마감 임박 알림 | `auction:closing-soon:due` | 알림 시각 | `CLOSING_SOON_POLL_INTERVAL_MS` 기본 500ms | `CLOSING_SOON_VISIBILITY_TIMEOUT` 기본 10s |

하나로 합치지 않은 이유는 주기와 유예가 다르기 때문입니다. 마감은 늦으면 사용자가 바로 보게 되므로 100ms로 촘촘히 돌고, 알림은 그보다 덜 급합니다. 그리고 **재동기화 때 다루는 방식도 다릅니다.** 마감 예약은 DB 값으로 덮어쓰고(`schedule`), 알림 예약은 없을 때만 넣습니다(`scheduleIfAbsent`). 알림 시각은 앞으로 당겨질 일이 없기 때문입니다. → [자동 마감 멈춤](TS-자동-마감-멈춤)

멤버는 물품 id이고 score가 실행 시각입니다. 집을 때는 score가 지난 멤버를 꺼내 가시성 유예만큼 뒤로 밀어 두고, 처리가 끝나면 지웁니다. 처리 중 서버가 죽으면 유예가 지나 다시 집힙니다.

`ZADD`에 `GT` 옵션을 쓰는 자리가 있습니다. 이미 있는 score보다 클 때만 갱신하는 것이라 **연장은 뒤로만 밀립니다.** 앞으로 당기는 것은 앞당기기 경로에서 따로 덮어씁니다.

---

[← 위키 홈으로](Home)
