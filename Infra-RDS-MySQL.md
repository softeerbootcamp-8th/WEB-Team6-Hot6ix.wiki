# 데이터베이스 — RDS MySQL

`db.t4g.micro` 한 대, 단일 AZ, 기본 파라미터 그룹. 스키마는 Flyway가 관리하고
Hibernate는 `ddl-auto: validate`로 스키마를 건드리지 못하게 두 번(base, prod) 막아 둡니다.

## 구성

| 항목 | 값 |
| --- | --- |
| 엔진 버전 | MySQL 8.4.9 |
| 인스턴스 클래스 | `db.t4g.micro` (ARM Graviton2) |
| 가용성 | Multi-AZ 비활성화, `ap-northeast-2c` 단일 AZ |
| 스토리지 | gp3, 20GB 할당(오토스케일링 최대 1,000GB), 3,000 IOPS, 125MB/s |
| 파라미터 그룹 | `default.mysql8.4` — 커스텀 변경 없음, character_set/time_zone/max_connections 모두 엔진 기본값 |
| 저장 시 암호화 | KMS 활성화 |
| 삭제 보호 | 비활성화 |
| 백업 보존 | 7일, 백업 윈도우 04:27–04:57 KST |
| 유지보수 윈도우 | 매주 화요일 22:57–23:27 KST |
| 보안 그룹 | `upbid-sg-rds`(`sg-07981851b96ac8eae`) — `upbid-sg-app`, `upbid-sg-bastion-nat`, `upbid-monitor-sg` **세 보안 그룹 참조로만** 3306 허용, IP 직접 허용 없음 |

## 스키마 관리 — Flyway

`spring.flyway.baseline-on-migrate: true`가 `application-local.yaml`과 `application-prod.yaml`
양쪽에 있습니다. 초기에는 잦은 엔티티 변경을 빠르게 반영하기 위해 Hibernate `ddl-auto: create`를
의도적으로 사용했고, 스키마가 안정된 뒤 Flyway로 전환했습니다(이슈 #96). 기존 테이블은 있지만
이력 테이블(`flyway_schema_history`)만 없는 상태라, baseline이
없으면 Flyway가 "테이블이 이미 있다"며 첫 마이그레이션부터 실패합니다.

`spring.jpa.hibernate.ddl-auto: validate`를 base와 prod에 중복으로 넣어 둔 것도 같은 맥락입니다.
**prod 쪽 주석: "base가 바뀌어도 운영은 스키마를 자동 변경하지 않게 한 번 더 막는다."**

마이그레이션 파일(`src/main/resources/db/migration/`):

| 파일 | 내용 |
| --- | --- |
| `V1__baseline_schema.sql` | 베이스라인 |
| `V2__add_notified_at_and_deal_candidate_rank_index.sql` | `notified_at` 추가, `deal_candidate_rank` 인덱스 |
| `V3__add_bid_request_id.sql` | `bid_request_id` 추가 |
| `V4__add_auction_items_status_end_at_index.sql` | `(status, end_at)` 인덱스 |

`locations` 커스터마이징은 없어서 기본값(`classpath:db/migration`)을 씁니다. `build.gradle`은
`flyway-mysql`을 따로 명시하는데, **Flyway 10부터 DB별 지원이 별도 모듈로 갈려서 `flyway-core`만으론
MySQL을 인식하지 못하기 때문**입니다.

## 커넥션 풀 — HikariCP

`spring.datasource.hikari.maximum-pool-size: ${DB_POOL_SIZE:10}` 딱 한 줄만 있고, 나머지
(`connection-timeout`, `max-lifetime`, `minimum-idle` 등)는 HikariCP 기본값 그대로입니다
(connection-timeout 30s, max-lifetime 30분, idle-timeout 10분). **`10`은 지금 동작과 같은
기본값인데, 부하 측정에서 이 값 하나만 바꿔 재야 해서 밖으로 뺐습니다** — 고정돼 있으면
대조 실험마다 재배포가 필요했을 것입니다. 튜닝 이력과 측정값은 [DB 커넥션 풀](Performance-DB-커넥션-풀)에
정리합니다(현재 비어 있음).

## 주의할 점

- **기본 파라미터 그룹(`default.mysql8.4`)은 직접 수정할 수 없습니다.** character_set이나
  time_zone을 바꿔야 하면 커스텀 파라미터 그룹을 새로 만들어 교체해야 하고, 일부 값은
  적용에 재부팅이 필요합니다.
- **삭제 보호가 꺼져 있습니다.** 운영 DB인데 콘솔이나 CLI에서 실수로 삭제 명령이 나가면
  그대로 삭제됩니다.
- **Multi-AZ가 꺼져 있어 `ap-northeast-2c` 한 곳에만 있습니다.** 그 AZ에 장애가 나면
  DB가 복구될 때까지 서비스가 멈춥니다. ([전체 시스템 아키텍처](Architecture-전체-시스템-아키텍처)에도 같은 내용)
- `DB_POOL_SIZE`는 부하 측정용 손잡이입니다. 측정 중에 바꾼 값을 되돌리지 않고 배포하면
  평상시 운영값이 조용히 바뀝니다.

---

[← 위키 홈으로](Home)
