# S3 / CloudFront

버킷 두 개가 서로 다른 역할을 합니다. **`upbid-bucket`은 상품 이미지를 CloudFront 없이
직접 서빙**하고, **`upbid-frontend`는 비공개로 두고 CloudFront(OAC)로만 내보냅니다.**

## 구성

| 항목 | 값 |
| --- | --- |
| 상품 이미지 버킷 | `upbid-bucket` — public-base-url로 직접 서빙, CloudFront 없음 |
| 프론트 버킷 | `upbid-frontend` — 비공개, CloudFront(OAC)로만 접근 |
| CloudFront 배포 | `E17BE3ZTNT6VTF`, 도메인 `www.upbid.store`, ACM 인증서(us-east-1 고정) |
| IAM (앱) | 인스턴스 역할 `upbid-ec2-role` — `S3Presigner`가 `DefaultCredentialsProvider`로 자동 탐색, 코드에 액세스키 없음 |
| IAM (CI) | GitHub OIDC 역할(`AWS_ROLE_ARN`) |
| `upbid-bucket` CORS | 오리진 `http://localhost:5173`, `https://www.upbid.store` · 메서드 `PUT` · 허용 헤더 `Content-Type` · 노출 헤더 `ETag` · Max-Age 3,000초 |

## 상품 이미지 — presigned PUT 업로드

`POST /api/v1/uploads/presigned-url`(세션 인증 필요) → `UploadService.createPresignedUrl`.

- **TTL 5분** (`Duration.ofMinutes(5)`, 하드코딩).
- **Content-Type 화이트리스트**: `image/jpeg`, `image/png`, `image/webp`만 허용, 그 외는
  `UNSUPPORTED_IMAGE_TYPE` 예외.
- **키 규칙**: `{prefix}/{userId}/{uuid}.{ext}`.
  - `prefix`는 업로드 대상(`UploadDomain`)에서 정해집니다 — `SELLER_PROFILE→seller-profiles`,
    `PRODUCT→products`, `USER_PROFILE→user-profiles`, `AUCTION_ROOM_COVER→auction-room-covers`.
  - `userId`는 클라이언트가 아니라 **서버가 세션에서 주입**합니다 — 경로를 조작해 남의
    폴더에 쓰지 못하게 막는 것입니다.
  - 확장자는 클라이언트가 보낸 파일명이 아니라 **검증된 Content-Type에서 역산**합니다 —
    파일명 위조로 확장자를 속이지 못하게 막는 것입니다.
- 응답(`PresignedUrlResponseDto`): `uploadUrl`(서명된 PUT URL), `fileUrl`(공개 URL),
  `expiresInSeconds`.

**`public-base-url`을 버킷/리전 조합으로 만들지 않고 별도 값으로 둔 이유**: "나중에
CloudFront를 앞에 두면 읽는 주소만 그 도메인으로 바뀌고 버킷 이름은 그대로이기 때문."
지금은 이 값이 S3 도메인 그대로라 상품 이미지는 CloudFront를 안 거칩니다.

```mermaid
sequenceDiagram
  participant C as 브라우저
  participant S as Spring Boot
  participant B as S3 upbid-bucket
  C->>S: POST /uploads/presigned-url
  S->>S: userId 세션에서 주입, content-type 검증
  S-->>C: uploadUrl(5분 TTL), fileUrl
  C->>B: PUT uploadUrl (CORS)
  B-->>C: 200
```

## 프론트 정적 배포

GitHub Actions(`CICD-FE.yml`)가 빌드 후 두 단계로 업로드합니다.

1. `aws s3 sync dist s3://upbid-frontend --exclude 'index.html' --exclude 'manifest.webmanifest' --cache-control 'public,max-age=31536000,immutable'` — 해시가 붙은 자산 먼저.
2. `index.html`(`no-cache`)과 `manifest.webmanifest`를 개별 업로드 — **자산보다 나중에**. 새
   `index.html`이 참조하는 청크가 이미 S3에 있어야 하기 때문입니다.
3. `aws cloudfront create-invalidation --paths '/*'` 후 완료까지 대기.

**`--delete`를 쓰지 않습니다.** 라우트별 코드 분할로 이전 청크를 참조하는 탭이 열려 있을
수 있는데, 지우면 그 탭에서 404가 납니다.

**무효화를 `/*` 전체로 하는 이유**: SPA 라우트가 CloudFront 커스텀 오류 응답(403/404 →
`/index.html` + HTTP 200)으로 서비스되고, 그 응답도 경로별로 캐시되기 때문에 `index.html`만
무효화하면 부족합니다. (월 1,000경로까지 무료라 비용 문제는 없습니다.)

**도메인은 `www.upbid.store`를 씁니다.** CloudFront 기본 도메인을 쓰면 세션 쿠키가
`SameSite=Lax`라서 cross-site로 취급돼 로그인이 깨집니다. 도메인/TLS 전체 구성은
[전체 시스템 아키텍처](Architecture-전체-시스템-아키텍처)에도 있습니다.

## 주의할 점

- **Content-Type이 클라이언트가 보낸 값 그대로 서명에 묶입니다.** 프론트가 보낸 값과
  실제 PUT 요청의 `Content-Type` 헤더가 다르면 S3가 `SignatureDoesNotMatch`로 거절합니다 —
  흔한 디버깅 포인트입니다.
- **인스턴스 역할(`upbid-ec2-role`)에 의존하므로 로컬에서 이 기능을 테스트하려면
  `~/.aws/credentials`에 별도 자격증명이 있어야 합니다.**
- `upbid-bucket` CORS에 `localhost:5173`이 항상 허용돼 있습니다 — 로컬 개발 편의이지만,
  운영 버킷에 로컬 오리진이 상시로 열려 있다는 뜻이기도 합니다.
- `--delete` 없이 계속 sync만 하므로 오래된 자산이 버킷에 계속 쌓입니다. 별도 정리(라이프사이클
  정책 등)가 있는지 확인 안 됨.

---

[← 위키 홈으로](Home)
