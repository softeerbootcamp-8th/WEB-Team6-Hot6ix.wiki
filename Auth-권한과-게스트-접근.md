# 인증 설계

> Spring Security 없이 Interceptor와 커스텀 어노테이션으로 회원/비회원 인증을 구현한 과정입니다.

## 1. Interceptor 도입

인증 로직을 어디에 둘지 Filter와 Interceptor를 검토했습니다.

| 방안 | 특징 | 채택 |
|---|---|---|
| Servlet Filter | Servlet 레벨 동작, `HandlerMethod` 접근 불가 | ✗ |
| Spring MVC Interceptor | `HandlerMethod` 접근 가능, Spring Bean 주입 자연스러움 | ✓ |

Filter는 요청이 어떤 컨트롤러 메서드로 매핑되는지 알 수 없습니다. Interceptor는 `preHandle()`에서 `handler`를 `HandlerMethod`로 캐스팅하면 메서드 어노테이션을 읽을 수 있습니다. 이후 어노테이션 기반으로 접근 정책을 표현하려면 `HandlerMethod` 접근이 필수였기 때문에 Interceptor를 선택했습니다.

<br>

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

<br>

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
