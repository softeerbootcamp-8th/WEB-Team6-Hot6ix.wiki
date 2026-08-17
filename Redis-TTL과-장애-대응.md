# TTL 정책과 장애 대응

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## maxmemory policy — `noeviction`

**Redis가 가득 차면 키를 지우지 않고 에러를 뱉게** 했습니다. ([데일리 스크럼 — 2026.08.13](스크럼-2026-08-13))

이유는 Redis가 캐시가 아니라 **실시간 상태 원장**이기 때문입니다. 캐시라면 오래된 키를 버려도 DB에서 다시 읽으면 그만이지만, 진행 중인 물품의 현재가가 조용히 사라지면 입찰 판정이 틀어집니다. **조용히 틀리는 것보다 시끄럽게 실패하는 편이 낫다**고 본 것입니다.

## 타임아웃

| 설정 | 값 | 왜 |
| --- | --- | --- |
| `spring.data.redis.timeout` | `5000ms` | 기본값(60s)이면 연결 하나가 응답 없이 멈춰도 커맨드마다 60초씩 물고 있습니다 (이슈 #299) |
| `upbid.rate-limit.redis.command-timeout` | `200ms` | Rate Limiter는 훨씬 짧게 잡아 fail-open합니다 ([입찰 Rate Limiting](실시간-경매-입찰-Rate-Limiting)) |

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

## 안전망

| 무엇 | 어디 |
| --- | --- |
| 마감·알림 예약 재동기화 (10초) | `AuctionRecoveryRunner` |
| 진행 중 물품 Seed 복구 (10초) | `AuctionRedisSeedRecoveryRunner` |
| 낙찰 권한 복구 (5분) | `DealAwardRecoveryRunner` |
| 입찰 Stream 격리 | `quarantine-bid-stream.lua`, `BidStreamQuarantineStore` |

자세한 내용은 [서버 재시작 복구](실시간-경매-서버-재시작-복구)에 있습니다.

## 남은 것

> **TODO(담당자)**: 각 키의 TTL 값을 표로 채워 주세요. 그리고 Redis를 실제로 내려 보고 복구까지 몇 초 걸리는지 재서 적으면 좋겠습니다.

---

[← 위키 홈으로](Home)
