# CI/CD

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


GitHub Actions입니다. 워크플로는 `.github/workflows/`에 셋 있습니다.

| 파일 | 대상 |
| --- | --- |
| `CICD-BE.yml` | `backend/**` 변경 |
| `CICD-FE.yml` | `frontend/**` 변경 |
| `pr-agent.yml` | PR 리뷰 |

**둘 다 paths 필터가 걸려 있어 한쪽만 바뀌면 한쪽만 돕니다.**

## 트리거

| 이벤트 | 무엇이 도나 |
| --- | --- |
| `main`·`dev`로 향하는 PR | CI (빌드·테스트) |
| `main` push | CD (배포) |
| `workflow_dispatch` | CD. 커밋 없이 재배포할 때 씁니다 |

## Backend

### CI

```
JDK 21 (Temurin) + Gradle 캐시
→ ./gradlew --no-daemon build   (테스트 포함)
```

### CD

```mermaid
flowchart LR
  A[bootJar] --> B[app.jar 로 이름 고정]
  B --> C[QEMU + Buildx<br/>linux/arm64 빌드]
  C --> D[Docker Hub push<br/>upbid-app:SHA]
  D --> E[compose 파일 전송<br/>NAT 경유 scp]
  E --> G[.env 생성 후<br/>docker compose up -d]
```

CD는 테스트를 다시 돌리지 않습니다. PR 단계에서 이미 검증됐다고 봅니다.

이미지는 **`linux/arm64`**로 빌드합니다. 배포 대상이 Graviton(t4g)이기 때문입니다.

### 배포 경로

애플리케이션 서버는 private subnet에 있어서 **NAT를 경유해 SSH**로 들어갑니다. `appleboy/scp-action`과 `ssh-action`이 `proxy_host`로 NAT를 지나갑니다.

### compose와 .env를 서버에 두지 않는 이유

**배포할 때마다 새로 만들어 올립니다.**

`strip_components: 2`로 `backend/deploy/` 두 단계를 잘라내 `/home/ubuntu/app` 바로 아래 놓습니다. 경로가 어긋나면 compose 프로젝트 이름이 바뀌어 기존 컨테이너를 교체하지 못합니다.

### .env 값이 손상될 수 있는 지점 두 곳

워크플로 주석에 그대로 적혀 있습니다. **둘 다 막아야 합니다.**

1. **원격 셸** — heredoc을 `<<'EOF'`로 닫아 `$`와 백틱을 그대로 넘깁니다
2. **docker compose** — `.env`를 읽을 때 `$VAR`를 직접 치환합니다. 값을 작은따옴표로 감싸야 `$`, 백틱, `#`가 보존됩니다

> 따옴표를 빼면 `se$cret`이 `se`로 잘려 **값이 잘린 상태로 인증에 실패합니다.**

값 자체에 작은따옴표가 들어가면 이 방식으로 처리할 수 없으므로 그런 키는 쓰지 않습니다.

### secrets와 variables를 나눈 기준

`.env`를 append가 아니라 `cat >`로 **새로 쓰기** 때문에, 서버에서 손으로 넣은 값은 다음 배포에 지워집니다. 그래서 측정 중 조건이 달라지지 않도록 관련 설정을 모두 워크플로에 명시했습니다.

| 구분 | 무엇 | 왜 |
| --- | --- | --- |
| `secrets` | DB·카카오·NCP·Slack 자격증명, `DEV_LOGIN_TOKEN`, Redis 접속 정보 | `DEV_LOGIN_TOKEN`은 이 값을 아는 요청이 아무 회원으로나 로그인할 수 있는데, **variables는 읽기 권한이 있으면 다 보이고 로그에도 찍힙니다** |
| `variables` | 풀 크기, 폴링 주기, 타임아웃, 로그 레벨 등 튜닝 손잡이 | Actions 화면에서 값만 바꾸고 재배포하면 됩니다 |

variables를 하나도 만들지 않으면 빈 문자열이 들어가는데, compose가 전부 `${VAR:-기본값}` 꼴이고 `:-`는 빈 값도 기본값으로 받으므로 동작이 그대로입니다.

## Frontend

### CI

```
pnpm install --frozen-lockfile
→ pnpm format:check
→ pnpm lint
→ pnpm exec vite build
→ pnpm exec tsc -b
```

**`pnpm build`(= `tsc -b && vite build`)를 그대로 쓸 수 없습니다.** `src/routeTree.gen.ts`가 gitignore 대상이고 이 파일을 만드는 주체가 vite의 라우터 플러그인이라, 새 체크아웃에서 tsc가 먼저 돌면 라우트 타입을 못 찾고 실패합니다. 그래서 **vite build → tsc 순서로 나눴습니다.**

> `pnpm format:check`를 빠뜨리기 쉽습니다. 실제로 PR #113이 이것 때문에 깨진 적이 있습니다.

### CD

```
빌드 → 타입 검사 → OIDC 로 IAM 역할 assume
→ 정적 자산 S3 업로드 (1년 immutable)
→ index.html, manifest.webmanifest 업로드 (no-cache)
→ CloudFront 전체 무효화
```

### 왜 OIDC인가

장기 액세스 키를 저장하지 않으려는 것도 있지만, **더 직접적인 이유는 조직 SCP가 MFA 없는 요청에 `s3:*`, `cloudfront:*`를 explicit deny하기 때문**입니다. IAM 사용자의 장기 키는 MFA 컨텍스트가 없어 CD 요청이 `s3:ListBucket` 단계에서 모두 거부됐습니다.

역할·신뢰 정책은 `frontend/deploy/github-actions-trust-policy.json`, 권한은 `frontend/deploy/ci-iam-policy.json`에 있습니다.

### `--delete`를 쓰지 않는 이유

라우트별 코드 분할(`autoCodeSplitting`) 때문입니다. 지금 열려 있는 탭이 아직 예전 `index.html`을 들고 있는데 예전 청크를 지우면, **그 사용자가 다른 화면으로 이동하는 순간 청크 404로 화면이 깨집니다. 경매 진행 중에 이러면 입찰을 놓칩니다.**

낡은 파일이 쌓이는 건 수 MB 수준이라 그대로 두고 필요할 때 수동으로 정리합니다.

### 캐시 정책

| 대상 | Cache-Control | 왜 |
| --- | --- | --- |
| 해시 붙은 자산 | `public,max-age=31536000,immutable` | 내용이 바뀌면 파일명이 바뀝니다 |
| `index.html` | `no-cache` | 파일명이 고정입니다 |
| `manifest.webmanifest` | `no-cache` | 파일명이 고정이고 PWA 설치 경로·아이콘을 담습니다 |

### CloudFront 무효화를 `/*`로 하는 이유

SPA 라우트는 커스텀 오류 응답(403/404 → `/index.html`)으로 서비스되고 **그 응답도 경로별로 캐시됩니다.** `index.html`만 무효화하면 `/rooms/1` 같은 경로가 예전 문서를 계속 줍니다. `/*` 무효화는 월 1000 경로까지 무료입니다.

### concurrency

같은 브랜치의 앞선 실행은 취소하되, **배포(main push)는 취소하지 않습니다.** S3 sync 도중에 끊기면 `index.html`과 자산이 어긋난 상태로 남습니다.

## push 전에 로컬에서 돌릴 것

CI가 돌리는 명령을 그대로 돌리면 CI 실패를 사전에 확인할 수 있습니다.

```bash
# frontend/
pnpm format:check && pnpm lint && pnpm exec vite build && pnpm exec tsc -b

# backend/
./gradlew build
```

## 남은 것

> **TODO(인프라 담당)**: 배포 후 health check와 실패 시 롤백이 아직 없습니다. 그리고 무중단 배포도 없어서 배포할 때마다 서비스가 끊깁니다. 계획이 있으면 적어 주세요.

---

[← 위키 홈으로](Home)
