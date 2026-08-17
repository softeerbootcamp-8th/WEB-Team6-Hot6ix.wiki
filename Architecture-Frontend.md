# Frontend Architecture

> 상세 규칙은 저장소의 `frontend/docs/`에 있습니다. 여기에는 구조와 원칙만 적습니다.

## 구조 선택 — Route 기반

Feature 기반과 Route 기반 중 **Route Based**를 골랐습니다. URL 구조가 곧 파일 구조라 원하는 정보를 쉽고 빠르게 찾을 수 있기 때문입니다. ([데일리 스크럼 — 2026.07.22](스크럼-2026-07-22))

```
frontend/src/
├── routes/        TanStack Router 파일 기반 라우팅
├── components/    공용 컴포넌트 (ui/ 는 shadcn)
├── api/generated/ Orval 이 생성한 훅 (직접 수정하지 않음)
├── lib/           query-client, utils
├── hooks/
└── styles/        globals.css (Tailwind v4 @theme)
```

## 서버 상태 — Orval + TanStack Query

**직접 axios나 fetch를 호출하지 않습니다.** Orval이 OpenAPI에서 생성한 훅을 씁니다.

```
백엔드 Swagger 변경 → pnpm api:gen → 생성된 훅 사용
```

- 쿼리 키는 Orval이 생성·관리하므로 임의로 만들지 않습니다
- 전역 기본값(staleTime, retry)은 `src/lib/query-client.ts`에서 관리합니다
- **서버 상태는 Query, 화면 로컬 상태는 `useState`/`useReducer`**로 명확히 분리합니다

> 그래서 백엔드가 Swagger DTO를 꼼꼼히 적어야 프론트로 잘 나옵니다. 이게 `{도메인}Api` 인터페이스에 springdoc 어노테이션을 몰아 넣는 규칙의 실질적인 이유입니다.

## 스타일 — Tailwind v4 + shadcn/ui

- Tailwind v4는 CSS-first입니다. 설정은 `src/styles/globals.css`의 `@theme`에서 관리하고 별도 `tailwind.config.js`가 없습니다
- **색상은 디자인 토큰만** 씁니다 (`bg-brand-500`, `text-neutral-tertiary`). 헥스(`#3182f6`)나 기본 팔레트(`text-gray-500`)는 금지입니다
- 글자는 크기와 굵기를 항상 함께 적습니다 (`text-[14px] font-bold`)
- 다크모드는 제외했습니다 ([데일리 스크럼 — 2026.07.23](스크럼-2026-07-23))

## 네이밍

| 대상 | 규칙 | 예 |
| --- | --- | --- |
| 라우트 파일 | kebab-case | `routes/auction-detail.tsx` |
| 컴포넌트 파일 | kebab-case | `components/bid-card.tsx` |
| 컴포넌트 이름 | PascalCase | `BidCard` |
| 훅 | `use` + camelCase | `useAuctionList` |
| 상수 | UPPER_SNAKE | `MAX_BID_COUNT` |

Import는 항상 `@/` 별칭을 쓰고 상대경로를 지양합니다. 타입 전용 import는 `import type`으로 구분합니다 (`verbatimModuleSyntax`).

## 배포

S3에 정적 파일을 올리고 CloudFront로 서빙합니다. 라우트별 코드 스플리팅(`autoCodeSplitting`)이 켜져 있어서, 배포 시 **예전 청크를 지우지 않습니다.** 열려 있는 탭이 예전 `index.html`을 들고 있는데 청크를 지우면 화면 이동 시 404가 나기 때문입니다. 자세한 내용은 [CI/CD](Infra-CI-CD)에 있습니다.

## 참고 문서

저장소 `frontend/docs/` 아래에 있습니다.

| 문서 | 내용 |
| --- | --- |
| `SCREENS.md` | 어느 URL이 어느 화면인지, 로그인 상태 바꾸는 법 |
| `UI-RULES.md` | 공용 부품, 레이아웃 불변식, 이미 밟은 지뢰 목록 |
| `API-INTEGRATION.md` | 목업에서 API로 전환하는 순서, 로딩·에러 처리 |
| `CONVENTIONS.md` | 코드 작성 규칙 |
| `DEVELOPMENT.md` | 폴더 구조와 새 파일 두는 위치 |
| `DEPLOYMENT.md` | 배포 설정 |

---

[← 위키 홈으로](Home)
