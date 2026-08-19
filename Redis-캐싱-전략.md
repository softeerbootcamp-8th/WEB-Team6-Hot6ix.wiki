# 캐싱 전략

## 무엇을 캐싱하는가

지금 캐싱하는 것은 **종료된 경매방의 결과 조회** 하나입니다 (이슈 #329).

| 설정 | 기본값 | 환경변수 |
| --- | --- | --- |
| `upbid.auction.result-cache.enabled` | `true` | `RESULT_CACHE_ENABLED` |
| `upbid.auction.result-cache.ttl` | `60s` | `RESULT_CACHE_TTL` |
| `app.cache.time-to-live` | `5m` | `CACHE_TTL` |

코드는 `domain/auction/service/AuctionResultCache.java`와 `AuctionRoomPublicCacheService.java`에 있습니다.

<br>

## 왜 이것만 캐싱하는가

`application.yaml` 주석 그대로입니다.

> 종료된 경매방 결과 조회의 공개 부분만 담는다(#329). **CLOSED 방만 저장하므로 히트 = 되돌아갈 수 없는 상태다.**

경매가 진행 중인 값(현재가, 리더보드)은 계속 바뀌므로 캐싱 대상이 아닙니다. 그 역할은 Redis가 **캐시가 아니라 실시간 판정 기준 저장소**으로 맡습니다 ([Redis 도입 배경](Redis-도입-배경)).

<br>

## TTL 60초의 근거

CLOSED 방이라 결과 자체는 바뀌지 않지만, 남는 변동이 둘 있습니다.

- 상품 이름·이미지 수정 (`ProductService.update`가 이미 소급 반영을 수용한 트레이드오프)
- 닉네임·상점명 변경

이 둘을 실시간으로 반영하는 대신 TTL로 경계를 지었습니다. 최대 60초 늦게 반영됩니다.

<br>

## 무효화

방이 바뀌는 지점마다 캐시를 직접 지웁니다. `app.cache.time-to-live`(5분)는 그중 하나를 빠뜨렸을 때를 위한 **안전망**입니다.

<br>

## 측정 결과

부하 측정에서 나온 값입니다. 자세한 내용은 [결과 조회 캐싱 전후](Performance-결과-조회-캐싱)에 있습니다.

| 모드 | 캐시 | p95 | 처리량 | 요청당 SELECT |
| --- | --- | --- | --- | --- |
| guest | off | 60ms | 3,974 req/s | 3.00 |
| guest | **on** | **11ms** | **6,432 req/s** | **0.00** |
| member | off | 68ms | 2,502 req/s | 4.00 |
| member | on | 60ms | 3,357 req/s | 1.00 |

히트율은 모든 실행에서 0.9999 이상이었습니다.

두 가지가 걸립니다.

1. **member는 개선폭이 절반 이하입니다.** 로그인한 요청마다 `findMyRanksInRoom`이 한 번 더 도는데, 캐시가 히트해도 이 한 건은 남습니다
2. **커넥션 대기는 30에서 29로 거의 줄지 않았습니다.** `AuctionRoomService`가 클래스 레벨 `@Transactional(readOnly = true)`라 **실제 SQL이 0건이어도 트랜잭션은 열리고 커넥션은 잡힙니다.** 트랜잭션 경계와 fetch 전략을 같이 바꿔야 해서 별도 이슈로 남겼습니다

<br>

## 지표

| 지표 | 무엇 |
| --- | --- |
| `upbid.auction.result.cache` | 히트·미스 |

<br>

## 캐시를 직접 지우는 지점

방 공개 조회 캐시(`auction:room:public`)를 지우는 곳입니다. 전부 `AuctionRoomPublicCacheService.evict(shareCode)`를 부릅니다.

| 어디 | 언제 |
| --- | --- |
| `AuctionItemService` (5곳) | 물품 추가와 제외, 시작, 마감 앞당기기 등 방 화면에 보이는 값이 바뀔 때 |
| `AuctionRoomCloseService` | 경매방을 종료할 때 |

무효화는 커밋 뒤에 합니다. 커밋 전에 지우면 아직 옛 값이 보이는 동안 다른 요청이 그 값을 도로 담고, 그게 TTL이 끝날 때까지 남습니다.

<br>

## 안전망 TTL은 실제로 쓰이고 있습니다

기본 5분(`CACHE_TTL`)이고 **"지우는 지점을 빠뜨렸을 때"를 위한 값입니다.** 실제로 빠뜨린 경로가 하나 있습니다. **판매자 프로필을 수정해도 방 공개 조회 캐시를 지우지 않아서 최대 5분간 옛 가게 이름이 보입니다.** 지금은 TTL이 그 문제를 덮고 있습니다.

결과 조회 캐시(`upbid:auction:results`)는 성격이 다릅니다. **종료된 방만 담으므로 히트는 되돌아갈 수 없는 상태**이고, 남는 변동은 상품 이름과 이미지 수정, 닉네임과 상점명 변경뿐이라 TTL 60초로 경계를 짓습니다.

<br>

## 담지 않기로 한 것

- **현재가와 마감 시각, 물품 상태는 담지 않습니다.** 입찰을 판정하는 값이라 같이 낡으면 안 됩니다
- **`isOwner`와 `agreedToTerms`도 담지 않습니다.** 사람마다 다른 값이라 담으면 남의 것을 보여 줍니다. 대신 `sellerUserId`를 함께 담아 쿼리 없이 계산합니다

전후 측정은 [결과 조회 캐싱 전후](Performance-결과-조회-캐싱)에 있습니다.

---

[← 위키 홈으로](Home)
