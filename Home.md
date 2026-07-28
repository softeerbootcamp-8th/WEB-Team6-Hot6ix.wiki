# UpBid (Hot6ix)

> 입찰은 빠르게, 낙찰은 정확하게.

![UpBid](https://github.com/user-attachments/assets/942847be-6d04-4c6e-9893-d91609eaf235)

**현재 상태**: 2주차 — 최소 E2E 흐름 개발 중 (2026-07-28 기준)
**핵심 기술 과제**: 동시 입찰 정합성 · 실시간 상태 동기화 · 정확한 서버 기준 마감

[GitHub 저장소](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix) ·
[Figma WireFrame](https://www.figma.com/design/DVDS1Ie2YqLU25HW7HPXZB/Hot6ix?node-id=0-1&t=wireframe) ·
[Swagger UI](https://api.upbid.store/swagger-ui/index.html)

SNS(인스타 라이브, 카카오톡 오픈채팅, X, 디스코드 등)에서 댓글·DM·캡처로 수작업 진행되던
경매를, 링크와 QR 하나로 연결해 입찰부터 낙찰까지 서버가 투명하게 관리하는 실시간 경매
운영 서비스입니다.

"거래할 SNS가 없다"가 아니라 "SNS 안 경매가 댓글/채팅/DM/캡처로만 운영된다"는 것이
문제의 핵심입니다. UpBid는 새로운 마켓 플랫폼이 아니라, 판매자가 이미 쓰고 있는 SNS
라이브 방송을 보조하는 도구를 지향합니다.

이 Wiki는 "무엇을 만들었나"보다 "왜 이렇게 만들었나"에 집중한 기술 문서 아카이브입니다.
README보다 상세한 기술 의사결정, DB 설계, API 계약, 컨벤션, 배포 파이프라인을 여기에
모읍니다.

## 둘러보기

| 페이지 | 내용 |
| --- | --- |
| [ADR — 기술 의사결정 기록](ADR) | 실시간 통신 방식, Soft Close, 동시 입찰 정합성 등 "문제 → 대안 → 결정" |
| [DB 설계](DB-설계) | ERD, 테이블 구조, 설계 의도 |
| [API 명세](API-명세) | 공통 응답 형식, 인증 방향, Swagger UI |
| [컨벤션](컨벤션) | 브랜치·커밋·PR·코드 리뷰 규칙 |
| [배포 파이프라인](배포-파이프라인) | 인프라 구성과 CI/CD 흐름 |
| [그라운드룰](그라운드룰) | 협업 방식, 정기 일정, 의사소통 규칙 |

## 핵심 기능

- **빠른 참여** — 링크·QR 접속, 비로그인 미리보기, 입찰 시점에만 로그인 유도
- **실시간 경매** — 경매방 하나당 최대 3개 상품이 독립적으로 동시 진행 (상품별 현재가·리더보드·카운트다운)
- **정확한 낙찰** — 서버 시간 기준 마감, 이상 입찰 자동 거절, Soft Close(마감 직전 입찰 시 자동 연장), 자동 낙찰 확정
- **투명한 기록** — 입찰 이력, 낙찰 결과, 차순위 관리

## 서비스 흐름

**판매자**: 프로필/상품 준비 → 경매방 생성·공유(QR·링크) → 경매 진행(물품 시작·Soft Close·마감) → 결과 확인

**참여자**: 링크·QR로 접속 → 로그인 후 참여 → 실시간으로 현재가·순위 확인하며 입찰 → 결과 확인

> 판매자가 미리 등록해두는 **상품**(`products`)과, 그 상품을 실제 경매방에 편성한 것이
> **경매물품**(`auction_items`)으로 나뉩니다. 같은 상품을 여러 경매방에 재사용할 수 있다는
> 뜻입니다. 자세한 스키마는 [DB 설계](DB-설계) 참고.

전체 화면 흐름(구매자/판매자 6개 섹션)은 Figma WireFrame에 정리되어 있습니다.

- Figma WireFrame: https://www.figma.com/design/DVDS1Ie2YqLU25HW7HPXZB/Hot6ix?node-id=0-1&t=wireframe
  (같은 파일의 `Design` 페이지에는 화면 시안 여러 버전이 섞여 있어, 현재 기준 화면이
  확정되기 전까지는 WireFrame만 링크합니다.)

## 기술 스택

| 영역 | 스택 |
| --- | --- |
| Backend | Java 21, Spring Boot 4.x, Spring Data JPA |
| DB | MySQL 8.4 (RDS) |
| Realtime | 입찰 요청 HTTP, 결과·현황 전파는 SSE 방향으로 논의 중 (자세한 내용은 [ADR](ADR) 참고) |
| Infra | AWS ap-northeast-2 (EC2, RDS, S3), Docker, GitHub Actions |
| Test | JUnit 5 |
| Frontend | React 19, TypeScript, Vite, TanStack Router/Query, Tailwind CSS |

## 팀

| 이름 | 도메인 |
| --- | --- |
| 한기 | 입찰·낙찰 동시성 제어, 리더보드 |
| 우재, 서지 | 실시간 화면(SSE), Redis 캐싱·Rate Limiting, CI/CD |
| 승민 | 판매자 프로필·상품·경매방, 물품 상태(시작/Soft Close/마감/복구) |
| 원기 | 이벤트 기록, 낙찰 후보·차순위·결과 |

> GitHub 핸들·프로필 이미지는 README 작성과 함께 추후 채웁니다.

## 일정

4주 과정으로 진행합니다.

| 주차 | 목표 |
| --- | --- |
| 1주차 (07.20 ~ 07.26) | 기획 확정, ERD·와이어프레임·명세서 작성, 역할 분배 |
| 2주차 (07.27 ~ 08.02) | 최소 E2E 흐름 연결 |
| 3주차 (08.03 ~ 08.09) | MVP 완성 |
| 4주차 (08.10 ~ 08.16) | 통합 안정화·부하 검증·기술 회고 정리 |
