# 4.2 SSE 이벤트 계약

> **이것은 공용 계약입니다.** 프론트와 백엔드가 같이 갱신해야 합니다. enum 정의는 `backend/src/main/java/com/hot6ix/upbid/global/event/EventType.java`에 있습니다.

## 이벤트 목록

| 묶음 | `EventType` | 언제 발생하는가 | payload record |
| --- | --- | --- | --- |
| 방 | `ROOM_ENTERED` | 참여자가 경매방에 입장 | `RoomEntered` |
| 방 | `ROOM_CLOSED` | 경매방이 종료됨 (판매자 조작 또는 자동 종료) | `RoomClosed` |
| 방 | `ROOM_UPDATED` | 경매방 설정이 수정됨 | `RoomUpdated` |
| 편성 | `ITEM_ADDED` | 라이브 중 물품이 추가됨 | `ItemAdded` |
| 편성 | `ITEM_REMOVED` | 라이브 중 물품이 빠짐 | `ItemRemoved` |
| 물품 | `ITEM_STARTED` | 판매자가 물품 경매를 시작 | `ItemStarted` |
| 물품 | `ITEM_ENDED` | 물품이 마감됨 | `ItemEnded` |
| 물품 | `ITEM_CLOSING_SOON` | 마감이 임박함 | `ItemClosingSoon` |
| 물품 | `BID_PLACED` | 입찰이 승인됨 | `BidPlaced` |
| 물품 | `SOFT_CLOSE_EXTENDED` | 마감 직전 입찰로 마감 시각이 연장됨 | `SoftCloseExtended` |
| 물품 | `ITEM_CLOSE_ADVANCED` | 판매자가 마감을 앞당김 | `ItemCloseAdvanced` |
| 낙찰 | `DEAL_RIGHT_ASSIGNED` | 낙찰 권한이 후보에게 배정됨 | `DealRightAssigned` |
| 낙찰 | `WINNER_DECIDED` | 최종 낙찰자가 확정됨 | `WinnerDecided` |
| 낙찰 | `ITEM_PASSED` | 유찰됨 | `ItemPassed` |

**편성 이벤트(`ITEM_ADDED`, `ITEM_REMOVED`)는 이벤트 피드에 쌓이지 않습니다.** 화면에 물품 목록을 다시 읽으라는 신호로만 씁니다.

## 공통 필드

모든 payload record가 앞에 이 셋을 갖습니다.

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `eventId` | String | 이벤트 식별자. 재연결 시 누락분을 찾는 기준입니다 |
| `type` | `EventType` | 위 표의 값 |
| `roomId` | Long | 어느 경매방의 이벤트인지 |

> **TODO(실시간 담당)**: 이벤트별 나머지 필드를 표로 채워 주세요. `global/event/payload/*.java`가 원본입니다.

## 알림 보드에 보이는 것과 아닌 것

[07.29 회의](스크럼-2026-07-29)에서 정한 규칙입니다.

| 상황 | 알림 보드 | 개인 팝업 |
| --- | --- | --- |
| 입찰 성공 | 보인다 | 보인다 |
| 입찰 실패 | **안 보인다** | 보인다 |
| 물품 시작·마감·연장 | 보인다 | — |
| 유저 입장 | **안 보인다** | — |
| 물품 추가·제거 | **안 보인다** | — |

**알림 보드는 경매 관련 알림만 보여줍니다.** 그리고 알림은 저장하지 않습니다. 경매 중 발생한 알림을 다시 볼 일이 없고, 특정 사용자가 아니라 경매방 전체에 전달되는 것이라 저장할 이유가 없다고 봤습니다.

## 과거 이벤트

**경매방에 들어왔을 때 과거 알림을 보여주지 않습니다.** 경매에서는 과거 정보보다 현재 정보(최고가, 남은 시간)가 더 중요하다고 판단했습니다.

다만 **재연결은 다릅니다.** 연결이 끊겼다 붙으면 그동안 누락된 이벤트를 다시 보냅니다. 화면에 경매 이벤트가 안 보이는데 리더보드만 바뀌어 있으면 사용자가 서비스를 의심할 수 있기 때문입니다. 자세한 내용은 [4.3 이벤트 버퍼와 재연결](실시간-통신-이벤트-버퍼와-재연결)에 있습니다.

## 관련 설정

`application.yaml`의 `upbid.sse` 아래에 있습니다.

| 키 | 기본값 | 의미 |
| --- | --- | --- |
| `heartbeat-interval-ms` | 30000 | heartbeat 주기 |
| `emitter-timeout-ms` | 3600000 | emitter 타임아웃 |
| `buffer-size` | 50 | 재연결용 이벤트 버퍼 크기 |
| `emitter-queue-capacity` | 128 | emitter별 이벤트 큐. 포화 시 drop하므로 heartbeat 주기 안에 처리 가능한 크기로 잡습니다 |

---

[← 위키 홈으로](Home)
