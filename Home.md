<div align="center">

# 📚 UpBid Wiki

**입찰은 빠르게, 낙찰은 정확하게**

링크와 QR 하나로 참여하는 SNS 연계 실시간 경매 서비스

**소프티어 부트캠프 8기 · Team 6. Hot6ix**

![UpBid](https://github.com/user-attachments/assets/41de22a8-c9ff-4021-93dd-c0a7ce8162f3)

---

### 🗂️ 이 위키는

"무엇을 만들었나"보다 **"왜 이렇게 만들었나"**를 남기는 기술 문서 아카이브입니다.
전체 목차는 좌측 사이드바(1~14번)에 있고, 아래는 가장 많이 찾는 문서 바로가기입니다.

</div>

<table align="center">
  <tr>
    <td align="center" width="300">
      <a href="Performance-부하-테스트-전략">
        <img src="https://img.shields.io/badge/🚀_Performance-4A90E2?style=for-the-badge" alt="Performance" />
      </a>
      <br />
      <sub>부하 테스트 129회, 병목 분석과 개선</sub>
    </td>
    <td align="center" width="300">
      <a href="실시간-경매-Redis-Lua-원자적-입찰">
        <img src="https://img.shields.io/badge/⚡_실시간_경매-F16728?style=for-the-badge" alt="실시간 경매" />
      </a>
      <br />
      <sub>입찰 동시성, Redis Lua 원자적 입찰</sub>
    </td>
    <td align="center" width="300">
      <a href="실시간-통신-SSE-도입-이유">
        <img src="https://img.shields.io/badge/📡_실시간_통신-8E44AD?style=for-the-badge" alt="실시간 통신" />
      </a>
      <br />
      <sub>SSE 도입 이유, 팬아웃, 가상 스레드</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="300">
      <a href="Redis-도입-배경">
        <img src="https://img.shields.io/badge/🧠_Redis_Architecture-D2422F?style=for-the-badge" alt="Redis Architecture" />
      </a>
      <br />
      <sub>실시간 상태 원장, Key 설계, 정합성</sub>
    </td>
    <td align="center" width="300">
      <a href="TS-Full-GC-멈춤">
        <img src="https://img.shields.io/badge/🔥_Trouble_Shooting-C0392B?style=for-the-badge" alt="Trouble Shooting" />
      </a>
      <br />
      <sub>OOM, Full GC 20.8초, 타임존 9시간</sub>
    </td>
    <td align="center" width="300">
      <a href="Infra-AWS-구성">
        <img src="https://img.shields.io/badge/☁️_Infrastructure-E67E22?style=for-the-badge" alt="Infrastructure" />
      </a>
      <br />
      <sub>AWS 구성, CI/CD, 모니터링</sub>
    </td>
  </tr>
</table>

<div align="center">

---

## 🔗 바로가기

[GitHub 저장소](https://github.com/softeerbootcamp-8th/WEB-Team6-Hot6ix) ·
[서비스](https://www.upbid.store) ·
[Swagger UI](https://api.upbid.store/swagger-ui/index.html) ·
[Figma](https://www.figma.com/design/DVDS1Ie2YqLU25HW7HPXZB/Hot6ix) ·
[ERD](https://www.erdcloud.com/d/4FRa83M5MbkZsMeYY)

---

## 👥 Team Members

| [기승민](https://github.com/KiSeungMin) | [최서지](https://github.com/choiseoji) | [최한기](https://github.com/choicold) | [정우재](https://github.com/Woojae-Jeong) | [김원기](https://github.com/cylin0201) |
| :---: | :---: | :---: | :---: | :---: |
| <img width="110" alt="photo" src="https://github.com/user-attachments/assets/508bd507-dd85-49d5-baa6-f250ce1141c8" />| <img width="110" alt="3x4 event1" src="https://github.com/user-attachments/assets/c00b45ee-9954-4f84-8120-c44b0544dbbd" /> | <img width="110" alt="IMG_8795_6" src="https://github.com/user-attachments/assets/b17f8a7f-a966-4d58-a193-ab9b36826ed2" /> | <img src="https://github.com/Woojae-Jeong.png" width="110"> | <img width="110" alt="KakaoTalk_Photo_2026-08-17-12-09-19" src="https://github.com/user-attachments/assets/6c4f3fea-b740-4e93-9f1a-cd9f4fbddb8c" width="110" />|
| **경매 운영** | **실시간 · Redis** | **입찰** | **실시간 · Redis** | **이벤트 · 낙찰** |




</div>

---

## ✍️ 이 위키를 채우는 방법

**기획과 코드에서 확인되는 것은 미리 채워 두었습니다.** 남은 것은 **왜 그렇게 골랐는지와 측정값**이고, 그건 담당자만 쓸 수 있습니다.

| 상태 | 페이지 | 무엇 |
| --- | --- | --- |
| ✅ 채워짐 | 44개 | 기획(1장), 구조(2장), 코드에서 확인되는 설정과 규칙, 회의록, 팀 규칙 |
| ⬜ 비어 있음 | 63개 | 기술 선택의 근거(3~5장, 7장), 측정 결과(6장), 트러블슈팅(11장) |

**빈 페이지에는 `**상태**: 작성 전`이 적혀 있습니다.** 그 표시가 없으면 이미 내용이 있는 페이지입니다.

채워진 페이지에도 `> **TODO(담당자)**:` 블록이 곳곳에 있습니다. 코드만 봐서는 알 수 없어 비워 둔 자리이니, 아는 사람이 채워 주세요.

- 페이지 맨 위의 `**담당**` 칸에 이름을 적고 시작합니다. 다 쓰면 `**상태**`를 지웁니다.
- **미리 채워 둔 내용도 틀렸으면 고칩니다.** 코드에서 읽은 것이라 의도까지 맞다는 보장은 없습니다.
- **소제목은 바꿔도 됩니다.** 페이지마다 성격이 달라서 틀이 안 맞으면 틀을 고칩니다.
- **확정되지 않은 것을 확정처럼 적지 않습니다.** 아직 논의 중이면 그렇다고 적습니다.
- 측정값을 적을 때는 **측정 조건을 같이 적습니다.** 조건 없는 숫자는 나중에 못 씁니다.
- 코드를 인용할 때는 파일 경로를 함께 적습니다 (`backend/src/main/java/...`).
- 회의록에서 근거를 가져왔으면 해당 날짜 페이지로 링크를 겁니다.

### 페이지 틀 네 종류

| 틀 | 쓰는 곳 | 소제목 |
| --- | --- | --- |
| 의사결정형 | 3~5번, 7번의 선택 문서 | 배경 → 검토한 방안 → 결정 → 구현 → 결과와 남은 과제 |
| 설명형 | 1~2번, 8~10번, 12번 | 개요 → 구성 → 동작 → 주의할 점 |
| 측정형 | 6번 Performance | 무엇을 왜 쟀는가 → 측정 조건 → 결과 → 해석 → 결론 |
| 트러블슈팅형 | 11번 | 증상 → 원인 → 조치 → 재발 방지 |

## 📦 이전 문서

새 구조가 생기기 전에 쓰던 페이지입니다. 내용을 새 페이지로 옮긴 뒤에 지웁니다.

[ADR](ADR) · [DB 설계](DB-설계) · [API 명세](API-명세) · [컨벤션](컨벤션) · [그라운드룰](그라운드룰) · [배포 파이프라인](배포-파이프라인)
