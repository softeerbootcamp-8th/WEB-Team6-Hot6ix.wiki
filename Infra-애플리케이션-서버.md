# 애플리케이션 서버 — Docker, Nginx

앱 EC2(`t4g.micro`, ARM Graviton2, 1GiB RAM) 한 대에 컨테이너 하나가 뜨고, 그 앞에
배스천의 Nginx가 있습니다. 둘 다 처음 그대로가 아니라 **부하가 걸리고 나서 고친 값**이
대부분입니다.

## 컨테이너 — Docker

| 항목 | 값 | 파일 |
| --- | --- | --- |
| 베이스 이미지 | `eclipse-temurin:21-jre` | `Dockerfile` |
| 실행 커맨드 | `java -XX:MaxRAMPercentage=70.0 -jar app.jar` | `Dockerfile` |
| 컨테이너 메모리 제한 | `mem_limit: 700m` | `deploy/docker-compose.yml` |
| 헬스체크 | `curl -sf http://localhost:8080/actuator/health`, 30초 간격, 3회 재시도 | `deploy/docker-compose.yml` |
| 로그 로테이션 | `json-file`, `max-size 50m` × `max-file 3` (최대 150MB) | `deploy/docker-compose.yml` |

**`-Xmx`를 고정하지 않고 `MaxRAMPercentage=70.0`을 씁니다.** JVM이 cgroup의 `mem_limit`을
보고 힙을 700MB의 70% ≈ 490MB로 잡습니다. 나머지(메타스페이스, 스레드 스택, 논힙)가
1GiB짜리 인스턴스에서 210MB 안에 들어가야 합니다. 여유가 넓지 않다는 뜻이라, GC와 OOM
쪽 이슈([Full GC가 앱을 20.8초 멈춘 문제](TS-Full-GC-멈춤), [운영 서버 OOM과 디스크 부족](TS-운영-서버-OOM))는
먼저 이 숫자를 확인합니다.

**헬스체크는 이슈 #299 이후에 생겼습니다.** `/actuator/health`가 `DOWN`인 채로 계속
떠 있어도 감지할 방법이 없었습니다. `docker`가 자동으로 재시작해주지는 않지만, 최소한
`docker ps`와 모니터링에서 상태가 보입니다.

**로그 로테이션은 부하 측정을 겪은 뒤 넣었습니다.** 기본 `json-file`은 로테이션이 없어서
무한히 쌓입니다. 앱이 로그를 거의 안 남길 때는(22시간에 32KB) 문제가 안 됐는데, 요청마다
한 줄을 남기는 접근 로그가 붙으면서 전제가 깨졌습니다. 앱 EC2 디스크 여유가 11GB라
넉넉해 보이지만, 여기서 디스크를 채우면 로그만 못 남기는 게 아니라 **앱이 통째로 멈춥니다.**

## Nginx — SSE 때문에 손댄 부분

**설정 파일은 저장소(`backend/deploy/nginx/`)에 있지만 서버에 자동으로 반영되지 않습니다.**
CD가 배포하는 건 앱 컨테이너뿐입니다. 서버를 손으로 고쳤으면 저장소 파일도 같이 고쳐야
다음 사람이 현재 설정을 읽을 수 있고, Certbot이 `sites-available/upbid`를 다시 쓰기도
하므로 고치기 전에 서버에서 `sudo nginx -T`로 실제 값을 먼저 확인합니다.

| 항목 | 값 | 왜 |
| --- | --- | --- |
| `worker_processes` | `auto` (앱 EC2 2 vCPU라 실질 2) | — |
| `worker_connections` | `4096` | 2026-08-11에 손으로 넣음 |
| `upstream keepalive` | `128`, `keepalive_timeout 15s` | 2026-08-11에 손으로 넣음 |
| `keepalive_timeout` 15초 | 톰캣 기본 keep-alive(20초)보다 짧게 | 15초 초과 시 톰캣이 먼저 닫은 커넥션에 요청을 보내 간헐적 502 |
| SSE 구독 경로만 `proxy_read_timeout`/`proxy_send_timeout` | `3600s` (기본 60s) | 앱의 `upbid.sse.emitter-timeout-ms`(기본 1시간)와 맞춤 |
| `/actuator` | `deny all` | `AuthInterceptor`가 `/api/v1` 아래만 봐서 인증이 없음 |

**keepalive 128 이전에는 요청마다 앱으로 TCP를 새로 열었습니다.** 끊은 포트가 60초
잠기므로, 포트 범위(약 28,000개) ÷ 60 = 초당 약 470건에서 포트가 말랐습니다. 로컬에서
앱만 재면 2,900 req/s가 나오는데 앞단이 6분의 1로 막고 있었던 것입니다. 같은 날
`proxy_http_version 1.1`과 클라이언트 HTTP/2도 함께 켰습니다.

**SSE 경로에만 타임아웃을 늘린 이유는 대조 실험 때문입니다.** heartbeat 주기
(`SSE_HEARTBEAT_MS`, 기본 30초)를 60초 넘게 늘리는 실험을 하려면, 기본값 60초인
`proxy_read_timeout`에 서버가 아니라 nginx가 먼저 끊깁니다. 나머지 경로는 기본값 그대로
둡니다 — 다 늘리면 앱이 멈춘 요청까지 오래 붙듭니다.

**SSE 응답 버퍼링은 nginx가 아니라 앱이 끕니다.** `SseController`가 응답에
`X-Accel-Buffering: no`를 직접 실어 보내서, nginx 쪽에 별도 설정이 필요 없습니다.

**SSE 동시 접속 상한은 대략 4,096개입니다.** `worker_processes(2) × worker_connections(4096) ÷ 2`
— SSE 하나가 슬롯을 둘(클라이언트 쪽, 앱으로 가는 쪽) 쓰기 때문에 2로 나눕니다.

## 요청이 지나가는 길

```mermaid
flowchart LR
  U[클라이언트] -->|일반 API| N["Nginx<br/>keepalive 128 · 15s"]
  U -->|SSE 구독| N
  N -->|"기본 60s 타임아웃"| A1["앱 컨테이너<br/>일반 요청 처리"]
  N -->|"3600s 타임아웃"| A2["앱 컨테이너<br/>SSE emitter"]
  A2 -.X-Accel-Buffering:no.-> N
```

## 주의할 점

- **`perf/nginx.conf`의 `keepalive_timeout 300s`를 운영에 그대로 옮기면 안 됩니다.** 톰캣의
  20초 keep-alive보다 길어서 간헐적 502가 납니다. 측정 환경과 운영 환경의 nginx 설정을
  섞으면 이 값이 제일 먼저 새어 들어옵니다.
- **`access_log`는 평소에 켜 둔 채입니다.** 부하 측정 창구에만 `access_log off;`를 넣었다가
  끝나면 되돌립니다 — 평소에 꺼 두면 운영 기록이 없어지고, 켜 둔 채 측정하면 초당 수천 줄이
  디스크로 가서 재는 대상에 로그 I/O가 섞입니다.
- **`mem_limit: 700m`을 늘릴 때는 인스턴스 전체 RAM(1GiB)과 OS·다른 프로세스 몫을 먼저
  뺍니다.** 컨테이너 제한만 올리고 인스턴스가 그만큼 여유가 없으면 커널 OOM killer가
  컨테이너가 아니라 다른 프로세스를 죽이거나, 스왑을 타고 GC가 멈춥니다.
- SSE 연결 상태 자체의 지뢰(끊어진 연결, 재연결 버퍼링)는 [SSE 끊어진 연결](TS-SSE-끊어진-연결),
  [SSE 버퍼링](TS-SSE-버퍼링)에 따로 있습니다.

---

[← 위키 홈으로](Home)
