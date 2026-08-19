# 팀원 및 역할

## 팀원

| 이름 | GitHub | 주요 담당 |
| --- | --- | --- |
| 기승민 | [@KiSeungMin](https://github.com/KiSeungMin) | 팀장, 경매 생명주기·마감 스케줄링, DB·락 병목 분석, 부하 측정·JVM GC, Figma·프론트 기반 |
| 김원기 | [@cylin0201](https://github.com/cylin0201) | 도메인 이벤트, 낙찰·거래, 결과 화면, AWS 배포, Redis 운영 |
| 정우재 | [@Woojae-Jeong](https://github.com/Woojae-Jeong) | CI/CD, 회원·Redis Session, 인증 화면, SSE 집계·성능 측정 |
| 최서지 | [@choiseoji](https://github.com/choiseoji) | 공통 계약, 회원·인증, SSE 연결·복구·멀티 인스턴스 대응 |
| 최한기 | [@choicold](https://github.com/choicold) | 입찰·리더보드, 이미지 업로드, Redis Stream, 실시간 상태 동기화 |

처음 나눈 도메인 역할에 프로젝트를 진행하며 맡은 작업을 더해 정리했습니다. 아래 PR은 각 작업의 흐름을 확인하기 좋은 대표 사례입니다.

<br>

## 대표 기술 문제 한눈에 보기

| 팀원 | 대표 문제 1 | 대표 문제 2 |
| --- | --- | --- |
| 기승민 | 재시작·다중 인스턴스에서도 마감 예약을 잃지 않는 방법 | 성능 측정값을 신뢰할 수 있는 조건과 JVM 정지 원인 판별 |
| 김원기 | 마감 이후 낙찰 후보·차순위 거래를 일관되게 이어가는 방법 | 조회 폭주에 캐시를 어디까지 적용할지 결정하는 방법 |
| 정우재 | 다중 서버에서 로그인 세션을 안전하게 공유하는 방법 | 여러 서버의 비로그인 시청자까지 실시간 집계하는 방법 |
| 최서지 | 재연결·서버 이동에도 SSE 이벤트 순서를 복구하는 방법 | 느린 SSE 구독자를 격리하면서 유실을 복구하는 방법 |
| 최한기 | Hot Item 입찰 판정을 DB 락 밖으로 옮기면서 영속성을 지키는 방법 | HTTP·SSE 순서가 바뀌어도 라이브 화면을 수렴시키는 방법 |

아래 항목은 PR 작성 이력과 기술 문서에서 확인되는 판단만 같은 형식으로 정리했습니다. 공동 설계 영역을 한 사람의 단독 결정으로 표현하지 않고, 구현 목록보다 **어떤 문제에서 어떤 선택을 했고 무엇으로 확인했는지**에 초점을 맞췄습니다.

<br>

## 팀원별 대표 기술 문제

### 기승민

#### 대표 문제 1 (재시작·다중 인스턴스에서도 마감 예약을 잃지 않는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | JVM 메모리 예약은 서버가 재시작되면 사라지고, 서버가 두 대면 같은 물품을 두 번 마감했습니다. Redis 예약 자체가 유실될 때의 복구 경로도 필요했습니다. |
| 본인이 내린 결정 | 실행 시각을 score로 둔 Redis ZSET 지연 큐를 사용하고, Lua의 원자적 claim과 visibility timeout으로 작업 소유권을 관리했습니다. Redis 큐는 DB의 진행 중 물품을 주기적으로 읽어 복구하고, ShedLock은 결과의 정확성보다 중복 전체 조회를 막는 용도로만 뒀습니다. |
| 구현 | `RedisDelayQueue`, 마감 Poller·Scheduler, DB 재동기화 Runner와 지표를 연결하고 재동기화 조회에 `(status, end_at)` 인덱스를 적용했습니다. |
| 검증 결과 | 로컬 2개 인스턴스에서 기존에는 물품 12개가 모두 중복 마감됐지만 전환 후 중복 마감이 0개였습니다. 큐 Key 삭제 뒤 재시작 복구, Redis 30초 중단 뒤 밀린 알림 복구도 확인했습니다. |
| PR / Discussion | [마감 예약 문서](실시간-경매-마감-예약과-스케줄링) · [PR #306](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306) · [PR #317](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/317) |

#### 대표 문제 2 (성능 측정값을 신뢰할 수 있는 조건과 JVM 정지 원인 판별)

| 항목 | 내용 |
| --- | --- |
| 상황 | 부하 발생기 선병목, 설정 미반영과 워밍업 차이가 개선처럼 보였고, 운영에서는 Full GC가 애플리케이션을 20.8초 멈췄습니다. 숫자를 내는 것보다 어떤 숫자를 버려야 하는지가 먼저였습니다. |
| 본인이 내린 결정 | 앱·DB·부하 발생기의 자원 한도와 실행 순서를 고정하고, 락·커넥션·JVM·호스트 스왑을 분리 계측했습니다. 적용되지 않은 설정이나 표본이 부족한 p95는 결과에서 제외하고, GC는 `vmstat`·cgroup·장시간 old gen 추세로 교차 검증했습니다. |
| 구현 | Docker 기반 k6·Prometheus·Grafana 측정 환경, 실행 결과 계약 검사, JFR·메모리·스왑 수집과 SSE 장시간 측정 시나리오를 구성했습니다. |
| 검증 결과 | SSE 400개를 60분 유지한 실험으로 단순 연결 누수 가설을 기각했고, 13.8시간 추적과 호스트 스왑 지표로 20.8초 Full GC의 조건을 좁혔습니다. 설정이 실제 배포에 없던 비교값은 공개 문서에서도 무효 처리했습니다. |
| PR / Discussion | [부하 테스트 전략](Performance-부하-테스트-전략) · [JVM 메모리·GC](Performance-JVM-메모리-GC) · [PR #245](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/245) · [Discussion #394](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/discussions/394) |

<br>

### 김원기

#### 대표 문제 1 (마감 이후 낙찰 후보·차순위 거래를 일관되게 이어가는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 경매의 `SOLD`와 실제 거래의 성사·실패는 다른 상태이고, 1순위 거래가 실패하면 탈퇴자를 건너뛰어 다음 후보에게 권한을 넘겨야 했습니다. 마감 이벤트 유실이나 중복 호출에도 후보가 빠지거나 두 번 생기면 안 됐습니다. |
| 본인이 내린 결정 | 마감 커밋 뒤 입찰 이력으로 후보 스냅샷을 한 번 생성하고, 현재 권한자는 별도 컬럼으로 저장하지 않고 후보의 순위와 상태에서 계산했습니다. 후보 생성은 물품 행 락으로 멱등하게 만들고, 실패한 비동기 생성은 복구 Runner가 다시 실행하도록 분리했습니다. |
| 구현 | 도메인 이벤트와 `DealCandidateService`, `INSERT ... SELECT` 후보 생성, 거래 상태 전이·차순위 조회, 마감 후 Listener와 복구 Runner를 결과 화면까지 연결했습니다. |
| 검증 결과 | MySQL Testcontainers와 서비스 테스트로 동일 입찰자의 최고가 한 행, 연속 순위, 탈퇴자 제외, 중복 award 방지와 차순위 승계를 검증했습니다. `READ COMMITTED` 적용 전후에는 후보 5명 기준 `bids`·`users`의 공유 레코드 락이 6개씩 걸리던 상태가 0개가 되는 것도 확인했습니다. |
| PR / Discussion | [낙찰 후보와 거래](Database-낙찰-후보와-거래) · [PR #43](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/43) · [PR #257](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/257) |

#### 대표 문제 2 (조회 폭주에 캐시를 어디까지 적용할지 결정하는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 링크와 QR 공개 직후 경매방 조회가 몰렸지만, 캐시를 붙이면 실시간 가격과 사용자별 권한이 오래되거나 다른 사용자에게 섞일 수 있었습니다. Redis 장애 때 캐시 조회가 요청마다 5초를 기다리는 문제도 있었습니다. |
| 본인이 내린 결정 | 캐시 전 부하 시나리오를 먼저 만들고, 방의 공통 기본 정보만 캐시했습니다. 현재가·상태·리더보드와 `isOwner`·약관 동의 여부는 제외하고, 무효화는 트랜잭션 커밋 뒤에 수행했습니다. 캐시는 Redis 단절 시 즉시 DB로 우회하도록 명령 대기를 거절했습니다. |
| 구현 | 경매 결과·공개 조회 캐시 계층, 커밋 후 무효화, Redis fail-fast 설정과 k6 조회 폭주 시나리오를 구성했습니다. |
| 검증 결과 | 로컬 초당 1,600요청에서 방 조회 p95가 191.0ms에서 160.7ms, MySQL CPU 최대가 51.2%에서 35.2%로 낮아졌습니다. 배포에서는 초당 300요청까지 p95가 약 21ms라 현재 병목이 아님을 확인했고, Redis 단절 지연은 5.05초에서 0.01초로 줄였습니다. |
| PR / Discussion | [결과 조회 캐싱 전후](Performance-결과-조회-캐싱) · [Issue #320](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/issues/320) · [PR #331](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/331) |

<br>

### 정우재

#### 대표 문제 1 (다중 서버에서 로그인 세션을 안전하게 공유하는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 로컬 `HttpSession`은 요청이 다른 서버로 가면 로그인 상태를 찾지 못했습니다. Redis로 옮기면 직렬화 호환성, 저장 실패 시점과 DB 트랜잭션 범위, 공개 API의 불필요한 네트워크 조회가 새 문제가 됐습니다. |
| 본인이 내린 결정 | 사용하지 않는 principal 인덱스를 만들지 않는 `RedisSessionRepository`를 선택하고, `PendingSignup`의 타입 복원을 위해 타입 정보가 있는 JSON 직렬화를 사용했습니다. `FlushMode.IMMEDIATE`로 성공 응답 전에 저장 실패를 드러내되, Redis 실패 때문에 이미 생성된 사용자를 롤백해 DB 커넥션을 오래 잡지는 않도록 했습니다. |
| 구현 | Spring Session Redis 설정, 세션 직렬화, 로그인·회원가입·로그아웃 흐름과 `@GuestAllowed`·`@LoginUserId` 조합에 따른 세션 조회 생략을 구현했습니다. |
| 검증 결과 | 직렬화 왕복에서 `PendingSignup`이 `LinkedHashMap`이 아니라 원래 타입과 값으로 복원되는지 확인했습니다. 인터셉터 테스트로 공개 API의 세션 조회 생략과 선택적 사용자 주입 세 경우를 각각 검증했습니다. |
| PR / Discussion | [Redis Session 전환](인메모리-세션에서-Redis-Session으로-전환) · [PR #321](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/321) |

#### 대표 문제 2 (여러 서버의 비로그인 시청자까지 실시간 집계하는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 참여자 수에는 로그인하지 않은 시청자도 포함해야 했고, 여러 서버가 가진 로컬 SSE 연결 수를 합쳐야 했습니다. 비정상 종료된 연결이나 서버의 값이 Redis에 남으면 숫자가 계속 틀어질 수 있었습니다. |
| 본인이 내린 결정 | 경매 규칙에 쓰지 않는 보조 지표라는 성격에 맞춰 고유 사용자 대신 활성 SSE 커넥션 수를 집계했습니다. Redis에 서버별 값을 두고 Lua로 증감·합산하며, heartbeat에서 실제 로컬 절대값으로 보정하고 TTL이 지난 서버 값은 제외했습니다. |
| 구현 | 서버 식별자, 참여자 수 Publisher·Subscriber, Redis Lua와 heartbeat 보정, 방 종료 정리와 관련 지표를 연결했습니다. |
| 검증 결과 | 실제 Redis 테스트에서 두 서버의 값을 합산하고 감소·만료·방 종료를 처리하는지 확인했습니다. 로컬 동시 구독 테스트에서는 16개 스레드로 64개 연결을 만들어 집계가 64와 일치했고, 죽은 연결이 heartbeat 뒤 제거되는 것도 검증했습니다. 전체 팬아웃 성능의 공개 비교값은 아직 없어 기능·정합성 테스트 결과로만 표현했습니다. |
| PR / Discussion | [SSE 참여자 수 집계](경매방-참여자-수-집계) · [PR #344](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/344) · [PR #362](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/362) |

<br>

### 최서지

#### 대표 문제 1 (재연결·서버 이동에도 SSE 이벤트 순서를 복구하는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 인메모리 버퍼와 이벤트 ID는 서버마다 달라 다른 인스턴스로 재연결하면 놓친 이벤트를 복구할 수 없었습니다. `INCR`과 `PUBLISH`를 따로 호출하면 낮은 ID가 더 늦게 전송되는 순서 역전도 재현됐습니다. |
| 본인이 내린 결정 | Redis Pub/Sub 단일 채널과 방별 ZSET replay 버퍼를 사용하고, `INCR → ZADD → PUBLISH`를 하나의 Lua로 묶었습니다. 브라우저는 `Last-Event-ID` 이후를 어느 서버에서든 같은 버퍼에서 읽도록 했습니다. |
| 구현 | SSE EventBuffer를 Redis로 옮기고 Publisher·Subscriber, TTL·개수 상한과 재연결 replay 경로를 연결했습니다. |
| 검증 결과 | 실제 Redis 통합 테스트에서 구독 인스턴스 두 개가 같은 이벤트 ID를 받는지 확인했습니다. 16개 스레드가 각 20건씩 동시에 발행한 320개 이벤트도 도착 ID가 정렬된 상태를 유지했고, 새 인스턴스가 같은 replay 버퍼를 읽었습니다. |
| PR / Discussion | [SSE 이벤트 복구](SSE-이벤트-복구) · [멀티 인스턴스 전파](실시간-통신-멀티-인스턴스-전파) · [PR #254](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/254) · [PR #312](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/312) |

#### 대표 문제 2 (느린 SSE 구독자를 격리하면서 유실을 복구하는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 하나의 디스패치 스레드가 모든 `SseEmitter.send()`를 순차 실행하면 느린 클라이언트 하나가 나머지 구독자를 막았습니다. 단순 병렬화는 같은 구독자에게 이벤트가 역순으로 갈 수 있고, bounded queue는 포화 시 유실을 숨길 수 있었습니다. |
| 본인이 내린 결정 | Emitter마다 독립적인 bounded queue를 두고 하나의 drain만 순차 소비하게 해 구독자 간 지연을 격리했습니다. queue에서 복구할 수 없는 유실을 감지하면 `SSE_EVENTS_LOST`를 보내고 프론트엔드가 서버 상태를 다시 조회하도록 했습니다. |
| 구현 | Emitter Dispatcher·Subscriber와 가상 스레드 drain, queue 포화·전송 실패 정리, 유실 DTO·지표와 프론트 상태 재조회 경로를 구현했습니다. |
| 검증 결과 | 테스트로 죽은 Emitter가 섞여도 나머지 구독자가 전송을 계속 받는지, 같은 Emitter의 순서와 queue 유실 알림이 유지되는지 확인했습니다. 별도 팬아웃 성능 비교 결과는 공개 Wiki에 없으므로 처리량 개선 수치는 주장하지 않았습니다. |
| PR / Discussion | [PR #330](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/330) · [PR #363](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/363) · [PR #390](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/390) |

<br>

### 최한기

#### 대표 문제 1 (Hot Item 입찰 판정을 DB 락 밖으로 옮기면서 영속성을 지키는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | 같은 물품에 요청이 몰리면 MySQL 행 락을 기다리는 동안 DB 커넥션까지 점유했고, Redis에서 먼저 승인하더라도 프로세스 종료·중복 전달 때 MySQL 입찰 이력이 빠지거나 두 번 저장될 수 있었습니다. |
| 본인이 내린 결정 | 진행 중 판정 원본을 Redis로 옮기고 Lua가 검증·현재가·Soft Close·requestId 결과·Stream `XADD`를 함께 성공시킬 때만 승인했습니다. MySQL은 Stream을 최소 한 번 전달받아 멱등 반영하고, 커밋 뒤에만 ACK하도록 했습니다. |
| 구현 | `bid.lua`, Redis 입찰 Store, Stream Consumer·실패 분류·격리, requestId UNIQUE와 단조 현재가 갱신을 하나의 파이프라인으로 구성했습니다. |
| 검증 결과 | 단위·통합 테스트로 동시 Lua 판정, 같은 requestId 재시도의 단일 Stream·DB 반영, 커밋 후 ACK 전 종료 복구와 늦게 도착한 낮은 입찰의 현재가 역전을 막았습니다. 배포 2시간 소크에서는 입찰 API p95 7ms, 5xx·Stream 처리 실패·격리 0건과 입찰 성공 49,276건을 기록했습니다. |
| PR / Discussion | [Lua 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰) · [Stream 영속화](실시간-경매-Redis-Stream-입찰-영속화) · [PR #337](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337) · [PR #352](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352) |

#### 대표 문제 2 (HTTP·SSE 순서가 바뀌어도 라이브 화면을 수렴시키는 방법)

| 항목 | 내용 |
| --- | --- |
| 상황 | Redis-first 입찰에서는 SSE가 HTTP 성공 응답보다 먼저 올 수 있고, MySQL 기반 REST 응답은 Redis보다 늦을 수 있었습니다. 이벤트 유실·중복이나 재조회 응답의 역전이 현재가와 리더보드를 과거 상태로 되돌릴 수 있었습니다. |
| 본인이 내린 결정 | 진행 중 상태를 Redis Live Snapshot API로 제공하고 모든 변화에 단조 증가하는 revision을 실었습니다. 프론트는 REST Snapshot을 기준값으로 삼고 SSE 변화량을 revision 순서로 병합하며, 유실 신호에는 Snapshot을 다시 읽어 수렴하도록 했습니다. |
| 구현 | Live Snapshot DTO·조회 서비스, Redis-first SSE payload의 revision·비식별 리더보드 key와 프론트 이벤트 버퍼·병합 로직을 백엔드와 화면에 함께 연결했습니다. |
| 검증 결과 | 백엔드 테스트로 Snapshot 조회가 DB 커넥션을 점유하지 않는 경계와 SSE payload 계약을 확인했습니다. 프론트 순수 로직 테스트로 HTTP/SSE 순서 역전, 중복·누락 revision, 재조회 응답 병합과 최근 이벤트 중복 제거를 검증했습니다. 브라우저 E2E는 아직 없어 남은 검증 범위로 표시했습니다. |
| PR / Discussion | [프론트엔드 아키텍처](Architecture-Frontend) · [PR #388](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/388) · [PR #392](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/392) |

<br>

## 역할을 나눈 과정

[스크럼 07.24](스크럼-2026-07-24)에서 확정했습니다. 처음 A~E 다섯 갈래로 나눴고, 논의를 거쳐 아래처럼 정리했습니다.

| 역할 | 범위 | 담당 |
| --- | --- | --- |
| A | 입찰과 현재가·리더보드 | 한기 |
| B + E | 실시간 통신과 Redis 읽기 최적화 | 우재, 서지 |
| C | 물품 상태 관리(시작부터 마감까지) | 승민 |
| D | 이벤트 아키텍처와 낙찰 | 원기 |

논의에서 갈렸던 지점입니다.

- **C와 D를 합치자는 안이 있었습니다.** C를 단순 스케줄러로 보면 작아 보이지만, 진행 물품 수가 늘었을 때 정확한 시간에 마감을 체크하는 문제가 간단하지 않다고 보고 합치지 않았습니다
- **B의 범위가 좁아 보였습니다.** 다른 방과 연결되는 문제와 연결이 끊겼을 때의 복구까지 포함하면 충분하다고 정리했고, 실제로 이 부분이 [실시간 통신](SSE-도입-이유) 전체가 됐습니다
- **DB 조회 최적화는 각 담당자가 맡고, E는 Redis 전담**으로 갔습니다

<br>

## 페어 프로그래밍

우재와 서지는 B+E를 페어로 진행했습니다. 회고에서 정리한 방식입니다. ([스크럼 07.29](스크럼-2026-07-29), [데일리 스크럼 2026.07.30](스크럼-2026-07-30))

- 설계는 같이하고 구현은 나눈 뒤 하나의 코드로 합친다
- 공부는 각자 하고, 설계를 같이하는 데 집중한다
- 설계 흐름 정도는 미리 준비해 온다. 와서 생각하지 않는다

<br>

## 그레이 영역은 어떻게 정했나

현재가·마감·낙찰처럼 여러 담당자의 코드가 연결되는 영역이 많았습니다. [멘토링](스크럼-2026-08-03)에서 받은 답은 **"합의로 진행하되, 여유 있는 쪽이나 영향도가 큰 쪽이 가져간다"**였고, 실제로 그렇게 운영했습니다. 예를 들어 경매방 종료(D012)는 처음 D 담당이었으나 8월 3일에 C(승민) 담당으로 정리됐습니다.

---

[← 위키 홈으로](Home)
