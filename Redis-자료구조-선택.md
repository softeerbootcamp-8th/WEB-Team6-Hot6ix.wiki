# Redis 자료구조 선택 — Hash, Set, ZSET, Stream

> Redis에 모든 데이터를 같은 형태로 저장하지 않았습니다.
> 변경 가능한 현재 상태, 참여 여부, 실행 시각이 있는 예약과 재처리가 필요한 이벤트는 서로 요구사항이 달라 각각 다른 자료구조를 선택했습니다.

> **이 문서의 책임:** Hash·Set·Sorted Set·Stream을 선택한 기준과 수명주기만 설명합니다. Lua 판정 순서는 [Redis Lua 기반 원자적 입찰](실시간-경매-Redis-Lua-원자적-입찰), Stream 장애 처리는 [Redis Stream 기반 입찰 영속화](실시간-경매-Redis-Stream-입찰-영속화)에서 다룹니다.
>
> **대표 구현:** [PR #337 — Redis Lua와 Stream 기반 입찰 처리 전환](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/337) · [PR #306 — Redis ZSET 마감 예약](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/pull/306)

## 목차

- [문서 범위와 전체 구성](#문서-범위)
- [Hash 선택](#물품-상태에-hash를-선택한-이유)
- [Set과 참여자 데이터](#참여자에-set을-선택한-이유)
- [requestId 결과와 Stream](#requestid-결과에-hash를-선택한-이유)
- [Sorted Set 기반 예약](#마감-예약에-sorted-set을-선택한-이유)
- [원자성·Cluster 제약·생명주기](#자료구조별-원자성-경계)
- [선택 결과와 검증](#선택-결과)
- [고정 코드 링크](#코드-위치)

## 문서 범위

이 문서는 경매 입찰과 마감 경로에서 사용하는 Redis 자료구조를 다룹니다.

- 물품의 실시간 상태
- 경매방 참여자
- 입찰 멱등성 결과
- MySQL 영속화 이벤트
- 실패 이벤트 격리
- 물품 마감과 마감 임박 알림 예약

인증 세션, SMS 인증과 일반 조회 캐시는 별도의 문서에서 다룹니다.

## 전체 구성

| Key | 자료구조 | 역할 |
| --- | --- | --- |
| `auction:item:{itemId}` | Hash | 진행 중 물품의 실시간 상태 |
| `auction:room:{roomId}:participants` | Set | 입찰 약관 동의 참여자 |
| `auction:room:{roomId}:participant-nicknames` | Hash | 참여자의 표시용 닉네임 |
| `auction:bid:request:{requestId}` | Hash | 승인 요청의 fingerprint와 최초 결과 |
| `auction:bid:stream` | Stream | MySQL에 반영할 입찰·마감 이벤트 |
| `auction:bid:stream:quarantine` | Stream | 실패 이벤트의 원문과 실패 정보 |
| `auction:bid:stream:quarantine:index` | Hash | 원본 recordId별 격리 중복 방지 |
| `auction:close:due` | Sorted Set | 물품 마감 예약 |
| `auction:closing-soon:due` | Sorted Set | 마감 임박 알림 예약 |

자료구조 선택 기준은 다음과 같습니다.

```text
필드 일부를 자주 읽고 변경하는 현재 상태
→ Hash

특정 사용자의 포함 여부
→ Set

실행 시각 순으로 꺼내고 재예약하는 작업
→ Sorted Set

순서·재전달·ACK가 필요한 이벤트
→ Stream
```

## 물품 상태에 Hash를 선택한 이유

진행 중 물품 상태는 하나의 값만 저장하는 것이 아니라 여러 필드가 함께 변경됩니다.

```text
roomId
sellerUserId
status
itemName
startingPrice
currentPrice
leaderUserId
bidIncrement
endAt
softCloseTriggerSeconds
softCloseExtendSeconds
totalExtensionSeconds
maxTotalExtensionSeconds
```

현재 Key는 다음과 같습니다.

```text
auction:item:{itemId}
```

예시는 다음과 같습니다.

```redis
HSET auction:item:10
  roomId 3
  sellerUserId 1
  status IN_PROGRESS
  itemName "포토카드"
  startingPrice 10000
  currentPrice 20000
  leaderUserId 5
  bidIncrement 1000
  endAt 1786975230000
  totalExtensionSeconds 30
  maxTotalExtensionSeconds 120
```

### String JSON과 비교

물품 전체를 JSON String으로 저장할 수도 있습니다.

```redis
SET auction:item:10 '{"currentPrice":20000,...}'
```

하지만 입찰 한 번에 변경되는 값은 일부입니다.

- `currentPrice`
- `leaderUserId`
- `endAt`
- `totalExtensionSeconds`

String JSON을 사용하면 다음 과정이 필요합니다.

```text
전체 JSON 읽기
→ 역직렬화
→ 일부 필드 수정
→ 전체 JSON 직렬화
→ 전체 값 다시 저장
```

Hash를 사용하면 필요한 필드만 읽고 갱신할 수 있습니다.

```redis
HGET auction:item:10 currentPrice

HSET auction:item:10
  currentPrice 20000
  leaderUserId 5
```

Lua에서도 JSON 전체를 해석하지 않고 `HGET`, `HSET`으로 직접 처리할 수 있습니다.

### 하나의 큰 Hash와 비교

모든 물품을 하나의 Hash에 넣는 방법도 있습니다.

```text
auction:items
  item:1 → JSON
  item:2 → JSON
  item:3 → JSON
```

현재는 물품마다 Key를 분리했습니다.

```text
auction:item:1
auction:item:2
auction:item:3
```

물품별 Key를 선택한 이유는 다음과 같습니다.

- 물품별 생명주기와 삭제 시점을 분리할 수 있다.
- Lua에서 특정 물품 상태를 직접 조회할 수 있다.
- 서로 다른 물품의 상태를 하나의 거대한 값으로 읽지 않는다.
- 잘못된 물품 하나의 상태가 다른 물품 필드와 섞이지 않는다.
- 향후 물품별 TTL이나 파티셔닝을 검토하기 쉽다.

대신 물품 수만큼 Redis Key가 증가합니다.

## Hash는 스키마를 자동으로 보장하지 않는다

Redis Hash에는 MySQL의 컬럼 타입, `NOT NULL`과 CHECK 제약이 없습니다.

다음처럼 필드가 없거나 잘못된 문자열이 저장될 수 있습니다.

```text
currentPrice 없음
bidIncrement = "abc"
status = "UNKNOWN"
```

따라서 Lua가 쓰기 전에 다음 내용을 검사합니다.

- Key의 Redis 자료형
- 필수 필드 존재 여부
- 숫자 필드의 정수 형식
- 입찰 단위가 양수인지
- 상태 값이 판정 가능한지

Hash를 선택하면 부분 읽기와 갱신이 편해지지만, 스키마 검증 책임이 애플리케이션과 Lua로 이동합니다.

## 참여자에 Set을 선택한 이유

입찰 판정에서 필요한 질문은 다음과 같습니다.

> 이 사용자가 해당 경매방의 참여 약관에 동의했는가?

현재 Key는 다음과 같습니다.

```text
auction:room:{roomId}:participants
```

참여자를 추가할 때는 `SADD`를 사용합니다.

```redis
SADD auction:room:3:participants 10
```

입찰 Lua에서는 `SISMEMBER`로 한 사람의 참여 여부만 확인합니다.

```redis
SISMEMBER auction:room:3:participants 10
```

전체 참여자 목록을 읽거나 Lua에서 반복하지 않습니다.

```text
참여자 10명
참여자 10,000명

특정 사용자 한 명의 포함 여부 확인
→ SISMEMBER 한 번
```

Lua는 실행되는 동안 다른 Redis 명령을 막기 때문에 참여자 수에 따라 반복시간이 늘어나지 않도록 하는 것이 중요합니다.

### List와 비교

참여자를 List에 저장하면 동일 사용자가 중복 삽입될 수 있고, 특정 사용자 포함 여부를 찾기 위해 순회해야 합니다.

```text
List
→ 중복 허용
→ 특정 회원 검색 O(N)

Set
→ 중복 자동 제거
→ SISMEMBER로 포함 여부 확인
```

따라서 순서가 필요하지 않고 유일한 사용자 ID의 포함 여부가 중요한 참여자 데이터에는 Set이 적합했습니다.

## 닉네임에 별도 Hash를 사용한 이유

Set은 사용자의 참여 여부만 저장할 수 있고 닉네임 같은 부가 정보를 함께 저장할 수 없습니다.

따라서 다음 Hash를 별도로 사용합니다.

```text
auction:room:{roomId}:participant-nicknames
```

```redis
HSET auction:room:3:participant-nicknames
  10 "구매자A"
  20 "구매자B"
```

입찰 승인 응답과 SSE에 표시할 닉네임은 다음처럼 조회합니다.

```redis
HGET auction:room:3:participant-nicknames 10
```

현재 구조에서 역할은 다음과 같이 분리됩니다.

```text
Set
→ 입찰 권한 판정

Hash
→ 화면 표시 메타데이터
```

하나의 Hash에서 `HEXISTS userId`로 참여 여부까지 확인하는 설계도 가능합니다. 현재는 권한을 나타내는 참여자 집합과 표시 정보를 명시적으로 분리했습니다.

그 대가로 두 자료구조의 상태를 함께 유지해야 합니다.

## 참여자 Set과 닉네임 Hash의 원자적 준비

참여자 Set만 생성되고 닉네임 Hash가 생성되지 않은 상태에서 입찰이 실행되면 참여자 검증은 통과하지만 닉네임 조회에 실패할 수 있습니다.

이를 막기 위해 `seed-auction.lua`가 다음 순서로 준비합니다.

```text
1. 참여자 nickname Hash 작성
2. 참여자 Set 작성
3. 두 자료구조에 준비 완료 marker 작성
4. 물품 Hash를 마지막에 공개
```

준비 완료 marker는 다음과 같습니다.

```text
__seed_initialized__
```

참여자가 한 명도 없는 경매방에서도 빈 Set과 Hash는 Redis에 Key로 남지 않을 수 있습니다. Marker를 넣어 데이터가 비어 있는 것과 아직 초기화하지 않은 것을 구분합니다.

입찰 Lua는 물품 Hash가 존재하면 참여자 Set과 닉네임 Hash도 준비됐다고 간주할 수 있습니다.

## requestId 결과에 Hash를 선택한 이유

승인된 입찰 요청은 다음 Key에 최초 결과를 저장합니다.

```text
auction:bid:request:{requestId}
```

저장하는 값에는 두 종류가 있습니다.

### 요청 fingerprint

- `itemId`
- `bidderUserId`
- `amount`

### 최초 승인 결과

- `roomId`
- `itemName`
- `bidderNickname`
- `acceptedAt`
- `endAt`
- `extendedSeconds`

같은 requestId가 다시 들어오면 Lua는 fingerprint를 직접 비교합니다.

```text
동일한 itemId·bidderUserId·amount
→ 최초 승인 결과 반환

하나라도 다름
→ IDEMPOTENCY_KEY_CONFLICT
```

JSON String으로 저장하면 Lua가 전체 JSON을 해석해야 합니다. Hash를 사용하면 필요한 필드를 `HGET`으로 읽어 비교하고 응답을 다시 만들 수 있습니다.

승인 결과는 요청 단위로 독립적인 생명주기를 가지므로 requestId마다 Key를 분리합니다.

거절 결과는 저장하지 않습니다. 승인된 요청만 결과 Hash를 생성합니다.

## 입찰 이력에 ZSET을 사용하지 않은 이유

Redis Sorted Set은 점수 순서로 데이터를 조회할 수 있으므로 입찰 금액을 score로 저장하는 방법을 생각할 수 있습니다.

```text
ZADD auction:item:10:bids
  20000 request-1
```

이 방법은 가격 순위 조회에는 편리할 수 있습니다.

하지만 현재 필요한 것은 단순한 Redis 리더보드가 아닙니다.

- 승인 이벤트를 순서대로 MySQL에 전달해야 한다.
- Consumer가 처리했는지 확인해야 한다.
- Consumer 종료 시 다시 전달해야 한다.
- Pending 이벤트를 확인해야 한다.
- 입찰과 마감 이벤트의 순서를 함께 보존해야 한다.
- 이벤트별 여러 필드를 전달해야 한다.

ZSET에는 Consumer Group, PEL과 ACK 개념이 없습니다.

따라서 영속화 이벤트에는 ZSET이 아니라 Stream을 선택했습니다.

실시간 최고가는 전체 입찰 이력을 Redis에서 정렬해 다시 계산하지 않고 물품 Hash의 `currentPrice`와 `leaderUserId`에 직접 저장합니다.

## 영속화 이벤트에 Stream을 선택한 이유

현재 Stream Key는 다음과 같습니다.

```text
auction:bid:stream
```

Stream에는 다음 이벤트가 들어갑니다.

- `BID_ACCEPTED`
- `ITEM_CLOSE_ADVANCED`
- `ITEM_CLOSING`

Stream을 선택한 이유는 다음과 같습니다.

- `XADD`로 이벤트를 추가한 순서를 보존한다.
- 하나의 이벤트에 여러 필드를 저장할 수 있다.
- Consumer Group으로 처리 작업을 분리할 수 있다.
- 읽은 이벤트를 PEL에서 추적할 수 있다.
- DB 커밋 후 `XACK`할 수 있다.
- Consumer가 종료되면 `XCLAIM`으로 Pending을 회수할 수 있다.

```text
XADD
  ↓
XREADGROUP
  ↓
PEL
  ↓
MySQL COMMIT
  ↓
XACK
  ↓
XDEL
```

### List와 비교

Redis List도 `LPUSH`, `BRPOP`을 이용해 큐로 사용할 수 있습니다.

하지만 Consumer가 값을 꺼낸 직후 종료되면 처리 중이던 값을 별도로 복구해야 합니다.

Stream은 Consumer Group과 PEL을 통해 전달됐지만 완료되지 않은 이벤트를 관리합니다.

### Pub/Sub과 비교

Pub/Sub은 현재 연결된 Subscriber에게 실시간 메시지를 전달하지만 메시지를 보관하지 않습니다.

```text
이벤트 발행 시 Consumer 종료
→ 메시지 유실
```

입찰 이력은 나중에 MySQL에 반드시 반영돼야 하므로 Pub/Sub을 영속화 채널로 사용할 수 없습니다.

Pub/Sub은 화면 실시간 전파에 사용할 수 있지만, DB 영속화에는 Stream이 필요합니다.

## 하나의 Stream을 선택한 이유와 대가

입찰과 마감 이벤트는 현재 하나의 Stream에 기록합니다.

```text
BID_ACCEPTED
BID_ACCEPTED
ITEM_CLOSING
```

같은 Stream을 한 Consumer가 순차 처리하면 선행 입찰을 MySQL에 반영한 뒤 물품을 마감할 수 있습니다.

이는 입찰과 마감 순서를 단순하게 보장한다는 장점이 있습니다.

하지만 다음 대가가 있습니다.

- 서로 다른 경매방도 하나의 전역 처리 순서를 공유한다.
- 영구 실패 이벤트 하나가 뒤의 모든 이벤트를 막을 수 있다.
- 단일 Consumer의 DB 처리량이 전체 처리량 상한이 될 수 있다.
- Stream 파티셔닝과 병렬 Consumer가 어렵다.

향후 파티셔닝하더라도 같은 물품의 입찰과 마감은 반드시 같은 파티션에 들어가야 합니다.

현재는 실제 배포 환경에서 이벤트 유입량과 Consumer 처리량을 측정하기 전까지 단일 Stream 구조를 유지합니다.

## 실패 원문에 Stream, 중복 방지에 Hash

영구 실패 또는 재시도 소진 이벤트는 다음 격리 Stream에 기록합니다.

```text
auction:bid:stream:quarantine
```

격리 이벤트는 발생 순서와 원본 내용을 보존해야 하므로 Stream이 적합합니다.

저장 내용은 다음과 같습니다.

- 원본 Stream Key
- 원본 recordId
- 이벤트 유형
- 원본 필드
- 실패 종류와 코드
- 예외 클래스와 메시지
- 전달 횟수
- 격리 시각
- Consumer 이름

그러나 Stream만 사용하면 특정 원본 recordId가 이미 격리됐는지 확인하기 위해 전체 이벤트를 검색해야 합니다.

따라서 별도 Index Hash를 사용합니다.

```text
auction:bid:stream:quarantine:index

field: originalRecordId
value: quarantineRecordId
```

```text
Stream
→ 순서와 실패 원문 보존

Hash Index
→ 원본 recordId의 격리 여부를 즉시 확인
```

격리 Stream의 `XADD`와 Index Hash의 `HSET`은 하나의 Lua로 처리해 둘 중 하나만 생성되는 상태를 줄입니다.

## AOF와 Stream은 역할이 다르다

AOF도 Redis 명령을 순서대로 파일에 기록하므로 Stream과 비슷한 로그처럼 보일 수 있습니다.

하지만 목적이 다릅니다.

| 구분 | AOF | Redis Stream |
| --- | --- | --- |
| 목적 | Redis 자체 데이터 복구 | 애플리케이션 이벤트 전달 |
| 기록 대상 | Redis에서 실행된 명령 | 애플리케이션이 정의한 이벤트 |
| Consumer Group | 없음 | 있음 |
| Pending 관리 | 없음 | 있음 |
| ACK | 없음 | 있음 |
| 재처리 상태 | 애플리케이션에서 알 수 없음 | PEL로 확인 |
| MySQL 반영 계약 | 없음 | 이벤트 필드로 정의 |

AOF는 Redis Hash와 Stream을 Redis 재시작 후 복구하기 위한 내구성 장치입니다.

Stream은 MySQL Consumer에게 `BID_ACCEPTED`와 같은 비즈니스 이벤트를 전달하기 위한 자료구조입니다.

AOF 파일을 읽어 MySQL 영속화 이벤트를 대신할 수 없습니다.

## 마감 예약에 Sorted Set을 선택한 이유

물품 마감 예약은 다음 두 값이 필요합니다.

```text
무엇을 실행할 것인가
→ auctionItemId

언제 실행할 것인가
→ endAt
```

Sorted Set에서는 member와 score로 이를 표현할 수 있습니다.

```redis
ZADD auction:close:due
  1786975230000 10
```

```text
member = auctionItemId
score = 실행할 epoch millis
```

실행 시각이 지난 예약은 점수 범위로 조회합니다.

```redis
ZRANGEBYSCORE auction:close:due
  -inf {now}
```

Sorted Set을 선택한 이유는 다음과 같습니다.

- 실행 시각 순으로 예약을 조회할 수 있다.
- 점수 범위로 현재 처리할 대상만 가져올 수 있다.
- 같은 물품 ID를 다시 `ZADD`하면 실행 시각을 갱신할 수 있다.
- Soft Close로 마감 시각이 바뀌어도 member 중복 없이 score만 변경된다.
- 가장 가까운 예약과 밀린 예약 수를 조회할 수 있다.

### Stream과 비교

Stream은 이벤트가 추가된 순서를 보존하지만 미래의 특정 시각이 됐을 때 이벤트를 깨우는 기능은 없습니다.

마감 예약은 입력 순서가 아니라 실행 예정 시각 순서가 중요합니다.

```text
먼저 등록됐지만 11시에 마감
나중에 등록됐지만 10시에 마감

→ 10시 예약을 먼저 실행
```

따라서 마감 예약에는 Stream보다 Sorted Set이 적합합니다.

## 마감과 마감 임박 알림 ZSET을 분리한 이유

현재 두 개의 Sorted Set을 사용합니다.

```text
auction:close:due
auction:closing-soon:due
```

같은 물품이라도 마감 시각과 마감 임박 알림 시각은 다릅니다.

ZSET의 한 Key 안에서 같은 member는 하나의 score만 가질 수 있습니다.

```text
member = item 10
score = 알림 시각

같은 Key에 다시 저장
member = item 10
score = 마감 시각

→ 기존 알림 시각이 덮어써짐
```

따라서 용도가 다른 두 예약은 Key를 분리했습니다.

같은 `RedisDelayQueue` 구현을 사용하지만 생성할 때 서로 다른 Key를 주입합니다.

## 예약을 꺼낼 때 바로 삭제하지 않는 이유

마감 시각이 지난 예약을 조회하면서 즉시 `ZREM`하면 처리 서버가 종료됐을 때 예약이 사라질 수 있습니다.

```text
예약 조회 및 삭제
  ↓
처리 서버 종료
  ↓
마감 실행 안 됨
  ↓
ZSET에도 예약 없음
```

현재 `claimDue()`는 예약을 삭제하지 않고 visibility timeout만큼 뒤로 미룹니다.

```text
예약 시각 도달
  ↓
Lua로 due 예약 조회
  ↓
score를 현재 + visibility로 변경
  ↓
처리 성공
  ├─ 성공 → ZREM
  └─ 실패·서버 종료 → visibility 이후 다시 조회
```

조회와 score 변경은 하나의 Lua로 처리합니다. 여러 서버가 동시에 같은 예약을 집는 가능성을 줄이기 위해서입니다.

처리 도중 Soft Close 등으로 새로운 예약 시각이 저장될 수 있으므로, 이전 claim이 새 예약을 삭제하지 않도록 기대한 score와 일치할 때만 삭제하는 Lua도 사용합니다.

## ZSET은 판정 원본이 아니다

마감 예약 ZSET은 언제 물품을 다시 확인할지를 나타내는 스케줄링 인덱스입니다.

```text
ZSET 예약 도달
  ↓
마감 처리 실행
  ↓
현재 물품 상태와 endAt 재검증
  ↓
마감 또는 재예약
```

Soft Close로 실제 `endAt`이 변경됐는데 낡은 예약이 실행되더라도 물품을 즉시 마감하지 않고 최신 상태를 확인해야 합니다.

따라서 ZSET이 손상되거나 유실되면 예약 실행은 늦어질 수 있지만, 저장된 score만 보고 경매 결과를 확정하지는 않습니다.

필요하면 진행 중 물품 상태를 조회해 누락된 예약을 다시 채울 수 있습니다. 이때 기존 ZSET 예약을 과거 DB 시각으로 덮어쓰지 않도록 `ZADD NX`에 해당하는 `addIfAbsent`를 사용합니다.

## 자료구조별 원자성 경계

자료구조를 선택하는 것만으로 여러 작업의 원자성이 자동으로 보장되지는 않습니다.

| 작업 | 원자적으로 묶는 방법 |
| --- | --- |
| 참여자 Set·닉네임 Hash·물품 Hash 준비 | `seed-auction.lua` |
| 참여자 ID와 닉네임 추가 | `add-auction-participant.lua` |
| 물품 Hash 갱신·Stream XADD·request Hash 저장 | `bid.lua` |
| 물품 마감 전이·Stream XADD | `close-auction.lua` |
| 격리 Stream XADD·Index Hash HSET | `quarantine-bid-stream.lua` |
| ZSET due 조회·visibility 연기 | `RedisDelayQueue`의 claim Lua |
| ZSET 조건부 삭제 | cancel-if-deferred Lua |

Hash, Set, Stream과 ZSET은 각각 개별 명령의 동작만 보장합니다. 여러 자료구조가 함께 변경돼야 하면 Lua로 경계를 명시해야 합니다.

## 현재 구조의 Redis Cluster 제약

현재 경매 입찰 구조는 단일 Redis 인스턴스를 전제로 합니다.

`bid.lua`는 한 번에 다음 Key를 사용합니다.

```text
auction:item:{itemId}
auction:bid:request:{requestId}
auction:bid:stream
auction:room:{roomId}:participants
auction:room:{roomId}:participant-nicknames
```

Redis Cluster에서는 하나의 Lua가 접근하는 Key들이 같은 Hash Slot에 있어야 합니다.

현재 Key들은 같은 Hash Tag를 공유하지 않으며, 물품별 Key와 하나의 전역 Stream을 동시에 사용합니다. 따라서 현재 설계 그대로 Redis Cluster로 전환할 수 없습니다.

Cluster를 도입하려면 다음 내용을 함께 재설계해야 합니다.

- Lua에서 접근하는 Key의 Hash Tag
- 전역 Stream의 파티셔닝
- 물품과 경매방 Key의 Slot 기준
- requestId 결과의 위치
- 같은 물품의 입찰·마감 순서 보장
- 파티션별 Consumer Group

현재 운영 범위는 직접 설치한 단일 Redis 프로세스와 재시작 복구까지이며 Redis Cluster는 범위에 포함하지 않습니다.

## 자료구조별 생명주기

| 자료구조 | 생성 시점 | 정리 기준 |
| --- | --- | --- |
| 물품 Hash | 물품 시작 Seed | 마감 후 복구 유예기간이 끝난 뒤 |
| 참여자 Set | 방 시작 또는 물품 Seed | 경매방 종료 후 |
| 참여자 닉네임 Hash | 방 시작 또는 물품 Seed | 경매방 종료 후 |
| requestId 결과 Hash | 입찰 최초 승인 | 마감 후 재시도 유예기간이 끝난 뒤 |
| 영속화 Stream 이벤트 | Lua 승인 또는 마감 전이 | MySQL COMMIT 후 XACK·XDEL |
| 격리 Stream | 영구 실패 또는 재시도 소진 | 운영자 확인·복구 정책에 따름 |
| 마감 ZSET member | 물품 시작·연장 | 마감 성공 후 제거 |
| 임박 알림 ZSET member | 물품 시작·연장 | 알림 성공 또는 물품 마감 후 제거 |

자료구조마다 복구와 재시도에 필요한 기간이 다르므로 하나의 공통 TTL을 무조건 적용하지 않습니다.

## 선택 결과

| 요구사항 | 선택 |
| --- | --- |
| 물품 필드 일부 조회·변경 | Hash |
| 참여 여부 O(1) 확인 | Set |
| 사용자별 닉네임 조회 | Hash |
| 요청 fingerprint와 승인 결과 재사용 | Hash |
| MySQL 영속화 이벤트 전달 | Stream |
| Consumer 장애 후 재처리 | Stream Consumer Group과 PEL |
| 실패 원문 보존 | Stream |
| 실패 원본 recordId 중복 확인 | Hash |
| 실행 시각 순 예약 | Sorted Set |
| Soft Close 예약 시각 갱신 | 동일 ZSET member의 score 변경 |

## 검증한 항목

현재 단위·통합 테스트에서 다음 내용을 확인합니다.

- 참여자 Set과 닉네임 Hash가 준비된 후 물품 Hash를 공개한다.
- 참여자가 없는 방도 준비 완료 marker로 초기화 여부를 구분한다.
- 잘못된 Key 자료형이면 상태 변경 전에 실패한다.
- 승인 시 물품 Hash, requestId Hash와 Stream 이벤트가 함께 생성된다.
- 동일 requestId 재시도는 Stream을 추가하지 않는다.
- 격리 Stream과 Index Hash에 동일 원본을 한 번만 저장한다.
- 같은 물품의 마감 예약을 다시 등록하면 score가 갱신된다.
- 존재하지 않는 예약만 복구용으로 추가할 수 있다.
- due 예약을 claim하면 삭제하지 않고 visibility 뒤로 미룬다.
- 처리 중 예약이 변경되면 과거 claim이 새 예약을 삭제하지 않는다.

## 남은 과제

- Redis 전환 후 자료구조별 메모리 사용량 측정
- 물품·참여자·requestId Key의 실제 개수와 크기 측정
- 마감 후 TTL과 정리 작업 검증
- Stream backlog와 격리 Stream 보존 기간 결정
- requestId 결과 Hash의 최대 보존량 측정
- 단일 Stream의 Head-of-Line Blocking 대응
- Stream 파티셔닝 여부와 파티션 수 결정
- Redis 재시작 후 Hash·Set·ZSET·Stream·PEL 복구 검증
- AOF `always`가 입찰 Lua 지연에 미치는 영향 측정
- 향후 Redis Cluster 도입 시 Key Hash Slot 재설계

현재 자료구조 선택은 코드와 정합성 테스트를 통해 기능적으로 검증했지만, 운영 데이터 규모에서의 메모리와 성능은 아직 측정해야 합니다.

## 코드 위치

> 아래 링크는 [`c06620f3`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/tree/c06620f37ec11cd53f4039de4a897af474d71d0c) 기준 permalink입니다. 이후 코드가 바뀌어도 이 문서가 설명한 구현을 그대로 확인할 수 있습니다.

| 역할 | 코드 |
| --- | --- |
| 경매 Redis Key 생성 | [`domain/auction/store/AuctionRedisKeys.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisKeys.java) |
| Redis 구조 접근 | [`domain/auction/store/AuctionRedisStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/store/AuctionRedisStore.java) |
| 물품·참여자 Seed | [`backend/src/main/resources/lua/seed-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/seed-auction.lua) |
| 참여자 추가 | [`backend/src/main/resources/lua/add-auction-participant.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/add-auction-participant.lua) |
| 입찰 판정 | [`backend/src/main/resources/lua/bid.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/bid.lua) |
| 마감 판정 | [`backend/src/main/resources/lua/close-auction.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/close-auction.lua) |
| Stream 격리 | [`backend/src/main/resources/lua/quarantine-bid-stream.lua`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/resources/lua/quarantine-bid-stream.lua) |
| Stream Consumer | [`domain/bid/stream/BidStreamConsumer.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamConsumer.java) |
| Stream 격리 저장소 | [`domain/bid/stream/BidStreamQuarantineStore.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/bid/stream/BidStreamQuarantineStore.java) |
| Sorted Set 지연 큐 | [`global/redis/RedisDelayQueue.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/global/redis/RedisDelayQueue.java) |
| 마감 ZSET 설정 | [`domain/auction/config/AuctionSchedulingConfig.java`](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix/blob/c06620f37ec11cd53f4039de4a897af474d71d0c/backend/src/main/java/com/hot6ix/upbid/domain/auction/config/AuctionSchedulingConfig.java) |

## 관련 문서

- [Redis 도입 배경](Redis-도입-배경)
- [Redis Key 설계](Redis-Key-설계)
- [입찰 판정을 Redis Lua로](실시간-경매-Redis-Lua-원자적-입찰)
- [입찰을 MySQL에 남기기](실시간-경매-Redis-Stream-입찰-영속화)
- [Redis Seed와 복구](Redis-Seed와-복구)
- [Redis 마감 예약 지연 큐](Redis-마감-예약-지연-큐)
- [Redis와 MySQL 정합성](Redis-MySQL-정합성)
- [Redis TTL과 장애 대응](Redis-TTL과-장애-대응)
- [마감 예약과 스케줄링](실시간-경매-마감-예약과-스케줄링)

---

[← 위키 홈으로](Home)
