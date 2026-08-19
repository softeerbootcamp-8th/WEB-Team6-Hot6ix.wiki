# 백엔드 아키텍처

## 패키지 구조

도메인형 패키지 + `Controller → Service → Repository` 구조입니다.

```
com.hot6ix.upbid
├── global
│   ├── alert          Slack 알림 (SlackAppender, SlackRateLimiter)
│   ├── common
│   ├── config         Clock, Cache, Jpa, S3, Scheduling, Swagger, WebMvc
│   ├── event          DomainEvent, EventType, payload/, publisher/, listener/
│   ├── exception      ApplicationException, GlobalExceptionHandler
│   ├── interceptor
│   ├── logging        AccessLogFilter, TraceIdFilter
│   ├── metrics        ProcessSwapMetrics
│   ├── redis          RedisDelayQueue, RateLimiterRedisClient
│   ├── response       공통 응답 래퍼
│   └── session
└── domain
    ├── auction        경매방·경매물품, 마감 스케줄러, Redis store
    ├── auth           세션, 카카오 OAuth, SMS 인증
    ├── bid            입찰, Rate Limiter, Redis Stream Consumer
    ├── deal           낙찰 후보와 거래, 복구 러너
    ├── product        상품
    ├── sse            SSE 연결 관리, 이벤트 버퍼, Redis Pub/Sub
    ├── upload         S3 presigned URL
    └── user           회원
```

각 도메인은 `api / controller / service / repository / entity / dto / exception`으로 나뉩니다.

<br>

## 계층 규칙

| 규칙 | 내용 |
| --- | --- |
| 트랜잭션 | **Service 계층에서만** 관리합니다 |
| DTO | Entity를 요청·응답 DTO로 그대로 쓰지 않습니다. Request/Response를 분리하고 `record`로 작성합니다 |
| 검증 | 필드 형식은 DTO에서(Bean Validation), 권한·상태 전이·입찰 규칙은 Service에서 검증합니다 |
| 예외 | `ApplicationException` + 도메인별 `ErrorType` enum + `GlobalExceptionHandler` |
| 의존성 주입 | 생성자 주입만 사용합니다. 필드 주입 금지 |
| 연관관계 | 객체 참조를 사용합니다 |

<br>

## 이벤트

경매 과정에서 도메인 이벤트를 발행하고, Listener가 SSE로 내보냅니다.

```mermaid
flowchart LR
  S[Service] -->|커밋 후| P[DomainEventPublisher]
  P --> L[DomainEventSseListener]
  L --> R[(Redis Pub/Sub)]
  R --> E[SSE Emitter]
```

- 이벤트 발행은 **트랜잭션 커밋 이후**에 합니다 (`@TransactionalEventListener(AFTER_COMMIT)`)
- 이벤트 종류는 [SSE 이벤트 정의](SSE-이벤트-정의)에 있습니다

---

[← 위키 홈으로](Home)
