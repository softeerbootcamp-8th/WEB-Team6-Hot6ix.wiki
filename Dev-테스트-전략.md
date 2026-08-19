# 테스트 전략

> 실제 DB에 붙는 테스트를 Testcontainers로 띄우고, 단위 테스트와 통합 테스트가 무엇을 나눠 맡는지 정해 두었습니다.

<br>

## 개요

초기 개발에서는 잦은 엔티티 변경을 반영하려고 `ddl-auto: create`를 의도적으로 사용했습니다. 그런데 테스트가 개발 DB를 함께 쓰면 테스트 실행도 같은 초기화를 일으키고, CI에는 MySQL이 없어 실행되지 않았습니다. 운영 설정과 별개로 테스트 DB를 격리해야 한다고 보고 Testcontainers를 도입했습니다([ddl-auto 전환 기록](TS-ddl-auto-데이터-소실)).

고른 것은 **Testcontainers**입니다. 테스트용 스키마를 별도로 두는 방식과의 차이는 "새 의존성이냐 아니냐"가 아니라 **"컨테이너를 준비하는 로직이 어디에 있느냐"**였습니다. Testcontainers는 순수 자바 라이브러리라서 로컬인지 CI인지를 구분하지 않고 **실행되는 머신의 Docker 소켓만 찾습니다.** 준비 로직이 CI 설정이 아니라 테스트 코드 안에 있어서 **별도 CI 설정 없이도 동작합니다.**

<br>

## 구성

| 항목 | 값 / 위치 | 설명 |
| --- | --- | --- |
| MySQL 컨테이너 | `global/support/AbstractMySqlContainerTest` | `mysql:8.4.9`를 `@ServiceConnection`으로 붙입니다. **이미지 버전을 로컬 개발 DB와 똑같이 고정**해 방언 차이를 없앴습니다 |
| Redis 컨테이너 | `global/support/AbstractRedisContainerTest` | 지연 큐, 분산 락, 입찰 Lua 테스트가 씁니다 |
| 컨트롤러 | `global/support/AbstractControllerTest` | 웹 계층 테스트 공통 |
| 스키마 | Flyway V1~ | `ddl-auto`는 전 프로필 `validate`입니다 |
| 테스트 수 | `src/test` 아래 클래스 124개 | 단위 테스트가 대부분이고 통합 테스트가 10여 개입니다 |
| 실행 | `./gradlew build` | CI(`CICD-BE.yml`)가 도는 명령과 같습니다 |

<br>

## 동작

컨테이너는 공용 베이스 클래스에서 한 번만 띄우고 재사용합니다. 클래스마다 새로 띄우면 부팅 비용이 테스트 수만큼 붙습니다.

```
./gradlew build
   ↓
AbstractMySqlContainerTest (static 블록에서 컨테이너 기동)
   ↓
Flyway V1~ 적용            ← 여기서 마이그레이션이 엔티티와 맞는지 검증됩니다
   ↓
ddl-auto: validate 통과
   ↓
테스트 실행
```

전 프로필을 `validate`로 둔 이유가 여기 있습니다. prod에서만 Flyway를 켜면 V1이 실제 엔티티와 맞는지를 로컬도 CI도 검증하지 않게 되고, **운영에 배포해서 `validate`가 터져야 알게 됩니다.** 지금은 마이그레이션이 엔티티와 어긋나는 순간 CI가 잡아 줍니다.

<br>

## 주의할 점

무엇을 통합 테스트로 쓰는지 정해 두었습니다. 프레임워크가 보장해 주는 `save()`나 `findById()`를 다시 검증하는 가치는 낮습니다. 가치가 높은 것은 **실제 DB와 JPA 동작에 의존하는 쪽**입니다.

- 메서드 이름으로 만든 복잡한 쿼리나 직접 쓴 쿼리
- unique, NOT NULL, 외래키 같은 **DB 제약**
- 연관관계 매핑, cascade, soft delete 조건
- fetch join과 N+1
- 비관적 락, 낙관적 락 같은 **동시성 설정**

비즈니스 규칙은 단위 테스트로 빠르게 많이 검증하고, Repository는 **DB 고유 동작이 필요한 핵심 사례만** 통합 테스트로 보완합니다.

통합 테스트가 실제로 그 버그를 잡는지 확인합니다. [#327](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/issues/327)에서 회귀 테스트를 붙인 뒤 고친 코드를 옛 동작으로 잠깐 되돌려 봤고, `expected: FAILED but was: IN_PROGRESS`로 실패하는 것을 확인했습니다. **테스트가 통과하는 것과 그 테스트가 무언가를 지키는 것은 다릅니다.**

테스트 간 상태가 격리되지 않습니다. 커밋하는 통합 테스트는 MySQL 컨테이너를 클래스끼리 함께 쓰기 때문에, 남긴 진행 중 물품이 다른 테스트에 영향을 줍니다. 실제로 `AuctionItemRepositoryTest`가 해당 원인으로 실패해 `@AfterEach`로 지우게 했습니다. **`AuctionRoomPublicCacheIntegrationTest`도 물품을 시작만 하고 안 닫습니다.** 지금은 실행 순서 덕에 안 걸리는 것이라 실행 순서가 바뀌면 실패할 수 있습니다.

Docker가 안 켜져 있으면 실패합니다. 이것이 Testcontainers를 고르면서 받아들인 비용입니다.

Spring Boot 4가 관리하는 Testcontainers는 2.x라 아티팩트명과 클래스 위치가 1.x와 다릅니다. 1.x 기준 문서와 예제가 그대로 안 통합니다.

관련 문서: [Flyway 마이그레이션](Database-Flyway-마이그레이션) · [CI/CD](Infra-CI-CD) · [코드 컨벤션](Dev-코드-컨벤션)

---

[← 위키 홈으로](Home)
