# 5.5 마감 예약 지연 큐

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 무엇인가

"몇 시 몇 분에 이 물품을 마감해라"는 예약을 Redis ZSET에 담아 두고, 폴러가 만기된 것을 집어 가는 구조입니다. `global/redis/RedisDelayQueue.java` 하나가 마감과 마감 임박 알림 양쪽에 쓰입니다.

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

## visibility timeout 방식

집어 갈 때 지우지 않고 **`visibility`만큼 뒤로 미룹니다.**

```
claimDue(now, 50, 30s)
  → 만기된 예약 최대 50건을 돌려주고
  → 그 예약들의 score 를 now + 30s 로 밀어 둔다
  → 처리에 성공하면 cancelIfDeferred 로 지운다
  → 처리 중 서버가 죽으면 30초 뒤 다시 떠올라 다른 서버가 집는다
```

**처리 도중 서버가 죽어도 예약이 사라지지 않습니다.** 대신 `visibility`가 너무 짧으면 처리 중에 다시 떠올라 다른 서버가 같은 물품에 달라붙습니다. 그래서 마감 한 건의 실측(배포 389~492ms)보다 충분히 큰 **30초**로 잡았습니다.

마감 임박 알림은 **10초**입니다. 중복이 나가도 `notified_at`이 막아 주므로 길게 잡아 얻는 것이 없고, 죽은 서버가 쥔 알림만 늦어지기 때문입니다.

## 왜 Redis인가

예약이 JVM 메모리(`ConcurrentHashMap`)에 있던 구조에서는 둘 다 깨졌습니다.

1. **재시작하면 예약이 통째로 사라져 물품이 영원히 안 닫힌다**
2. **서버가 2대면 같은 물품을 중복 마감한다**

예약을 서버 밖으로 꺼내야 서버가 내려가도 물품이 마감됩니다. 그래도 Redis가 비는 경우가 남아서, DB를 보고 다시 채우는 재동기화를 안전망으로 뒀습니다 ([3.13 서버 재시작 복구](실시간-경매-서버-재시작-복구)).

## 지표

| 지표 | 무엇 |
| --- | --- |
| `upbid.auction.close.backlog` | 큐에 밀린 예약 수 |
| `upbid.auction.close.delay` | 예정 시각과 실제 실행 사이의 지연 |

## 남은 것

> **TODO(담당자)**: ZSET 키 이름과, 마감·알림 두 큐가 키를 어떻게 나눠 쓰는지 적어 주세요.

---

[← 위키 홈으로](Home)
