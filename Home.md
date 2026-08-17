<div align="center">

# 📚 UpBid Wiki

**입찰은 빠르게, 낙찰은 정확하게**

링크와 QR 하나로 참여하는 SNS 연계 실시간 경매 서비스

**소프티어 부트캠프 8기 · Team 6. Hot6ix**

![UpBid](https://github.com/user-attachments/assets/72703977-da20-47fd-8985-2674e5a8bcec)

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
| <img src="https://github.com/KiSeungMin.png" width="110"> | <img src="https://github.com/choiseoji.png" width="110"> | <img src="https://github.com/choicold.png" width="110"> | <img src="https://github.com/Woojae-Jeong.png" width="110"> | <img src="https://github.com/cylin0201.png" width="110"> |
| **경매 운영** | **실시간 · Redis** | **입찰** | **실시간 · Redis** | **이벤트 · 낙찰** |

</div>

---

## ✍️ 이 위키를 채우는 방법

**기술 문서 페이지(1~12번)는 지금 전부 빈 껍데기입니다.** 제목과 소제목, 그리고 무엇을 적어야 하는지 안내만 들어 있습니다. 자기 담당 페이지를 열어 채우면 됩니다.

- 페이지 맨 위의 `**담당**` 칸에 이름을 적고 시작합니다. 다 쓰면 `**상태**`를 지웁니다.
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
