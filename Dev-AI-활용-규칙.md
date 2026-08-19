# AI 활용 규칙

> 팀 차별점이라 따로 뺐습니다. 스쿼드 세션에서 "다른 팀과 차별되는 우리 팀만의 무언가"라는 조언을 받은 것도 배경입니다.

<br>

## 문서 계층

루트 하나와 영역별 하나씩 둡니다.

| 파일 | 무엇을 적나 |
| --- | --- |
| `CLAUDE.md` (루트) | 서비스 설명, 프로젝트 구조, 항상 지켜야 하는 규칙, 개발 프로세스 |
| `backend/CLAUDE.md` | 백엔드 아키텍처, 코딩 컨벤션, 금지 패턴 |
| `frontend/CLAUDE.md` | 프론트 규칙과 화면 작업 지침 |
| `frontend/docs/*.md` | 화면 지도, UI 규칙, API 연동 순서 |

`AGENTS.md`도 같은 내용을 다른 도구용으로 두고 있습니다.

<br>

## 스킬과 커맨드

`.claude/` 아래에 팀 공용 워크플로를 두었습니다.

| 커맨드 | 무엇 |
| --- | --- |
| `/commit` | 팀 컨벤션에 맞춰 커밋 |
| `/pr` | 컨벤션에 맞는 PR 생성 |
| `/issue` | 컨벤션에 맞는 이슈 생성 |
| `/check` | 지정 커밋부터 지금까지를 컨벤션·테스트 누락·에러 위험 관점에서 검증 (읽기 전용) |
| `/verify` | 변경 영역의 테스트·lint·타입 검사·빌드 실행 |
| `/pr-review` | 팀원 PR을 worktree로 받아 카테고리별 리뷰 |

`.claude/skills/hot6ix-development/`에 도메인·계약·백엔드·프론트·워크플로 참고 문서를 두고, 작업에 필요한 것만 읽게 합니다.

<br>

## 자동 차단 훅

`.claude/hooks/block-forbidden-commands.sh`가 `DROP`, `TRUNCATE`, `flyway clean`, `docker compose down -v`, `git push --force`, `git reset --hard`, `git clean`을 막습니다.

> **다만 이는 1차 방어선이며 보증이 아닙니다.** 훅은 Bash 명령 문자열만 보므로 파일 안의 SQL(`mysql < migrate.sql`), Gradle 태스크가 감싼 실행, 스크립트 경유 실행은 잡지 못합니다. 최종 방어선은 DB 권한 분리, 백업, 브랜치 보호 규칙입니다.

<br>

---

[← 위키 홈으로](Home)
