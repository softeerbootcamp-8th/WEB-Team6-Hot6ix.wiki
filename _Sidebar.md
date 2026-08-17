# UpBid Wiki

[🏠 Home](Home)

## 📌 1. Project

- [1.1 서비스 소개](Project-서비스-소개)
- [1.2 기획 배경과 문제 정의](Project-기획-배경)
- [1.3 주요 기능](Project-주요-기능)
- [1.4 팀원 및 역할](Project-팀원-및-역할)
- [1.5 기술 스택](Project-기술-스택)
- [1.6 개발 일정](Project-개발-일정)

## 📐 2. Architecture

- [2.1 전체 시스템 아키텍처](Architecture-전체-시스템-아키텍처)
- [2.2 Backend Architecture](Architecture-Backend)
- [2.3 Frontend Architecture](Architecture-Frontend)
- [2.4 도메인 모델과 ERD](Architecture-도메인-모델과-ERD)
- [2.5 주요 데이터 흐름](Architecture-주요-데이터-흐름)
- [2.6 API 계약과 공통 응답 형식](Architecture-API-계약)

## ⚡ 3. 실시간 경매 시스템

- [3.1 경매 상태와 전이 규칙](실시간-경매-상태와-전이-규칙)
- [3.2 입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [3.3 입찰 동시성 — 비관적 락](실시간-경매-입찰-동시성-비관적-락)
- [3.4 Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)
- [3.5 Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)
- [3.6 입찰 Rate Limiting](실시간-경매-입찰-Rate-Limiting)
- [3.7 Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장)
- [3.8 마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)
- [3.9 마감 임박 알림](실시간-경매-마감-임박-알림)
- [3.10 마감 앞당기기](실시간-경매-마감-앞당기기)
- [3.11 낙찰과 차순위 이전](실시간-경매-낙찰과-차순위-이전)
- [3.12 경매방 자동 종료](실시간-경매-경매방-자동-종료)
- [3.13 서버 재시작 복구](실시간-경매-서버-재시작-복구)

## 📡 4. 실시간 통신 (SSE)

- [4.1 SSE 도입 이유](실시간-통신-SSE-도입-이유)
- [4.2 SSE 이벤트 계약](실시간-통신-SSE-이벤트-계약)
- [4.3 이벤트 버퍼와 재연결](실시간-통신-이벤트-버퍼와-재연결)
- [4.4 팬아웃 구조](실시간-통신-팬아웃-구조)
- [4.5 멀티 인스턴스 전파](실시간-통신-멀티-인스턴스-전파)
- [4.6 참여자 수 전역 집계](실시간-통신-참여자-수-집계)
- [4.7 순서·중복·유실 처리](실시간-통신-순서-중복-유실)

## 🧠 5. Redis Architecture

- [5.1 Redis 도입 배경](Redis-도입-배경)
- [5.2 Redis Key 설계](Redis-Key-설계)
- [5.3 자료구조 선택](Redis-자료구조-선택)
- [5.4 Seed와 Cold Start 복구](Redis-Seed와-복구)
- [5.5 마감 예약 지연 큐](Redis-마감-예약-지연-큐)
- [5.6 분산 락 — ShedLock](Redis-분산-락-ShedLock)
- [5.7 캐싱 전략](Redis-캐싱-전략)
- [5.8 Redis ↔ MySQL 정합성](Redis-MySQL-정합성)
- [5.9 TTL 정책과 장애 대응](Redis-TTL과-장애-대응)

## 🚀 6. Performance

- [6.1 부하 테스트 전략과 환경](Performance-부하-테스트-전략)
- [6.2 측정 지표와 수집 방법](Performance-측정-지표)
- [6.3 Baseline — 단일 서버 기준선](Performance-Baseline)
- [6.4 DB 커넥션 풀](Performance-DB-커넥션-풀)
- [6.5 물품 행 락 병목](Performance-물품-행-락-병목)
- [6.6 SSE 팬아웃 병목과 개선](Performance-SSE-팬아웃)
- [6.7 JVM 메모리 · Swap · Full GC](Performance-JVM-메모리-GC)
- [6.8 결과 조회 캐싱 전후](Performance-결과-조회-캐싱)
- [6.9 Redis 전환 후 재측정](Performance-Redis-전환-후-재측정)
- [6.10 최종 성능 개선 결과](Performance-최종-결과)

## 🔐 7. Authentication & Security

- [7.1 인증 구조 개요](Auth-인증-구조-개요)
- [7.2 세션 vs JWT](Auth-세션-vs-JWT)
- [7.3 카카오 OAuth 로그인](Auth-카카오-OAuth)
- [7.4 전화번호 인증](Auth-전화번호-인증)
- [7.5 Redis Session 전환](Auth-Redis-Session-전환)
- [7.6 권한과 게스트 접근](Auth-권한과-게스트-접근)
- [7.7 탈퇴와 개인정보 처리](Auth-탈퇴와-개인정보)

## 💾 8. Database & Data

- [8.1 MySQL 스키마](Database-MySQL-스키마)
- [8.2 주요 도메인 모델](Database-주요-도메인-모델)
- [8.3 경매방과 경매물품](Database-경매방과-경매물품)
- [8.4 입찰](Database-입찰)
- [8.5 낙찰 후보와 거래](Database-낙찰-후보와-거래)
- [8.6 인덱스 설계](Database-인덱스-설계)
- [8.7 Flyway 마이그레이션](Database-Flyway-마이그레이션)
- [8.8 Soft Delete 정책](Database-Soft-Delete-정책)

## ☁️ 9. Infrastructure & Deployment

- [9.1 AWS 인프라 구성](Infra-AWS-구성)
- [9.2 애플리케이션 서버](Infra-애플리케이션-서버)
- [9.3 RDS MySQL](Infra-RDS-MySQL)
- [9.4 Redis](Infra-Redis)
- [9.5 S3 / CloudFront](Infra-S3-CloudFront)
- [9.6 CI/CD](Infra-CI-CD)
- [9.7 환경 분리와 환경 변수](Infra-환경-분리와-환경-변수)
- [9.8 측정용 환경](Infra-측정용-환경)

## 📊 10. Monitoring & Operations

- [10.1 Prometheus 지표](Monitoring-Prometheus-지표)
- [10.2 Grafana 대시보드](Monitoring-Grafana-대시보드)
- [10.3 로그 수집 — Loki](Monitoring-로그-수집-Loki)
- [10.4 Slack 장애 알림](Monitoring-Slack-알림)
- [10.5 요청 추적 — traceId](Monitoring-요청-추적-traceId)
- [10.6 운영 중 대응 절차](Monitoring-운영-대응-절차)

## 🔥 11. Trouble Shooting

- [11.1 운영 서버 OOM과 디스크 부족](TS-운영-서버-OOM)
- [11.2 Full GC 20.8초 멈춤](TS-Full-GC-멈춤)
- [11.3 SSE 스트림 버퍼링](TS-SSE-버퍼링)
- [11.4 타임존 미고정 9시간 오차](TS-타임존-9시간-오차)
- [11.5 끊어진 SSE 연결이 나머지를 막던 문제](TS-SSE-끊어진-연결)
- [11.6 ddl-auto create로 인한 데이터 소실](TS-ddl-auto-데이터-소실)
- [11.7 재시작 후 물품이 마감되지 않던 문제](TS-재시작-후-미마감)
- [11.8 물품 자동 마감 멈춤](TS-자동-마감-멈춤)
- [11.9 Redis 입찰 Seed 유실과 복구](TS-Redis-Seed-유실)
- [11.10 RoomClosed 이벤트 유실](TS-RoomClosed-유실)
- [11.11 프록시 헤더가 Swagger를 막던 문제](TS-프록시-헤더-Swagger)
- [11.12 share_code 재시도의 세션 오염](TS-share-code-세션-오염)
- [11.13 측정 스크립트 멱등키 누락](TS-측정-멱등키-누락)
- [11.14 배포 앱에 없는 설정으로 낸 결론](TS-측정-설정-미반영)

## 📚 12. Development

- [12.1 팀 협업 규칙](Dev-팀-협업-규칙)
- [12.2 Git 브랜치 전략](Dev-Git-브랜치-전략)
- [12.3 Issue / PR 컨벤션](Dev-Issue-PR-컨벤션)
- [12.4 코드 컨벤션](Dev-코드-컨벤션)
- [12.5 로컬 실행 방법](Dev-로컬-실행-방법)
- [12.6 부하 측정 환경 실행](Dev-부하-측정-환경-실행)
- [12.7 테스트 전략](Dev-테스트-전략)
- [12.8 AI 활용 규칙](Dev-AI-활용-규칙)

## 📝 13. 회의록

- [회의록 목록](회의록-목록)

<details>
<summary>주간 회의</summary>

- [2026.07.16](주간회의-2026-07-16)
- [2026.07.17](주간회의-2026-07-17)
- [2026.08.04](주간회의-2026-08-04)

</details>

<details>
<summary>데일리 스크럼</summary>

- [07.20](스크럼-2026-07-20)
- [07.21](스크럼-2026-07-21)
- [07.22](스크럼-2026-07-22)
- [07.23](스크럼-2026-07-23)
- [07.24](스크럼-2026-07-24)
- [07.27](스크럼-2026-07-27)
- [07.28](스크럼-2026-07-28)
- [07.29](스크럼-2026-07-29)
- [07.30](스크럼-2026-07-30)
- [07.31](스크럼-2026-07-31)
- [08.03](스크럼-2026-08-03)
- [08.04](스크럼-2026-08-04)
- [08.06](스크럼-2026-08-06)
- [08.07](스크럼-2026-08-07)
- [08.10](스크럼-2026-08-10)
- [08.11](스크럼-2026-08-11)
- [08.12](스크럼-2026-08-12)
- [08.13](스크럼-2026-08-13)
- [08.14](스크럼-2026-08-14)
- [08.17](스크럼-2026-08-17)

</details>

## 🪞 14. 회고

- [14.1 주간 회고](회고-주간-회고)
- [14.2 기술 선택의 변화](회고-기술-선택의-변화)
- [14.3 잘한 점](회고-잘한-점)
- [14.4 아쉬운 점](회고-아쉬운-점)
- [14.5 다음에 개선할 것](회고-개선할-것)
