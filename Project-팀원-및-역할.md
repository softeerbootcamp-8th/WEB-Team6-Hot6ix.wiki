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

## 대표 기술 문제 한눈에 보기

| 팀원 | 대표 문제 | 선택과 결과 | 근거 |
| --- | --- | --- | --- |
| 기승민 | 재시작·다중 인스턴스에서 마감 예약이 사라지거나 중복됨 | Redis ZSET 지연 큐와 DB 재동기화로 로컬 2인스턴스 중복 마감 12개를 0개로 줄임 | [마감 예약](실시간-경매-마감-예약과-스케줄링) · [#306](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306) |
| 김원기 | 낙찰 이후 차순위 승계와 거래 상태를 일관되게 관리해야 함 | 도메인 이벤트와 낙찰 후보·거래 흐름을 연결하고 결과 화면까지 구현 | [낙찰과 차순위](실시간-경매-낙찰과-차순위-이전) · [#145](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/145) |
| 정우재 | 서버가 늘어날 때 인메모리 세션과 참여자 집계를 공유할 수 없음 | Redis Session으로 전환하고 인스턴스별 SSE 연결 수를 Redis에서 합산·보정 | [Redis Session](인메모리-세션-‐--Redis-세션으로-전환) · [참여자 수](실시간-통신-참여자-수-집계) |
| 최서지 | SSE 재연결 유실과 멀티 인스턴스 간 이벤트 전파 | 이벤트 버퍼·재전송, Redis Pub/Sub과 인스턴스 내부 전송 큐를 구현 | [재연결](실시간-통신-이벤트-버퍼와-재연결) · [멀티 인스턴스](실시간-통신-멀티-인스턴스-전파) |
| 최한기 | Hot Item의 DB 행 락 처리량과 Redis 승인 결과의 MySQL 영속화 | Lua 원자적 판정과 Stream Consumer·멱등 저장을 구현하고 라이브 상태 조회를 연결 | [Lua 입찰](실시간-경매-Redis-Lua-원자적-입찰) · [Stream 영속화](실시간-경매-Redis-Stream-입찰-영속화) |

표는 대표 문제 하나만 고른 요약이고, 아래에는 각 팀원이 함께 맡은 범위와 대표 PR을 모두 적었습니다.

## 프로젝트에서 맡은 일

### 기승민

판매자가 경매방을 만들고 물품을 마감하는 흐름을 맡았습니다. 운영 조건이 붙으면서 확인할 것도 늘었습니다. 예약이 서버 메모리에만 있어도 되는지, 입찰이 몰릴 때 커넥션과 행 락 중 어디에서 기다리는지, 측정 환경 자체가 먼저 막히지는 않는지를 하나씩 확인했습니다.

#### 기술적으로 깊게 다룬 문제

| 기술 문제 | 직접 확인한 것 | 결정 |
| --- | --- | --- |
| **JVM 마감 예약은 재시작·다중 인스턴스에서 어떻게 깨지는가** | 로컬 2인스턴스에서 물품 12개가 모두 중복 마감됐고, 예약을 가진 서버를 끄면 마감이 사라졌습니다 | Redis ZSET 지연 큐 + 원자적 claim + visibility timeout + DB 재동기화 ([문서](실시간-경매-마감-예약과-스케줄링), [#306](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306), [#317](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/317)) |
| **행 락 안에 어디까지 남길 것인가** | 락 대기·보유 시간과 커넥션 획득 시간을 나눠 쟀습니다. 조회 두 개를 락 밖으로 옮긴 뒤 비커밋 구간은 6.6ms에서 3.1ms로 줄었지만, 전체 락 시간은 편차가 커 개선됐다고 단정하지 않았습니다 | 판매자·상품명·연장 설정처럼 바뀌지 않는 값은 락 전에 읽고, 현재가·상태·마감 시각만 락 안에서 확인 ([행 락 병목](Performance-물품-행-락-병목), [커넥션 풀](Performance-DB-커넥션-풀), [#247](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/247)) |
| **마감 재동기화 조회는 데이터가 커져도 버티는가** | 100만 건과 입찰 부하를 함께 둔 조건에서 6.4초, 1,000,003건 읽기를 재현했습니다 | 같은 측정 쌍에서 `(status, end_at)` 인덱스로 7.6ms·2건 읽기까지 줄이고, Soft Close의 `end_at` 갱신 비용도 따로 측정 ([인덱스 설계](Database-인덱스-설계), [#350](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/350)) |
| **성능 측정값을 믿어도 되는가** | 부하 발생기 선병목, 프록시·앱 병목 혼합, 재시작·설정 미반영·멱등키 누락을 따로 재현했습니다 | k6·Prometheus·Grafana·SSE 클라이언트의 조건과 결과 형식을 고정 ([전략](Performance-부하-테스트-전략), [환경](Infra-측정용-환경), [#245](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/245)) |
| **Full GC 20.8초는 어디서 생겼는가** | SSE 400개를 60분 유지해 누수를 기각하고, `vmstat`·cgroup·13.8시간 Tenured 추적으로 원인과 계산을 다시 확인했습니다 | 호스트 스왑과 Full GC의 관계를 확인하고 70%·50% 장시간 비교 조건을 정리 ([상세](Performance-JVM-메모리-GC), [사고 기록](TS-Full-GC-멈춤), [Discussion #394](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/discussions/394)) |

#### 함께 맡은 구현 범위

- **서비스 흐름과 화면 기반**: 링크·QR로 참여하는 핵심 Flow와 Figma 와이어프레임·디자인 초안을 만들고, 전체 화면·라우팅·공통 프론트 기반을 잡았습니다. ([주요 기능](Project-주요-기능), [#63](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/63))
- **판매 흐름 구현**: 판매자 프로필·상품·경매방을 백엔드와 화면에 연결하고, 물품 시작부터 방 종료까지의 상태 전이를 구현했습니다. ([#16](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/16), [#47](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/47), [#121](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/121), [#157](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/157))
- **마감 공정성**: 마감 직전 입찰에서 요청 도착 시각과 락 획득 시각을 분리해 판정하고, Soft Close·마감 임박 알림·판매자 마감 앞당기기를 연결했습니다. ([Soft Close](실시간-경매-Soft-Close-자동-연장), [#204](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/204), [#221](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/221), [#239](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/239))

### 김원기

- 도메인 이벤트의 공통 형식과 처리 흐름을 만들고, 낙찰 후보·거래·거래 기록까지 이어지는 구조를 구현했습니다. ([#18](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/18), [#31](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/31), [#43](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/43), [#145](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/145))
- 경매 결과와 거래 내역 화면을 API와 연결하고, 유찰 물품 재등록과 구매 상태 변경 흐름을 다듬었습니다. ([#93](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/93), [#153](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/153), [#211](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/211), [#226](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/226))
- 프론트엔드를 S3와 CloudFront에 배포하고 GitHub OIDC 기반 배포 환경을 구성했습니다. ([#84](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/84), [#109](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/109))
- Redis 연결 상태와 복구 절차를 정비하고, 결과 캐시·입찰 Rate Limiting·조회 성능을 개선했습니다. ([#278](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/278), [#300](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/300), [#313](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/313), [#324](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/324), [#331](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/331))

### 정우재

- 프로젝트 초기에 CI/CD 파이프라인을 구성했습니다. ([#12](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/12))
- 로그인·회원가입·로그아웃·회원 탈퇴 흐름을 구현하고 세션 저장소를 Redis로 전환했습니다. ([#189](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/189), [#209](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/209), [#238](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/238), [#321](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/321))
- 전화번호 인증·가입 완료 화면과 개발용 로그인 도구를 만들어 인증 기능을 프론트엔드까지 연결했습니다. ([#205](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/205), [#208](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/208))
- SSE 연결 종료 시점과 전체 참여자 수 집계를 다듬고, SSE 성능 측정 환경을 구성했습니다. ([#322](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/322), [#344](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/344), [#362](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/362))

### 최서지

- 공통 응답·예외 처리와 핵심 엔티티 관계를 만들며 백엔드의 기본 계약을 정리했습니다. ([#3](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/3), [#8](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/8))
- Kakao OAuth, 전화번호 인증, 인증 테스트와 사용자 프로필 화면을 구현했습니다. ([#48](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/48), [#61](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/61), [#62](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/62), [#197](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/197))
- SSE 연결 관리부터 프론트엔드 반영, 재연결 시 이벤트 복구까지 실시간 통신 흐름을 구현했습니다. ([#71](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/71), [#74](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/74), [#155](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/155), [#254](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/254))
- Redis Pub/Sub과 이벤트 버퍼, Emitter 전송 큐를 도입해 멀티 인스턴스에 대비한 전파와 팬아웃 구조를 만들었습니다. ([#312](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/312), [#330](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/330), [#390](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/390))
- traceId 기반 로그, Slack 오류 알림과 PWA 설정을 추가했습니다. ([#104](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/104), [#120](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/120), [#244](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/244))

### 최한기

- 입찰 API와 정책 검증, 현재가·리더보드·참여 내역을 구현하고 프론트엔드와 연결했습니다. ([#46](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/46), [#68](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/68), [#114](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/114), [#222](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/222))
- S3 Presigned URL을 이용한 상품 이미지 업로드·조회·삭제 흐름을 만들었습니다. ([#125](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/125), [#195](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/195), [#201](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/201), [#225](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/225))
- 입찰 성능의 기준선을 측정하고, Redis Lua·Stream 기반 입찰과 장애 시 Seed·AOF 복구 절차를 구현했습니다. ([#264](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/264), [#291](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/291), [#337](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337), [#352](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352), [#368](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/368))
- Redis 우선 실시간 전파, Live Snapshot과 revision 기반 상태 동기화를 백엔드와 프론트엔드에 연결했습니다. ([#365](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/365), [#385](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/385), [#388](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/388), [#392](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/392))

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
- **B의 범위가 좁아 보였습니다.** 다른 방과 연결되는 문제와 연결이 끊겼을 때의 복구까지 포함하면 충분하다고 정리했고, 실제로 이 부분이 [장 실시간 통신](SSE--vs-WebSocket) 전체가 됐습니다
- **DB 조회 최적화는 각 담당자가 맡고, E는 Redis 전담**으로 갔습니다

## 페어 프로그래밍

우재와 서지는 B+E를 페어로 진행했습니다. 회고에서 정리한 방식입니다. ([스크럼 07.29](스크럼-2026-07-29), [데일리 스크럼 — 2026.07.30](스크럼-2026-07-30))

- 설계는 같이하고 구현은 나눈 뒤 하나의 코드로 합친다
- 공부는 각자 하고, 설계를 같이하는 데 집중한다
- 설계 흐름 정도는 미리 준비해 온다. 와서 생각하지 않는다

## 그레이 영역은 어떻게 정했나

현재가·마감·낙찰처럼 여러 담당자의 코드가 연결되는 영역이 많았습니다. [멘토링](스크럼-2026-08-03)에서 받은 답은 **"합의로 진행하되, 여유 있는 쪽이나 영향도가 큰 쪽이 가져간다"**였고, 실제로 그렇게 운영했습니다. 예를 들어 경매방 종료(D012)는 처음 D 담당이었으나 8월 3일에 C(승민) 담당으로 정리됐습니다.

---

[← 위키 홈으로](Home)
