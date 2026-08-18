# Redis 도입 배경

> Redis는 단순히 MySQL보다 빠르다는 이유로 도입하지 않았습니다.
> 비관적 락 구조의 정합성을 유지하면서, Hot Item 입찰 경쟁이 DB 커넥션 풀까지 전파되는 문제를 실제로 측정한 뒤 Redis Lua와 Stream으로 책임을 분리했습니다.

> **이 문서의 책임:** 측정한 병목, 검토한 대안과 Redis 채택 결론을 설명합니다. 자료구조·Lua·Stream·정합성의 세부 동작은 각 전문 문서로 분리합니다.
>
> **대표 구현:** [PR #337 — Redis Lua와 Stream 기반 입찰 처리 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337)

## 목차

- [MySQL 비관적 락 기준선](#출발점-mysql-비관적-락)
- [측정 결과와 병목 재정의](#측정부터-시작한-이유)
- [대안 비교와 최종 선택](#검토한-대안)
- [Redis Lua·Stream을 선택한 이유](#왜-redis-lua인가)
- [단계별 판정 원본](#단계별-source-of-truth)
- [장애 정책과 안전장치](#redis-장애-시-db로-우회하지-않는-이유)
- [검증·측정 원칙·도입 비용](#현재까지-검증한-것)
- [최종 결정](#최종-결정)

## 출발점: MySQL 비관적 락

초기 입찰 구조에서는 MySQL의 `SELECT ... FOR UPDATE`를 사용했습니다.

```text
입찰 요청
  ↓
DB 커넥션 획득
  ↓
AuctionItem SELECT ... FOR UPDATE
  ↓
최신 현재가로 입찰 검증
  ↓
Bid INSERT
  ↓
현재가·최고 입찰자 UPDATE
  ↓
COMMIT 후 응답
```

같은 물품에 대한 입찰을 MySQL 행 락으로 직렬화해 다음 정합성을 비교적 단순하게 보장했습니다.

- 현재가가 낮아지지 않는다.
- 최고 입찰자와 현재가가 같은 입찰을 가리킨다.
- 최신 상태로 입찰 금액을 다시 검증한다.
- 입찰 이력과 물품 상태를 하나의 트랜잭션으로 저장한다.
- 여러 애플리케이션 서버에서도 같은 MySQL 행을 기준으로 순서를 정한다.

비관적 락은 정합성 측면에서 잘못된 선택이 아니었습니다. 실제 동시 요청 테스트에서도 현재가 역전, 동시성 충돌과 5xx 없이 최종 최고가를 보존했습니다.

문제는 정합성이 아니라 상품에 경합이 몰리는 상황에서 발생하는 처리 비용이었습니다.

## 측정부터 시작한 이유

비관적 락이 있다는 이유만으로 이를 병목이라고 단정하지 않았습니다.

응답 지연은 다음처럼 서로 다른 구간에서 발생할 수 있기 때문입니다.

- DB 커넥션 획득 대기
- MySQL 행 락 대기
- 락 획득 후 검증과 쿼리
- 트랜잭션 커밋
- 애플리케이션 CPU
- RDS CPU
- 부하 발생기 자체의 한계

따라서 Redis 도입안을 먼저 확정하지 않고 다음 순서로 원인을 확인했습니다.

```text
비관적 락 코드의 트랜잭션·락 범위 확인
  ↓
필요한 지표 추가
  ↓
동일 물품과 분산 물품 비교
  ↓
커넥션 풀 크기별 비교
  ↓
일정 요청률로 처리 상한 측정
  ↓
Redis가 해결해야 할 문제 정의
```

최종 결정의 근거는 특정 기술에 대한 선호가 아니라 실제 배포 측정과 장애 시나리오였습니다.

## 측정 전 가설

처음에는 다음과 같이 예상했습니다.

```text
동일 물품에 요청 집중
  ↓
MySQL 행 락 대기 증가
  ↓
DB CPU 포화
  ↓
요청 처리 지연
```

하지만 응답 시간만 측정하면 락 대기와 커넥션 대기를 구분할 수 없습니다.

따라서 다음 지표를 함께 확인했습니다.

- API p50·p95·p99
- 요청 처리량과 승인 처리량
- HikariCP Active·Pending
- Connection Acquire 시간
- Connection Usage 시간
- MySQL Row Lock Wait
- 애플리케이션 CPU
- RDS CPU
- 최종 현재가와 최고 입찰자
- 비즈니스 거절과 시스템 오류

## 실제 병목

배포 환경에서 확인한 구조는 단순한 DB CPU 포화가 아니었습니다.

```text
Hot Item 입찰 집중
  ↓
같은 AuctionItem 행에서 직렬화
  ↓
락을 기다리는 트랜잭션도 DB 커넥션 점유
  ↓
HikariCP Active가 최대 크기에 도달
  ↓
추가 요청은 Connection을 얻기 전부터 Pending
  ↓
Acquire Latency와 API Tail Latency 증가
```

대표 측정에서 HikariCP 커넥션 사용시간 p95는 약 31 ~ 36ms였고, 동일 물품의 행 락 대기 p95는 약 21 ~ 22ms였습니다.

즉, 커넥션을 빌린 시간 중 상당 부분을 실제 SQL 실행이 아니라 같은 물품 행의 락을 기다리는 데 사용했습니다.

## Hot Item과 분산 물품 비교

같은 서버와 요청량에서 동일 물품에 집중한 경우와 여러 물품에 분산한 경우를 비교했습니다.

| VU | 동일 물품 승인/s | 분산 물품 승인/s | 차이 |
| ---: | ---: | ---: | ---: |
| 12 | 16.4 | 104.0 | 6.3배 |
| 20 | 14.9 | 107.7 | 7.2배 |
| 40 | 12.9 | 84.2 | 6.5배 |

요청량과 애플리케이션 코드는 같았지만 물품을 분산했을 때 승인 처리량이 크게 증가했습니다.

이 결과는 단순히 애플리케이션 서버가 느리거나 네트워크가 느린 것이 아니라 동일 물품의 직렬화가 처리량을 제한했다는 근거가 됐습니다.

## 커넥션 풀을 늘려도 해결되지 않았다

커넥션 풀을 늘리면 더 많은 요청이 락 앞까지 진입할 수 있습니다. 하지만 같은 물품 행은 여전히 한 번에 하나만 갱신할 수 있습니다.

| 커넥션 풀 | 승인/s | Lock Wait p95 |
| ---: | ---: | ---: |
| 5 | 10.7 | 11.7ms |
| 10 | 13.0~13.3 | 약 21ms |
| 20 | 10.6~11.2 | 약 49~51ms |
| 30 | 7.5 | 약 93ms |
| 40 | 7.0~7.5 | 약 109~120ms |

풀 크기를 10에서 40으로 늘렸지만 승인 처리량은 오히려 감소했습니다.

```text
커넥션 풀 증가
  ↓
동시에 DB에 들어간 요청 증가
  ↓
같은 행 락을 기다리는 트랜잭션 증가
  ↓
Connection Usage와 Lock Wait 증가
  ↓
요청당 DB 점유 비용 증가
```

커넥션 풀은 너무 작아도 앞단 병목이 되지만, Hot Item에서 계속 늘린다고 처리량이 증가하지도 않았습니다.

## 일정 요청률에서 확인한 상한

Closed Model은 서버 응답이 느려지면 부하 발생기의 다음 요청도 늦어집니다. 이를 보완하기 위해 일정 요청률로 입찰을 발생시키는 Open Model 테스트도 수행했습니다.

| 목표 요청률 | 실제 입찰 시도/s | 승인/s | 승인율 | p99 | Pending 최대 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 20/s | 19.9 | 19.4 | 97.3% | 49ms | 0 |
| 50/s | 49.5 | 23.5 | 47.5% | 72ms | 12 |
| 100/s | 98.7 | 22.6 | 22.9% | 225ms | 35 |

요청률을 50/s에서 100/s로 올려도 당시 Hot Item 승인 처리량은 약 23/s에 머물렀습니다.

이 값은 서비스의 절대적인 한계가 아니라 당시 배포 사양, 커넥션 풀과 입찰 금액 패턴에서 관측한 기준선입니다.

중요한 점은 요청량이 증가할 때 승인 처리량보다 Pending과 Tail Latency가 먼저 증가했다는 것입니다.

## CPU 부족이 주원인은 아니었다

해당 측정에서 CPU는 먼저 포화되지 않았습니다.

- 애플리케이션 EC2 CPU 최대: 약 63.6%
- RDS CPU: 약 65%
- CPU Credit 소진 없음
- 시스템 오류와 Connection Timeout 없음

CPU에 여유가 있는데도 동일 물품 승인 처리량이 증가하지 않았고, 요청을 여러 물품으로 분산하면 처리량이 크게 증가했습니다.

따라서 당시 해결해야 할 문제는 서버 전체 CPU 부족이 아니라 동일 행의 직렬화와 그 대기가 DB 커넥션까지 점유하는 구조였습니다.

## 문제를 다시 정의하다

측정 전에는 문제를 다음과 같이 생각했습니다.

> MySQL 비관적 락이 느리다.

측정 후에는 더 구체적으로 바뀌었습니다.

> 승인될지 거절될지 모르는 모든 입찰 요청이 DB 커넥션을 얻고, 동일 물품 행 락 앞에서 기다린다.

현재가보다 낮아서 거절될 요청도 최신 현재가를 확인하려면 락을 획득해야 했습니다.

```text
승인 요청
→ DB 커넥션
→ 행 락
→ INSERT·UPDATE
→ COMMIT

거절 요청
→ DB 커넥션
→ 행 락
→ 금액 검증 실패
→ ROLLBACK
```

거절 요청은 쓰기를 하지 않지만 DB 커넥션과 행 락 경로는 통과합니다.

따라서 개선 목표는 단순히 락 구현을 바꾸는 것이 아니라 다음과 같이 정했습니다.

```text
DB 커넥션을 얻기 전에
입찰 승인과 거절을 판정한다.
```

## 검토한 대안

| 방안 | 장점 | 남는 문제 | 결정 |
| --- | --- | --- | --- |
| 비관적 락 유지와 풀 조정 | 구현과 정합성 모델을 유지한다 | Hot Item의 직렬화와 DB 커넥션 점유가 남는다 | 기준선으로 유지 |
| 락 전 검증 확대 | 불필요한 락 획득을 일부 줄인다 | 가격처럼 최신 상태가 필요한 검증은 DB 안에 남는다 | 일부 적용 |
| 조건부 UPDATE | DB round trip을 줄일 수 있다 | 실패 사유 구분, Bid INSERT, Soft Close와 이벤트 결합이 복잡하다 | 미채택 |
| Redis 분산 락 + MySQL | DB 앞에서 요청 순서를 정할 수 있다 | 모든 요청의 조회·판정·저장은 여전히 DB가 담당한다 | 미채택 |
| Redis Lua + MySQL 동기 저장 | DB 진입 전 거절할 수 있다 | 사용자 응답이 다시 MySQL COMMIT을 기다린다 | 미채택 |
| Redis Lua + Stream 비동기 저장 | Redis에서 판정하고 DB 저장을 응답 경로 밖으로 분리한다 | 내구성·재시도·멱등성·운영 복잡도가 증가한다 | 채택 |

## 왜 Redis 분산 락만 사용하지 않았는가

Redis 분산 락을 DB 앞에 두면 동시에 MySQL에 진입하는 요청 수를 제한할 수 있습니다.

```text
요청
  ↓
Redis 분산 락 대기
  ↓
DB 커넥션 획득
  ↓
MySQL에서 현재가 조회·검증·저장
```

이는 DB 커넥션을 들고 행 락을 기다리는 문제를 줄일 수 있습니다.

하지만 다음 비용은 그대로 남습니다.

- 승인될 요청과 거절될 요청이 모두 MySQL에 진입한다.
- 현재가 조회와 입찰 규칙 검증이 DB에 남는다.
- 사용자 응답은 MySQL 커밋을 기다린다.
- Redis 락과 MySQL 트랜잭션을 하나의 원자적 작업으로 만들 수 없다.
- lease, timeout, watchdog과 소유권 검증이 필요하다.
- 락 만료 후 이전 작업이 늦게 커밋되는 문제에는 fencing 전략이 필요하다.

분산 락은 대기 장소를 MySQL에서 Redis로 옮기지만, DB에서 수행하던 판정 자체를 줄이지는 않습니다.

우리가 해결하려던 문제는 줄을 세우는 장소가 아니라 거절 요청까지 DB에 도착하는 구조였습니다.

## 왜 Redis Lua인가

개별 Redis 명령만 원자적으로 실행해서는 현재가 조회부터 Soft Close·이벤트 생성까지의 사이에 다른 요청이 끼어드는 것을 막을 수 없습니다. Lua를 선택해 검증과 상태 변경을 한 번의 Redis 실행으로 묶고, Redis를 진행 중 경매의 판정 주체로 만들었습니다.

검증 순서, requestId 처리와 원자성이 끝나는 지점은 [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰)에만 정리합니다.

## 왜 Redis Stream인가

승인 뒤 MySQL에 동기 저장하면 응답이 다시 DB 커넥션과 커밋을 기다리고, Lua 성공과 DB 호출 사이에 프로세스가 종료되면 전달 근거도 사라집니다. 그래서 Lua가 상태 변경과 `XADD`를 함께 끝낸 뒤 응답하고, Consumer가 MySQL을 비동기로 따라가게 했습니다.

비동기는 DB 저장을 제거하지 않고 사용자 요청 경로 밖으로 옮깁니다. Pending 우선 처리, ACK와 격리 규칙은 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에만 정리합니다.

## 단계별 Source of Truth

Redis 도입 과정에서 가장 중요한 결정은 Redis와 MySQL 중 하나를 서비스 전체의 영구적인 단일 원본으로 고르는 것이 아니었습니다.

경매 생명주기에 따라 판정 원본을 나눴습니다.

| 단계 | 판정 기준 | 영속 기준 |
| --- | --- | --- |
| 시작 전 | MySQL | MySQL |
| 시작 직후 | MySQL 데이터를 Redis에 Seed | MySQL |
| 경매 진행 중 | Redis Lua | Stream을 거쳐 MySQL |
| 마감 전환 | Redis 상태와 최종 스냅샷 | Stream을 거쳐 MySQL |
| 마감 반영 완료 후 | MySQL | MySQL |

이 표는 도입 결정을 이해하기 위한 요약입니다. 성공 응답의 의미, 마감 전환 조건과 장애 시점별 결과는 [Redis와 MySQL 사이의 정합성](Redis-MySQL-정합성)에만 정리합니다.

## Redis를 캐시로만 보지 않은 이유

일반적인 캐시는 사라져도 원본 DB에서 다시 만들 수 있습니다.

하지만 경매 진행 중 Redis 상태에는 MySQL보다 앞선 정보가 존재할 수 있습니다.

```text
Redis
- 현재가 30,000원
- 최고 입찰자 A
- endAt 10:00:30

MySQL
- 현재가 20,000원
- 최고 입찰자 B
- endAt 10:00:00
```

이 시점에 Redis가 사라졌다고 MySQL 상태를 그대로 다시 Seed하면 이미 승인된 입찰과 Soft Close를 되돌릴 수 있습니다.

따라서 진행 중 Redis는 단순 조회 캐시가 아니라 판정 원본입니다.

다만 모든 영속 책임까지 Redis에 맡긴다는 의미는 아닙니다. 승인 이력과 최종 결과는 Stream을 통해 MySQL에 계속 저장합니다.

## Redis 장애 시 DB로 우회하지 않는 이유

Redis 장애 시 입찰을 MySQL 비관적 락 방식으로 자동 전환하는 방안도 생각할 수 있습니다.

하지만 다음 문제가 있습니다.

```text
Redis 장애 직전 현재가: 30,000원
MySQL 반영된 현재가: 20,000원
```

이 상태에서 MySQL을 기준으로 25,000원 입찰을 승인하면 Redis에서 이미 승인된 30,000원보다 낮은 입찰이 성공하게 됩니다.

Consumer backlog가 완전히 비어 있다는 보장 없이 MySQL로 자동 전환하면 두 판정 원본이 동시에 존재합니다.

따라서 현재 정책은 다음과 같습니다.

```text
Redis 판정 상태를 신뢰할 수 없음
→ 입찰 Fail-Closed
→ Redis 복구와 상태 검증
→ 입찰 재개
```

가용성을 위해 낡은 상태로 입찰을 승인하는 것보다 입찰을 일시 중단해 정합성을 지키는 방향입니다.

## Redis 도입으로 해결하려는 것

| 문제 | Redis 구조의 대응 |
| --- | --- |
| 거절 요청도 DB 커넥션 사용 | Lua에서 거절해 MySQL 진입 차단 |
| 동일 물품 행 락 대기 | Redis 단일 실행 순서로 판정 |
| DB 커밋이 응답 지연에 포함 | Stream으로 MySQL 저장을 비동기화 |
| 다중 앱 서버의 공통 판정 상태 | 모든 서버가 같은 Redis 상태 사용 |
| HTTP 재시도 중복 | requestId 승인 결과 Hash |
| Consumer 재전달 중복 | `bids.request_id` UNIQUE |
| 입찰과 마감 경계 경쟁 | Redis Lua 상태 전이와 동일 Stream |
| 앱 종료 시 승인 이벤트 유실 | Lua 안에서 Hash 갱신과 XADD 결합 |

## Redis가 해결하지 않는 것

| 문제 | 별도로 필요한 대응 |
| --- | --- |
| Redis 프로세스·디스크 장애 | AOF와 영속 볼륨 |
| Redis와 MySQL의 원자적 커밋 | Stream, PEL, 멱등 재처리 |
| Consumer 영구 실패 | Fail-Stop, 격리, 운영자 복구 |
| Stream 처리량 부족 | backlog·lag 측정과 Consumer 구조 개선 |
| Redis 단일 장애점 | 복구 절차 또는 향후 HA 구성 |
| SSE 전달 실패 | 별도의 실시간 이벤트 정책 |
| Seed 실패 | 진행 물품 자동 Seed 복구 |
| Redis Cluster 확장 | Key Hash Slot과 파티셔닝 재설계 |

Redis를 도입했다고 내구성, 가용성, Exactly-once와 성능이 자동으로 보장되는 것은 아닙니다.

## 빠른 응답을 위해 추가한 안전장치

Redis Lua + Stream 비동기 구조는 사용자 응답을 빠르게 만들 수 있지만, 대신 장애 복구 책임을 가져옵니다.

### Idempotency-Key

클라이언트의 한 입찰 동작에는 하나의 requestId를 사용합니다.

- HTTP 재시도에는 같은 requestId를 사용한다.
- Redis는 최초 승인 결과를 재사용한다.
- 같은 requestId에 다른 물품·사용자·금액이 오면 충돌로 거절한다.
- MySQL은 `request_id` UNIQUE로 Stream 중복 저장을 막는다.

### AOF와 영속 볼륨

Redis를 직접 설치한 EC2에서는 다음 설정을 운영 내구성 기준으로 선택했습니다.

```text
appendonly yes
appendfsync always
영속 EBS 경로
```

`appendfsync always`는 승인 명령마다 fsync 비용을 지불하지만 성공 응답한 최근 입찰의 유실 가능성을 줄이기 위한 선택입니다.

설정 파일을 준비한 것과 실제 운영 프로세스에 적용·검증한 것은 구분해야 합니다. Redis 재시작 후 Hash, Stream과 PEL 복구 검증은 별도로 수행해야 합니다.

### COMMIT 후 ACK

Consumer는 MySQL 커밋에 성공한 후에만 Stream 이벤트를 ACK합니다.

```text
MySQL COMMIT
  ↓
XACK
  ↓
XDEL
```

DB 커밋 후 ACK 전에 앱이 종료되면 같은 이벤트가 재전달되지만 requestId로 중복 저장을 막습니다.

### Fail-Stop과 격리

실패한 입찰 이벤트를 건너뛰고 뒤의 마감 이벤트를 처리하면 누락된 입찰 상태로 낙찰을 확정할 수 있습니다.

현재는 실패 이벤트를 PEL에 남기고 뒤 이벤트 처리를 멈춥니다.

영구 실패는 별도 격리 Stream에 원문과 오류를 기록하지만 자동 ACK하지 않습니다. 정합성을 알 수 없는 상태에서 계속 진행하지 않기 위한 선택입니다.

## 현재 구현 구조

| 구간 | 핵심 책임 | 상세 문서 |
| --- | --- | --- |
| 시작 | MySQL 커밋 뒤 Redis Seed | [Redis Seed와 복구](Redis-Seed와-복구) |
| 입찰 | Lua가 판정·상태 변경·이벤트 생성을 원자 실행 | [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰) |
| 영속화 | Stream Consumer가 MySQL 반영 뒤 ACK | [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화) |
| 마감 이후 | MySQL을 최종 조회·거래 원본으로 전환 | [Redis와 MySQL 사이의 정합성](Redis-MySQL-정합성) |

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| Redis 물품 준비·Lua 실행 | [`domain/auction/store/AuctionRedisStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisStore.java) |
| 물품·참여자 Seed | [`backend/src/main/resources/lua/seed-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/seed-auction.lua) |
| 입찰 원자 판정 | [`backend/src/main/resources/lua/bid.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/bid.lua) |
| 마감 상태 전이 | [`backend/src/main/resources/lua/close-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/close-auction.lua) |
| 입찰 서비스 | [`domain/bid/service/BidService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidService.java) |
| Stream Consumer | [`domain/bid/stream/BidStreamConsumer.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamConsumer.java) |
| MySQL 영속화 | [`domain/bid/service/BidStreamPersistenceService.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/service/BidStreamPersistenceService.java) |
| 실패 격리 | [`domain/bid/stream/BidStreamQuarantineStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamQuarantineStore.java) |
| Stream 계측 | [`domain/bid/stream/BidStreamMetrics.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamMetrics.java) |

## 현재까지 검증한 것

코드와 통합 테스트에서 다음 내용을 검증했습니다.

- 동시 Lua 요청이 최신 Redis 상태를 기준으로 순차 판정된다.
- 입찰 승인과 Hash·Stream·멱등 결과가 함께 생성된다.
- 같은 requestId 재시도는 Stream 이벤트를 추가하지 않는다.
- 마감 이후 입찰은 Redis 시각으로 거절한다.
- Soft Close와 최고가 갱신이 한 Lua에서 처리된다.
- Consumer 재시작 후 Pending 이벤트를 다시 처리한다.
- MySQL 커밋 후 ACK 전 종료에도 중복 Bid가 생성되지 않는다.
- 높은 입찰 이후 낮은 이벤트가 저장돼도 DB 현재가가 내려가지 않는다.
- 입찰과 마감 이벤트를 Stream 순서대로 DB에 반영한다.
- 영구 실패 이벤트를 격리하고 뒤 이벤트 처리를 멈춘다.
- 한 poll에서 건수·시간 상한까지 Stream을 연속 처리한다.

## 아직 검증하지 않은 것

Redis 전환 후 동일한 배포 환경과 부하 조건의 최종 성능 재측정은 아직 수행하지 않았습니다.

따라서 다음 표현은 아직 사용할 수 없습니다.

> Redis 도입으로 처리량이 몇 배 증가했다.

> Redis 도입으로 p99가 몇 퍼센트 감소했다.

현재 단계에서 말할 수 있는 것은 구조적 변화와 정합성 테스트 결과입니다.

배포 환경에서 다음 항목을 다시 측정해야 합니다.

- Redis Lua 승인 처리량
- 입찰 API p50·p95·p99
- Hot Item과 분산 물품 차이
- DB SELECT·UPDATE 감소량
- HikariCP Active·Pending·Acquire 시간
- Redis CPU·메모리·Lua 실행 지연
- Stream 이벤트 유입량
- Consumer의 초당 MySQL 반영량
- 승인부터 MySQL 커밋까지의 지연
- backlog 증가와 회복 속도
- `ITEM_CLOSING`의 최대 지연
- Redis AOF fsync 비용
- Redis 재시작 후 복구
- 다중 애플리케이션 서버에서의 판정 일치

## Before/After 측정 원칙

Redis 효과와 인스턴스 확장 효과를 한 번에 바꾸면 원인을 구분할 수 없습니다.

다음처럼 축을 분리해야 합니다.

| 동시성 제어 | 앱 1대 | 앱 여러 대 |
| --- | --- | --- |
| MySQL 비관적 락 | 기존 기준선 | 별도 비교 대상 |
| Redis Lua | Redis 자체 효과 | Scale-out 효과 |

우선 같은 앱 인스턴스 수에서 비관적 락과 Redis Lua를 비교합니다.

```text
A → B
동일 서버 수
비관적 락 → Redis Lua
```

그다음 Redis Lua 구조를 유지한 채 앱 인스턴스를 늘립니다.

```text
B → D
Redis Lua 유지
앱 1대 → 여러 대
```

이렇게 해야 다음 두 질문을 구분할 수 있습니다.

- Redis Lua가 DB 경합과 응답 시간을 실제로 줄였는가?
- Redis 공통 상태를 사용하면 애플리케이션 Scale-out이 실제 처리량 증가로 이어지는가?

## 도입의 대가

Redis 도입으로 DB 요청 경로는 줄었지만 시스템 전체는 더 복잡해졌습니다.

```text
이전
MySQL 트랜잭션 하나

현재
Redis Hash
+ Lua
+ Stream
+ Consumer Group
+ PEL
+ MySQL 멱등 저장
+ AOF
+ Seed 복구
+ Fail-Stop
+ 격리와 운영 대응
```

새로 관리해야 할 장애 상태도 생겼습니다.

- Redis 상태는 갱신됐지만 MySQL 반영이 지연되는 상태
- Stream backlog가 지속해서 증가하는 상태
- Consumer가 Pending 이벤트에서 멈춘 상태
- Seed가 실패해 물품 Hash가 없는 상태
- Redis 재시작 후 AOF 복구가 필요한 상태
- SSE 전달은 실패했지만 입찰 승인은 유효한 상태

따라서 Redis 도입은 단순한 성능 최적화가 아니라 일관성 모델과 운영 책임을 바꾸는 구조 변경입니다.

## 최종 결정

비관적 락은 폐기해야 할 잘못된 구현이 아니라 정합성을 먼저 확보하기 위한 출발점이었습니다.

실제 배포 측정에서 다음 구조적 한계를 확인했습니다.

```text
Hot Item 경합
→ 행 락 대기
→ DB 커넥션 점유
→ HikariCP Pending
→ API Tail Latency 증가
```

이를 해결하기 위해 다음과 같이 역할을 나눴습니다.

```text
Redis Lua
→ 경매 진행 중 입찰·마감 판정

Redis Stream
→ 승인 이벤트의 비동기 전달과 재처리

MySQL
→ 영속 입찰 이력, 최종 결과와 거래
```

결론적으로 Redis는 MySQL을 제거하기 위해 도입한 것이 아닙니다.

> 경매 진행 중의 짧고 경쟁적인 판정은 Redis에서 처리하고, 복구 가능한 이벤트를 통해 MySQL에 영속화하기 위해 도입했습니다.

## 관련 문서

- [입찰 동시성 — 비관적 락](실시간-경매-입찰-동시성-비관적-락)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [입찰을 MySQL에 남기기](실시간-경매-Redis-Stream-입찰-영속화)
- [입찰 데이터베이스 설계](Database-입찰)
- [Redis Key 설계](Redis-Key-설계)
- [Redis 자료구조 선택](Redis-자료구조-선택)
- [Redis Seed와 복구](Redis-Seed와-복구)
- [Redis와 MySQL 정합성](Redis-MySQL-정합성)
- [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)
- [부하 테스트 전략](Performance-부하-테스트-전략)
- [기준선](Performance-Baseline)
- [DB 커넥션 풀](Performance-DB-커넥션-풀)
- [물품 행 락](Performance-물품-행-락-병목)

---

[← 위키 홈으로](Home)
