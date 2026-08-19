# 부하 측정 환경 실행

> 자세한 원본은 저장소의 `backend/perf/README.md`에 있습니다. 측정 규약은 [부하 테스트 전략과 환경](Performance-부하-테스트-전략)과 [측정 지표와 수집 방법](Performance-측정-지표)를 보세요.

<br>

## 이 환경이 무엇인가

다섯 명이 각자 노트북에서 **같은 조건으로** 재고 숫자를 합칠 수 있게 만든 것입니다 (이슈 #242).

입구는 **개발 콘솔** 한 페이지입니다. 위쪽이 화면 확인, 아래쪽이 부하 테스트이고 **둘은 서로 다른 서버를 봅니다.** 위는 개발 앱(`:8080`), 아래는 도커로 따로 띄우는 측정용 앱입니다. **부하를 재도 개발 경매방은 그대로 남습니다.**

터미널을 쓰는 건 처음 설치할 때 한 번뿐이고, 그 뒤로는 파일 더블클릭과 브라우저 버튼으로 끝납니다.

<br>

## 설치 (한 번만)

| 무엇 | 어떻게 | 왜 |
| --- | --- | --- |
| Docker Desktop | [docker.com](https://www.docker.com/products/docker-desktop) | MySQL, Grafana, 부하 발생기가 전부 도커로 뜹니다 |
| Java 21 | `brew install --cask temurin@21` | 백엔드를 돌립니다 |
| jq | `brew install jq` | 스크립트가 결과에서 숫자를 뽑습니다 |
| Python 3 | `xcode-select --install` | 브라우저 버튼으로 측정을 돌리는 작은 서버 |

k6는 안 깔아도 됩니다. `run.sh`가 도커 이미지로 띄우고, 그래서 **다섯 명이 같은 버전을 씁니다.**

<br>

## Docker Desktop 설정을 한 군데 바꾼다

Settings → Resources → CPUs를 6개 이상으로 올립니다.

> 앱 2 + MySQL 2를 주고 나면 나머지가 부하 발생기 몫이라, **4코어에서 돌리면 서버보다 부하 발생기가 먼저 막혀서 나온 숫자가 서버 한계가 아니게 됩니다.**

그리고 k6를 돌리는 셸에서 `ulimit -n 65535`를 올립니다. macOS 기본값이 낮아 SSE 수백 개에서 먼저 터집니다.

<br>

## 켜기

```
backend/UpBid 개발환경 켜기.command        더블클릭
```

측정 콘솔만 따로 띄우려면 `perf/부하테스트-콘솔 켜기.command`를 씁니다. 위 런처가 이미 띄우므로 보통은 쓸 일이 없습니다.

| 주소 | 무엇 |
| --- | --- |
| <http://localhost:8080/dev-console.html> | 개발 콘솔 (측정 실행) |
| <http://localhost:13000> | Grafana |
| <http://localhost:18099> | 콘솔 서버 |

<br>

## 폴더 구성

```
backend/perf/
  docker-compose.perf.yml        nginx, app, mysql, redis, prometheus, grafana, sse-client
  docker-compose.perf-prod.yml   배포 서버 측정용
  k6/                            시나리오 스크립트
  grafana/                       대시보드·데이터소스 (한 명이 만들어 커밋)
  prometheus.yml
  run.sh                         실행과 결과 수집
  seed.sh                        테스트 데이터 시딩
  console-server.py
  results/                       실행별 결과 (index.csv 포함)
  README.md
```

<br>

## 결과가 남는 곳

`perf/results/{run_id}/` 아래입니다. `run.sh`가 `meta.json`, `metrics.csv`, `summary.json`, `grafana.png`를 채우고, **사람이 쓰는 파일은 `note.md` 하나**입니다.

`index.csv`에 한 줄 = 한 실행으로 쌓입니다. 사람이 쓰는 칸은 `bottleneck`과 `note` 둘뿐입니다.

<br>

## 배포 서버에서 잴 때

`docker-compose.perf-prod.yml`을 씁니다. 배포 앱에 측정용 손잡이를 넣으려면 GitHub Actions의 Repository variables를 바꾸고 재배포합니다 ([환경 분리와 환경 변수](Infra-환경-분리와-환경-변수)).

> ⚠️ **서버에서 손으로 `.env`를 고치지 마세요.** CD가 `.env`를 append가 아니라 새로 쓰기 때문에 다음 배포에 지워지고, 그러면 측정 중 조건이 달라집니다.

---

[← 위키 홈으로](Home)
