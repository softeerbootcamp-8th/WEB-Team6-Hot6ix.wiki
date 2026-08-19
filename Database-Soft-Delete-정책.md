# Soft Delete 정책

> 무엇을 소프트 삭제하고 무엇을 실제로 지우는지, 그리고 삭제 후 재등록이 UNIQUE 제약과 부딪힌 사례를 적습니다.

<br>

## 배경

경매 기록은 지우면 안 되는 것이 섞여 있습니다. 판매자가 프로필을 지웠다고 그 판매자가 진행했던 경매의 낙찰 기록까지 사라지면, 구매자 쪽에서 자기 거래 내역을 볼 수 없게 됩니다. 회원 탈퇴도 같습니다. **탈퇴한 회원이 최고 입찰자였던 경매의 결과는 남아 있어야 합니다.**

그래서 지우는 대신 `deleted_at`에 시각을 찍고 조회에서 걸러내는 방식을 씁니다.

<br>

## 검토한 방안

| 방안 | 장점 | 단점 | 채택 |
| --- | --- | --- | --- |
| 실제로 삭제 | 스키마가 단순합니다 | 이 행을 참조하는 FK가 유효하지 않게 됩니다. 경매 기록이 함께 사라집니다 | ✗ |
| **전 테이블 소프트 삭제** | 일관됩니다 | 경매 진행 중 생기는 행(입찰, 낙찰 후보)까지 필터가 붙어 조회가 복잡해집니다 | ✗ |
| **필요한 테이블만 소프트 삭제** | 지워질 일이 있는 것에만 붙습니다 | 어느 엔티티가 어느 쪽인지 외워야 합니다 | ✓ |

<br>

## 결정

사용자가 지울 수 있는 것만 소프트 삭제합니다. 상속을 두 단계로 나눠서 그 구분을 코드에 명시했습니다.

| 상위 클래스 | 컬럼 | 상속하는 엔티티 |
| --- | --- | --- |
| `BaseTimeEntity` | `created_at`, `updated_at` | `AuctionItem`, `Bid`, `DealCandidate`, `AuctionParticipant` |
| `BaseEntity` | `+ deleted_at` | `User`, `SellerProfile`, `Product`, `AuctionRoom` |

경매가 돌아가는 동안 생기는 행은 **사용자가 지우는 대상이 아니라** 상태로 끝납니다. 물품은 `SOLD`나 `FAILED`로 닫히고 입찰은 남습니다.

<br>

## 구현

`global/common/BaseEntity`가 셋을 제공합니다.

```java
public void softDelete(LocalDateTime deletedAt) { this.deletedAt = deletedAt; }
public void restore() { this.deletedAt = null; }
public boolean isDeleted() { return deletedAt != null; }
```

`restore()`가 UNIQUE 제약 문제를 푸는 자리입니다. `seller_profiles.user_id`에 UNIQUE가 걸려 있어서(회원당 프로필 하나), 프로필을 지운 회원이 다시 등록할 때 새 행을 넣으면 **삭제된 행이 그 자리를 차지하고 있어 제약에 걸립니다.**

그래서 새로 넣지 않고 기존 행을 복원합니다.

```java
/**
 * 삭제된 프로필을 등록 요청 값으로 복원한다. 새 행을 넣는 대신 이 행을 복원하므로
 * seller_profile_id가 유지되고, 이 값을 가리키던 경매방·상품·거래가 그대로 붙는다.
 */
public void restore(SellerProfileCreateRequestDto request) { ... }
```

`seller_profile_id`가 유지되는 것이 핵심입니다. 새 행을 넣었다면 이전 경매방과 상품, 거래가 사라진 프로필을 가리키게 됩니다.

조회에서 걸러내는 것은 쿼리 메서드 이름으로 강제합니다. `findByXxxAndDeletedAtIsNull` 형태를 쓰고, 지금 그런 조회가 38곳입니다.

<br>

## 결과와 남은 과제

탈퇴는 소프트 삭제에 개인정보 처리가 붙습니다.

- 회원 행은 `deleted_at`을 찍고 개인정보 필드를 비웁니다
- **전화번호는 바로 지우지 않고 30일 뒤에 지웁니다.** 경매방이 끝났는데 낙찰자가 확정되지 않은 상태에서 탈퇴하면 판매자가 연락할 방법이 없어지기 때문입니다
- 탈퇴한 회원은 낙찰 후보에서 제외합니다

주의할 사항은 세 가지입니다.

- **다른 도메인 엔티티를 조회해 연관관계에 붙일 때 필터를 빼먹으면 삭제된 행이 걸립니다.** 단순 `findById`로 회원을 찾으면 탈퇴한 회원의 userId로도 등록이 됩니다.
- **UNIQUE 제약이 걸린 컬럼은 삭제 후 재등록 경로를 반드시 확인해야 합니다.** 프로필 처리에서 문제가 발생했고, 같은 구조가 `(provider, provider_id)`에도 있습니다.
- **탈퇴한 회원이 재로그인하면 로그인 화면을 벗어나지 못하는 문제가 남아 있습니다.** `findByProviderAndProviderId`에 `deleted_at` 필터가 없어서 삭제된 행이 먼저 걸립니다.

**안 한 것**: 소프트 삭제된 행을 실제로 정리하는 배치는 없습니다. 전화번호 30일 삭제만 예정돼 있고 행 자체는 계속 남습니다.

---

[← 위키 홈으로](Home)
