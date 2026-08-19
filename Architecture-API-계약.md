# API 계약과 공통 응답 형식

> **이것은 공용 계약입니다.** 여기 적힌 것을 바꾸려면 프론트와 백엔드, 문서, 테스트를 함께 갱신해야 합니다.

<br>

## Swagger UI

<https://api.upbid.store/swagger-ui/index.html> (OpenAPI 문서: `/v3/api-docs`)

프론트는 이 문서에서 Orval로 훅을 생성합니다. **Swagger가 곧 프론트 코드의 입력**이라, 명세를 먼저 고치고 코드를 짜는 순서를 지킵니다. ([멘토링](스크럼-2026-08-03))

<br>

## 공통 응답 형식

성공

```json
{
  "success": true,
  "data": {}
}
```

실패

```json
{
  "success": false,
  "code": "AUCTION_NOT_FOUND",
  "message": "경매를 찾을 수 없습니다."
}
```

목록 (커서 페이지네이션)

```json
{
  "success": true,
  "data": {
    "items": [],
    "nextCursor": null,
    "hasNext": false
  }
}
```

<br>

## 에러 체계

`ApplicationException` 하나를 상위에 두고, 도메인별 `ErrorType` enum이 `status` / `code` / `message`를 들고 있습니다. `GlobalExceptionHandler`가 전역에서 위 형식으로 변환합니다.

```
ApplicationException
  └─ ErrorType (도메인별 enum)
       ├─ status   HTTP 상태 (예: 404)
       ├─ code     서비스 코드 (예: 4001)
       └─ message  사용자에게 보여줄 문구
```

엔드포인트마다 발생 가능한 주요 `ErrorType`을 `@ApiResponse`로 각각 명시합니다. 성공 응답만 적지 않습니다.

도메인마다 1,000 단위로 블록을 나눠 쓰고, **전체 코드 목록은 [에러 코드](Architecture-에러-코드)에 있습니다.**

<br>

## 네이밍

| 대상 | 규칙 | 예 |
| --- | --- | --- |
| URL | kebab-case, 복수 명사 | `/api/v1/auction-rooms` |
| Request DTO | `{도메인}{동작}RequestDto` | `BidCreateRequestDto` |
| Response DTO | `{도메인}{동작}ResponseDto` | `AuctionDetailResponseDto` |

DTO는 `record`로 작성하고 정적 팩토리 메서드(`from`, `of`)를 씁니다. **같은 내용이어도 재사용하지 않고 분리합니다.**

<br>

## 검증

- 필드 형식 검증(형식, null 여부)은 Request DTO에서 Bean Validation으로 합니다. 컨트롤러 파라미터에 `@Valid` 필수
- 비즈니스 규칙 검증(권한, 상태 전이, 입찰 규칙)은 Service 계층에서 합니다

<br>

## 인증

세션 쿠키(`SESSION`) 기반입니다. `http-only`이고 운영에서는 `secure`와 `same-site`를 환경 변수로 설정합니다.

| 어노테이션 | 의미 |
| --- | --- |
| `@LoginUser` | 로그인한 회원을 주입받습니다 |
| `@GuestAllowed` | 비로그인도 허용합니다 (경매방 조회, 물품 조회, SSE 구독) |

비로그인 사용자는 경매방과 물품을 조회하고 SSE를 구독할 수 있지만, 입찰할 때는 로그인해야 합니다.

<br>

## 멱등성

입찰 등 재시도가 위험한 요청은 `Idempotency-Key` 헤더를 요구합니다.

> 부하 측정 스크립트가 이 헤더를 빠뜨려 6,463건이 전부 400으로 거절된 적이 있습니다 ([부하 측정이 멱등키를 빠뜨려 6,463건이 전부 거절된 일](TS-측정-멱등키-누락)).

<br>

## 변경 절차

아래 항목은 **팀 확인 없이 바꾸지 않습니다.**

- API Method, Path, 요청·응답 필드
- 권한, enum 값, 날짜·금액 형식
- 실시간 이벤트 payload ([SSE 이벤트 정의](SSE-이벤트-정의))
- DB 스키마와 마이그레이션
- 인증 방식

---

[← 위키 홈으로](Home)
