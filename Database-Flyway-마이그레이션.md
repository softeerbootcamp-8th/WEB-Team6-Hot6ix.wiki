# Flyway 마이그레이션

## 왜 도입했나

초기에는 엔티티와 연관관계가 자주 바뀌었습니다. 이 시기에 마이그레이션 파일을 변경할 때마다 작성하기보다, Hibernate가 엔티티를 기준으로 스키마를 매번 다시 만들도록 `ddl-auto: create`를 사용했습니다. 데이터가 초기화되는 동작과 위험은 알고 있었고, EC2 배포 후 엔티티와 스키마가 안정될 때까지만 한시적으로 쓰기로 한 설정이었습니다.

`update`도 검토했지만 컬럼 삭제, 타입 변경, 제약 조건을 정확하게 반영하지 않아 엔티티와 실제 스키마가 어긋날 수 있었습니다. 실제로 8월 3일 [PR #94](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/94)에서 `update`를 `create`로 되돌리며 이 이유와 Flyway 도입 후 `validate`로 바꿀 계획을 주석으로 남겼습니다.

다음 단계로는 Flyway 전환을 잡아 두었습니다. [이슈 #49](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/issues/49)에도 baseline, `validate`, 제약 조건과 배포 순서가 정리돼 있었습니다. EC2 배포 후 스키마가 안정되면 Flyway로 버전 관리를 시작할 계획이었고, 이슈 #96에서 실제 전환했습니다.

전환이 필요해진 이유는 두 가지였습니다.

- 엔티티와 API 구조가 안정되면서 변경 이력을 SQL로 남길 수 있는 시점이 됐습니다
- 운영 중 예기치 않은 재시작이 발생하면, 계획한 배포가 아니어도 `create`가 실행돼 데이터가 사라졌습니다

<br>

## 지금 설정

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

스키마는 Hibernate가 아니라 Flyway가 만듭니다. 엔티티를 바꾸면 `src/main/resources/db/migration`에 `V{다음번호}__{설명}.sql`을 직접 추가해야 합니다.

<br>

## 마이그레이션 목록

| 파일 | 내용 |
| --- | --- |
| `V1__baseline_schema.sql` | Flyway 도입 시점(#96)의 스키마 전체 |
| `V2__add_notified_at_and_deal_candidate_rank_index.sql` | `auction_items.notified_at` 컬럼, `deal_candidates` 순위 인덱스 (#290, #313) |
| `V3__add_bid_request_id.sql` | `bids.request_id` (입찰 멱등 키) |
| `V4__add_auction_items_status_end_at_index.sql` | `auction_items(status, end_at)` 인덱스 (#335) |

<br>

## V1을 손으로 쓰지 않은 이유

주석 그대로입니다.

> 손으로 쓴 것이 아니라, 빈 MySQL 8.4.9에 이 커밋을 `ddl-auto: create`로 띄워 Hibernate가 만든 스키마를 `mysqldump --no-data`로 뽑았다. **운영 RDS도 같은 Hibernate가 만든 것이라 이래야 실제 운영 스키마와 어긋나지 않는다.**
>
> `FKrst179ldcyphob14adwxf1u2g` 같은 제약 이름은 Hibernate가 지은 것인데, 운영에 그 이름으로 이미 있으므로 바꾸지 않는다. **바꾸면 운영과 새로 만드는 DB의 이름이 갈린다.**

<br>

## 테스트도 같은 마이그레이션을 쓴다

`src/test/resources`에 yaml이 없어서 Testcontainers 테스트가 `application.yaml`을 그대로 읽습니다. 그래서 **마이그레이션이 엔티티와 어긋나면 CI가 잡습니다.** `AbstractMySqlContainerTest`가 빈 컨테이너를 띄우므로 V1부터 다 돕니다.

> 마이그레이션이 CI에서 검증되는 유일한 수단입니다. 테스트만 `ddl-auto`로 남기면 깨진 걸 배포할 때 처음 알게 됩니다.

`@DataJpaTest` 슬라이스는 Flyway 자동설정을 기본으로 안 켜므로 `spring-boot-starter-flyway-test`를 의존성에 넣었습니다.

<br>

## 로컬 baseline

```yaml
# application-local.yaml
spring:
  flyway:
    baseline-on-migrate: true
```

주석 그대로입니다.

> 쓰던 로컬 DB에는 `create`가 만든 테이블만 있고 이력 테이블이 없다. 없으면 Flyway가 기동을 거부해서 **팀원 전원이 로컬 DB를 지워야 한다** (#96).

<br>

## 의존성

Boot 4는 자동 설정도 별도 모듈로 제공하므로 `flyway-core`만 추가하면 Flyway가 자동 구성되지 않습니다. Flyway 10부터는 DB별 지원 모듈도 분리되어 `flyway-mysql`이 없으면 MySQL을 지원하지 않습니다.

```gradle
implementation 'org.springframework.boot:spring-boot-starter-flyway'
implementation 'org.flywaydb:flyway-mysql'
```

<br>

## 관련 트러블슈팅

[Flyway 전환 전 운영 재시작으로 데이터가 초기화된 문제](TS-ddl-auto-데이터-소실)

---

[← 위키 홈으로](Home)
