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
| 의존성 주입 | 생성자 주입만 씁니다. 필드 주입 금지 |
| OSIV | **off.** 컨트롤러는 DTO만 반환하고 Service에서 트랜잭션을 끝내므로 OSIV의 장점이 없습니다 |
| 연관관계 | 객체 참조를 씁니다. 어떤 경우에 id 참조가 유리한지 설계 단계에서 판단할 수 없어, 일단 객체 참조로 하고 문제가 생기면 리팩터링하기로 했습니다 ([데일리 스크럼 2026.07.27](스크럼-2026-07-27)) |

<br>

## 문서화 규칙

- **Service의 public 메서드**에는 Javadoc을 답니다 (설명, 필요시 `@param`/`@return`/`@throws`)
- **Controller는 Javadoc 대신** 같은 도메인 `controller` 폴더의 `{도메인}Api` 인터페이스에 springdoc 어노테이션(`@Tag`, `@Operation`, `@ApiResponse`)을 선언합니다
- **매핑 어노테이션(`@GetMapping` 등)은 인터페이스가 아니라 Controller 클래스에 답니다.** 인터페이스는 API 명세, Controller는 실제 엔드포인트 설정을 담당합니다

<br>

## 이벤트

상태 변경은 도메인 이벤트로 발행하고, 리스너가 SSE로 내보냅니다.

```mermaid
flowchart LR
  S[Service] -->|커밋 후| P[DomainEventPublisher]
  P --> L[DomainEventSseListener]
  L --> R[(Redis Pub/Sub)]
  R --> E[SSE Emitter]
```

- 이벤트 발행은 **트랜잭션 커밋 이후**에 합니다 (`@TransactionalEventListener(AFTER_COMMIT)`)
- payload에는 화면 표시에 필요한 데이터를 싣습니다. 멘토 기준("발행 당시 데이터가 필요하면 다 싣고, 처리 시점 데이터가 필요하면 ID만")과 대조한 결과입니다
- 이벤트 종류는 [SSE 이벤트 정의](SSE-이벤트-정의)에 있습니다

<br>

## 배경 작업

| 무엇 | 어디 |
| --- | --- |
| 마감 예약 실행 | `auction/scheduler/AuctionClosePoller`, `RedisAuctionCloseScheduler` |
| 마감 임박 알림 | `auction/scheduler/ItemClosingSoonPoller` |
| 경매방 자동 종료 | `auction/scheduler/AuctionRoomIdleCloseRunner` |
| 재시작 복구 | `auction/scheduler/AuctionRecoveryRunner`, `auction/store/AuctionRedisSeedRecoveryRunner` |
| 입찰 영속화 | `bid/stream/BidStreamConsumer` |
| 낙찰 복구 | `deal/recovery/` |

여러 인스턴스에서 중복 실행되지 않도록 **ShedLock**으로 잠급니다.

---

[← 위키 홈으로](Home)
