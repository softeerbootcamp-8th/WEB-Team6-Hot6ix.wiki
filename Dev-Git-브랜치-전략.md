# Git 브랜치 전략

## 브랜치 구조

```
main
└── dev
    ├── be/feat/10-order
    ├── be/fix/327-auction-close-stuck
    ├── fe/feat/12-profile
    └── all/feat/202-item-closing-soon-publish
```

`main ← dev ← {영역}/{타입}/{이슈번호}-{기능}` 흐름입니다.

| 영역 | 언제 |
| --- | --- |
| `be` | 백엔드만 |
| `fe` | 프론트만 |
| `all` | 양쪽 다 (공용 계약이 바뀔 때) |

> GitHub flow만으로 충분하다고 판단했습니다. git flow는 배포 버전이 많아 다양한 기기에 대응할 때 쓰는 것입니다.

<br>

## 머지 방식

| 흐름 | 방식 |
| --- | --- |
| `feat → dev` | **스쿼시 머지** |
| `dev → main` | **일반 머지** |

<br>

## 커밋 메시지

```
[BE] feat: 마감 앞당기기에 남길 시간 지정
```

`[BE]` / `[FE]` / `[ALL]` 접두사 + `<type>: <요약>` 형식입니다.

| type | 언제 |
| --- | --- |
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변화 없는 구조 개선 |
| `chore` | 빌드·설정 |
| `docs` | 문서 |
| `test` | 테스트 |
| `style` | 포맷 |

<br>

## 배포와 태그

매일 오전 10시 전에 `dev → main`을 머지하고 배포합니다.

main에 push된 커밋 하나 = 배포 하나이고, 배포마다 annotated 태그를 답니다.

| 종류 | 형식 | 예 |
| --- | --- | --- |
| 정기 배포 | `YYYY.MM.DD.N` | `2026.08.11.1`, `2026.08.11.2` |
| 하루 한 번뿐인 날 | 차수 생략 | `2026.08.10` |
| 핫픽스 | 직전 정기 차수에 매단다 | `2026.08.11.1-hotfix1` |

핫픽스에 통번호를 매기지 않습니다. 배포 순서대로 1, 2, 3을 매기면 커밋 메시지의 "8/11 3차"와 태그 번호가 어긋납니다.

태그는 **배포 CI가 성공한 것을 확인한 뒤에** 답니다. 태그 push는 배포를 다시 돌리지 않습니다. `CICD-BE.yml`과 `CICD-FE.yml` 둘 다 트리거가 `push: branches: [main]`, `pull_request`, `workflow_dispatch`뿐이라 `push: tags`가 없습니다.

<br>

## 브랜치 보호

`main`과 `dev`는 **2인 이상 approve가 있어야 머지**됩니다.

---

[← 위키 홈으로](Home)
