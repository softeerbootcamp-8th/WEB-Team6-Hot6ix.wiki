# AWS 인프라 구성

VPC `10.0.0.0/16`(`vpc-02a9e225dae385d5a`, ap-northeast-2) 안에 서브넷 3개가 있고,
관리형 NAT Gateway 없이 배스천 EC2 한 대가 NAT·Nginx·SSH 점프박스를 모두 겸합니다.

## VPC와 서브넷

| 서브넷 | AZ | 유형 | 무엇이 있는지 |
| --- | --- | --- | --- |
| `upbid-public-a` | ap-northeast-2a | 퍼블릭 | 배스천 EC2(`t4g.nano`, 사설 `10.0.0.24`, 고정 EIP `3.36.33.153`) |
| `upbid-private-app-a` | ap-northeast-2a | 프라이빗 | 앱 EC2(`t4g.micro`, `10.0.1.88`), Redis EC2(`10.0.1.194`), 관측 EC2(`10.0.1.119`) |
| `upbid-private-db-c` | ap-northeast-2c | 프라이빗 | RDS MySQL(`db.t4g.micro`) |

라우팅 테이블 3개(`upbid-rt-public`, `upbid-rt-private`, `rtb-0386ae5998f0f0be0`)가 있고,
인터넷 게이트웨이(`upbid-igw`)는 `upbid-rt-public`에만 연결됩니다.

**RDS는 Multi-AZ가 꺼져 있어 `ap-northeast-2c` 단일 AZ로 돕니다.** 백업 보존 기간은 7일입니다.
장애 시 그 AZ가 죽으면 DB가 같이 죽습니다.

## 배스천 = NAT + Nginx + SSH 프록시

퍼블릭 서브넷에 배스천 EC2 한 대만 있고, 이 한 대가 세 역할을 겸합니다.

- **NAT**: 프라이빗 서브넷(앱, Redis, 관측 EC2)의 아웃바운드 인터넷 트래픽이 이 인스턴스를 거쳐 나갑니다. 관리형 NAT Gateway를 쓰지 않습니다.
- **Nginx**: `api.upbid.store`를 TLS 종단하고 앱 EC2(`10.0.1.88:8080`)로 프록시합니다. `upbid.store`(apex)도 이 nginx가 받아서 `www.upbid.store`로 리다이렉트만 합니다.
- **SSH 점프박스**: 프라이빗 서브넷 인스턴스로 들어가는 SSH가 이 배스천을 거칩니다.

## 보안 그룹 — `upbid-sg-bastion-nat` (`sg-0e56d047c99a2d3a6`)

| IP 버전 | 유형 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- | --- |
| IPv4 | 모든 트래픽 | 전체 | `10.0.0.0/16` | `nat` — VPC 내부에서 오는 트래픽(NAT 반환 경로) 전체 허용 |
| IPv4 | HTTP | 80 | `0.0.0.0/0` | `nginx` |
| IPv4 | HTTPS | 443 | `0.0.0.0/0` | `nginx_ssl` |
| IPv4 | SSH | 22 | `0.0.0.0/0` | `woojae` |
| IPv4 | SSH | 22 | `115.90.185.254/32` | `bastion` |

아웃바운드는 규칙 1개(세부 내용 미확인).

## 트래픽 경로

```mermaid
flowchart LR
  I[인터넷] -->|IGW: upbid-igw| B["배스천 EC2<br/>NAT + Nginx + SSH<br/>upbid-public-a"]
  B -->|:8080| A["앱 EC2<br/>upbid-private-app-a"]
  A --> R[("Redis EC2<br/>10.0.1.194")]
  A --> M[("RDS MySQL<br/>upbid-private-db-c")]
  A -.아웃바운드 NAT 경유.-> B
  R -.아웃바운드 NAT 경유.-> B
  B -.egress.-> I
```

## 주의할 점

- **`22`번 포트가 `0.0.0.0/0`에도 열려 있습니다(`woojae` 규칙).** 같은 보안 그룹에 특정 IP(`115.90.185.254/32`)로 좁힌 SSH 규칙(`bastion`)이 따로 있지만, 전체 허용 규칙이 살아 있는 한 그 제한은 의미가 없습니다.
- **배스천 EC2가 단일 장애점입니다.** NAT, `api.upbid.store` 진입, SSH 접근이 모두 이 한 대에 몰려 있어서, 이 인스턴스가 죽으면 프라이빗 서브넷의 아웃바운드 인터넷과 API 접근이 동시에 끊깁니다.
- **RDS Multi-AZ 비활성 + 단일 AZ(`2c`)** — 그 AZ 장애 시 DB 복구까지 서비스가 멈춥니다.
- RDS/Redis의 인스턴스 스펙과 설정 이유는 각각 [RDS MySQL](Infra-RDS-MySQL), [Redis](Infra-Redis) 페이지에 더 채웁니다(현재 비어 있음).

---

[← 위키 홈으로](Home)
