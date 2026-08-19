# 개발 일정

4주 동안 실제로 완료한 작업을 `dev` 머지 시점 기준으로 정리했습니다. 배포만을 위한 PR과 같은 내용을 다시 배포한 PR은 제외했습니다.

<br>

## 1주차 · 기획과 개발 기반

`07.20 ~ 07.26`

- **기획** — 서비스 주제와 핵심 Flow, 기능 명세 확정
- **설계** — ERD, API 명세, Figma 와이어프레임과 디자인 초안 작성
- **개발 환경** — Spring Boot·React 모노레포 구성
- **협업 기반** — 역할 분배, Git 규칙과 Issue·PR 템플릿 준비

기능 PR은 2주차부터 본격적으로 `dev`에 들어오기 시작했습니다.

<br>

## 2주차 · 핵심 기능 연결

`07.27 ~ 08.02`

- **백엔드 기반** — 공통 응답·예외, JPA 엔티티, 테스트 격리와 환경 분리
- **경매 기본 흐름** — 판매자 프로필, 상품, 경매방, 입찰, 물품 시작 구현
- **회원** — 카카오 OAuth, 세션 인증, 전화번호 인증 구현
- **프론트엔드** — 전체 화면·라우팅 구성 후 공유·입찰·SSE 연동
- **배포** — 백엔드 CI/CD와 프론트엔드 S3·CloudFront 배포 구성

물품 마감과 스케줄러는 8월 3일에 머지되어, 로그인부터 경매 종료까지의 전체 E2E는 3주차 첫날에 완성됐습니다.

<details>
<summary>대표 PR 보기</summary>

| 영역 | PR |
| --- | --- |
| 개발 기반 | [#3 공통 응답·예외](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/3) · [#8 핵심 엔티티](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/8) · [#25 Testcontainers](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/25) |
| 경매 흐름 | [#16 판매자 프로필](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/16) · [#37 상품](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/37) · [#47 경매방](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/47) · [#46 입찰](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/46) · [#83 물품 시작](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/83) |
| 인증 | [#48 OAuth·Session](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/48) · [#56 세션 인증 적용](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/56) · [#62 전화번호 인증](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/62) |
| 프론트·실시간 | [#63 전체 화면·라우팅](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/63) · [#66 공유 링크·QR](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/66) · [#68 입찰 연동](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/68) · [#74 SSE 연동](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/74) |
| 인프라 | [#12 CI/CD](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/12) · [#30 환경 분리](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/30) · [#84 S3·CloudFront](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/84) |

</details>

<br>

## 3주차 · MVP 완성과 기능 보강

`08.03 ~ 08.09`

- **전체 경매 Flow** — 물품 마감, 낙찰과 거래까지 연결
- **화면 연동** — 판매자 조작, 경매 결과·거래, 참여자 수와 설정 화면 완성
- **경매 정책** — Soft Close, 마감 임박 알림, 유찰 물품 재등록과 마감 앞당기기 구현
- **사용자 경험** — 이미지 업로드, 참여 기록, 목록·상태 표시와 모바일 화면 개선
- **성능 측정** — k6·Prometheus·Grafana 기반 공용 측정 환경 구축 시작

<details>
<summary>대표 PR 보기</summary>

| 영역 | PR |
| --- | --- |
| 경매 종료 | [#87 마감·스케줄러](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/87) · [#157 경매방 종료](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/157) |
| 화면 연동 | [#121 경매방 생성](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/121) · [#144 판매자 조작](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/144) · [#153 결과·거래](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/153) · [#186 경매방 설정](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/186) |
| 경매 정책 | [#204 Soft Close](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/204) · [#211 유찰 물품 재등록](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/211) · [#221 마감 임박 알림](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/221) · [#239 마감 앞당기기](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/239) |
| 사용자 경험 | [#125 이미지 업로드](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/125) · [#224 마스코트 연출](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/224) · [#229 목록·상태 개선](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/229) · [#241 UI 개선](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/241) |
| 성능 측정 | [#245 부하 측정 환경](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/245) |

</details>

<br>

## 4주차 · 안정화와 성능 개선

`08.10 ~ 08.16`

- **복구** — SSE 재연결, 마감 이벤트와 알림 유실 대응
- **측정** — 배포 서버 기준선, 다중 방과 SSE 비교 시나리오 구축
- **Redis 전환** — 마감 예약, 알림, SSE 전파·버퍼와 로그인 세션 이전
- **트래픽 대응** — 조회 캐시, Rate Limiting, 인덱스와 자동 방 종료 적용
- **입찰 구조** — Redis Lua 판정과 Stream 영속화, 재처리 안전장치 도입
- **운영** — traceId, 접근 로그, Grafana 로그 조회와 Slack 오류 알림 추가

> 운영 애플리케이션 EC2는 한 대로 유지했습니다. 다중 서버 대응은 로컬에서 앱 컨테이너 두 개를 띄워 검증했습니다.

<details>
<summary>대표 PR 보기</summary>

| 영역 | PR |
| --- | --- |
| 복구 | [#254 SSE 이벤트 유실 방지](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/254) · [#257 마감 이벤트 복구](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/257) · [#261 알림 복구](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/261) |
| 측정 환경 | [#269 배포 서버 측정](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/269) · [#291 입찰 기준선](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/291) · [#344 SSE 비교 환경](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/344) · [#348 측정 도구 보강](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/348) |
| Redis 전환 | [#306 마감 예약](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306) · [#317 마감 임박 알림](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/317) · [#312 SSE Pub/Sub·버퍼](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/312) · [#321 Redis Session](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/321) |
| 트래픽 대응 | [#313 조회·인덱스](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/313) · [#324 Rate Limiting](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/324) · [#326 공개 조회 캐시](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/326) · [#331 결과 조회 캐시](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/331) |
| 입찰·운영 | [#337 Redis Lua·Stream](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337) · [#352 Stream 안전장치](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/352) · [#357 로그·알림](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/357) |

</details>

<br>

## 08.17 · 일정 이후 마무리

- **복구 보강** — Redis Seed 자동 복구, AOF 검증과 시각 기준 통일
- **처리량 개선** — Stream Consumer 배출 처리량과 실시간 이벤트 발행 개선
- **최종 점검** — 시연 중 발견한 프론트·마감·방 종료 문제 수정
- **문서** — README를 최종 구조에 맞게 정리

<details>
<summary>대표 PR 보기</summary>

[#360 Seed 자동 복구](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/360) · [#353 Stream 처리량](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/353) · [#365 실시간 이벤트 발행](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/365) · [#368 AOF 복구 검증](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/368) · [#372 Redis 시각](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/372) · [#375 프론트 버그](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/375) · [#377 마감·Stream 버그](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/377) · [#379 방 종료 버그](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/379) · [#376 README](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/376)

</details>

<br>

## 관련 기록

- 결정 과정은 [회의록 목록](회의록-목록)에서 날짜별로 볼 수 있습니다.
- 매일 데일리 스크럼 전에 `dev → main`을 머지해 배포했고, 정기 배포와 핫픽스에 각각 태그를 남겼습니다.

---

[← 위키 홈으로](Home)
