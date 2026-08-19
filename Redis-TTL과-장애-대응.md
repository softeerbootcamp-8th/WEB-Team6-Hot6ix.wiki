# TTL 정책과 장애 대응

> Redis 가 캐시가 아니라 실시간 판정 기준 저장소라서, TTL 을 붙이는 기준이 보통의 캐시와 다릅니다. 입찰 판정에 쓰는 키에는 TTL 을 아예 안 붙였습니다.
>
> **Redis 를 30초 내려 보고 무엇이 멈추고 무엇이 남는지 실제로 쟀습니다. 예약은 사라지지 않았고, 복구되자 밀린 알림이 30.9초 지연으로 곧바로 나갔습니다.**

<br>

## maxmemory policy (`noeviction`)

Redis가 가득 차면 키를 지우지 않고 오류를 반환하도록 했습니다. ([데일리 스크럼 2026.08.13](스크럼-2026-08-13))

이유는 Redis가 캐시가 아니라 **실시간 판정 기준 저장소**이기 때문입니다. 캐시라면 오래된 키를 버려도 DB에서 다시 읽으면 그만이지만, 진행 중인 물품의 현재가가 오류 없이 사라지면 입찰 판정이 틀어집니다. **잘못된 값으로 판정하는 것보다 명시적으로 실패하는 편이 낫다**고 본 것입니다.

<br>

## 타임아웃

| 설정 | 값 | 왜 |
| --- | --- | --- |
| `spring.data.redis.timeout` | `5000ms` | 기본값(60s)이면 연결 하나가 응답 없이 멈춰도 명령마다 최대 60초 대기합니다 (이슈 #299) |
| `upbid.rate-limit.redis.command-timeout` | `200ms` | Rate Limiter는 훨씬 짧게 잡아 fail-open합니다 ([입찰 Rate Limiting](실시간-경매-입찰-Rate-Limiting)) |

<br>

## TLS

운영 Redis는 자체 호스팅 EC2이고 **자체 서명 인증서**를 씁니다. JVM 기본 트러스트스토어가 신뢰하지 않으므로 별도 번들을 등록했습니다.

```yaml
spring:
  data:
    redis:
      ssl:
        enabled: ${REDIS_SSL_ENABLED:false}
        bundle: redis
  ssl:
    bundle:
      pem:
        redis:
          truststore:
            certificate: classpath:redis-ca.crt
```

`redis-ca.crt`에 담긴 것은 **공개 인증서뿐**이고 개인키는 Redis 서버에만 있습니다. `ssl.enabled=false`인 local과 perf에서는 무시됩니다.

<br>

## Redis가 죽으면 무엇이 멈추나

`application.yaml` 주석이 짚어 둔 것입니다.

> 실제로 이 연결을 쓰는 것 — ShedLock 분산 락(#286)과 물품 마감 예약(#289). **마감 예약은 Redis에만 있어서, 이 연결이 죽으면 마감 시각이 지난 물품이 안 닫힌다.**

| 기능 | Redis가 죽으면 |
| --- | --- |
| 입찰 판정 | 멈춤 (판정이 Lua에 있음) |
| 마감 예약 | 멈춤. 복구되면 재동기화가 10초 안에 다시 채움 |
| 로그인 세션 | 멈춤 (Spring Session 저장소) |
| SSE 멀티 인스턴스 전파 | 멈춤 |
| Rate Limiting | **통과**(fail-open) |
| 결과 조회 | DB로 폴백 |

<br>

## 안전망

| 무엇 | 어디 |
| --- | --- |
| 마감·알림 예약 재동기화 (10초) | `AuctionRecoveryRunner` |
| 진행 중 물품 Seed 복구 (10초) | `AuctionRedisSeedRecoveryRunner` |
| 낙찰 권한 복구 (5분) | `DealAwardRecoveryRunner` |
| 입찰 Stream 격리 | `quarantine-bid-stream.lua`, `BidStreamQuarantineStore` |

자세한 내용은 [서버 재시작 복구](실시간-경매-서버-재시작-복구)에 있습니다.

<br>

## TTL 값

| 키 | TTL | 왜 그 값인가 |
| --- | --- | --- |
| 입찰 판정 키 (`auction:item:*`, `auction:room:*:participants`, `auction:bid:request:*`, `auction:bid:stream`) | **없음** | 만료되면 판정 기준이 오류 없이 사라집니다. 무엇이 진행 중인지는 DB가 정합니다 |
| 마감·알림 지연 큐 (`auction:close:due`, `auction:closing-soon:due`) | **없음** | 실행하면 멤버가 빠집니다 |
| SSE 순번과 이벤트 버퍼 (`upbid:sse:{room:id}:*`) | **2일** | 발행마다 갱신합니다. 방이 비정상 종료돼도 키가 남지 않게 하려는 것입니다 |
| 방 공개 조회 캐시 | **5분** (`CACHE_TTL`) | 지우는 지점을 빠뜨렸을 때의 안전망입니다 |
| 종료된 방 결과 캐시 | **60초** (`RESULT_CACHE_TTL`) | 종료된 방만 담으므로 짧게 둘 이유가 적지만, 이름과 이미지 수정이 소급 반영되는 경계를 짓습니다 |
| Rate Limit 버킷 | `capacity / refill_rate` 초 | 버킷이 다 찬 뒤에는 남길 이유가 없습니다 |

<br>

## Redis를 실제로 내려 보고 잰 것

알림 시각이 단절 구간에 들어가도록 맞춰 놓고 **Redis 컨테이너를 30초 동안 내렸습니다.**

| 무엇 | 결과 |
| --- | --- |
| 단절 중 조회 시도 | 인스턴스마다 약 360회 실패 (마감 100ms, 알림 500ms 주기) |
| 남은 로그 | **인스턴스당 2줄.** 실패할 때마다가 아니라 상태가 바뀔 때만 찍습니다 |
| 단절 중 실행 | 마감도 알림도 실행되지 않습니다. 대신 **예약이 사라지지도 않습니다** |
| 복구 뒤 | 복구 로그가 각각 한 번 뜨고, 시각이 지나가 버린 알림이 **30.9초 지연으로** 곧바로 나갔습니다 |
| 큐를 통째로 지웠을 때 | 재시작 **25초 뒤** 예약이 다시 차고, 그 예약으로 알림과 마감이 제 시각에 실행됐습니다 |

조회 캐시는 반대 방향으로 한 번 물렸습니다. Redis가 죽었을 때 조회가 건당 **5.0초**씩 걸렸습니다. Lettuce가 끊긴 동안 들어온 커맨드를 큐에 쌓고 `spring.data.redis.timeout`(5초)을 다 기다렸다가 실패하기 때문입니다. `disconnectedBehavior(REJECT_COMMANDS)`를 얹어 5.05초가 0.01초가 됐습니다. **이 설정은 앱 전체 Lettuce 설정이라 마감 예약과 ShedLock에도 같이 걸립니다.**

자세한 재현 기록은 [재시작 후 미마감](TS-재시작-후-미마감)과 [결과 조회 캐싱 전후](Performance-결과-조회-캐싱)에 있습니다.

---

[← 위키 홈으로](Home)
