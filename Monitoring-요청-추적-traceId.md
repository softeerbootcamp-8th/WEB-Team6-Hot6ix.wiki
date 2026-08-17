# 10.5 요청 추적 — traceId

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

## 남은 것

> **TODO(담당자)**: traceId를 응답 헤더로도 내려 주는지, 프론트에서 에러를 신고할 때 이 값을 쓸 수 있는지 적어 주세요. 그리고 SSE처럼 오래 열려 있는 연결에서는 traceId가 어떻게 다뤄지는지도요.

---

[← 위키 홈으로](Home)
