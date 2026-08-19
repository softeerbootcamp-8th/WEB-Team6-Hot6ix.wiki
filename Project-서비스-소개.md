<div align="center">

# UpBid

### SNS 경매를 위한 실시간 입찰 서비스

링크나 QR로 간편하게 참여할 수 있는 SNS 연계 실시간 경매 서비스입니다.

![UpBid](https://github.com/user-attachments/assets/41de22a8-c9ff-4021-93dd-c0a7ce8162f3)

</div>

---

<br>

## UpBid가 해결하려는 문제

인스타그램이나 유튜브 라이브에서는 굿즈와 중고 물품을 판매하기 위한 경매가 자주 열립니다. 경매를 진행할 공간은 이미 있지만, 댓글과 DM만으로 입찰 순서와 낙찰자를 판단해야 한다는 문제가 있습니다.

> **문제는 경매할 채널이 없는 것이 아니라, 이미 SNS에서 열리는 경매가 댓글·채팅·DM·캡처만으로 운영된다는 점입니다.**

UpBid는 판매자가 직접 확인하던 입찰 순서와 최고가를 서버에서 판정하고, 마감과 낙찰 후보 선정까지 자동으로 처리합니다.

| | 💬 댓글로 하는 경매 | 🛎️ UpBid |
| --- | --- | --- |
| **최고가 확인** | 이전 댓글을 거슬러 올라가며 확인 | 현재 최고가를 화면 상단에 표시 |
| **입찰 순서** | 댓글 정렬이나 네트워크 지연에 따라 달라질 수 있음 | 서버에 도착한 순서대로 확정 |
| **마감 시점** | 판매자가 상황을 보고 직접 결정 | 서버 시간을 기준으로 자동 마감 |
| **낙찰자 선정** | 최고 입찰 금액과 작성 순서를 직접 대조 | 서버에서 최고 입찰자를 자동 선정 |
| **차순위 승계** | 차순위 입찰자를 다시 찾아 연락 | 저장된 순위에 따라 차순위 후보로 승계 |
| **경매 기록** | 별도로 남기지 않으면 사라짐 | 입찰 내역과 최종 결과를 서비스에 보관 |

### 서비스 이용 흐름

![UpBid 핵심 Flow](https://github.com/user-attachments/assets/3ebce61e-d68b-44c9-85aa-13a2544f7af3)

판매자가 경매방을 만든 뒤 SNS에 링크나 QR을 공유하면, 구매자는 해당 경매방에 들어와 입찰할 수 있습니다. 입찰 검증과 마감, 낙찰자 선정은 UpBid가 담당하며, 실제 거래는 서비스 밖에서 판매자와 구매자가 진행합니다.

| 역할 | 01 준비·접속 | 02 공유·참여 | 03 경매 진행 | 04 결과 확인 |
| --- | --- | --- | --- | --- |
| **판매자** | 프로필·상품·경매방 준비 | 링크·QR을 기존 SNS에 공유 | 방송 흐름에 맞춰 물품별 경매 시작 | 낙찰 후보와 차순위 확인 |
| **참여자** | SNS의 링크·QR로 경매방 접속 | 로그인 후 원하는 물품에 입찰 | 현재가·리더보드·남은 시간 확인 | 입찰 이력과 낙찰 결과 확인 |

### 서비스 범위

UpBid는 **빠른 참여, 실시간 입찰, 서버 기준 마감, 낙찰과 검증 가능한 기록**에 집중합니다. 라이브 방송은 기존 SNS에서, 결제·배송과 실제 거래는 서비스 밖에서 진행합니다.

<br>

## 주요 기능

### 링크와 QR을 이용한 경매 참여

![링크로 참여](https://github.com/user-attachments/assets/70ed7fc7-3116-4aec-bc03-ef54adb36c8d)

- 판매자는 경매방 링크와 QR을 만들어 SNS에 바로 공유할 수 있습니다.
- 로그인하지 않은 사용자도 경매방과 판매 물품을 먼저 확인할 수 있습니다. 입찰하려면 로그인이 필요합니다.
- 로그인과 인증을 마치면 보던 경매방으로 돌아와 입찰을 이어갈 수 있습니다.

### 실시간 입찰 반영

![동시 입찰](https://github.com/user-attachments/assets/462cf48e-efa6-4a1f-ab09-27fa293c2ddc)

- 여러 입찰이 동시에 들어와도 현재가와 리더보드는 서버에서 확정한 순서대로 모든 접속자에게 전달됩니다.
- 하나의 경매방에는 최대 3개의 물품을 등록할 수 있으며, 물품마다 독립적으로 경매가 진행됩니다.
- 현재가와 리더보드, 경매 이벤트는 모든 접속자에게 실시간으로 전달됩니다.

### 서버 시간을 기준으로 한 마감

![Soft Close](https://github.com/user-attachments/assets/9aca3784-d250-43e4-9deb-dcd702dd2f86)

- 경매 종료 시점은 사용자 기기의 시간이 아닌 서버 시간을 기준으로 계산합니다.
- 마감 직전에 입찰이 들어오면 해당 물품의 종료 시간만 자동으로 연장하는 Soft Close 방식이 적용됩니다.
- 현재가 이하의 입찰, 입찰 단위에 맞지 않는 금액, 마감 이후의 입찰, 판매자 본인의 입찰은 거절됩니다.

### 낙찰자 선정과 경매 기록 관리

![거래 성사와 실패](https://github.com/user-attachments/assets/c67db920-ff78-4aca-9538-4270e3590a02)

- 경매가 끝나면 물품별 낙찰 후보를 입찰 순위대로 저장합니다. 1순위 후보와의 거래가 성사되지 않으면 다음 순위 후보에게 거래 기회가 넘어갑니다.
- 물품별 입찰 내역이 함께 보관되기 때문에 낙찰 후보가 결정된 과정을 확인할 수 있습니다.

<br>

## 화면 구성

PC와 모바일에서 같은 경매방에 접속할 수 있으며, 화면 크기에 맞춰 동일한 기능을 제공합니다.

<table>
  <tr>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/01d50d20-5ec7-4bb0-b90a-8260b977721e" width="230" alt="경매방 입장" /><br/><b>경매방 입장</b><br/><sub>입장 동의를 마치면 경매방에 참여</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/8325487d-2520-4ffe-9c01-3d65c3a0c638" width="230" alt="경매방" /><br/><b>경매방</b><br/><sub>판매 물품과 경매 이벤트를 함께 확인</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/98066282-f4e8-448e-85c4-9ffebab438e2" width="230" alt="빠른 입찰" /><br/><b>빠른 입찰</b><br/><sub>진행 중인 물품을 선택해 입찰</sub></td>
  </tr>
</table>

<details>
<summary><b>화면 더 보기</b> (입찰 흐름, 판매자 조작, 모바일 12장)</summary>

<br/>

### 입찰 과정

![입찰하기](https://github.com/user-attachments/assets/934160d1-6e10-4b2d-857b-616bb272cc40)

입찰 단위 버튼으로 금액을 조정한 뒤, 최종 확인 화면에서 입찰을 확정합니다. 서버가 입찰을 승인하면 이벤트 피드와 리더보드, 현재가가 갱신되고 현재 접속 중인 모든 참여자에게 전달됩니다.

### 판매자 기능

<table>
  <tr>
    <td width="50%"><img src="https://github.com/user-attachments/assets/34ca1862-616d-4895-8893-51b4272cab0b" alt="마감 앞당기기" /></td>
    <td width="50%"><img src="https://github.com/user-attachments/assets/3d5defaa-8392-4498-ac24-32224eb29868" alt="경매방 종료" /></td>
  </tr>
  <tr>
    <td align="center"><b>마감 앞당기기</b><br/><sub>지정된 시간으로 마감을 앞당깁니다. 직전에 입찰이 들어오면 다시 연장됩니다</sub></td>
    <td align="center"><b>경매방 종료</b><br/><sub>낙찰 및 유찰 건수와 총 낙찰 금액을 집계해 화면에 표시합니다</sub></td>
  </tr>
</table>

### 모바일 화면

<table>
  <tr>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/9f1ac88e-4b98-429e-80c1-b4ec9b083735" width="230" alt="내 경매방" /><br/><b>내 경매방</b><br/><sub>만든 경매방과 참여한 경매방을 한곳에서 확인</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/f9d94d90-905b-4b3c-8fe9-0b031fdc5f2d" width="230" alt="입찰 규칙" /><br/><b>입찰 규칙</b><br/><sub>입찰 단위와 마감 연장 조건을 설정</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/0cc4836d-50f6-4533-a16b-38e41c3f17b9" width="230" alt="판매 물품 선택" /><br/><b>판매 물품 선택</b><br/><sub>등록한 상품 중 경매에 올릴 물품을 선택</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/99ddd58a-e0c5-40a9-961e-fbbf1407e861" width="230" alt="공유 QR" /><br/><b>공유 QR</b><br/><sub>경매방 링크와 QR을 생성해 공유</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/1174c5ed-7648-4e06-a31b-d077432989e7" width="230" alt="물품 상세" /><br/><b>물품 상세</b><br/><sub>상품 설명과 현재가, 남은 시간을 확인</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/28092082-a80c-4df7-923e-eadb1db6906a" width="230" alt="리더보드" /><br/><b>리더보드</b><br/><sub>물품별 입찰 순위와 사용자의 현재 순위를 확인</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/f522ba6a-daac-451c-8ea9-8bd927f071a6" width="230" alt="입찰 확정" /><br/><b>입찰 확정</b><br/><sub>제출하기 전에 입찰 금액을 다시 확인</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/ee6a0056-6764-4fc9-81a1-2715127700f0" width="230" alt="입찰 등록" /><br/><b>입찰 등록</b><br/><sub>정상적인 입찰인 경우에만 입찰 완료</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/fba1cec2-3bc0-4963-ab8e-c6b0a2484646" width="230" alt="마감 앞당기기" /><br/><b>마감 앞당기기</b><br/><sub>판매자가 경매중인 물품의 마감 시간을 조정</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/0e08058d-a615-4591-b35b-0fe29342be0d" width="230" alt="종료 결과" /><br/><b>종료 결과</b><br/><sub>낙찰 및 유찰 건수와 총 낙찰 금액을 정리</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/09df720d-ffd2-4d72-b61c-b3a00e6a878f" width="230" alt="낙찰 후보" /><br/><b>낙찰 후보</b><br/><sub>낙찰 후보의 순위와 차순위 승계를 관리</sub></td>
    <td width="33%" align="center"><img src="https://github.com/user-attachments/assets/74c56aa4-e01f-433e-918b-51bf8de09f0d" width="230" alt="거래 완료" /><br/><b>거래 완료</b><br/><sub>판매자와 구매자 사이에 성사된 거래를 기록</sub></td>
  </tr>
</table>

</details>
