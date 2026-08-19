# 로그 수집 (Loki)

> 앱이 Loki 로 로그를 직접 보냅니다. 앱 서버에 수집기 컨테이너를 띄우지 않는데, **여유 메모리가 214MB 뿐이라 그럴 자리가 없었습니다.**
>
> **그래서 이 문서의 절반은 "로그를 보내다가 앱을 죽이지 않는 방법"입니다. 못 보낸 로그가 힙에 쌓이면 바로 Full GC 정지로 이어집니다.**

<br>

## 구조

앱이 직접 Loki로 보냅니다. 앱 서버에 수집기 컨테이너(Promtail 등)를 띄우지 않습니다.

```gradle
implementation 'com.github.loki4j:loki-logback-appender:2.0.0'
```

`build.gradle` 주석 그대로입니다.

> 로그를 측정 EC2의 Loki로 보낸다 (이슈 #332). 앱이 직접 보내는 방식이라 앱 서버에 수집기 컨테이너를 띄우지 않는다 — **여유 메모리가 214MB뿐이라 그럴 자리가 없다.**

<br>

## 켜고 끄기

`logback-spring.xml`이 `springProperty`로 `app.logging.loki.url`을 읽어 갑니다.

| 조건 | 동작 |
| --- | --- |
| `LOKI_URL`이 비어 있음 | **appender가 활성화되지 않습니다.** 지금과 동작이 같습니다 |
| `LOKI_URL` + `SPRING_PROFILES_ACTIVE`에 `loki` | 로그가 나갑니다 |

> **두 값을 모두 설정해야 로그가 전송됩니다.** 측정 EC2에서 Loki가 준비된 뒤 URL을 설정합니다. **연결할 수 없는 주소를 설정하면 애플리케이션 기동이 실패할 수 있습니다.**

<br>

## 로그 레벨

| 프로필 | root | `com.hot6ix.upbid` |
| --- | --- | --- |
| local | info | **debug** (+ `org.hibernate.SQL: debug`) |
| prod | info | info |
| perf | warn | **warn** |

perf에서 내리는 이유는 `DomainEventSseListener`가 입찰 1건마다 한 줄을 **응답 경로 안에서** 쓰기 때문입니다. 안 내리면 재는 대상에 로그 출력이 섞입니다.

local에서 `debug`인 이유는 자주 발생하는 정상 동작(SSE 연결·종료, 마감 건너뜀)을 개발 중에 그대로 보기 위해서입니다. prod는 info라 조용합니다.

<br>

## 요청 추적

로그 패턴에 traceId가 들어갑니다.

```yaml
logging:
  pattern:
    correlation: "%correlationId{traceId(8)}"
```

자세한 내용은 [요청 추적 (traceId)](Monitoring-요청-추적-traceId)에 있습니다.

<br>

## traceId 와 접근 로그를 넣는 곳

| 무엇 | 파일 |
| --- | --- |
| 접근 로그 | `global/logging/AccessLogFilter.java` |
| traceId 주입 | `global/logging/TraceIdFilter.java` |

<br>

## 라벨

`logback-spring.xml`의 `<labels>`에 셋만 있습니다.

| 라벨 | 값 |
| --- | --- |
| `app` | `upbid` |
| `host` | `${HOSTNAME}` (컨테이너 호스트명). 인스턴스를 늘리면 이 값으로 갈립니다 |
| `level` | 로그 레벨 |

`traceId`는 라벨이 아닙니다. 값마다 시계열이 새로 생겨서 Loki가 감당하지 못합니다. 대신 loki4j의 기본 `structuredMetadata`가 `*=%mdc`라 **MDC 값 전체가 포함되고**, 본문 패턴에도 `[%mdc{traceId:-}]`로 들어갑니다.

> **라벨은 줄바꿈으로 나눕니다. 쉼표가 아닙니다.** loki4j 2.0의 기본 `pairSeparator`가 `regex:\n|\r`라, 한 줄에 쉼표로 이어 쓰면 기동할 때 예외가 나고 앱이 뜨지 않습니다. 들여쓰기도 키에 섞이므로 왼쪽에 붙여 씁니다.

<br>

## 자주 쓰는 LogQL

```
{app="upbid", level="ERROR"}                     에러만. 슬랙으로 나간 것과 같습니다
{app="upbid"} |= "8f3c1a2b"                      traceId 하나로 요청 하나를 따라갑니다
{app="upbid"} |= "요청 - " |= "POST /api/v1/auction-items"   특정 엔드포인트의 접근 로그
{app="upbid", level="WARN"} |= "요청 - "          5xx 응답. 5xx는 warn으로 남깁니다
{app="upbid"} |= "물품 마감 실행"                  마감이 언제 몇 ms 지연으로 돌았는지
{app="upbid"} |= "마감 예약을 못 읽는다"            Redis 단절 구간
sum(count_over_time({app="upbid", level="ERROR"}[5m]))      5분간 에러 수
```

`host` 라벨을 붙이면 인스턴스별로 가릴 수 있습니다(`{app="upbid", host="..."}`).

<br>

## 앱을 지키는 자리

Loki가 죽거나 느려지면 못 보낸 로그가 앱 힙에 쌓입니다. 배포 서버는 힙이 490MB인데 이미 스왑을 쓰고 있어서, 여기서 메모리를 더 먹으면 바로 Full GC 정지로 이어집니다([JVM 메모리와 Swap, Full GC](Performance-JVM-메모리-GC)). 그래서 큐를 기본값보다 훨씬 작게 잡고 **넘치면 버립니다.** 버려도 콘솔에는 남습니다.

| 설정 | 값 | 왜 |
| --- | --- | --- |
| `sendQueueMaxBytes` | 8 MB | 기본값(수십 MB)이면 힙을 위협합니다 |
| `maxBytes` | 1 MB | 큐가 배치의 5배 이상이어야 경고가 안 납니다. 큐를 키우는 대신 배치를 줄였습니다 |
| `maxItems` | 1,000 | 접근 로그 한 줄이 150B 남짓이라 대개 이 조건이 먼저 걸립니다 |

<br>

## 정리

| | |
| --- | --- |
| 왜 앱이 직접 보내나 | 앱 서버 여유 메모리가 214MB 뿐이라 수집기 컨테이너를 띄울 자리가 없었습니다 |
| 켜는 조건 | `LOKI_URL` 과 `loki` 프로필이 **둘 다** 있어야 나갑니다. 하나만 있으면 appender 가 안 붙습니다 |
| 라벨 셋 | `app`, `host`, `level` 뿐입니다. `traceId` 는 값마다 시계열이 생겨서 라벨로 안 씁니다 |
| 기동을 막았던 것 | 라벨을 쉼표로 이어 쓰면 예외가 나고 앱이 안 뜹니다. loki4j 2.0 의 기본 구분자가 줄바꿈입니다 |
| 앱을 지키는 자리 | 큐를 8MB 로 작게 잡고 넘치면 버립니다. 버려도 콘솔에는 남습니다 |
| perf 에서 warn 인 이유 | `DomainEventSseListener` 가 입찰 1건마다 응답 경로 안에서 한 줄을 씁니다 |

---

[← 위키 홈으로](Home)
