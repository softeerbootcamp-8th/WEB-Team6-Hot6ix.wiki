# 개발 일정

4주 과정입니다. 주차별로 **목표와 실제로 끝난 것**을 함께 적습니다.

| 주차 | 목표 | 실제 |
| --- | --- | --- |
| 1주차 (07.20 ~ 07.26) | 기획 확정, ERD·와이어프레임·명세서, 역할 분배 | 기획과 역할 분배를 마치고 모노레포, Spring Boot, React 프로젝트와 Issue·PR 템플릿까지 준비 |
| 2주차 (07.27 ~ 08.02) | 로그인부터 경매 종료까지 최소 E2E 흐름 | 인증·판매자·상품·경매방·입찰·SSE와 주요 화면을 연결. 물품 마감 PR은 08.03에 머지되어 전체 E2E 완성은 3주차 초로 넘어감 |
| 3주차 (08.03 ~ 08.09) | MVP 완성 | 마감·낙찰·거래까지 흐름을 닫고 주요 화면을 API와 연결. Soft Close, 재등록, 이미지, 참여 기록과 UX를 보완하고 성능 측정 환경 구축 시작 |
| 4주차 (08.10 ~ 08.16) | 다중 서버 대응, 응답 속도 개선, 딥다이브 | Redis 전환, 재연결·복구, 캐시·Rate Limiting과 부하 측정을 진행. 로컬 2인스턴스 정합성을 검증했지만 운영 앱 EC2는 한 대로 유지 |

4주차의 다중 서버 작업은 운영 EC2를 두 대로 늘린 것이 아닙니다. 세션, SSE 전파, 마감 예약처럼 서버 메모리에 묶여 있던 상태를 Redis로 옮기고, 로컬 성능 측정 환경에서 `docker compose --scale app=2`로 동작을 확인했습니다. 실제 운영 환경의 애플리케이션 EC2는 프로젝트 종료까지 한 대였습니다.

## PR로 본 개발 흐름

주차는 작업을 시작한 날이 아니라 `dev`에 머지된 날짜를 기준으로 나눴습니다. `dev → main` 배포 PR과 같은 내용을 다시 배포한 PR은 빼고, 흐름을 확인하기 좋은 PR만 연결했습니다.

### 1주차 — 기획과 개발 기반

- 주제와 핵심 Flow를 정하고 기능 명세, ERD, API 명세, 와이어프레임을 만들었습니다.
- 저장소를 프론트엔드와 백엔드가 함께 있는 모노레포로 바꾸고 Spring Boot와 React 프로젝트를 초기화했습니다.
- Issue·PR 템플릿과 Git 규칙을 준비했습니다. 기능 PR이 본격적으로 `dev`에 들어오기 시작한 것은 7월 27일부터입니다.

### 2주차 — 핵심 기능을 세로로 연결

- 공통 응답·예외와 핵심 엔티티를 먼저 만들고, CI/CD와 Testcontainers 기반 테스트 격리, 로컬·운영 설정 분리를 붙였습니다. ([#3](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/3), [#8](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/8), [#12](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/12), [#25](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/25), [#30](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/30))
- 판매자 프로필, 상품, 경매방, 입찰, 물품 시작 API를 순서대로 구현했습니다. 이때 판매자가 방을 만들고 물품을 올려 경매를 시작하는 백엔드 흐름이 갖춰졌습니다. ([#16](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/16), [#37](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/37), [#47](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/47), [#46](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/46), [#83](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/83))
- 도메인 이벤트와 낙찰·거래 구조를 만들고, 전 입찰자를 낙찰 후보로 남기는 흐름까지 확장했습니다. ([#18](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/18), [#31](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/31), [#43](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/43), [#51](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/51), [#69](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/69))
- 카카오 OAuth와 세션, 전화번호 인증을 구현하고 기존 API의 임시 사용자 헤더를 실제 세션 인증으로 교체했습니다. ([#48](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/48), [#56](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/56), [#61](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/61), [#62](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/62))
- Figma를 기준으로 전체 화면과 라우팅을 만든 뒤 공유 링크·QR, 입찰 화면, SSE를 연결하고 프론트엔드를 S3·CloudFront에 배포했습니다. ([#63](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/63), [#66](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/66), [#68](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/68), [#74](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/74), [#84](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/84))

물품 마감과 스케줄러([#87](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/87))가 8월 3일에 머지됐기 때문에, PR 기준으로 보면 로그인부터 마감까지의 전체 E2E는 3주차 첫날에 완성됐습니다.

### 3주차 — MVP 완성과 화면 연동

- 물품 마감과 스케줄러를 붙여 경매 시작부터 낙찰까지 흐름을 닫았습니다. 이후 판매자 프로필·상품·경매방 생성 화면을 실제 API와 연결했습니다. ([#87](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/87), [#107](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/107), [#113](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/113), [#121](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/121))
- 라이브 판매자 조작, 참여자 수, 경매방 종료, 결과·거래 화면과 설정 변경을 연결해 시연 가능한 MVP를 만들었습니다. ([#144](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/144), [#153](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/153), [#155](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/155), [#157](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/157), [#186](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/186))
- S3 Presigned URL 이미지 업로드, 공개 경매방의 `share_code` 전환, 회원 정보 수정과 경매방 커버 이미지까지 사용자 흐름을 보완했습니다. ([#125](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/125), [#196](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/196), [#197](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/197), [#201](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/201))
- Soft Close, 마감 임박 알림, 유찰·거래 실패 물품 재등록, 판매자의 마감 앞당기기를 구현했습니다. ([#204](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/204), [#211](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/211), [#221](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/221), [#226](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/226), [#239](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/239))
- 목록 페이지네이션과 상태 표시, 마스코트 연출, 모바일·정보 표시를 다듬고, 주말에는 공용 부하 측정 환경을 구성했습니다. ([#224](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/224), [#229](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/229), [#241](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/241), [#245](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/245))

### 4주차 — 복구, Redis 전환과 성능 측정

- SSE 재연결 중 이벤트 유실, 마감 이벤트 유실과 새로고침 뒤 알림 복구를 먼저 처리했습니다. 요청 추적을 위한 traceId와 연결 종료 정리도 이때 들어갔습니다. ([#244](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/244), [#254](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/254), [#257](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/257), [#259](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/259), [#261](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/261))
- k6·Prometheus·Grafana 환경을 배포 서버 측정까지 확장하고 입찰 기준선, 다중 방, SSE 전송 비교 시나리오를 추가했습니다. ([#264](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/264), [#269](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/269), [#283](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/283), [#291](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/291), [#344](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/344), [#348](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/348))
- Flyway로 스키마 변경을 관리하기 시작하고 Redis 연결과 장애 복구를 정비했습니다. 이어서 마감 예약·마감 임박 알림, SSE Pub/Sub·EventBuffer, 로그인 세션을 서버 메모리 밖으로 옮겼습니다. ([#267](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/267), [#278](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/278), [#294](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/294), [#300](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/300), [#306](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306), [#317](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/317), [#312](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/312), [#321](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/321))
- 낙찰 후보 쿼리와 인덱스, 입찰 Rate Limiting, 공개 경매방 캐시와 방 자동 종료를 추가했습니다. ([#313](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/313), [#324](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/324), [#326](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/326), [#325](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/325))
- 마지막 날에는 입찰 판정을 Redis Lua로 옮기고 Stream으로 MySQL에 반영하는 구조를 적용했습니다. Stream 재처리 안전장치와 SSE 전송 큐, 결과 조회 캐시·로그·알림도 함께 보강했습니다. ([#337](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337), [#352](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352), [#330](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/330), [#331](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/331), [#357](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/357))

### 08.17 — 일정 이후 마무리

4주 일정이 끝난 다음 날에도 시연과 최종 검증에서 나온 작업을 반영했습니다.

- Redis Seed 자동 복구와 반복 부하 제거, 마감 예약 조회 인덱스를 추가했습니다. ([#360](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/360), [#367](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/367), [#350](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/350))
- Stream Consumer 처리량과 Redis-first 실시간 이벤트 발행을 보완하고 AOF 복구 도구와 Redis 시각 기준을 추가했습니다. ([#353](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/353), [#365](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/365), [#368](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/368), [#372](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/372))
- 시연 중 발견된 프론트·마감·방 종료 문제를 고치고 README를 현재 구조에 맞게 정리했습니다. ([#375](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/375), [#377](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/377), [#379](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/379), [#376](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/376))

## 회의에서 정한 것

### 1주차 — 기획 확정

| 날짜 | 확정한 것 |
| --- | --- |
| [데일리 스크럼 — 2026.07.20](스크럼-2026-07-20) | SNS 경매 SaaS로 주제 확정. 개발 규칙 12개 항목 합의 |
| [데일리 스크럼 — 2026.07.21](스크럼-2026-07-21) | 기능 명세. 판매자 프로필 1개 제한, 경매방 생성 시 물품 함께 등록 |
| [데일리 스크럼 — 2026.07.22](스크럼-2026-07-22) | 비로그인 입장 허용, 경매방당 동시 3개 제한, Route 기반 프론트 구조 |
| [데일리 스크럼 — 2026.07.23](스크럼-2026-07-23) | 디자인 테마(블루 계열), ERD 초안 8개 테이블, API 명세서 |
| [데일리 스크럼 — 2026.07.24](스크럼-2026-07-24) | 역할 분배 최종 확정 |

### 2주차 — 최소 E2E

| 날짜 | 확정한 것 |
| --- | --- |
| [데일리 스크럼 — 2026.07.27](스크럼-2026-07-27) | JPA 선택, OSIV off, 객체 참조. 1주차 최소 흐름 정의 |
| [데일리 스크럼 — 2026.07.28](스크럼-2026-07-28) | 스쿼시 머지로 변경 |
| [데일리 스크럼 — 2026.07.29](스크럼-2026-07-29) | 재연결 시 누락 이벤트 재전송, 알림은 저장하지 않음 |
| [데일리 스크럼 — 2026.07.30](스크럼-2026-07-30) | 카카오 OAuth + 휴대폰 인증, 최종 순위 페이지네이션 |

### 3주차 — MVP

| 날짜 | 확정한 것 |
| --- | --- |
| [데일리 스크럼 — 2026.08.03](스크럼-2026-08-03) | 멘토링. Redis Lua, ZSET, 확장 순서(Redis → ALB → 다중 인스턴스), latency budget 1초 |
| [주간 회의 — 2026.08.04](주간회의-2026-08-04) | 전수조사 79개 항목 우선순위. 수요일까지 기능 완성, 목요일 버그 |
| [데일리 스크럼 — 2026.08.06](스크럼-2026-08-06) | 마감 앞당기기 방식, 유찰 물품만 재등록, 탈퇴 시 전화번호 30일 보존 |
| [데일리 스크럼 — 2026.08.07](스크럼-2026-08-07) | 부하 테스트 공통 설정 확정. 주간 회고에서 **위키 활성화** 결정 |

### 4주차 — 확장 대비와 측정

| 날짜 | 확정한 것 |
| --- | --- |
| [데일리 스크럼 — 2026.08.10](스크럼-2026-08-10) | 주말 부하 테스트 결과 공유. 이번 주 로드맵 |
| [데일리 스크럼 — 2026.08.11](스크럼-2026-08-11) | Redis 분산 락이 아니라 **원자적 연산(Lua)** 채택 |
| [데일리 스크럼 — 2026.08.12](스크럼-2026-08-12) | Redis 도입 전 비교군 데이터 확보, ShedLock 적용 |
| [데일리 스크럼 — 2026.08.13](스크럼-2026-08-13) | Redis pub/sub 도입, Lua + Stream 설계, SQL 튜닝 |
| [데일리 스크럼 — 2026.08.14](스크럼-2026-08-14) | 데모 부스와 버그 데이 |

## 배포

매일 오전 10시 데일리 스크럼 전에 `dev → main`을 머지하고 배포했습니다. 배포 하나마다 annotated 태그를 답니다 (정기는 `YYYY.MM.DD.N`, 핫픽스는 `-hotfixN`).

---

[← 위키 홈으로](Home)
