# 환경 분리와 환경 변수

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


> **실제 값은 여기 적지 않습니다.** 키 이름과 기본값, 그리고 그 값을 왜 그렇게 잡았는지만 적습니다.

## 프로필

| 프로필 | 파일 | 용도 |
| --- | --- | --- |
| `local` (기본) | `application-local.yaml` | 개발자 로컬 |
| `prod` | `application-prod.yaml` | 배포 |
| `perf` | `application-perf.yaml` | 부하 측정 |
| `loki` | — | 로그를 Loki로 보낼 때 함께 켭니다 |

공통 설정은 `application.yaml`에 있고 `spring.profiles.default: local`입니다.

값은 `.env` 파일에서 읽습니다 (`spring.config.import: optional:file:.env[.properties]`).

## 프로필별로 다른 것

| 항목 | local | prod | perf |
| --- | --- | --- | --- |
| 서버 포트 | 8080 | 8080 | 컨테이너 내부 8080 |
| 로그 레벨 | `debug` (앱), `org.hibernate.SQL: debug` | `info` | `warn` |
| Flyway baseline | `baseline-on-migrate: true` | — | — |
| Redis TLS | off | **on** (자체 서명 인증서) | off |
| 세션 쿠키 `secure` | `false` | `true` | — |

### 로그 레벨을 perf에서 warn으로 내린 이유

`DomainEventSseListener`가 입찰 1건마다 한 줄을 **응답 경로 안에서** 씁니다. 로그를 안 내리면 재는 대상에 로그 출력이 섞입니다.

### 포트를 옮기지 않은 이유

개발 포트 8080과 프론트 5173은 IntelliJ 실행 버튼이 기본으로 쓰는 값이라 그대로 뒀습니다. **겹치면 안 되는 건 부하 측정 환경 쪽이라 그쪽만 18xxx 대역으로 떨어뜨렸습니다.**

그리고 `server.port`를 base(`application.yaml`)가 아니라 `application-local.yaml`에 둔 이유는, 배포 compose가 `8080:8080`으로 매핑하고 있어서 base를 바꾸면 **운영 포트 매핑이 달라지기** 때문입니다.

## 주요 환경 변수

### 데이터베이스

| 키 | 기본값 | 비고 |
| --- | --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | `localhost`, `3306`, `upbid` | |
| `DB_POOL_SIZE` | `10` | HikariCP 기본값과 같습니다. **밖으로 뺀 이유는 부하 측정에서 이 값 하나만 바꿔 재야 하는데 고정돼 있으면 대조 실험에 재배포가 필요하기 때문**입니다. 측정 결과 권장값은 20입니다 ([DB 커넥션 풀](Performance-DB-커넥션-풀)) |

### Redis

| 키 | 기본값 | 비고 |
| --- | --- | --- |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | `localhost`, `6379`, 빈 값 | |
| `REDIS_COMMAND_TIMEOUT` | `5000` | 기본값 60s면 연결 하나가 멈춰도 명령마다 최대 60초 대기합니다 (#299) |
| `REDIS_SSL_ENABLED` | `false` | 운영만 `true` |

### 스케줄러와 마감

| 키 | 기본값 |
| --- | --- |
| `SCHEDULER_POOL_SIZE` | `4` |
| `CLOSE_POLL_INTERVAL_MS` | `100` |
| `CLOSE_CLAIM_BATCH_SIZE` | `50` |
| `CLOSE_VISIBILITY_TIMEOUT` | `30s` |
| `CLOSE_WORKER_POOL_SIZE` | `4` |
| `CLOSE_RESYNC_INTERVAL_MS` | `10000` |
| `CLOSING_SOON_POLL_INTERVAL_MS` | `500` |
| `CLOSING_SOON_VISIBILITY_TIMEOUT` | `10s` |
| `REDIS_SEED_RECOVERY_INTERVAL_MS` | `10000` |
| `ROOM_IDLE_CLOSE_AFTER` | `12h` |

근거는 [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)과 [경매방 자동 종료](실시간-경매-경매방-자동-종료)에 있습니다.

### SSE

| 키 | 기본값 |
| --- | --- |
| `SSE_HEARTBEAT_MS` | `30000` |
| `SSE_TIMEOUT_MS` | `3600000` |
| `SSE_BUFFER_SIZE` | `50` |
| `SSE_EMITTER_QUEUE_CAPACITY` | `128` |

### 입찰 Stream

| 키 | 기본값 |
| --- | --- |
| `BID_STREAM_POLL_DELAY` | `100ms` |
| `BID_STREAM_BLOCK_TIMEOUT` | `50ms` |
| `BID_STREAM_LOCK_AT_MOST_FOR` | `60s` |
| `BID_STREAM_RETRY_DELAY` | `5s` |
| `BID_STREAM_MAX_FAST_ATTEMPTS` | `5` |
| `BID_STREAM_HALTED_RETRY_DELAY` | `60s` |

### 세션과 인증

| 키 | 기본값 | 비고 |
| --- | --- | --- |
| `SESSION_TIMEOUT` | `1h` | |
| `SESSION_COOKIE_SECURE` | `false` | 운영은 `true` |
| `SESSION_COOKIE_SAME_SITE` | `lax` | |
| `DEV_LOGIN_TOKEN` | 빈 값 | **비어 있으면 local·perf에서만 dev-login이 열립니다.** 배포에서 값을 주면 그동안만 엔드포인트가 생기고 헤더가 맞는 요청만 세션을 받습니다 (#266) |

### 관측

| 키 | 기본값 | 비고 |
| --- | --- | --- |
| `LOG_LEVEL`, `APP_LOG_LEVEL` | `info` | |
| `LOKI_URL` | 빈 값 | **값이 없으면 appender가 활성화되지 않습니다.** 측정 EC2에서 Loki가 준비된 뒤 URL을 설정합니다. 연결할 수 없는 주소를 설정하면 애플리케이션 기동이 실패할 수 있습니다 |
| `SLACK_WEBHOOK_URL` | 빈 값 | |
| `SLACK_ALERT_COOLDOWN_SECONDS` | `60` | |
| `ACTUATOR_EXPOSURE` | — | 노출할 actuator 엔드포인트 |

## 규칙

- 실제 값은 `.env` 또는 GitHub Secrets에서 관리합니다
- `.env.example`에는 **key만** 기록합니다
- 백엔드 secret을 프론트 빌드 환경에 전달하지 않습니다
- 환경 변수를 추가하면 example, README, 배포 설정을 함께 확인합니다

> **프론트 환경 변수는 비밀이 될 수 없습니다.** 번들에 그대로 박히기 때문입니다. `VITE_KAKAO_CLIENT_ID`를 Secrets에서 가져오는 것은 값이 새는 걸 막는 게 아니라 **커밋 이력에 남지 않게** 하려는 것입니다.

## AWS 자격증명

액세스 키와 시크릿을 설정에도 환경변수에도 두지 않습니다.

- **배포**: app EC2에 붙인 인스턴스 역할 `upbid-ec2-role`을 `DefaultCredentialsProvider`가 찾아 씁니다
- **로컬**: `aws configure`로 만든 `~/.aws/credentials`를 같은 provider가 찾습니다

그래서 설정이 환경마다 갈리지 않습니다.

---

[← 위키 홈으로](Home)
