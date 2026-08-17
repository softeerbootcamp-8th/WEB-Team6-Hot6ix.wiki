# 요청 추적 — traceId

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 왜 필요한가

5xx Slack 알림을 붙였는데 **알림을 받아도 로그에서 그 요청을 찾을 방법이 없었습니다.** 8월 4일 전수조사에서 기록된 항목입니다.

## 구조

```mermaid
flowchart LR
  R[요청] --> T[TraceIdFilter<br/>MDC 에 traceId 주입]
  T --> A[AccessLogFilter]
  A --> C[Controller → Service]
  C --> L[로그 한 줄마다<br/>traceId 포함]
  C -->|5xx| S[Slack 알림<br/>traceId 포함]
  L --> K[(Loki)]
```

| 무엇 | 파일 |
| --- | --- |
| traceId 발급·주입 | `global/logging/TraceIdFilter.java` |
| 접근 로그 | `global/logging/AccessLogFilter.java` |

## 로그 패턴

```yaml
logging:
  pattern:
    correlation: "%correlationId{traceId(8)}"
```

traceId 앞 **8자리**만 찍습니다. 한 줄이 길어지는 것보다 눈으로 대조할 수 있는 길이가 낫다고 봤습니다.

## 쓰는 법

1. Slack 알림에서 traceId를 복사합니다
2. Grafana의 Loki에서 그 값으로 검색합니다
3. 그 요청이 지나간 로그가 전부 나옵니다

## 응답 헤더로도 내려갑니다

`TraceIdFilter`가 MDC에 심는 것과 같은 값을 **`X-Trace-Id` 응답 헤더로도 내려 줍니다.** UUID에서 하이픈을 뺀 앞 8자입니다.

```java
MDC.put(TRACE_ID, traceId);
response.setHeader(TRACE_ID_HEADER, traceId);
```

그래서 **프론트에서 에러를 신고할 때 이 값을 그대로 쓸 수 있습니다.** 응답 헤더에서 읽어 화면이나 에러 리포트에 붙이면, 서버 쪽에서 `{app="upbid"} |= "<그 값>"` 한 줄로 그 요청이 남긴 로그를 전부 모을 수 있습니다. 다만 **프론트가 아직 이 헤더를 읽지 않습니다.**

**필터 순서가 `HIGHEST_PRECEDENCE`입니다.** 다른 필터가 남기는 로그에도 traceId가 붙게 하려는 것입니다. 그리고 `finally`에서 MDC를 지웁니다. 톰캣이 스레드를 재사용하므로 지우지 않으면 다음 요청 로그에 이전 traceId가 남습니다.

## 요청 스레드를 벗어나면 붙지 않습니다

MDC는 스레드에 매인 값이라, **요청 스레드 밖에서 도는 것에는 traceId가 없습니다.**

| 어디 | traceId |
| --- | --- |
| 컨트롤러부터 서비스, 리포지토리까지 | 붙습니다 |
| SSE 전송 (`sse-dispatch`, 가상 스레드) | **없습니다** |
| 입찰 Stream 컨슈머, 마감 폴러, 재동기화 | **없습니다** |

**그래서 입찰 한 건을 끝까지 한 값으로 따라갈 수 없습니다.** 입찰 API 응답까지는 traceId로 묶이지만, 그 뒤 MySQL 반영과 SSE 전파는 다른 스레드에서 돌아 별도로 찾아야 합니다. 이 구간은 `requestId`(멱등 키)와 `itemId`로 잇습니다. → [주요 데이터 흐름](Architecture-주요-데이터-흐름)

## SSE 구독 요청은 접근 로그에서 빠집니다

구독 요청 자체에도 traceId가 붙지만 **접근 로그는 남기지 않습니다.** 이 필터는 연결이 끊길 때 비로소 끝나서 걸린 시간이 "응답까지"가 아니라 "연결이 살아 있던 시간"으로 찍히고, 한 시간 붙어 있었으면 3,600,000ms짜리 줄이 남아 응답 시간 통계를 통째로 망가뜨립니다. 접속과 종료는 `RoomSseManager`가 따로 남깁니다.

`/actuator`도 같은 이유로 빼 두었습니다. Prometheus가 5초마다 긁어서 그것만으로 하루 17,000줄이 쌓입니다.

---

[← 위키 홈으로](Home)
