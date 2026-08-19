# 코드 컨벤션

<br>

## 백엔드

### 구조

- 도메인형 패키지 + `Controller → Service → Repository` ([백엔드 아키텍처](Architecture-Backend))
- 트랜잭션은 **Service 계층에서만** 관리합니다
- 의존성 주입은 **생성자 주입만** 씁니다 (필드 주입 금지)

<br>

### DTO

- Entity를 요청·응답 DTO로 그대로 쓰지 않습니다
- `record`로 작성하고 정적 팩토리 메서드(`from`, `of`)를 씁니다
- **같은 내용이어도 재사용하지 않고 분리합니다**
- 네이밍: `{도메인}{동작}RequestDto` / `{도메인}{동작}ResponseDto`
- `@Schema`로 필드 설명과 예시를 답니다

<br>

### Entity

- **정적 팩토리와 mutator는 DTO 단위로 받습니다.** `SellerProfile.from(User, SellerProfileCreateRequestDto)`처럼 request DTO 하나를 받아 내부에서 이름 기반으로 매핑합니다. 같은 타입(특히 `String`) 파라미터 여러 개로 풀어서 넘기지 않습니다 — Builder를 쓰는 이유(같은 타입 파라미터 순서 실수를 컴파일러가 못 잡는 문제)가 그대로 남기 때문입니다
- `BaseEntity`가 `created_at`, `updated_at`, `deleted_at`을 갖습니다

<br>

### 검증

- 필드 형식 검증은 Request DTO에서 Bean Validation으로. 컨트롤러 파라미터에 `@Valid` 필수
- 비즈니스 규칙 검증(권한, 상태 전이, 입찰 규칙)은 Service에서

<br>

### 예외

- `ApplicationException` + 도메인별 `ErrorType` enum(`status`, `code`, `message`) + `GlobalExceptionHandler`
- `e.printStackTrace()` 금지
- `System.out.println()` 금지

<br>

### 조회

다른 도메인 엔티티를 조회해 연관관계에 붙이거나 권한을 확인할 때는 `deleted_at IS NULL`로 거릅니다. soft delete를 지원하는 엔티티를 단순 `findById`로 조회하면 탈퇴·삭제된 행도 걸려서, 예를 들어 탈퇴한 회원의 userId로도 등록이 되는 문제가 생깁니다. `findByXxxAndDeletedAtIsNull` 같은 쿼리 메서드를 처음부터 만들어 씁니다.

<br>

### 문서화

- **Service의 public 메서드**에는 Javadoc(설명, 필요시 `@param`/`@return`/`@throws`)
- **Controller는 Javadoc 대신** 같은 도메인 `controller` 폴더의 `{도메인}Api` 인터페이스에 springdoc 어노테이션을 답니다
- **매핑 어노테이션(`@GetMapping` 등)은 인터페이스가 아니라 Controller 클래스에** 답니다.
- 엔드포인트별로 발생 가능한 주요 `ErrorType`을 `@ApiResponse`로 각각 명시합니다
- DTO·Repository·private 메서드는 이름만으로 충분하면 생략합니다
- 메서드 본문 안에는 숨겨진 제약이나 버그 우회처럼 코드만 봐서는 안 드러나는 이유가 아니면 인라인 주석을 달지 않습니다

<br>

### 네이밍

| 대상 | 규칙 | 예 |
| --- | --- | --- |
| 클래스·인터페이스 | PascalCase | `AuctionItemService` |
| 변수·메서드 | camelCase | `addBookmark()` |
| 상수 | UPPER_SNAKE | `MAX_BID_UNIT` |
| boolean | `is`/`has` 접두어 | `isClosed`, `hasWinner()` |
| 컬렉션 | 복수형 | `bids`, `auctionItems` |
| REST URL | kebab-case, 복수 명사 | `/api/v1/auction-rooms` |
| DB 테이블·컬럼 | snake_case, 복수 | `auction_items` |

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

---

[← 위키 홈으로](Home)
