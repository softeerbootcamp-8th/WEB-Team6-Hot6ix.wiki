# 측정 지표와 수집 방법

> [회의](스크럼-2026-08-07)에서 정한 공통 규약입니다. **이걸 안 맞추면 다섯 명의 표를 겹칠 수 없습니다.**

<br>

## 무엇을 보나

### 클라이언트 (k6)

| 지표 | 왜 중요한가 |
| --- | --- |
| 처리량 (TPS/RPS) | 부하를 올려도 안 오르면 한계 도달 |
| 응답 시간 | **평균이 아니라 p95, p99를 봅니다** |
| 에러율 | 올라가기 시작하는 지점이 무너지는 지점 |
| 동시 연결 수 | SSE 특화. 몇 개까지 유지되나 |

> **평균 100ms여도 p99가 5초면 100명 중 1명은 5초를 기다린 것입니다.**

<br>

### 시스템

| 지표 | 확인 방법 | 무너질 때 신호 |
| --- | --- | --- |
| CPU 사용률 | htop, Actuator | 100%면 CPU 병목 |
| CPU 크레딧 (t4g 특화) | AWS 콘솔 `CPUCreditBalance` | 바닥나면 성능 강제 하락 |
| 메모리 | `free -h`, `jvm_memory_used` | 꽉 차면 GC 폭주 또는 OOM |
| **스왑** | `ProcessSwapMetrics` | 힙이 스왑에 걸치면 Full GC가 디스크를 읽습니다 |

<br>

### 애플리케이션

| 지표 | 확인 방법 | 무너질 때 신호 |
| --- | --- | --- |
| 톰캣 스레드 | `tomcat_threads_busy` | max(200)에 닿으면 새 요청 거부 |
| JVM 힙 | `jvm_memory_used` | 우상향하면 누수 의심 |
| GC 빈도·시간 | GC 로그 | 자주·오래 돌면 응답 지연 원인 |
| 활성 스레드 | Actuator threaddump | 스레드가 어디서 막혔는지 |

<br>

### 데이터베이스

| 지표 | 확인 방법 | 무너질 때 신호 |
| --- | --- | --- |
| 커넥션 풀 | `hikaricp_connections_active` / `_pending` | 풀 크기만큼 다 쓰면 대기 |
| 슬로우 쿼리 | slow query log | 인덱스 문제 |
| DB CPU·메모리 | RDS 콘솔 | DB 자체가 병목인지 |

<br>

## 커스텀 지표

접두사를 `upbid.`로 통일했습니다. 전체 목록은 [Prometheus 지표](Monitoring-Prometheus-지표)에 있습니다. 측정에서 특히 자주 보는 것은 이 여섯입니다.

| 무엇 | Micrometer | Prometheus |
| --- | --- | --- |
| 락 대기 | `upbid.bid.lock.wait` | `upbid_bid_lock_wait_seconds_bucket` |
| SSE 접속 수 | `upbid.sse.connections` | `upbid_sse_connections` |
| SSE 방 수 | `upbid.sse.rooms` | `upbid_sse_rooms` |
| heartbeat 한 바퀴 | `upbid.sse.heartbeat` | `upbid_sse_heartbeat_seconds_bucket` |
| 브로드캐스트 | `upbid.sse.broadcast` | `upbid_sse_broadcast_seconds_bucket` |
| 마감 지연 | `upbid.auction.close.delay` | `upbid_auction_close_delay_seconds_bucket` |

<br>

## 값을 뽑는 규칙

여기가 제일 자주 어긋납니다. 3분짜리 한 줄에서 어느 값을 쓸지 정해두지 않으면 누구는 최대치를, 누구는 평균을 적어 표가 무의미해집니다.

| 종류 | 집계 |
| --- | --- |
| 처리량, SSE 접속 수 | 구간 평균 |
| p95 계열 (응답, 락 대기, heartbeat, 마감 지연) | **구간 전체를 하나의 `histogram_quantile`로** |
| 스레드, 커넥션 active/pending, 힙, k6 CPU | max |
| GC pause | `rate(..._sum[30s])` |

> ⚠️ **p95 점들을 평균 내면 안 됩니다.** Grafana에 5초 간격 p95가 찍히는데 그걸 평균 내는 건 수학적으로 틀립니다. 구간 전체에 한 번 계산합니다.

<br>

## 단위와 구간

| 항목 | 규칙 |
| --- | --- |
| 시간 | ms 정수 |
| 메모리 | MB 정수 |
| 처리량 | req/s 소수 1자리 |
| CPU | % 정수 |
| 구간 | k6 시작 +30초부터 종료까지 (`run.sh`가 자동 계산) |

<br>

## `index.csv` 헤더

컬럼 순서까지 고정합니다.

```
run_id,who,commit,scenario,vus,pool,items,sse,rps,p95_ms,
tomcat_busy_max,hikari_active_max,hikari_pending_max,heap_mb_max,
lock_wait_p95_ms,close_delay_p95_ms,k6_cpu_max,
accepted,rejected_4xx,failed_5xx,bottleneck,note
```

<br>

## 측정 대상에 측정 자체가 섞이지 않게

- **perf 프로필은 로그 레벨이 `warn`입니다.** `DomainEventSseListener`가 입찰 1건마다 한 줄을 응답 경로 안에서 씁니다
- **부하 발생기 한계를 먼저 확인합니다** (시나리오 0)
- **Docker Desktop 코어를 6개 이상**으로 둡니다. 4코어면 부하 발생기가 서버보다 먼저 막힙니다

<br>

## 정리

| | |
| --- | --- |
| 왜 규약이 필요한가 | 3분짜리 한 줄에서 어느 값을 쓸지 정해두지 않으면, 누구는 최대치를 누구는 평균을 적어서 다섯 명의 표를 겹칠 수 없습니다 |
| 응답 시간 | 평균이 아니라 p95 와 p99 를 봅니다. 평균 100ms 여도 p99 가 5초면 100명 중 1명은 5초를 기다린 것입니다 |
| 제일 자주 틀리는 것 | Grafana 에 5초 간격으로 찍힌 p95 를 평균 내면 안 됩니다. 구간 전체에 `histogram_quantile` 을 한 번 계산합니다 |
| 고정한 것 | 집계 방법, 단위, 구간, `index.csv` 컬럼 순서까지 고정했습니다 |

---

[← 위키 홈으로](Home)
