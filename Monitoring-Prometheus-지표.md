# Prometheus 지표

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


Actuator + `micrometer-registry-prometheus`입니다. `/actuator/prometheus`로 노출하고, 노출 범위는 `ACTUATOR_EXPOSURE`로 조절합니다.

## 커스텀 지표

접두사를 전부 **`upbid.`**로 맞췄습니다. yaml 한 줄(`percentiles-histogram: upbid: true`)로 히스토그램을 한꺼번에 켤 수 있게 하려는 것입니다.

### 입찰

| 지표 | 무엇 |
| --- | --- |
| `upbid.bid.lock.wait` | 락 대기 시간 |
| `upbid.bid.lock.hold` | 락 유지 시간 |
| `upbid.bid.before.lock` | 락 잡기 전까지 걸린 시간 |
| `upbid.bid.commit` | 커밋 시간 |
| `upbid.bid.lua.decisions` | Lua 판정 건수 |
| `upbid.bid.lua.failures` | Lua 실패 건수 |

### 입찰 영속화 (Redis Stream)

| 지표 | 무엇 |
| --- | --- |
| `upbid.bid.stream.pending` | 아직 ACK 되지 않은 레코드 수 |
| `upbid.bid.stream.oldest.pending.age` | 가장 오래된 pending의 나이 |
| `upbid.bid.stream.lag` | 소비 지연 |
| `upbid.bid.stream.processed` | 처리 건수 |
| `upbid.bid.stream.persist` | DB 저장 소요 |
| `upbid.bid.stream.retries` | 재시도 |
| `upbid.bid.stream.halted` | 중단 상태 |
| `upbid.bid.stream.quarantined` | 격리된 레코드 수 |
| `upbid.bid.stream.ack.failures` | ACK 실패 |
| `upbid.bid.stream.quarantine.write.failures` | 격리 기록 실패 |

> **이 묶음이 "Redis에는 들어갔는데 MySQL에 안 들어간 입찰"을 잡아냅니다.** `pending`과 `oldest.pending.age`가 올라가면 영속화가 밀리고 있다는 뜻입니다.

### 마감

| 지표 | 무엇 |
| --- | --- |
| `upbid.auction.close.delay` | 예정 시각과 실제 실행 사이의 지연 |
| `upbid.auction.close.duration` | 마감 한 건 소요 |
| `upbid.auction.close.backlog` | 큐에 밀린 예약 수 |
| `upbid.auction.close.failures` | 실패 건수 |
| `upbid.auction.close.lock.wait` / `.hold` | 락 대기·유지 |
| `upbid.auction.redis.seed.failures` | Seed 실패 |
| `upbid.auction.result.cache` | 결과 조회 캐시 히트·미스 |

### SSE

| 지표 | 무엇 |
| --- | --- |
| `upbid.sse.connections` | 현재 접속 수 |
| `upbid.sse.connections.opened` / `.closed` | 연결·해제 누적 |
| `upbid.sse.rooms` | 구독 중인 방 수 |
| `upbid.sse.heartbeat` | heartbeat 한 바퀴 소요 |
| `upbid.sse.broadcast` | 브로드캐스트 소요 |
| `upbid.sse.fanout` | 팬아웃 |
| `upbid.sse.send` / `.attempts` / `.successes` / `.failures` | 전송 |
| `upbid.sse.queue.depth` | emitter별 큐 깊이 |
| `upbid.sse.queue.wait` | 큐 대기 시간 |
| `upbid.sse.queue.saturated` | 큐 포화 (drop) |
| `upbid.sse.in.flight` | 전송 중 |
| `upbid.sse.events.published` | 발행 건수 |
| `upbid.sse.publish.failures` | 발행 실패 |
| `upbid.sse.rejected` | 거절된 구독 |

### 낙찰

| 지표 | 무엇 |
| --- | --- |
| `upbid.deal.award` | 낙찰 권한 배정 |
| `upbid.deal.candidate.insert` | 후보 생성 |

### 시스템

| 지표 | 무엇 |
| --- | --- |
| `ProcessSwapMetrics` (`global/metrics/`) | 프로세스 스왑 사용량 |

> 스왑 지표를 직접 만든 이유는 **Full GC 20.8초의 원인이 힙 일부가 스왑에 걸쳐 있던 것**이었기 때문입니다 ([Full GC가 앱을 20.8초 멈춘 문제](TS-Full-GC-멈춤)).

## 기본 제공 지표 중 자주 보는 것

| 지표 | 무엇을 판단하나 |
| --- | --- |
| `http_server_requests` (p50/p95/p99) | 응답 시간 |
| `hikaricp_connections_active` / `_pending` | 커넥션 풀 포화 |
| `tomcat_threads_busy` | 스레드 고갈 (max 200) |
| `jvm_memory_used` | 힙 사용량. 우상향하면 누수 의심 |
| `jvm_gc_pause` | GC 멈춤 |

톰캣 지표를 보려면 `server.tomcat.mbeanregistry.enabled: true`가 필요합니다.

## 히스토그램 설정

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
        upbid: true
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99
```

> **p95를 그래프 점들의 평균으로 내면 안 됩니다.** 구간 전체에 `histogram_quantile`을 한 번 계산해야 합니다. 자세한 규칙은 [측정 지표와 수집 방법](Performance-측정-지표)에 있습니다.

## 남은 것

> **TODO(담당자)**: 각 지표에 붙은 태그(label)와, 어느 값이 넘으면 이상으로 보는지 임계값을 적어 주세요.

---

[← 위키 홈으로](Home)
