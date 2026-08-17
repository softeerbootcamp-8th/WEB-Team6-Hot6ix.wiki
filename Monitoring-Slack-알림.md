# Slack 장애 알림

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 무엇을 보내나

운영에서 5xx가 나면 Slack Webhook으로 보냅니다 (이슈 #101).

| 무엇 | 파일 |
| --- | --- |
| logback appender | `global/alert/SlackAppender.java` |
| 발송 제한 | `global/alert/SlackRateLimiter.java` |

## 설정

| 키 | 기본값 | 비고 |
| --- | --- | --- |
| `app.alert.slack.webhook-url` | 빈 값 | 비어 있으면 안 보냅니다 |
| `app.alert.slack.cooldown-seconds` | `60` | 같은 알림이 쏟아지는 것을 막습니다 |

## 왜 rate limiter가 필요한가

장애는 보통 한 건이 아니라 초당 수십 건으로 옵니다. 그대로 보내면 채널이 잠기고, 정작 다음 장애를 못 봅니다. 그래서 **60초 쿨다운**을 뒀습니다.

## traceId를 함께 보낸다

알림만 받고 로그에서 그 요청을 찾을 수 없으면 소용이 없습니다. 그래서 요청 추적 ID를 알림에 넣었습니다. 자세한 내용은 [요청 추적 — traceId](Monitoring-요청-추적-traceId)에 있습니다.

> 이 필요는 8월 4일 전수조사에서 "5xx 알림은 붙였는데 알림을 받아도 로그에서 그 요청을 찾을 방법이 없다"로 처음 기록됐습니다.

## 어느 채널로 가나

**웹훅 URL이 채널을 결정합니다.** URL은 `SLACK_WEBHOOK_URL` 환경변수이고 비밀값이라 저장소와 위키에 두지 않습니다. 값이 비어 있으면 appender가 아예 붙지 않고, `prod` 프로파일에서만 켜집니다.

## 알림 형식

```
🚨 *[ERROR]* `BidStreamConsumer`
*시각*: 2026-08-17 03:06:44
*메시지*: 입찰 Stream 처리 실패: requestId=...
*예외*: `DataIntegrityViolationException: ... ← SQLIntegrityConstraintViolationException: ...`
*스택트레이스*:
```com.hot6ix.upbid... at com.hot6ix.upbid...```
```

- **예외는 원인을 끝까지 따라가서 한 줄로 잇습니다.** 맨 바깥 예외만 찍으면 `DataIntegrityViolationException`처럼 껍데기만 남고 실제 원인이 안 보입니다.
- **스택트레이스는 우리 패키지 프레임을 우선해서 고릅니다.** 앞에서 그냥 자르면 프록시와 프레임워크 프레임이 자리를 다 먹습니다.
- 로거 이름은 마지막 마디만 남깁니다.

## 쿨다운 단위

`SLACK_ALERT_COOLDOWN_SECONDS` 기본 60초이고, 같은 키의 알림은 그 사이에 한 번만 나갑니다. 키는 **로거 이름 + 메시지 + 예외 클래스 + 우리 패키지의 첫 프레임**입니다.

**도메인 키(itemId 등)를 일부러 넣지 않았습니다.** 넣으면 물품 100개가 한꺼번에 실패할 때 채널에 100줄이 쌓여서, 도배를 막으려고 둔 쿨다운이 무력해집니다. 어느 물품이었는지는 본문 메시지에 남습니다.

## 5xx는 두 번 가지 않습니다

접근 로그는 **5xx를 `error`가 아니라 `warn`으로** 남깁니다. `error`로 남기면 이 appender가 집어가서, 이미 예외를 잡아 알림을 보낸 `GlobalExceptionHandler`와 같은 실패로 두 번 알림이 갑니다.

## 아직 안 보내는 것

- **프론트에서 터진 에러는 아무도 모릅니다.** 브라우저 쪽 수집 경로가 없습니다
- **지표 기반 알림이 없습니다.** 마감 실패나 Stream 격리가 0이 아니게 되는 순간은 ERROR 로그가 있어야 알림이 갑니다
- 배포 직후에는 채널이 시끄러워질 수 있습니다. 알림 대상이 `GlobalExceptionHandler` 한 곳에서 서비스 코드의 `log.error` 여러 곳으로 늘어난 배포가 있었습니다. → [운영 중 대응 절차](Monitoring-운영-대응-절차)

---

[← 위키 홈으로](Home)
