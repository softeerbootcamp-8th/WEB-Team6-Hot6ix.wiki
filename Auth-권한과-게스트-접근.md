# 인증 설계

> **상태**: 작성 중 · **담당**: 최서지
>
> Spring Security 없이 Interceptor와 커스텀 어노테이션으로 회원/비회원 인증을 구현한 과정입니다.

## 1. Interceptor 도입

인증 로직을 어디에 둘지 Filter와 Interceptor를 검토했습니다.

| 방안 | 특징 | 채택 |
|---|---|---|
| Servlet Filter | Servlet 레벨 동작, `HandlerMethod` 접근 불가 | ✗ |
| Spring MVC Interceptor | `HandlerMethod` 접근 가능, Spring Bean 주입 자연스러움 | ✓ |

Filter는 요청이 어떤 컨트롤러 메서드로 매핑되는지 알 수 없습니다. Interceptor는 `preHandle()`에서 `handler`를 `HandlerMethod`로 캐스팅하면 메서드 어노테이션을 읽을 수 있습니다. 이후 어노테이션 기반으로 접근 정책을 표현하려면 `HandlerMethod` 접근이 필수였기 때문에 Interceptor를 선택했습니다.

## 2. @LoginUserId — 세션에서 userId 주입

`AuthInterceptor`를 붙이고 나서, 세션에서 꺼낸 userId를 컨트롤러에 전달하는 방법이 필요했습니다.

가장 단순한 방법은 컨트롤러마다 `HttpServletRequest`를 받아 직접 꺼내는 것입니다.

```java
// @LoginUserId 없이 직접 꺼내는 방식
ResponseEntity<...> placeBid(HttpServletRequest request, ...) {
    Long userId = (Long) request.getAttribute(SessionKeys.USER_ID);
    return bidService.placeBid(userId, ...);
}

ResponseEntity<...> getMyPage(HttpServletRequest request, ...) {
    Long userId = (Long) request.getAttribute(SessionKeys.USER_ID);
    return userService.getMyPage(userId, ...);
}
```

인증이 필요한 API마다 동일한 세션 조회 코드가 반복됩니다. 세션 키(`SessionKeys.USER_ID`)가 바뀌면 모든 컨트롤러를 수정해야 합니다.

대신 `@LoginUserId` 어노테이션과 `ArgumentResolver`를 만들어, 컨트롤러는 `Long userId`만 선언하면 자동으로 주입되도록 했습니다.

```java
// @LoginUserId 적용 후
ResponseEntity<...> placeBid(@LoginUserId Long userId, ...);

ResponseEntity<...> getMyPage(@LoginUserId Long userId, ...);
```

`AuthInterceptor`가 세션에서 userId를 꺼내 `request` 속성에 저장해두고, `ArgumentResolver`는 그 값을 읽어 파라미터로 주입합니다. 세션을 두 번 조회하지 않습니다.

## 3. @GuestAllowed — 비회원 접근 허용

여기서 문제가 생겼습니다. 우리 서비스는 로그인하지 않아도 경매방을 조회하거나 SSE로 입찰 현황을 볼 수 있어야 합니다. 그런데 `AuthInterceptor`가 모든 요청에서 세션을 요구하면 비회원은 아무 API도 쓸 수 없습니다.

비회원 허용 API를 구분하는 방법을 검토했습니다.

| 방안 | 장점 | 단점 | 채택 |
|---|---|---|---|
| URL 패턴으로 구분 (WebMvcConfig) | 설정 한 곳에 집중 | 컨트롤러만 보고는 접근 정책 파악 불가, API 추가 시 설정 파일도 함께 수정 | ✗ |
| `@GuestAllowed` 어노테이션 | 인증 정책이 API 코드에 바로 보임, 추가·변경 시 한 곳만 수정 | — | ✓ |

`@GuestAllowed`를 API 인터페이스에 붙이면 코드에서 바로 접근 정책을 파악할 수 있습니다.

```java
// 회원만 — 어노테이션 없음
ResponseEntity<...> placeBid(@LoginUserId Long userId, ...);

// 비회원도 가능
@GuestAllowed
ResponseEntity<...> getRoom(...);

// 비회원도 가능하지만, 로그인했으면 userId도 알고 싶음
@GuestAllowed
ResponseEntity<...> getRoomWithContext(@LoginUserId Long userId, ...);
```

세 번째 케이스(`@GuestAllowed` + `@LoginUserId`)는 "로그인했으면 userId를 알고 싶고, 안 했어도 괜찮다"는 의미입니다. `AuthInterceptor`는 통과시키고, `ArgumentResolver`가 userId를 꺼내 주입합니다. 비로그인이면 null이 주입되고, 컨트롤러가 null을 확인해 로그인 여부에 따라 다른 응답을 내려줄 수 있습니다.

최종 흐름은 다음과 같습니다.

```
── AuthInterceptor (preHandle) ──────────────────────────

요청
  ↓
@GuestAllowed 있는가?
  ├─ 아니오
  │     ↓
  │   userId 없음 → 401
  │   userId 있음 → request attribute 세팅 후 통과
  │
  └─ 예
        ↓
    @LoginUserId 파라미터 있는가?
      ├─ 아니오 → 세션 확인 없이 즉시 통과
      └─ 예
              ↓
          userId 없음 → attribute 세팅 없이 통과
          userId 있음 → request attribute 세팅 후 통과

── ArgumentResolver (resolveArgument) ───────────────────

@LoginUserId 파라미터
  → request attribute에서 userId 꺼내 주입
    (attribute 없으면 null 주입)
```

---

[← 위키 홈으로](Home)



---

# 권한과 게스트 접근

> 아래는 **저장소 코드에서 확인한 사실**입니다. 담당자가 보완해 주세요.

## 두 개의 어노테이션

| 어노테이션 | 의미 |
| --- | --- |
| `@LoginUser` | 로그인한 회원을 주입받습니다 |
| `@GuestAllowed` | 비로그인도 허용합니다 |

> 처음에 `@AuthRequired`와 `@GuestAllowed` 중 무엇으로 할지 고민했고, **기본을 "로그인 필요"로 두고 예외만 표시하는** 쪽을 골랐습니다 ([데일리 스크럼 — 2026.07.29](스크럼-2026-07-29)). 빠뜨렸을 때 열리는 것이 아니라 닫히는 방향이라 안전합니다.

## 게스트가 할 수 있는 것

| 동작 | 게스트 |
| --- | --- |
| 공유 링크로 경매방 조회 | ✅ |
| 물품 목록·상세 조회 | ✅ |
| SSE 구독 (실시간 화면 보기) | ✅ |
| **입찰** | ❌ 로그인 필요 |
| 참여자로 기록 | ❌ |

**게스트가 방까지는 들어오고 입찰에서만 막힙니다.** 이것이 "둘러보는 동안은 로그인이 필요 없다"는 서비스 가치를 지탱하는 경계입니다. ([데일리 스크럼 — 2026.07.22](스크럼-2026-07-22))

비로그인 유저에게 게스트 프로필은 주지 않습니다. 내부에서 상호작용하는 것이 없기 때문입니다.

## 입찰에 필요한 조건

로그인만으로는 부족합니다.

| 조건 | 위반 시 |
| --- | --- |
| 로그인 | 401 |
| 경매방 입장 약관 동의 | `TERMS_NOT_AGREED` (7008, 403) |
| 판매자 본인이 아닐 것 | `SELLER_CANNOT_BID` (7007, 403) |

약관 동의는 `auction_participants`에 `agreed_at`과 `terms_version`으로 남습니다.

## 공개 URL은 숫자 PK가 아니다

경매방 공개 조회는 `auction_room_id`가 아니라 **`share_code`**(varchar 32)로 합니다. 숫자 PK를 그대로 노출하면 남의 경매방을 순서대로 열어 볼 수 있기 때문입니다 (이슈 #167 / PR #196).

## 프론트는 권한을 보장하지 않는다

루트 `CLAUDE.md`에 적힌 원칙입니다.

> 프론트는 화면 제어만으로 권한을 보장하지 않고, **백엔드는 실제 권한을 검증한다.**

버튼을 숨기는 것은 UX이고, 실제 차단은 서버에서 합니다.

## 다른 도메인 엔티티를 조회할 때

`BaseEntity`를 상속하는(soft delete를 지원하는) 엔티티를 단순 `findById`로 조회하면 **탈퇴·삭제된 행도 걸립니다.** 예를 들어 탈퇴한 회원의 userId로도 등록이 됩니다.

그래서 `findByXxxAndDeletedAtIsNull` 같은 쿼리 메서드를 씁니다.

## 남은 것

> **TODO(인증 담당)**: 판매자 전용 엔드포인트를 어떻게 구분하는지(별도 어노테이션인지 서비스 내 검증인지), 그리고 SSE 구독에서 세션이 만료되면 어떻게 되는지 적어 주세요.

---

[← 위키 홈으로](Home)
