# 에러 코드

> **담당**: 기승민
>
> 노션 자료실의 「Exception 번호」에 블록 구분만 있고 실제 코드 목록은 흩어져 있어서, **코드에서 그대로 뽑아** 한자리에 모았습니다. 원본은 각 도메인의 `ErrorType` enum이고, 이 표와 코드가 다르면 코드가 맞습니다.

## 블록 배정

도메인마다 1,000 단위로 블록을 나눠 씁니다.

| 블록 | 도메인 | enum |
| --- | --- | --- |
| 1000 | 인증 (카카오 OAuth, 세션) | `domain/auth/exception/AuthErrorType` |
| 2000 | 공통 | `global/exception/CommonErrorType` |
| 3000 | 판매자 프로필 | `domain/user/exception/SellerProfileErrorType` |
| 4000 | 경매방과 경매 물품 | `domain/auction/exception/AuctionErrorType` |
| 5000 | 상품 | `domain/product/exception/ProductErrorType` |
| 6000 | 낙찰과 거래 | `domain/deal/exception/DealErrorType` |
| 7000 | 입찰 | `domain/bid/exception/BidErrorType` |
| 8000 | SMS 인증 | `domain/auth/exception/SmsVerificationErrorType` |
| 9000 | 회원 | `domain/user/exception/UserErrorType` |
| **10000** | **이미지 업로드** | `domain/upload/exception/UploadErrorType` |

> **10000번대는 노션 자료실의 「Exception 번호」에 없습니다.** 나중에 생긴 블록이라 그렇습니다. 새 블록을 만들면 노션과 이 표를 같이 고칩니다.

## 응답 형식

```json
{
  "success": false,
  "code": 7004,
  "message": "최소 입찰 금액보다 낮습니다."
}
```

`ApplicationException`을 던지면 `GlobalExceptionHandler`가 위 형식으로 바꿉니다. 자세한 계약은 [API 계약과 공통 응답 형식](Architecture-API-계약)에 있습니다.

## 1000번대 인증

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 1001 | 502 | `KAKAO_TOKEN_REQUEST_FAILED` | 카카오 인증 서버와 통신에 실패했습니다. |
| 1002 | 502 | `KAKAO_USER_INFO_REQUEST_FAILED` | 카카오 사용자 정보 조회에 실패했습니다. |
| 1004 | 400 | `UNSUPPORTED_OAUTH_PROVIDER` | 지원하지 않는 로그인 방식입니다. |
| 1005 | 401 | `UNAUTHORIZED` | 로그인이 필요합니다. |
| 1006 | 401 | `OAUTH_LOGIN_FAILED` | 소셜 로그인에 실패했습니다. |
| 1008 | 422 | `USER_INFO_INVALID` | 사용자 정보가 정책에 위배되어 처리할 수 없습니다. |
| 1009 | 401 | `PENDING_SIGNUP_NOT_FOUND` | 가입 진행 정보가 없거나 만료되었습니다. 다시 로그인해 주세요. |
| 1010 | 400 | `PHONE_NOT_VERIFIED` | 전화번호 인증이 완료되지 않았습니다. |

> 1003과 1007은 비어 있습니다.

## 2000번대 공통

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 2001 | 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류가 발생했습니다. |
| 2002 | 400 | `INVALID_REQUEST` | 잘못된 요청입니다. |
| 2003 | 404 | `RESOURCE_NOT_FOUND` | 요청한 리소스를 찾을 수 없습니다. |
| 2004 | 405 | `METHOD_NOT_ALLOWED` | 허용되지 않은 HTTP Method입니다. |

## 3000번대 판매자 프로필

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 3001 | 409 | `DUPLICATE_SELLER_PROFILE` | 이미 등록된 판매자 프로필이 있습니다. |
| 3002 | 404 | `SELLER_PROFILE_NOT_FOUND` | 판매자 프로필을 찾을 수 없습니다. |
| 3003 | 409 | `SELLER_PROFILE_IN_USE` | 진행 중인 경매방이 있어 삭제할 수 없습니다. |

## 4000번대 경매방과 경매 물품

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 4001 | 404 | `AUCTION_ITEM_NOT_FOUND` | 존재하지 않는 경매 물품입니다. |
| 4002 | 404 | `AUCTION_ROOM_NOT_FOUND` | 존재하지 않는 경매방입니다. |
| 4003 | 409 | `AUCTION_ROOM_ALREADY_STARTED` | 경매가 시작된 경매방은 수정할 수 없습니다. |
| 4004 | 409 | `AUCTION_ROOM_CLOSED` | 종료된 경매방입니다. |
| 4005 | 409 | `PRODUCT_ALREADY_IN_AUCTION` | 아직 경매·거래가 진행 중인 상품입니다. |
| 4006 | 409 | `AUCTION_ITEM_ALREADY_STARTED` | 경매가 시작된 물품은 제외할 수 없습니다. |
| 4007 | 409 | `AUCTION_ITEM_NOT_READY` | 대기 중인 물품만 시작할 수 있습니다. |
| 4008 | 409 | `AUCTION_ITEM_START_LIMIT_EXCEEDED` | 한 경매방에서는 최대 3개 물품만 동시에 진행할 수 있습니다. |
| 4009 | 409 | `AUCTION_ITEM_LIMIT_EXCEEDED` | 한 경매방에는 최대 100개 물품만 등록할 수 있습니다. |
| 4010 | 409 | `AUCTION_ITEM_NOT_IN_PROGRESS` | 진행 중인 물품이 아닙니다. |
| 4011 | 409 | `AUCTION_ITEM_ALREADY_CLOSING_SOON` | 이미 마감이 임박한 물품입니다. |
| 4012 | 409 | `AUCTION_ROOM_HAS_IN_PROGRESS_ITEM` | 진행 중인 물품이 있어 경매방을 종료할 수 없습니다. |
| 4013 | 409 | `AUCTION_ITEM_CLOSE_EARLY_REMAINING_TOO_SHORT` | 마감까지 남길 시간은 경매방의 연장 트리거 시간 이상이어야 합니다. |
| 4014 | 409 | `AUCTION_ITEM_CLOSE_EARLY_REMAINING_TOO_LONG` | 마감까지 남길 시간은 지금 마감까지 남은 시간보다 짧아야 합니다. |

4008과 4009는 **부하 측정에서 자주 도달하는 상한**입니다. 방당 동시 3개, 방당 100개라 시나리오를 짤 때 방을 나눠야 합니다 ([측정용 환경](Infra-측정용-환경)). 4011과 4013, 4014가 갈리는 이유는 [마감 앞당기기](실시간-경매-마감-앞당기기)에 있습니다.

## 5000번대 상품

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 5001 | 404 | `PRODUCT_NOT_FOUND` | 상품을 찾을 수 없습니다. |
| 5002 | 409 | `PRODUCT_AUCTION_ALREADY_STARTED` | 경매방이 시작된 상품은 수정·삭제할 수 없습니다. |
| 5003 | 409 | `PRODUCT_IN_AUCTION` | 경매방에 올라간 상품은 삭제할 수 없습니다. 경매방에서 먼저 빼주세요. |

## 6000번대 낙찰과 거래

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 6001 | 403 | `NOT_DEAL_OWNER` | 해당 물품의 판매자만 거래 상태를 변경할 수 있습니다. |
| 6002 | 409 | `ITEM_NOT_SOLD` | 낙찰이 확정되지 않은 물품입니다. |
| 6003 | 404 | `DEAL_CANDIDATE_NOT_FOUND` | 낙찰 후보를 찾을 수 없습니다. |
| 6004 | 409 | `DEAL_CANDIDATE_ALREADY_RESOLVED` | 이미 처리된 낙찰 후보입니다. |
| 6005 | 409 | `DEAL_CANDIDATE_NOT_ACTIVE` | 현재 낙찰 권한을 가진 후보가 아닙니다. |
| 6006 | 409 | `DEAL_ALREADY_COMPLETED` | 이미 완료된 거래입니다. |
| 6007 | 403 | `NOT_DEAL_VIEWER` | 해당 물품의 거래 당사자만 낙찰 후보를 조회할 수 있습니다. |

## 7000번대 입찰

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 7001 | 409 | `ITEM_NOT_IN_PROGRESS` | 진행중인 물품이 아닙니다. |
| 7002 | 409 | `ITEM_CLOSED` | 마감된 물품입니다. |
| 7003 | 409 | `ALREADY_TOP_BIDDER` | 이미 최고 입찰자입니다. |
| 7004 | 409 | `BID_AMOUNT_TOO_LOW` | 최소 입찰 금액보다 낮습니다. |
| 7005 | 409 | `INVALID_BID_UNIT` | 입찰 단위에 맞지 않는 금액입니다. |
| 7006 | 409 | `CONCURRENT_BID_CONFLICT` | 다른 분이 먼저 입찰했습니다. 현재가를 확인해 주세요. |
| 7007 | 403 | `SELLER_CANNOT_BID` | 판매자는 자신의 물품에 입찰할 수 없습니다. |
| 7008 | 403 | `TERMS_NOT_AGREED` | 경매방 입장 약관에 동의한 회원만 입찰할 수 있습니다. |
| 7009 | 429 | `TOO_MANY_BIDS` | 요청이 너무 많습니다. 잠시 후 다시 시도해주세요. |
| 7010 | 409 | `IDEMPOTENCY_KEY_CONFLICT` | 이미 다른 입찰에 사용된 멱등 키입니다. |

**물품이 없을 때는 여기서 정의하지 않고 4001을, 입찰자가 없을 때는 2003을 재사용합니다.** 그리고 부하 측정에서 자주 보는 두 가지가 여기 있습니다. 7009는 rate limiter가 부하를 서버 앞에서 끊은 것이고([물품 행 락 병목](Performance-물품-행-락-병목)), 7010은 멱등 키를 실행 사이에 다시 쓴 것입니다([측정 멱등키 누락](TS-측정-멱등키-누락)).

## 8000번대 SMS 인증

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 8001 | 502 | `SMS_SEND_FAILED` | SMS 발송에 실패했습니다. |
| 8002 | 400 | `CODE_NOT_FOUND` | 인증번호를 먼저 요청해주세요. |
| 8003 | 400 | `CODE_EXPIRED` | 인증번호가 만료되었습니다. 다시 발급해주세요. |
| 8004 | 400 | `CODE_MISMATCH` | 인증번호가 일치하지 않습니다. |
| 8005 | 400 | `CODE_MAX_FAIL_EXCEEDED` | 인증번호 입력 횟수를 초과했습니다. 다시 발급해주세요. |
| 8006 | 429 | `SEND_COOLDOWN` | 인증번호 재발송은 1분 후에 가능합니다. |
| 8007 | 429 | `SEND_HOURLY_LIMIT_EXCEEDED` | 1시간 내 인증번호 발송 횟수를 초과했습니다. |
| 8008 | 429 | `SEND_DAILY_LIMIT_EXCEEDED` | 오늘 인증번호 발송 횟수를 초과했습니다. |
| 8009 | 429 | `DAILY_TOTAL_LIMIT_EXCEEDED` | 서비스 일일 발송 한도를 초과했습니다. 내일 다시 시도해주세요. |

8006부터 8009까지가 [전화번호 인증](Auth-전화번호-인증)의 제한 네 겹(쿨다운, 시간당, 일당, 서비스 총량)입니다.

## 9000번대 회원

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 9001 | 404 | `USER_NOT_FOUND` | 존재하지 않는 회원입니다. |

## 10000번대 이미지 업로드

| 코드 | HTTP | 이름 | 메시지 |
| --- | --- | --- | --- |
| 10001 | 400 | `UNSUPPORTED_IMAGE_TYPE` | 지원하지 않는 이미지 형식입니다. image/jpeg, image/png, image/webp만 올릴 수 있습니다. |
| 10002 | 400 | `INVALID_IMAGE_URL` | 이미지 주소가 올바르지 않습니다. 업로드 URL 발급 API로 받은 주소만 저장할 수 있습니다. |

## 코드를 추가할 때

- **도메인 블록 안에서 다음 번호를 씁니다.** 이미 쓴 번호는 프론트가 분기에 쓰고 있을 수 있어 다시 쓰지 않습니다.
- **다른 도메인에 이미 있는 의미면 재사용합니다.** 입찰에서 물품이 없을 때 4001을 쓰는 것이 그 예입니다.
- **엔드포인트마다 발생 가능한 코드를 `@ApiResponse`로 명시합니다.** 성공 응답만 적지 않습니다.
- **`code`는 공용 계약입니다.** 값이나 의미를 바꾸면 프론트 분기 동작에 영향을 주므로 팀 확인을 받습니다.

---

[← 위키 홈으로](Home)
