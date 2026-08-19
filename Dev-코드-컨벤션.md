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

### REST API

수정 API의 PATCH/PUT은 mutator의 실제 동작을 보고 정합니다. "이름이 수정이니까 PATCH"로 기본값을 정하지 않습니다.

- mutator가 생략된 필드를 기존 값으로 유지하지 않고 요청 값(대개 `null`)으로 덮어쓴다면 그건 **PUT**(전체 교체)입니다
- 부분 병합으로 만들 거면 mutator에 null 가드를 명시적으로 두고, 전체 교체로 만들 거면 필수 필드를 request DTO에서 `@NotBlank` 등으로 강제합니다

<br>

### 문서화

- **Service의 public 메서드**에는 Javadoc(설명, 필요시 `@param`/`@return`/`@throws`)
- **Controller는 Javadoc 대신** 같은 도메인 `controller` 폴더의 `{도메인}Api` 인터페이스에 springdoc 어노테이션을 답니다
- **매핑 어노테이션(`@GetMapping` 등)은 인터페이스가 아니라 Controller 클래스에** 답니다. `{도메인}Api`에는 `org.springframework.web.bind.annotation.*Mapping` import가 하나도 없어야 합니다
- 엔드포인트별로 발생 가능한 주요 `ErrorType`을 `@ApiResponse`로 각각 명시합니다
- DTO·Repository·private 메서드는 이름만으로 충분하면 생략합니다
- 메서드 본문 안에는 숨겨진 제약이나 버그 우회처럼 코드만 봐서는 안 드러나는 이유가 아니면 인라인 주석을 달지 않습니다

> PR #16 최초 구현 때는 매핑 어노테이션까지 인터페이스에 몰아넣었다가, **리뷰어 두 명이 독립적으로 같은 지적**을 해서 Controller로 옮겼습니다. 인터페이스는 API 명세, Controller는 실제 엔드포인트 설정을 담당해야 한다는 것입니다.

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

---

[← 위키 홈으로](Home)
