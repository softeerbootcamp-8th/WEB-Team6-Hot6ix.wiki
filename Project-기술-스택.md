# 기술 스택

버전만이 아니라 **왜 그것을 골랐는지**를 함께 적습니다. 선택 근거가 긴 항목은 별도 문서로 링크했습니다.

<br>

## Backend

| 스택 | 버전 | 고른 이유 |
| --- | --- | --- |
| Java | 21 | 가상 스레드를 쓸 수 있습니다. [서버가 여러 대일 때](실시간-통신-멀티-인스턴스-전파)에서 실제로 씁니다 |
| Spring Boot | 4.x | - |
| Spring Data JPA | - | JDBC Template은 대규모 배치에 SQL을 직접 쓰기 위한 것이고, 우리는 영속성 컨텍스트를 활용해 빠르게 개발하는 편이 낫다고 봤습니다. JPA도 낙관적·비관적 락을 지원해 동시성 제어가 충분합니다 ([데일리 스크럼 2026.07.27](스크럼-2026-07-27)) |
| QueryDSL (openfeign fork) | 7.x | 타입 안전한 동적 쿼리. 빌드 설정 변경이라 브랜치가 벌어지기 전에 먼저 넣었습니다 |
| Flyway (+ flyway-mysql) | - | 초기에는 잦은 엔티티 변경을 `ddl-auto: create`로 반영했고, 스키마가 안정된 뒤 변경 이력과 운영 데이터를 보존하기 위해 전환했습니다 ([Flyway 마이그레이션](Database-Flyway-마이그레이션)) |
| Spring Session Data Redis | - | 인메모리 `HttpSession`으로는 서버가 2대가 되면 로그인이 요청마다 풀립니다 ([Redis Session 전환](인메모리-세션에서-Redis-Session으로-전환)) |
| ShedLock | - | 스케줄러가 여러 인스턴스에서 중복 실행되는 것을 막습니다 ([분산 락과 ShedLock](Redis-분산-락-ShedLock)) |
| springdoc-openapi | 3.0.2 | `{도메인}Api` 인터페이스에 어노테이션을 몰아 Swagger UI를 실제 API 문서로 씁니다 |
| Actuator + Micrometer Prometheus | - | 부하 측정에서 서버 내부 지표를 봐야 했습니다 ([Prometheus 지표](Monitoring-Prometheus-지표)) |
| loki-logback-appender | 2.0.0 | 앱이 직접 Loki로 보냅니다. 앱 서버에 수집기 컨테이너를 띄울 메모리 여유가 없었습니다 |
| AWS SDK v2 (S3) | 2.50.2 | presigned URL로 이미지를 업로드합니다 |

<br>

## Database / Cache

| 스택 | 용도 |
| --- | --- |
| MySQL 8.4 (RDS) | Source of Truth. 경매·입찰·낙찰 기록 |
| Redis | 실시간 판정 기준 저장소, 세션, 마감 예약 지연 큐, Rate Limiting, 결과 조회 캐시 ([장](Redis-도입-배경)) |

<br>

## Frontend

| 스택 | 버전 | 고른 이유 |
| --- | --- | --- |
| React | 19 | - |
| TypeScript | 5.7 | - |
| Vite | 6 | - |
| TanStack Router | 1.95 | 파일 기반 라우팅. **Route 기반 구조**를 골랐습니다. URL 구조가 곧 파일 구조라 원하는 정보를 빠르게 찾을 수 있습니다 ([데일리 스크럼 2026.07.22](스크럼-2026-07-22)) |
| TanStack Query | 5.62 | 서버 상태와 화면 로컬 상태를 분리합니다 |
| Orval | 7.3 | OpenAPI에서 훅을 생성합니다. **직접 axios/fetch를 호출하지 않습니다** |
| Tailwind CSS | 4 | CSS-first 설정. 색상은 디자인 토큰만 씁니다 |
| shadcn/ui | - | radix-ui slot + cva + tailwind-merge |
| pnpm | 11.18 | - |

<br>

## Infra

| 스택 | 용도 |
| --- | --- |
| AWS ap-northeast-2 | EC2, RDS, S3, CloudFront |
| Docker / Docker Hub | 백엔드 이미지 빌드와 레지스트리 |
| GitHub Actions | CI/CD ([CI/CD](Infra-CI-CD)) |
| Prometheus + Grafana | 지표 수집과 대시보드 |
| Loki | 로그 수집 |
| k6 | 부하 발생기 ([부하 테스트 전략과 환경](Performance-부하-테스트-전략)) |

<br>

## Test

| 스택 | 용도 |
| --- | --- |
| JUnit 5 | 단위·통합 테스트 |
| Testcontainers | MySQL 컨테이너로 테스트 DB를 격리합니다. Redis는 `GenericContainer`로 띄워 ShedLock 락을 테스트합니다 |

<br>

## 도입하지 않은 것

| 항목 | 이유 |
| --- | --- |
| WebSocket | 단방향으로 충분했습니다. 입찰은 REST로 보내고 결과만 전파합니다 ([SSE 도입 이유](SSE-도입-이유)) |
| JWT | 세션으로 갔습니다 ([세션 vs JWT](세션-vs-JWT)) |
| Transactional Outbox | 검토했으나 도입하지 않았습니다. Redis Stream의 최소 한 번 전달과 `requestId` 멱등 저장으로 대신하고 있습니다 |
| ECS / EKS / 쿠버네티스 | 과정 제약으로 쓸 수 없습니다. 오토스케일링을 가정하고 설계했습니다 |
| 프론트엔드 테스트 러너 | 목업이 곧 사라지는데 목업 정합성 테스트를 새로 만드는 건 낭비라고 판단했습니다 (이슈 #92, `not planned`) |

---

[← 위키 홈으로](Home)
