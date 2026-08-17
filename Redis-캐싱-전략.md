# 5.7 캐싱 전략

> 아래는 **저장소 코드에서 확인한 사실**입니다. 배경과 트레이드오프, 측정값은 담당자가 채워 주세요.
> 코드가 바뀌면 이 페이지도 같이 고칩니다.


## 무엇을 캐싱하는가

지금 캐싱하는 것은 **종료된 경매방의 결과 조회** 하나입니다 (이슈 #329).

| 설정 | 기본값 | 환경변수 |
| --- | --- | --- |
| `upbid.auction.result-cache.enabled` | `true` | `RESULT_CACHE_ENABLED` |
| `upbid.auction.result-cache.ttl` | `60s` | `RESULT_CACHE_TTL` |
| `app.cache.time-to-live` | `5m` | `CACHE_TTL` |

코드는 `domain/auction/service/AuctionResultCache.java`와 `AuctionRoomPublicCacheService.java`에 있습니다.

## 왜 이것만 캐싱하는가

`application.yaml` 주석 그대로입니다.

> 종료된 경매방 결과 조회의 공개 부분만 담는다(#329). **CLOSED 방만 저장하므로 히트 = 되돌아갈 수 없는 상태다.**

경매가 진행 중인 값(현재가, 리더보드)은 계속 바뀌므로 캐싱 대상이 아닙니다. 그 역할은 Redis가 **캐시가 아니라 실시간 상태 원장**으로 맡습니다 ([5.1](Redis-도입-배경)).

## TTL 60초의 근거

CLOSED 방이라 결과 자체는 바뀌지 않지만, 남는 변동이 둘 있습니다.

- 상품 이름·이미지 수정 (`ProductService.update`가 이미 소급 반영을 수용한 트레이드오프)
- 닉네임·상점명 변경

**이 둘을 실시간으로 반영하는 대신 TTL로 경계를 지었습니다.** 최대 60초 늦게 반영됩니다.

## 무효화

방이 바뀌는 지점마다 캐시를 직접 지웁니다. `app.cache.time-to-live`(5분)는 그중 하나를 빠뜨렸을 때를 위한 **안전망**입니다.

## 측정 결과

부하 측정에서 나온 값입니다. 자세한 내용은 [6.8 결과 조회 캐싱 전후](Performance-결과-조회-캐싱)에 있습니다.

| 모드 | 캐시 | p95 | 처리량 | 요청당 SELECT |
| --- | --- | --- | --- | --- |
| guest | off | 60ms | 3,974 req/s | 3.00 |
| guest | **on** | **11ms** | **6,432 req/s** | **0.00** |
| member | off | 68ms | 2,502 req/s | 4.00 |
| member | on | 60ms | 3,357 req/s | 1.00 |

히트율은 모든 실행에서 0.9999 이상이었습니다.

**두 가지가 걸립니다.**

1. **member는 개선폭이 절반 이하입니다.** 로그인한 요청마다 `findMyRanksInRoom`이 한 번 더 도는데, 캐시가 히트해도 이 한 건은 남습니다
2. **커넥션 대기는 30에서 29로 거의 줄지 않았습니다.** `AuctionRoomService`가 클래스 레벨 `@Transactional(readOnly = true)`라 **실제 SQL이 0건이어도 트랜잭션은 열리고 커넥션은 잡힙니다.** 트랜잭션 경계와 fetch 전략을 같이 바꿔야 해서 별도 이슈로 남겼습니다

## 지표

| 지표 | 무엇 |
| --- | --- |
| `upbid.auction.result.cache` | 히트·미스 |

## 남은 것

> **TODO(담당자)**: 캐시를 직접 지우는 지점 목록(어느 서비스의 어느 메서드)을 적어 주세요. 안전망 TTL이 실제로 쓰인 적이 있는지도요.

---

[← 위키 홈으로](Home)
