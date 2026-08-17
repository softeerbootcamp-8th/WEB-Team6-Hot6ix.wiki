# 10.3 로그 수집 — Loki

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 구조

**앱이 직접 Loki로 보냅니다.** 앱 서버에 수집기 컨테이너(Promtail 등)를 띄우지 않습니다.

```gradle
implementation 'com.github.loki4j:loki-logback-appender:2.0.0'
```

`build.gradle` 주석 그대로입니다.

> 로그를 측정 EC2의 Loki로 보낸다 (이슈 #332). 앱이 직접 보내는 방식이라 앱 서버에 수집기 컨테이너를 띄우지 않는다 — **여유 메모리가 214MB뿐이라 그럴 자리가 없다.**

## 켜고 끄기

`logback-spring.xml`이 `springProperty`로 `app.logging.loki.url`을 읽어 갑니다.

| 조건 | 동작 |
| --- | --- |
| `LOKI_URL`이 비어 있음 | **appender가 아예 안 켜집니다.** 지금과 동작이 같습니다 |
| `LOKI_URL` + `SPRING_PROFILES_ACTIVE`에 `loki` | 로그가 나갑니다 |

> **둘 다 채워야 로그가 나갑니다.** 그리고 측정 EC2에 Loki를 먼저 띄운 뒤에 넣습니다. **안 뜬 주소로 보내기 시작하면 앱이 기동에 실패할 수 있습니다.**

## 로그 레벨

| 프로필 | root | `com.hot6ix.upbid` |
| --- | --- | --- |
| local | info | **debug** (+ `org.hibernate.SQL: debug`) |
| prod | info | info |
| perf | warn | **warn** |

perf에서 내리는 이유는 `DomainEventSseListener`가 입찰 1건마다 한 줄을 **응답 경로 안에서** 쓰기 때문입니다. 안 내리면 재는 대상에 로그 출력이 섞입니다.

local에서 `debug`인 이유는 자주 발생하는 정상 동작(SSE 연결·종료, 마감 건너뜀)을 개발 중에 그대로 보기 위해서입니다. prod는 info라 조용합니다.

## 요청 추적

로그 패턴에 traceId가 들어갑니다.

```yaml
logging:
  pattern:
    correlation: "%correlationId{traceId(8)}"
```

자세한 내용은 [10.5 요청 추적 — traceId](Monitoring-요청-추적-traceId)에 있습니다.

## 관련 필터

| 무엇 | 파일 |
| --- | --- |
| 접근 로그 | `global/logging/AccessLogFilter.java` |
| traceId 주입 | `global/logging/TraceIdFilter.java` |

## 남은 것

> **TODO(담당자)**: Loki에 붙는 라벨과, Grafana에서 자주 쓰는 LogQL 쿼리를 몇 개 적어 주세요.

---

[← 위키 홈으로](Home)
