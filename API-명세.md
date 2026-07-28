# API 명세

Swagger UI: https://api.upbid.store/swagger-ui/index.html (OpenAPI 문서: `/v3/api-docs`)

이 문서 작성 시점(2026-07-28)에는 헬스체크(`GET /test/health`) 엔드포인트 1개만 실제로
배포되어 있습니다. 기능별 엔드포인트는 아직 구현 전이라, 여기에는 이미 확정되어
코드에 반영된 **공통 규칙**만 적습니다. 실제 엔드포인트 목록은 각 기능 PR이 머지되는
대로 이 페이지에 채워나갑니다.

## Base URL / 경로 규칙

- Prefix: `/api/v1`
- URL은 kebab-case, 복수 명사를 사용합니다.
- 권한 수준: 불필요 / 회원 / 판매자 / 소유자 / 참여자·소유자로 구분합니다.

## 공통 응답 형식

`CommonResponse`(Swagger 상 `CommonResponseString` 등으로 노출)로 응답을 통일합니다.

데이터 없는 성공 응답:

```json
{
  "success": true,
  "message": "성공 응답입니다."
}
```

데이터 있는 성공 응답:

```json
{
  "success": true,
  "message": "성공 응답입니다.",
  "data": {
    "id": 1,
    "name": "홍길동"
  }
}
```

에러 응답:

```json
{
  "success": false,
  "code": 2003,
  "message": "요청한 리소스를 찾을 수 없습니다."
}
```

Validation 에러 응답 (`ValidationError`):

```json
{
  "success": false,
  "code": 2002,
  "message": "잘못된 요청입니다.",
  "errors": [
    { "field": "name", "message": "이름은 필수입니다." },
    { "field": "email", "message": "이메일 형식이 아닙니다." }
  ]
}
```

실제 필드 직렬화 순서는 `success → data → code → message → errors`이며,
`@JsonInclude(NON_NULL)`이 적용되어 있어 null 필드는 응답에서 빠집니다. 성공 응답에
`code`·`errors`가 없고, 데이터 없는 성공 응답에 `data`가 없는 이유입니다. JSON 키
순서 자체는 계약이 아니므로 파싱에는 영향이 없습니다.

## 페이지네이션

목록 API는 cursor 방식으로 확정했습니다 (`CursorPageResponse`, offset 방식은 새로
도입하지 않습니다).

```json
{
  "content": [],
  "nextCursor": 42,
  "hasNext": true,
  "size": 20
}
```

- `nextCursor`가 `null`이면 `hasNext`는 항상 `false`입니다.
- `size`는 요청한 페이지 크기가 아니라 실제로 반환된 `content`의 개수입니다.

## 인증

인증 스킴은 아직 Swagger에 정의되어 있지 않습니다. 세션 + HttpOnly 쿠키 방향으로
논의되고 있고(2026-07-28, 로그인은 실시간성 대응에 유리하다는 이유로 세션 방식 쪽에
무게가 실림), 세션 저장소를 MySQL로 할지 Redis로 할지는 아직 결정되지 않았습니다.
확정되는 대로 이 페이지와 [ADR](ADR)을 함께 갱신합니다.

## 멱등성 (설계 초안, 미구현)

노션 API 명세 초안에는 입찰 생성 요청(`POST /auction-items/{id}/bids`)에
`Idempotency-Key` 헤더(권장, 문자열)로 중복 입찰을 방지하는 설계가 있다. 아직
"초안" 단계이고 실제로 구현되지는 않았다.

## 계약 변경 시 확인 순서

1. 확정 명세인지 확인한다.
2. 프론트 화면, 백엔드 엔드포인트, 테스트에 미치는 영향을 찾는다.
3. 하위 호환성과 배포 순서를 정한다.
4. 서버·클라이언트·Swagger·이 문서를 함께 수정한다.
5. 통합 흐름을 검증한다.
