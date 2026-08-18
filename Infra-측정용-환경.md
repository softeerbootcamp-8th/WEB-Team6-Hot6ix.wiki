# 측정용 환경

> **담당**: 기승민
>
> 로컬 측정 스택(`backend/perf/`)과, 배포 서버에 부하를 걸기 위해 따로 둔 측정 전용 EC2 구성입니다. 실행 방법은 [부하 측정 환경 실행](Dev-부하-측정-환경-실행)에 있고, 이 페이지는 **어디에 무엇이 있고 왜 그렇게 뒀는지**를 적습니다.

## 개요

측정 환경이 두 벌입니다. **로컬**은 다섯 명이 각자 노트북에서 같은 조건으로 재고 숫자를 합치기 위한 것이고(`docker-compose.perf.yml`), **배포**는 실제 서버의 값을 재기 위한 것입니다(`docker-compose.perf-prod.yml` + 측정 전용 EC2). 로컬 스택은 `Dockerfile`이 같고 `mem_limit`도 700m로 같아서 **배포의 충실한 모사**입니다. 다른 것은 크레딧 소진 후 상태 하나뿐이고, 그때 배포는 0.2 vCPU로 떨어집니다.

## 구성

| 항목 | 값 / 위치 | 설명 |
| --- | --- | --- |
| 로컬 스택 | `backend/perf/docker-compose.perf.yml` | nginx, app, mysql, redis, prometheus, grafana, sse-client |
| 배포 측정 스택 | `backend/perf/docker-compose.perf-prod.yml` | 측정 EC2에서 k6와 Prometheus만 띄웁니다 |
| 시나리오 | `backend/perf/k6/` | 0(부하 발생기 한계) ~ 11(결과 조회). 입찰과 분산, SSE, 마감, 입장 폭주 등 |
| 실행 | `backend/perf/run.sh`, `seed.sh` | 결과는 실행별로 `results/index.csv`에 한 줄씩 쌓입니다 |
| 콘솔 | `backend/perf/console-server.py` | 브라우저 버튼으로 측정을 돌리는 작은 서버 |
| 배스천 겸 프록시 | `10.0.0.24` (EIP `3.36.33.153`) · **`t4g.nano`** | nginx 1.24.0 + TLS 종료. `api.upbid.store`는 ALB가 아니라 이 EIP의 A 레코드입니다 |
| 앱 서버 | `10.0.1.88` · **`t4g.micro`** (906 MiB) | 컨테이너 `mem_limit` 700 MiB, `NanoCpus=0`(제한 없음), 힙 상한 약 490 MiB |
| 측정 EC2 | `10.0.1.119` (프라이빗, NAT로 나감) | 부하 발생기와 Prometheus. Grafana는 SSH 터널로만 봅니다 |
| RDS | `10.0.2.14` · MySQL 8.4.9 | 측정 EC2에서 3306이 열려 있어야 채워지는 칸이 있습니다 |

## 동작

```
사용자 ──HTTPS──► 배스천 3.36.33.153 (nginx, TLS 종료) ──► 앱 10.0.1.88:8080 ──► RDS
                   t4g.nano                                 t4g.micro

측정 EC2 10.0.1.119 ─┬─ NAT ─► IGW ─► 3.36.33.153 (사용자 경로 재현)
                     └─ VPC 직접 ───► 10.0.1.88:8080 (앱 직접)
```

**같은 시나리오를 `BASE_URL`만 바꿔 두 번 돌립니다.**

| | `BASE_URL` | 재는 것 |
| --- | --- | --- |
| 전체 경로 | `https://api.upbid.store/api/v1` | 사용자가 겪는 값 |
| 앱만 | `http://10.0.1.88:8080/api/v1` | 프록시와 TLS를 뺀 앱 자체 |

차이가 곧 배스천의 비용입니다(다만 델타에 TLS 비용이 같이 들어갑니다). 앱 직접 호출이 그냥 되는 이유는 세션 쿠키가 `secure: false` 기본값이라 평문 요청에도 세션이 붙기 때문입니다.

**지표 출처가 둘로 갈립니다.** `index.csv`를 빠짐없이 채우려면 둘 다 필요합니다.

| Prometheus에서 오는 것 (actuator 필요) | MySQL에서 오는 것 (**3306 필요**) |
| --- | --- |
| 락 대기와 락 유지, 커밋, 락 앞 구간 | 입찰당 SELECT (`Com_select`) |
| 마감 계측 8개, 모든 `upbid.*` 앱 지표 | 갭 락 표본, MySQL 카운터 |

**락 지표가 MySQL이 아니라 앱 지표**라는 점만 알아 두면 됩니다. 그래서 actuator 노출과 3306이 서로 대체되지 않고, 둘 중 하나만 하면 각각 다른 칸이 빕니다.

접속은 `~/.ssh/config`에 적어 둡니다. `ssh upbid-perf`로 들어가면 Grafana 터널(13000)까지 같이 붙습니다.

## 주의할 점

**1. 배스천이 앱보다 사양이 낮습니다.** `t4g.nano`(지속 0.1 vCPU)가 TLS 종료와 전 트래픽 프록시를 혼자 합니다. **프록시가 애플리케이션보다 먼저 병목이 될 수 있고, 그러면 프록시 한계를 앱 한계로 오독합니다.**

**2. keepalive가 없으면 초당 약 470건에서 포트가 마릅니다.** 2026-08-11에 배스천 nginx를 고쳤습니다.

| 항목 | 전 | 후 |
| --- | --- | --- |
| upstream keepalive | **없음** | `keepalive 128`, `keepalive_timeout 15s` |
| `proxy_http_version` | 기본 1.0 | `1.1` + `Connection ""` |
| 클라이언트 HTTP/2 | 꺼짐 | `listen 443 ssl http2` |
| `worker_connections` | 768 | 4096 (`worker_rlimit_nofile` 8192) |

**`keepalive_timeout`을 15초로 잡은 이유는 톰캣 기본 keep-alive가 20초이기 때문입니다.** nginx 쪽을 더 길게 잡으면 톰캣이 먼저 닫은 커넥션으로 요청을 보내 간헐적 502가 납니다. **`perf/nginx.conf`의 `keepalive_timeout 300s`를 운영에 그대로 옮기면 안 됩니다.**

**3. T 계열 크레딧은 보류 조건이 아니라 설계 제약입니다.** 앱 micro는 CPU 100% 사용 기준 약 170분, 배스천 nano의 크레딧은 더 빨리 소진됩니다. 소크를 창구 내내 백그라운드로 돌리면 **후반 구간 전체가 스로틀 상태에서 측정됩니다.**

**4. 배스천이 SSH 관문을 겸합니다.** 부하가 몰리면 서버에 못 들어갈 수 있으니 측정 전에 SSH 세션을 미리 열어 둡니다.

**5. `--pool`은 원격 측정에서 라벨일 뿐입니다.** 실제로 바꾸려면 앱 서버 `.env`의 `DB_POOL_SIZE`와 `PERF_RUN_ID`를 고치고 컨테이너만 다시 띄웁니다(25초). **`--run-label`과 `PERF_RUN_ID`가 같아야 지표가 붙고, 다르면 전부 NaN이 됩니다.**

**6. 앱 프로파일 차이가 결과를 바꿉니다.** perf와 prod는 로그 레벨(warn 대 INFO)과 방당 진행 물품 상한(50 대 3)이 다르고, `DevAuthController`가 `local`과 `perf` 전용이라 **prod에는 dev-login이 없습니다.** 그리고 `common.js`가 4xx를 성공으로 세기 때문에 **표에서는 정상 거절처럼 보입니다.** 실제로 그 함정에 두 번 걸렸습니다. → [측정 멱등키 누락](TS-측정-멱등키-누락) · [측정 설정 미반영](TS-측정-설정-미반영)

**7. 임시로 연 보안 그룹 규칙은 설명을 달고 끝나면 지웁니다.** `temp-perf-2026-08-11` 같은 설명을 붙여 두었습니다.

관련 문서: [AWS 구성](Infra-AWS-구성) · [부하 테스트 전략과 환경](Performance-부하-테스트-전략) · [Prometheus 지표](Monitoring-Prometheus-지표)

---

[← 위키 홈으로](Home)
