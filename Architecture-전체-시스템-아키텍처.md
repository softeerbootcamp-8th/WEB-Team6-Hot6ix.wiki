# 전체 시스템 아키텍처

![아키텍처](
<img width="5136" height="1920" alt="upbid-architecture" src="https://github.com/user-attachments/assets/7cb37f4f-d37a-477f-afe9-340a02ce6ebf" />)


> 위 다이어그램은 단일 인스턴스 기준입니다. Redis 전환 이후 구성이 달라진 부분은 아래 표와 [장](Redis-도입-배경)을 함께 보세요.
>
> **TODO(인프라 담당)**: 다중 인스턴스와 Redis를 반영한 다이어그램으로 갱신해 주세요.

## 구성 요소

| 계층 | 무엇 | 어디에 |
| --- | --- | --- |
| 프론트 | React SPA | S3 + CloudFront |
| 진입 | Nginx | Public EC2 |
| 애플리케이션 | Spring Boot | Private EC2 (Docker) |
| 영속 | MySQL 8.4 | RDS |
| 실시간 상태 | Redis | 자체 호스팅 EC2 (자체 서명 인증서 + TLS) |
| 파일 | 이미지 | S3 (presigned URL 업로드) |
| 관측 | Prometheus, Grafana, Loki | 측정용 EC2 |
| 외부 | 카카오 OAuth, NCP SENS(SMS), Slack Webhook | — |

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
  R -->|Pub/Sub| S[다른 인스턴스]
  S -->|SSE| U2[다른 참여자]
```

**입찰 판정은 Redis에서 즉시 끝나고, MySQL 저장은 Stream Consumer가 비동기로 합니다.** 자세한 내용은 [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)와 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에 있습니다.

### 실시간 전파 (읽기)

```mermaid
flowchart LR
  A1[인스턴스 A] -->|이벤트 발행| R[(Redis Pub/Sub)]
  R --> A2[인스턴스 B]
  R --> A3[인스턴스 C]
  A2 -->|SSE| U1[구독자]
  A3 -->|SSE| U2[구독자]
```

입찰은 HTTP로 보내고 **결과 전파만 SSE**로 합니다. 이유는 [SSE 도입 이유](실시간-통신-SSE-도입-이유)에 있습니다.

## 설계 원칙

이 세 줄이 저장소 루트 `CLAUDE.md`에도 그대로 적혀 있습니다.

- **DB를 경매 상태의 Source of Truth로 사용한다.** Redis는 실시간 판정을 맡고, 최종 진실은 MySQL에 있습니다
- **실시간 성공 상태는 서버 커밋 전 확정하지 않는다.** 화면이 먼저 성공을 그리지 않습니다
- **프론트는 화면 제어만으로 권한을 보장하지 않고, 백엔드는 실제 권한을 검증한다**

---

[← 위키 홈으로](Home)
