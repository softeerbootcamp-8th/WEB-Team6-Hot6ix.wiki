# 로컬 실행 방법

## 한 번에 띄우기 (macOS)

Finder에서 이 파일을 **더블클릭**합니다.

```
backend/UpBid 개발환경 켜기.command
```

터미널 창이 뜨지만 아무것도 치지 않아도 됩니다. 다섯 개를 순서대로 띄웁니다.

```
[1/5] 개발용 MySQL         docker compose up -d
[2/5] 그래프               http://localhost:13000  (Prometheus + Grafana)
[3/5] 부하 테스트 콘솔 서버  http://localhost:18099
[4/5] 프론트               http://localhost:5173
[5/5] 백엔드 앱             ./gradlew bootRun  — 뜨는 데 20초쯤

════════════════════════════════════════════
  준비 완료
     개발 콘솔   http://localhost:8080/dev-console.html
     그래프      http://localhost:13000
════════════════════════════════════════════
```

"준비 완료"가 뜨면 그때부터 쓰면 됩니다. 그 아래로 계속 흐르는 건 앱 로그입니다. **이 창은 닫지 않습니다.** 닫으면 전부 멈춥니다.

처음 한 번은 macOS가 막을 수 있습니다. 그러면 Finder에서 **우클릭 > 열기**로 실행합니다. **Docker Desktop을 먼저 켜 둬야 합니다.**

<br>

## 헷갈리기 쉬운 것 둘

- **Gradle 진행률이 `80% EXECUTING`에서 안 움직이는 건 정상입니다.** 앱이 끝나지 않는 작업이라 100%가 될 일이 없습니다. 위에 `준비 완료`가 찍혔으면 다 뜬 것입니다
- **Grafana는 측정을 돌리기 전까지 그래프가 비어 있습니다.** 접속은 되지만 그릴 숫자가 아직 없기 때문입니다

<br>

## 손으로 띄우기

```bash
# 1. MySQL
cd backend && docker compose up -d

# 2. 백엔드
./gradlew bootRun          # application.yaml / .env 의 로컬 DB 값으로 접속

# 3. 프론트
cd frontend && pnpm install && pnpm dev
```

기본 포트는 백엔드 8080, 프론트 5173입니다. IntelliJ 실행 버튼이 기본으로 쓰는 값이라 옮기지 않았습니다. 부하 측정 환경만 18xxx 대역으로 떨어뜨렸습니다.

<br>

## 끄기

```bash
docker compose down        # 중지 (데이터는 volume에 남음)
```

> ⚠️ **`docker compose down -v`는 로컬 DB 데이터까지 완전히 삭제합니다.** 팀 규칙상 임의 실행을 금지합니다.

<br>

## 설치가 필요한 것

| 무엇 | 어떻게 |
| --- | --- |
| Docker Desktop | [docker.com](https://www.docker.com/products/docker-desktop) |
| Java 21 | `brew install --cask temurin@21` |
| pnpm | `corepack enable` 또는 `npm i -g pnpm@11.18.0` |
| jq | `brew install jq` (측정 스크립트가 결과에서 숫자를 뽑습니다) |
| Python 3 | `xcode-select --install` (보통 이미 있습니다) |

<br>

## 주의할 점

- **Redis는 런처가 띄우지 않습니다.** 기본값이 `localhost:6379`이므로 따로 띄워야 세션과 입찰이 동작합니다. 부하 측정 환경(`perf/docker-compose.perf.yml`)에는 Redis가 포함돼 있습니다
- **로컬 DB에 Flyway 이력 테이블이 없으면** 기동이 거부됩니다. `application-local.yaml`이 `baseline-on-migrate: true`로 이걸 우회합니다 (#96)
- 프론트를 안 띄워도 백엔드와 개발 콘솔은 동작합니다

<br>

## API 문서 갱신

백엔드 Swagger가 바뀌면 프론트에서 훅을 다시 생성합니다.

```bash
cd frontend && pnpm api:gen
```

---

[← 위키 홈으로](Home)
