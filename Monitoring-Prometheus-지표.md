# Prometheus 지표

> Actuator + `micrometer-registry-prometheus` 입니다. `/actuator/prometheus` 로 노출하고, 노출 범위는 `ACTUATOR_EXPOSURE` 로 조절합니다.
>
> **커스텀 지표 접두사를 전부 `upbid.` 로 맞춰서, yaml 한 줄로 히스토그램을 한꺼번에 켜고 이름만으로 우리 지표를 골라낼 수 있게 했습니다.**

<br>

## 스크랩 대상

Prometheus 가 긁어 가는 곳은 둘입니다. 앱의 `/actuator/prometheus` 와 Prometheus 자기 자신입니다.

![Prometheus 스크랩 대상 (로컬 측정 스택)](https://raw.githubusercontent.com/wiki/softeerbootcamp-8th/WEB-Team6-Hot6ix/assets/monitoring/prometheus-%EC%8A%A4%ED%81%AC%EB%9E%A9-%EB%8C%80%EC%83%81.png)

배포 측정에서는 대상 IP 를 `targets.yml` 로 빼서 커밋하지 않습니다. → [Grafana 대시보드](Monitoring-Grafana-대시보드)

<br>

## 커스텀 지표

접두사를 전부 **`upbid.`**로 맞췄습니다. yaml 한 줄(`percentiles-histogram: upbid: true`)로 히스토그램을 한꺼번에 켤 수 있게 하려는 것입니다.

`{__name__=~"upbid_.*"}` 하나로 우리가 만든 지표만 뽑을 수 있습니다. 버킷을 뺀 시계열이 84개입니다.

![upbid_ 로 시작하는 커스텀 지표 (버킷 제외 84개 시계열)](https://raw.githubusercontent.com/wiki/softeerbootcamp-8th/WEB-Team6-Hot6ix/assets/monitoring/prometheus-%EC%BB%A4%EC%8A%A4%ED%85%80%EC%A7%80%ED%91%9C-%EB%AA%A9%EB%A1%9D.png)

`run` 라벨에 실행 이름이 그대로 붙어 있는 것이 보입니다. 어느 실행에서 나온 값인지를 지표 쪽에서도 가릴 수 있게 `run.sh` 가 넣어 줍니다. → [부하 테스트 전략](Performance-부하-테스트-전략)

<br>

### 입찰

| 지표 | 무엇 |
| --- | --- |
| `upbid.bid.lock.wait` | 락 대기 시간 |
| `upbid.bid.lock.hold` | 락 유지 시간 |
| `upbid.bid.before.lock` | 락 잡기 전까지 걸린 시간 |
| `upbid.bid.commit` | 커밋 시간 |
| `upbid.bid.lua.decisions` | Lua 판정 건수 |
| `upbid.bid.lua.failures` | Lua 실패 건수 |

<br>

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

<br>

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

<br>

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

<br>

### 낙찰

| 지표 | 무엇 |
| --- | --- |
| `upbid.deal.award` | 낙찰 권한 배정 |
| `upbid.deal.candidate.insert` | 후보 생성 |

<br>

### 시스템

| 지표 | 무엇 |
| --- | --- |
| `ProcessSwapMetrics` (`global/metrics/`) | 프로세스 스왑 사용량 |

> 스왑 지표를 직접 만든 이유는 **Full GC 20.8초의 원인이 힙 일부가 스왑에 걸쳐 있던 것**이었기 때문입니다 ([Full GC가 앱을 20.8초 멈춘 문제](TS-Full-GC-멈춤)).

<br>

## 기본 제공 지표 중 자주 보는 것

| 지표 | 무엇을 판단하나 |
| --- | --- |
| `http_server_requests` (p50/p95/p99) | 응답 시간 |
| `hikaricp_connections_active` / `_pending` | 커넥션 풀 포화 |
| `tomcat_threads_busy` | 스레드 고갈 (max 200) |
| `jvm_memory_used` | 힙 사용량. 우상향하면 누수 의심 |
| `jvm_gc_pause` | GC 멈춤 |

톰캣 지표를 보려면 `server.tomcat.mbeanregistry.enabled: true`가 필요합니다.

<br>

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

<br>

## 태그

태그는 카디널리티가 낮은 것만 붙였습니다. `itemId`나 `roomId`, `userId`는 값마다 시계열이 새로 생겨서 붙이지 않았습니다.

| 지표 | 태그 | 값 |
| --- | --- | --- |
| SSE 전송·전달 계열 | `event` | `BID_PLACED`, `ITEM_ENDED` 같은 이벤트 이름과 `heartbeat`, 참여자 수 이벤트 |
| SSE 실패 계열 | `event`, `cause` | 실패 원인 클래스 이름 |
| 캐시 히트·미스 | `cache`, `result` | 캐시 이름과 `hit` / `miss` |
| 그 밖의 커스텀 지표 | **없음** | 이름으로만 구분합니다 |

`event` 태그가 있어서 **마감이 쏜 알림만 따로 볼 수 있습니다.** 부하 측정에서 마감 소요를 쪼갤 때 이 태그로 갈랐습니다.

<br>

## 임계값은 아직 안 정했습니다

"이 값을 넘으면 이상"이라는 기준을 팀에서 정한 적이 없습니다. 알림도 지표가 아니라 ERROR 로그를 기준으로 나갑니다([Slack 장애 알림](Monitoring-Slack-알림)).

대신 측정에서 판정에 쓰는 기준은 있습니다. 임계값을 정할 때 출발점으로 쓸 수 있습니다.

| 지표 | 지금까지 본 값 | 판정에 쓴 기준 |
| --- | --- | --- |
| 입찰 API p95 | 7 ms (Redis 전환 후) | 실시간 latency budget **1초** (8월 3일 멘토링) |
| 마감 실패 누적 | 어느 조건에서도 **0** | 0이 아니면 무조건 이상 |
| Stream 처리 실패·격리 | **0** | 같습니다 |
| Full GC 정지 | 최악 20.8초 | 1초를 넘으면 사용자가 체감합니다 |
| 스왑 사용량 | 190~404 MB | 늘어나면 GC 정지가 같이 길어집니다 |
| 커넥션 대기 개수 | `참여자 − 풀 크기` | 산수로 예측되는 값이라 벗어나면 지표를 의심합니다 |

`_max` 계열은 시간이 지나면 감쇠합니다. Micrometer 특성이라 `close_delay_max`가 p95보다 작게 찍히는 일이 있고, 버킷에서 뽑는 p95 쪽이 더 믿을 만합니다. → [Grafana 대시보드](Monitoring-Grafana-대시보드)

---

[← 위키 홈으로](Home)
