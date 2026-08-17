### [UpBid 위키](Home)

**이 서비스는 무엇인가**

- [만든 것](Project-서비스-소개)
- [풀려는 문제](Project-기획-배경)
- [무엇을 할 수 있나](Project-주요-기능)
- [고른 것들](Project-기술-스택)
- [누가 뭐를 맡았나](Project-팀원-및-역할)
- [4주 동안 한 일](Project-개발-일정)

**무엇으로 짜여 있나**

- [전체 구조](Architecture-전체-시스템-아키텍처)
- [백엔드](Architecture-Backend)
- [프론트엔드](Architecture-Frontend)
- [도메인 모델과 ERD](Architecture-도메인-모델과-ERD)
- [입찰 한 건이 지나가는 길](Architecture-주요-데이터-흐름)
- [API 계약](Architecture-API-계약)

**경매가 도는 방식**

- [상태와 전이 규칙](실시간-경매-상태와-전이-규칙)
- [입찰 정책과 검증](실시간-경매-입찰-정책과-검증)
- [입찰 동시성, 비관적 락](실시간-경매-입찰-동시성-비관적-락)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [입찰을 MySQL에 남기기](실시간-경매-Redis-Stream-입찰-영속화)
- [입찰 Rate Limiting](실시간-경매-입찰-Rate-Limiting)
- [Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장)
- [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)
- [마감 임박 알림](실시간-경매-마감-임박-알림)
- [마감 앞당기기](실시간-경매-마감-앞당기기)
- [낙찰과 차순위 이전](실시간-경매-낙찰과-차순위-이전)
- [경매방 자동 종료](실시간-경매-경매방-자동-종료)
- [서버가 죽었다 살아나면](실시간-경매-서버-재시작-복구)

**모두가 같은 화면을 보게 하기**

- [왜 SSE인가](실시간-통신-SSE-도입-이유)
- [이벤트 계약](실시간-통신-SSE-이벤트-계약)
- [끊겼다 붙으면](실시간-통신-이벤트-버퍼와-재연결)
- [멀티 인스턴스 SSE 전파 — Redis Pub/Sub](실시간-통신-멀티-인스턴스-전파)
- [참여자 수 세기](실시간-통신-참여자-수-집계)
- [SSE 팬아웃 구조](SSE-팬아웃-구조)

**Redis를 원장으로 쓴 이유**

- [캐시가 아니라 원장이 된 과정](Redis-도입-배경)
- [Key 설계](Redis-Key-설계)
- [자료구조 고르기](Redis-자료구조-선택)
- [비어 있을 때 되살리기](Redis-Seed와-복구)
- [마감 예약 지연 큐](Redis-마감-예약-지연-큐)
- [분산 락, ShedLock](Redis-분산-락-ShedLock)
- [캐싱 전략](Redis-캐싱-전략)
- [MySQL과 어긋나면](Redis-MySQL-정합성)
- [TTL과 장애 대응](Redis-TTL과-장애-대응)

**누구인지 확인하기**

- [인증 구조](Auth-인증-구조-개요)
- [세션이냐 JWT냐](Auth-세션-vs-JWT)
- [카카오 로그인](Auth-카카오-OAuth)
- [전화번호 인증](Auth-전화번호-인증)
- [세션을 Redis로](Auth-Redis-Session-전환)
- [게스트는 어디까지](Auth-권한과-게스트-접근)
- [탈퇴와 개인정보](Auth-탈퇴와-개인정보)

**무엇을 남기나**

- [MySQL 스키마](Database-MySQL-스키마)
- [도메인 모델](Database-주요-도메인-모델)
- [경매방과 경매물품](Database-경매방과-경매물품)
- [입찰](Database-입찰)
- [낙찰 후보와 거래](Database-낙찰-후보와-거래)
- [인덱스 설계](Database-인덱스-설계)
- [Flyway 마이그레이션](Database-Flyway-마이그레이션)
- [지우지 않고 지우기](Database-Soft-Delete-정책)

**재보기**

- [무엇을 어떻게 쟀나](Performance-부하-테스트-전략)
- [지표와 집계 규칙](Performance-측정-지표)
- [기준선](Performance-Baseline)
- [DB 커넥션 풀](Performance-DB-커넥션-풀)
- [물품 행 락](Performance-물품-행-락-병목)
- [SSE 팬아웃](Performance-SSE-팬아웃)
- [JVM 메모리와 Full GC](Performance-JVM-메모리-GC)
- [결과 조회 캐싱](Performance-결과-조회-캐싱)
- [Redis 전환 후](Performance-Redis-전환-후-재측정)
- [최종 결과](Performance-최종-결과)

**운영하기**

- [AWS 구성](Infra-AWS-구성)
- [애플리케이션 서버](Infra-애플리케이션-서버)
- [RDS MySQL](Infra-RDS-MySQL)
- [Redis](Infra-Redis)
- [S3와 CloudFront](Infra-S3-CloudFront)
- [CI/CD](Infra-CI-CD)
- [환경 분리와 환경 변수](Infra-환경-분리와-환경-변수)
- [측정용 환경](Infra-측정용-환경)
- [Prometheus 지표](Monitoring-Prometheus-지표)
- [Grafana 대시보드](Monitoring-Grafana-대시보드)
- [로그 수집](Monitoring-로그-수집-Loki)
- [Slack 장애 알림](Monitoring-Slack-알림)
- [요청 추적](Monitoring-요청-추적-traceId)
- [장애가 나면](Monitoring-운영-대응-절차)

**고장 기록**

- [운영 서버 OOM](TS-운영-서버-OOM)
- [Full GC가 20.8초 멈춘 일](TS-Full-GC-멈춤)
- [SSE 스트림 버퍼링](TS-SSE-버퍼링)
- [마감이 9시간 어긋난 일](TS-타임존-9시간-오차)
- [끊어진 연결이 나머지를 막던 일](TS-SSE-끊어진-연결)
- [재배포마다 데이터가 사라진 일](TS-ddl-auto-데이터-소실)
- [재시작 후 물품이 안 닫힌 일](TS-재시작-후-미마감)
- [자동 마감이 멈춘 일](TS-자동-마감-멈춤)
- [Redis Seed 유실](TS-Redis-Seed-유실)
- [RoomClosed 이벤트 유실](TS-RoomClosed-유실)
- [프록시 헤더가 Swagger를 막던 일](TS-프록시-헤더-Swagger)
- [share_code 재시도의 세션 오염](TS-share-code-세션-오염)
- [멱등키를 빠뜨리고 잰 일](TS-측정-멱등키-누락)
- [없는 설정으로 낸 결론](TS-측정-설정-미반영)

**같이 일한 방식**

- [협업 규칙](Dev-팀-협업-규칙)
- [Git 브랜치 전략](Dev-Git-브랜치-전략)
- [Issue와 PR](Dev-Issue-PR-컨벤션)
- [코드 컨벤션](Dev-코드-컨벤션)
- [로컬에서 띄우기](Dev-로컬-실행-방법)
- [부하 측정 환경 띄우기](Dev-부하-측정-환경-실행)
- [테스트 전략](Dev-테스트-전략)
- [AI를 어떻게 썼나](Dev-AI-활용-규칙)
- [회의록](회의록-목록)

**돌아보기**

- [주간 회고](회고-주간-회고)
- [기술 선택의 변화](회고-기술-선택의-변화)
- [잘한 점](회고-잘한-점)
- [아쉬운 점](회고-아쉬운-점)
- [다음에 개선할 것](회고-개선할-것)
