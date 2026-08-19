# 프론트엔드 아키텍처

> 상세 규칙은 저장소의 `frontend/docs/`에 있습니다. 여기에는 구조와 원칙만 적습니다.

<br>

## 구조 선택 (Route 기반)

Feature 기반과 Route 기반 중 **Route Based**를 골랐습니다. URL 구조가 곧 파일 구조라 원하는 정보를 쉽고 빠르게 찾을 수 있기 때문입니다. ([데일리 스크럼 2026.07.22](스크럼-2026-07-22))

```
frontend/src/
├── routes/        TanStack Router 파일 기반 라우팅
├── components/    공용 컴포넌트 (ui/ 는 shadcn)
├── api/generated/ Orval 이 생성한 훅 (직접 수정하지 않음)
├── lib/           query-client, utils
├── hooks/
└── styles/        globals.css (Tailwind v4 @theme)
```

<br>

## 서버 상태 (Orval + TanStack Query)

직접 axios나 fetch를 호출하지 않습니다. Orval이 OpenAPI에서 생성한 훅을 씁니다.

```
백엔드 Swagger 변경 → pnpm api:gen → 생성된 훅 사용
```

- 쿼리 키는 Orval이 생성·관리하므로 임의로 만들지 않습니다
- 전역 기본값(staleTime, retry)은 `src/lib/query-client.ts`에서 관리합니다
- **서버 상태는 Query, 화면 로컬 상태는 `useState`/`useReducer`**로 명확히 분리합니다

> 그래서 백엔드가 Swagger DTO를 꼼꼼히 적어야 프론트로 잘 나옵니다. 이게 `{도메인}Api` 인터페이스에 springdoc 어노테이션을 몰아 넣는 규칙의 실질적인 이유입니다.

<br>

## 실시간 상태 (REST 기준값 + SSE 변화량)

라이브 경매방은 한 종류의 상태만 믿지 않습니다.

| 경로 | 맡는 역할 |
| --- | --- |
| REST 조회 | 처음 진입했을 때의 방·물품·리더보드 기준값, 재조회가 필요한 완성된 결과 |
| SSE | 입찰, 연장, 마감, 편성 변경처럼 접속 중 발생한 변화량 |
| 최근 이벤트 조회 | 새로고침·재진입 뒤 이벤트 피드를 복원 |
| React Query invalidation | SSE payload만으로 완성할 수 없는 서버 상태를 다시 조회 |

최근 이벤트를 다시 받을 때는 이벤트 피드만 복원하고 현재가·리더보드에는 재적용하지 않습니다. 물품 상태는 이미 최신 REST 응답을 반영했는데 과거 입찰을 다시 적용하면 입찰 수와 순위가 중복되기 때문입니다.

반대로 접속 중 SSE가 오면 이벤트 피드와 물품 목록을 함께 갱신합니다. 여러 물품의 마감 이벤트가 같은 렌더 사이에 연달아 올 수 있으므로 `setItems((prev) => ...)` 형태의 함수형 갱신을 사용합니다. 이전 상태를 캡처한 채 덮어쓰면 두 번째 이벤트가 첫 번째 마감 결과를 되돌릴 수 있습니다.

<br>

### 서버가 준 값을 그대로 쓴다

- Soft Close와 마감 앞당기기는 클라이언트에서 초를 더하거나 빼지 않고 서버가 보낸 `endedTime`을 사용합니다
- `ITEM_ENDED`를 받은 뒤에만 물품을 종료 상태로 표시합니다
- `ROOM_CLOSED`는 payload만으로 종료 화면을 만들지 않고 방 정보와 결과 조회를 무효화해 다시 읽습니다
- 클라이언트 카운트다운은 표시용이며 종료 판정에 사용하지 않습니다

이 원칙은 HTTP 응답과 SSE 이벤트의 도착 순서가 항상 같지 않다는 전제에서 출발합니다.

<br>

## 입찰 응답보다 SSE가 먼저 오는 경우

Redis-first 입찰은 Lua 승인 직후 HTTP 응답과 SSE 발행이 이어지므로, 브라우저가 두 결과를 받는 순서는 고정돼 있지 않습니다.

프론트는 요청을 보내기 전에 `(itemId, amount)`를 본인 입찰 후보로 기억합니다. 같은 금액의 `BID_PLACED` SSE가 응답보다 먼저 도착해도 리더보드에서 내 입찰로 표시하기 위해서입니다. 요청이 거절되면 후보를 제거합니다.

재시도에는 같은 `Idempotency-Key`를 사용합니다. 같은 물품과 금액의 요청이 네트워크 문제로 다시 실행될 때 새 입찰을 만들지 않도록, 성공이 확정되기 전까지 입찰 의도와 requestId를 연결해 둡니다.

관련 코드와 테스트:

- [`bid-request-id.ts`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/main/frontend/src/features/live/bid-request-id.ts)
- [`bid-request-id.test.ts`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/main/frontend/src/features/live/bid-request-id.test.ts)
- [`own-bid-tracker.ts`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/main/frontend/src/features/live/own-bid-tracker.ts)
- [`own-bid-tracker.test.ts`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/main/frontend/src/features/live/own-bid-tracker.test.ts)

<br>

## SSE 연결 생명주기

`useRealtimeStatus`가 `EventSource`의 생성과 종료를 한곳에서 관리합니다.

- 최초 연결은 `connecting`, 정상 연결은 `connected`
- 브라우저가 다시 붙을 수 있는 일시 단절은 `reconnecting`
- 404·409처럼 자동 재연결이 끝난 경우는 `failed`
- 방 종료 이벤트를 받은 경우는 `closed`
- 공유 코드 변경, 수동 재시도, 언마운트 시 기존 연결을 닫음

`ROOM_CLOSED`를 받은 뒤에는 `EventSource.close()`를 직접 호출합니다. SSE는 서버가 정상적으로 스트림을 끝낸 것과 네트워크 단절을 구분하지 못해 자동 재접속하려고 하므로, 닫지 않으면 이미 종료된 방에 다시 구독하고 사용자에게 연결 실패 경고를 보여 주게 됩니다.

이벤트 처리 콜백은 ref로 최신값을 유지합니다. 렌더마다 콜백 함수가 달라졌다는 이유로 SSE 연결을 끊고 다시 만들지 않습니다.

관련 코드: [`use-realtime-status.ts`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/main/frontend/src/features/live/use-realtime-status.ts)

<br>

## 화면 구조를 유지하는 이유

라이브 경매방에서 물품 상세는 전체 라우트를 교체하지 않고 `LiveShell` 안의 overlay로 엽니다. 상세를 볼 때도 경매방의 SSE 연결, 카운트다운과 지금까지 쌓인 이벤트 피드를 유지하기 위해서입니다.

데스크톱과 모바일은 CSS로 두 화면을 동시에 그린 뒤 하나를 숨기지 않습니다. `useIsDesktop()`으로 한 트리만 렌더링해 `<dialog>`와 listener가 두 벌 생기는 것을 막습니다.

물품 목록 일부가 실패해도 라이브 라우트 전체를 오류 화면으로 언마운트하지 않습니다. 열 내부에서 로딩·빈 상태·재시도를 처리해 실시간 연결과 다른 열의 상태를 보존합니다.

<br>

## 현재 테스트 범위와 한계

입찰 멱등키 재사용과 HTTP/SSE 순서 역전을 다루는 순수 로직 테스트는 있습니다. 그러나 별도 프론트엔드 테스트 스크립트와 컴포넌트·브라우저 E2E 테스트는 아직 없습니다.

우선 추가할 회귀 테스트는 다음과 같습니다.

- SSE가 HTTP 성공 응답보다 먼저 도착하는 입찰
- 두 물품이 같은 렌더 사이에 연속 마감되는 경우
- 재연결 중 최근 이벤트와 새 SSE가 겹치는 경우
- `ROOM_CLOSED` 뒤 자동 재구독이 발생하지 않는지
- 모바일·데스크톱 전환 시 구독과 dialog가 중복되지 않는지
- 서버 시각과 사용자 기기 시각이 다를 때 카운트다운 표시

<br>

## 스타일 (Tailwind v4 + shadcn/ui)

- Tailwind v4는 CSS-first입니다. 설정은 `src/styles/globals.css`의 `@theme`에서 관리하고 별도 `tailwind.config.js`가 없습니다
- **색상은 디자인 토큰만** 씁니다 (`bg-brand-500`, `text-neutral-tertiary`). 헥스(`#3182f6`)나 기본 팔레트(`text-gray-500`)는 금지입니다
- 글자는 크기와 굵기를 항상 함께 적습니다 (`text-[14px] font-bold`)
- 다크모드는 제외했습니다 ([데일리 스크럼 2026.07.23](스크럼-2026-07-23))

<br>

## 네이밍

| 대상 | 규칙 | 예 |
| --- | --- | --- |
| 라우트 파일 | kebab-case | `routes/auction-detail.tsx` |
| 컴포넌트 파일 | kebab-case | `components/bid-card.tsx` |
| 컴포넌트 이름 | PascalCase | `BidCard` |
| 훅 | `use` + camelCase | `useAuctionList` |
| 상수 | UPPER_SNAKE | `MAX_BID_COUNT` |

Import는 항상 `@/` 별칭을 쓰고 상대경로를 지양합니다. 타입 전용 import는 `import type`으로 구분합니다 (`verbatimModuleSyntax`).

<br>

## 배포

S3에 정적 파일을 올리고 CloudFront로 서빙합니다. 라우트별 코드 스플리팅(`autoCodeSplitting`)이 켜져 있어서, 배포 시 **예전 청크를 지우지 않습니다.** 열려 있는 탭이 예전 `index.html`을 들고 있는데 청크를 지우면 화면 이동 시 404가 나기 때문입니다. 자세한 내용은 [CI/CD](Infra-CI-CD)에 있습니다.

<br>

## 참고 문서

저장소 `frontend/docs/` 아래에 있습니다.

| 문서 | 내용 |
| --- | --- |
| `SCREENS.md` | 어느 URL이 어느 화면인지, 로그인 상태 바꾸는 법 |
| `UI-RULES.md` | 공용 부품, 레이아웃 불변식, 기존 주의 사항 |
| `API-INTEGRATION.md` | 목업에서 API로 전환하는 순서, 로딩·에러 처리 |
| `CONVENTIONS.md` | 코드 작성 규칙 |
| `DEVELOPMENT.md` | 폴더 구조와 새 파일 두는 위치 |
| `DEPLOYMENT.md` | 배포 설정 |

---

[← 위키 홈으로](Home)
