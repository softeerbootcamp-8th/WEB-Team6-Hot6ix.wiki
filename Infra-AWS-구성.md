# AWS 인프라 구성

서울 리전 VPC 안에 서브넷 3개가 있고,
관리형 NAT Gateway 없이 배스천 EC2 한 대가 NAT·Nginx·SSH 점프박스를 모두 겸합니다.

## VPC와 서브넷

| 서브넷 | AZ | 유형 | 무엇이 있는지 |
| --- | --- | --- | --- |
| `upbid-public-a` | ap-northeast-2a | 퍼블릭 | 배스천 EC2(`t4g.nano`, 고정 EIP) |
| `upbid-private-app-a` | ap-northeast-2a | 프라이빗 | 앱 EC2(`t4g.micro`), Redis EC2, 관측 EC2 |
| `upbid-private-db-c` | ap-northeast-2c | 프라이빗 | RDS MySQL(`db.t4g.micro`) |

퍼블릭·프라이빗용 라우팅 테이블 3개가 있고,
인터넷 게이트웨이(`upbid-igw`)는 `upbid-rt-public`에만 연결됩니다.

## 배스천 = NAT + Nginx + SSH 프록시

퍼블릭 서브넷에 배스천 EC2 한 대만 있고, 이 한 대가 세 역할을 겸합니다.

- **NAT**: 프라이빗 서브넷(앱, Redis, 관측 EC2)의 아웃바운드 인터넷 트래픽이 이 인스턴스를 거쳐 나갑니다. 관리형 NAT Gateway를 쓰지 않습니다.
- **Nginx**: `api.upbid.store`를 TLS 종단하고 프라이빗 서브넷의 앱 EC2로 프록시합니다. `upbid.store`(apex)도 이 nginx가 받아서 `www.upbid.store`로 리다이렉트만 합니다.
- **SSH 점프박스**: 프라이빗 서브넷 인스턴스로 들어가는 SSH가 이 배스천을 거칩니다.

## 배스천 보안 그룹

| IP 버전 | 유형 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- | --- |
| IPv4 | 모든 트래픽 | 전체 | VPC 내부 | `nat` — NAT 반환 경로 허용 |
| IPv4 | HTTP | 80 | 전체 인터넷 | `nginx` |
| IPv4 | HTTPS | 443 | 전체 인터넷 | `nginx_ssl` |
| IPv4 | SSH | 22 | 허용된 관리자 IP | `bastion` |


## 트래픽 경로

```mermaid
flowchart LR
  I[인터넷] -->|IGW: upbid-igw| B["배스천 EC2<br/>NAT + Nginx + SSH<br/>upbid-public-a"]
  B -->|:8080| A["앱 EC2<br/>upbid-private-app-a"]
  A --> R[("Redis EC2<br/>프라이빗 서브넷")]
  A --> M[("RDS MySQL<br/>upbid-private-db-c")]
  A -.아웃바운드 NAT 경유.-> B
  R -.아웃바운드 NAT 경유.-> B
  B -.egress.-> I
```

## 주의할 점

- **RDS는 Multi-AZ가 꺼져 있어 `ap-northeast-2c` 단일 AZ로 돕니다.** 백업 보존 기간은 7일입니다.
  장애 시 그 AZ가 죽으면 DB가 같이 죽습니다.

[← 위키 홈으로](Home)
