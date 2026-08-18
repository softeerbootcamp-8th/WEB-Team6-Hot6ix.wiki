# 전체 시스템 아키텍처

<img width="960" alt="image" src="https://github.com/user-attachments/assets/ecd26e87-95b1-44e2-ad59-6adff6f3e223" />

## 구성 요소

| 계층 | 무엇 | 어디에 |
| --- | --- | --- |
| 프론트 | React SPA | S3 `upbid-frontend`(비공개) + CloudFront(OAC) |
| 진입 | Nginx | Public EC2 (배스천 — NAT·SSH 프록시도 겸함) |
| 애플리케이션 | Spring Boot (`docker compose` 서비스명 `app`, 이미지 `upbid-app`) | Private EC2 (Docker) |
| 영속 | MySQL 8.4 | RDS (Flyway) |
| 실시간 상태 | Redis 8.10 | 자체 호스팅 EC2 (자체 서명 인증서 + TLS, AOF) |
| 파일 | 상품, 프로필 이미지 등 | S3 `upbid-bucket` (presigned URL 업로드, CloudFront 없이 직접 서빙) |
| 관측 | Prometheus, Grafana, Loki | 측정용 EC2 (프라이빗 서브넷, 배스천을 NAT로 사용) |
| 외부 | 카카오 OAuth, NCP SENS(SMS), Slack Webhook | — |

**도메인은 진입점이 둘로 나뉩니다.** `api.upbid.store`는 백엔드로, 배스천의 Nginx가 Let's Encrypt 인증서로 TLS를 종단하고 앱 EC2(`10.0.1.88:8080`)로 프록시합니다. `www.upbid.store`/`upbid.store`는 프론트로, TLS 종단과 정적 파일 서빙을 CloudFront가 맡고 배스천 Nginx는 리다이렉트만 처리합니다.

**운영 애플리케이션 EC2는 한 대입니다.** 아래 Redis Pub/Sub 그림은 실제 서버 대수를 나타내는 배포도가 아니라, 앱 인스턴스가 늘어났을 때 동작하도록 구현한 전파 흐름입니다. 두 인스턴스 검증은 로컬 성능 측정 환경에서 진행했습니다.

**Redis의 AOF·`appendfsync` 설정은 EC2 프로세스 설정이라 배포 파이프라인이 관리하지 않습니다.** Spring profile을 바꿔도 반영되지 않으므로, 배포 체크리스트에서 `redis-cli`와 마운트 상태로 직접 확인합니다.

## 요청 하나가 지나가는 길

### 입찰 (쓰기)

```mermaid
flowchart LR
  U[사용자] -->|POST /bids| N[Nginx]
  N --> A[Spring Boot]
  A -->|Lua 스크립트| R[(Redis)]
  R -->|판정 결과| A
  A -->|응답| U
  R -->|Stream| C[Bid Stream Consumer]
  C -->|INSERT| M[(MySQL)]
  R -->|확장 시 Pub/Sub| S[다른 인스턴스]
  S -->|SSE| U2[다른 참여자]
```

입찰 판정은 Redis에서 즉시 끝나고, MySQL 저장은 Stream Consumer가 비동기로 합니다. 자세한 내용은 [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)와 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에 있습니다.

### 실시간 전파 (읽기)

```mermaid
flowchart LR
  A1[인스턴스 A] -->|이벤트 발행| R[(Redis Pub/Sub)]
  R --> A2[확장 시 인스턴스 B]
  R --> A3[확장 시 인스턴스 C]
  A2 -->|SSE| U1[구독자]
  A3 -->|SSE| U2[구독자]
```

입찰은 HTTP로 보내고 **결과 전파만 SSE**로 합니다. 이유는 [SSE 도입 이유](SSE--vs-WebSocket)에 있습니다.

## 설계 원칙

이 세 줄이 저장소 루트 `CLAUDE.md`에도 그대로 적혀 있습니다.

- **DB를 경매 상태의 Source of Truth로 사용한다.** Redis는 실시간 판정을 맡고, 최종 진실은 MySQL에 있습니다
- **실시간 성공 상태는 서버 커밋 전 확정하지 않는다.** 화면이 먼저 성공을 그리지 않습니다
- **프론트는 화면 제어만으로 권한을 보장하지 않고, 백엔드는 실제 권한을 검증한다**

---

[← 위키 홈으로](Home)
