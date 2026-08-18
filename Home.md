# UpBid 위키

링크와 QR 하나로 참여하는 SNS 연계 실시간 경매 서비스. 소프티어 부트캠프 8기 Team 6. Hot6ix.

[서비스](https://www.upbid.store) · [저장소](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix) · [Swagger](https://api.upbid.store/swagger-ui/index.html) · [ERD](https://www.erdcloud.com/d/4FRa83M5MbkZsMeYY)

---

## 🔁 서비스 흐름

![UpBid 핵심 Flow](https://github.com/user-attachments/assets/3ebce61e-d68b-44c9-85aa-13a2544f7af3)

판매자가 경매방을 만들어 SNS에 공유하면, 구매자가 링크로 들어와 입찰합니다. 입찰 판정과 마감, 낙찰은 서버가 맡고, 거래는 서비스 밖에서 이어집니다. 각 단계를 어떻게 만들었는지는 아래 문서에 있습니다.

---

## 📚 문서 목록

| 분류 | 내용 |
| --- | --- |
| 📌 [프로젝트](Project-서비스-소개) | 서비스 소개, 기획 배경, 주요 기능, 기술 스택, 팀원과 역할 |
| 🏗️ [아키텍처](Architecture-전체-시스템-아키텍처) | 전체 구조, 백엔드와 프론트엔드, 도메인 모델, 데이터 흐름, API 계약 |
| ⚡ [실시간 경매](실시간-경매-상태와-전이-규칙) | 상태 전이, 입찰 정책과 동시성, Soft Close, 마감 스케줄링, 낙찰과 차순위 |
| 📡 [실시간 통신](SSE--vs-WebSocket) | SSE 도입 이유, 이벤트 계약, 재연결, 멀티 인스턴스 대응 |
| 🧠 [Redis](Redis-도입-배경) | 도입 배경, Key 설계, 지연 큐, 분산 락, MySQL 정합성 |
| 🔐 [인증과 권한](Auth-세션-vs-JWT) | 세션 선택 배경, Redis Session 전환, 게스트 접근과 권한 처리 |
| 💾 [데이터베이스](Database-MySQL-스키마) | 스키마, 도메인 모델, 인덱스 설계, Flyway, Soft Delete |
| 📊 [성능 측정](Performance-부하-테스트-전략) | 측정 전략과 지표, Baseline, 병목 분석, 개선 후 재측정 |
| ☁️ [인프라](Infra-AWS-구성) | AWS 구성, CI/CD, 환경 분리, 측정용 환경 |
| 📈 [모니터링](Monitoring-Prometheus-지표) | Prometheus, Grafana, Loki, Slack 알림, 운영 대응 절차 |
| 🔧 [트러블슈팅](TS-운영-서버-OOM) | OOM, Full GC, 타임존, 데이터 소실 등 운영 중 확인한 문제 |
| 🤝 [개발 문화](Dev-팀-협업-규칙) | 협업 규칙, 브랜치 전략, 컨벤션, 테스트, AI 활용 |
| 🗒️ [회의록](회의록-목록) | 날짜별 스크럼과 주간 회의 |
| 🔄 [회고](회고-주간-회고) | 주간 회고, 기술 선택의 변화, 잘한 점과 아쉬운 점 |

---

## 🔍 자주 찾는 문서

| 궁금한 것 | 문서 |
| --- | --- |
| 같은 물품에 입찰이 몰리면 누가 이기는가 | [입찰 동시성과 비관적 락](실시간-경매-입찰-동시성-비관적-락) · [Redis Lua 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰) |
| 서버가 여러 대가 될 때 이벤트 전파는 어떻게 대비했는가 | [멀티 인스턴스 전파](실시간-통신-멀티-인스턴스-전파) |
| 마감 직전 입찰은 어떻게 처리하는가 | [Soft Close 자동 연장](실시간-경매-Soft-Close-자동-연장) |
| 서버가 재시작돼도 물품이 제 시각에 닫히는가 | [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링) · [서버 재시작 복구](실시간-경매-서버-재시작-복구) |
| Full GC가 앱을 20.8초 멈춘 원인은 무엇인가 | [Full GC 트러블슈팅](TS-Full-GC-멈춤) · [JVM 메모리와 GC](Performance-JVM-메모리-GC) |
| 성능 측정값을 어떤 조건에서 믿을 수 있는가 | [부하 테스트 전략](Performance-부하-테스트-전략) · [측정용 환경](Infra-측정용-환경) |
| Redis를 왜 캐시가 아니라 원장으로 쓰는가 | [Redis 도입 배경](Redis-도입-배경) |
| 처음 정한 기술과 최종이 왜 다른가 | [기술 선택의 변화](회고-기술-선택의-변화) |

---

## 👥 팀

| <img width="96" src="https://github.com/user-attachments/assets/508bd507-dd85-49d5-baa6-f250ce1141c8" /> | <img width="96" src="https://github.com/user-attachments/assets/6c4f3fea-b740-4e93-9f1a-cd9f4fbddb8c" /> | <img width="96" src="https://github.com/user-attachments/assets/2895de91-b51d-4a7a-afcb-ff57f09a7f30" /> | <img width="96" src="https://github.com/user-attachments/assets/c00b45ee-9954-4f84-8120-c44b0544dbbd" /> | <img width="96" src="https://github.com/user-attachments/assets/b17f8a7f-a966-4d58-a193-ab9b36826ed2" /> |
| :---: | :---: | :---: | :---: | :---: |
| [기승민](https://github.com/KiSeungMin) | [김원기](https://github.com/cylin0201) | [정우재](https://github.com/Woojae-Jeong) | [최서지](https://github.com/choiseoji) | [최한기](https://github.com/choicold) |
| 마감 스케줄링·복구<br/>DB·락·부하 측정<br/>GC 분석·Figma·프론트 | 이벤트·낙찰·거래<br/>결과 화면<br/>AWS 배포·Redis 운영 | CI/CD · 회원·세션<br/>인증 화면<br/>SSE 집계·성능 측정 | 공통 계약 · 회원·인증<br/>SSE 연결·복구<br/>멀티 인스턴스 대응 | 입찰·리더보드<br/>이미지 업로드<br/>Redis Stream·상태 동기화 |

---

## 📓 관련 기록

팀 내부 문서에서 정리한 내용 중 외부에 공유할 수 있는 결정과 근거는 이 Wiki에 옮겨 두었습니다.

- 협업 방식과 규칙: [팀 협업 규칙](Dev-팀-협업-규칙) · [Git 브랜치 전략](Dev-Git-브랜치-전략) · [Issue와 PR 컨벤션](Dev-Issue-PR-컨벤션) · [코드 컨벤션](Dev-코드-컨벤션)
- 날짜별 논의와 결정: [회의록 목록](회의록-목록)
- 실행 환경과 설정 기준: [환경 분리와 환경 변수](Infra-환경-분리와-환경-변수)
- 성능 측정과 장애 기록: [부하 테스트 전략](Performance-부하-테스트-전략) · [트러블슈팅](TS-운영-서버-OOM)

실제 비밀값은 Wiki에 두지 않습니다. 키 이름과 기본값만 기록하고 값은 `.env`와 GitHub Secrets에서 관리합니다.
