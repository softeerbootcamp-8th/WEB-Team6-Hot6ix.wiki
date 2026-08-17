### 📖 [UpBid 위키](Home)

**📌 프로젝트**

- [서비스 소개](Project-서비스-소개)
- [기획 배경](Project-기획-배경)
- [주요 기능](Project-주요-기능)
- [기술 스택](Project-기술-스택)
- [팀원과 역할](Project-팀원-및-역할)
- [개발 일정](Project-개발-일정)

**🏗️ 아키텍처**

- [전체 시스템 구조](Architecture-전체-시스템-아키텍처)
- [백엔드 구조](Architecture-Backend)
- [프론트엔드 구조](Architecture-Frontend)
- [도메인 모델과 ERD](Architecture-도메인-모델과-ERD)
- [주요 데이터 흐름](Architecture-주요-데이터-흐름)
- [API 계약](Architecture-API-계약)
- [에러 코드](Architecture-에러-코드)

**⚡ 실시간 경매**

- [상태와 전이 규칙](실시간-경매-상태와-전이-규칙)
- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [입찰 동시성과 비관적 락](실시간-경매-입찰-동시성-비관적-락)
- [Redis Lua 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)
- [Redis Stream 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)
- [입찰 Rate Limiting](실시간-경매-입찰-Rate-Limiting)
- [Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장)
- [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)
- [마감 임박 알림](실시간-경매-마감-임박-알림)
- [마감 앞당기기](실시간-경매-마감-앞당기기)
- [낙찰과 차순위 이전](실시간-경매-낙찰과-차순위-이전)
- [경매방 자동 종료](실시간-경매-경매방-자동-종료)
- [서버 재시작 복구](실시간-경매-서버-재시작-복구)

**📡 실시간 통신 (SSE)**

- [SSE 도입 이유](SSE--vs-WebSocket)
- [SSE 이벤트 계약](실시간-통신-SSE-이벤트-계약)
- [이벤트 버퍼와 재연결](실시간-통신-이벤트-버퍼와-재연결)
- [멀티 인스턴스 전파](실시간-통신-멀티-인스턴스-전파)
- [참여자 수 집계](실시간-통신-참여자-수-집계)
- [SSE 팬아웃 구조](SSE-팬아웃-구조)

**🧠 Redis**

- [도입 배경](Redis-도입-배경)
- [Key 설계](Redis-Key-설계)
- [자료구조 선택](Redis-자료구조-선택)
- [Seed와 복구](Redis-Seed와-복구)
- [마감 예약 지연 큐](Redis-마감-예약-지연-큐)
- [분산 락과 ShedLock](Redis-분산-락-ShedLock)
- [캐싱 전략](Redis-캐싱-전략)
- [MySQL 정합성](Redis-MySQL-정합성)
- [TTL과 장애 대응](Redis-TTL과-장애-대응)

**🔐 인증과 권한**

- [인증 구조 개요](Auth-인증-구조-개요)
- [세션 vs JWT](Auth-세션-vs-JWT)
- [카카오 OAuth](Auth-카카오-OAuth)
- [전화번호 인증](Auth-전화번호-인증)
- [Redis Session 전환](인메모리-세션-‐--Redis-세션으로-전환)
- [권한과 게스트 접근](Auth-권한과-게스트-접근)
- [탈퇴와 개인정보](Auth-탈퇴와-개인정보)

**💾 데이터베이스**

- [MySQL 스키마](Database-MySQL-스키마)
- [주요 도메인 모델](Database-주요-도메인-모델)
- [경매방과 경매물품](Database-경매방과-경매물품)
- [입찰](Database-입찰)
- [낙찰 후보와 거래](Database-낙찰-후보와-거래)
- [인덱스 설계](Database-인덱스-설계)
- [Flyway 마이그레이션](Database-Flyway-마이그레이션)
- [Soft Delete 정책](Database-Soft-Delete-정책)

**📊 성능 측정**

- [부하 테스트 전략](Performance-부하-테스트-전략)
- [측정 지표](Performance-측정-지표)
- [Baseline](Performance-Baseline)
- [DB 커넥션 풀](Performance-DB-커넥션-풀)
- [물품 행 락 병목](Performance-물품-행-락-병목)
- [SSE 팬아웃](Performance-SSE-팬아웃)
- [JVM 메모리와 GC](Performance-JVM-메모리-GC)
- [결과 조회 캐싱](Performance-결과-조회-캐싱)
- [Redis 전환 후 재측정](Performance-Redis-전환-후-재측정)
- [최종 결과](Performance-최종-결과)

**☁️ 인프라**

- [AWS 구성](Infra-AWS-구성)
- [애플리케이션 서버](Infra-애플리케이션-서버)
- [RDS MySQL](Infra-RDS-MySQL)
- [Redis](Infra-Redis)
- [S3와 CloudFront](Infra-S3-CloudFront)
- [CI/CD](Infra-CI-CD)
- [환경 분리와 환경 변수](Infra-환경-분리와-환경-변수)
- [측정용 환경](Infra-측정용-환경)

**📈 모니터링**

- [Prometheus 지표](Monitoring-Prometheus-지표)
- [Grafana 대시보드](Monitoring-Grafana-대시보드)
- [로그 수집 (Loki)](Monitoring-로그-수집-Loki)
- [Slack 장애 알림](Monitoring-Slack-알림)
- [요청 추적 (traceId)](Monitoring-요청-추적-traceId)
- [운영 대응 절차](Monitoring-운영-대응-절차)

**🔧 트러블슈팅**

- [운영 서버 OOM](TS-운영-서버-OOM)
- [Full GC 20.8초 멈춤](TS-Full-GC-멈춤)
- [SSE 스트림 버퍼링](TS-SSE-버퍼링)
- [타임존 9시간 오차](TS-타임존-9시간-오차)
- [끊어진 SSE 연결](TS-SSE-끊어진-연결)
- [ddl-auto 데이터 소실](TS-ddl-auto-데이터-소실)
- [재시작 후 미마감](TS-재시작-후-미마감)
- [자동 마감 멈춤](TS-자동-마감-멈춤)
- [Redis Seed 유실](TS-Redis-Seed-유실)
- [RoomClosed 이벤트 유실](TS-RoomClosed-유실)
- [프록시 헤더와 Swagger](TS-프록시-헤더-Swagger)
- [share_code 세션 오염](TS-share-code-세션-오염)
- [측정 멱등키 누락](TS-측정-멱등키-누락)
- [측정 설정 미반영](TS-측정-설정-미반영)

**🤝 개발 문화**

- [팀 협업 규칙](Dev-팀-협업-규칙)
- [Git 브랜치 전략](Dev-Git-브랜치-전략)
- [Issue와 PR 컨벤션](Dev-Issue-PR-컨벤션)
- [코드 컨벤션](Dev-코드-컨벤션)
- [테스트 전략](Dev-테스트-전략)
- [AI 활용 규칙](Dev-AI-활용-규칙)
- [로컬 실행 방법](Dev-로컬-실행-방법)
- [부하 측정 환경 실행](Dev-부하-측정-환경-실행)

**🗒️ 회의록**

- [회의록 목록](회의록-목록)

**🔄 회고**

- [주간 회고](회고-주간-회고)
- [기술 선택의 변화](회고-기술-선택의-변화)
- [잘한 점](회고-잘한-점)
- [아쉬운 점](회고-아쉬운-점)
- [개선할 것](회고-개선할-것)
