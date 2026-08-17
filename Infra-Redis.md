# Redis

관리형 ElastiCache가 아니라 **EC2에 직접 설치한 Redis**입니다. 앱과 같은 프라이빗
서브넷에 있고, TLS는 자체 서명 인증서로 종단합니다.

> **TODO(담당자)**: ElastiCache 대신 EC2에 직접 올린 이유가 코드·문서 어디에도 없습니다.
> (비용, ARM 인스턴스 재사용, 학습 목적 등) 확인해서 채워 주세요.

## 구성

| 항목 | 값 |
| --- | --- |
| 배포 방식 | EC2 자체 호스팅 (`upbid-redis`, `i-0fb5dfa68590136a9`) |
| 버전 | Redis 8.10 |
| 인스턴스 | `t4g.micro`, 사설 IP `10.0.1.194`, `upbid-private-app-a` 서브넷(앱 EC2와 동일) |
| EBS 볼륨 | `vol-0d6f8ef1a1d5f139b` (크기 미확인) |
| 포트 | `6379`, TLS(자체 서명 인증서) |
| 보안 그룹 | `upbid-redis-sg`(`sg-0479945d041c5c08b`) — `upbid-sg-app`에서만 6379 허용, 외부 접근 없음 |
| 영속화 | AOF — **EC2 프로세스 설정이라 배포 파이프라인이 관리하지 않습니다** |

## TLS

앱은 공개 인증서만 신뢰합니다. `application.yaml`의
`spring.ssl.bundle.pem.redis.truststore.certificate: classpath:redis-ca.crt`가
트러스트스토어이고, **개인키는 Redis 서버에만 있습니다.** `REDIS_SSL_ENABLED` 환경변수로
켜고 끄며 운영 기본값은 `true`입니다.

## 앱 쪽 커넥션 설정

전용 `RedisConfig`/`LettuceConnectionFactory` 빈이 없습니다. 연결·풀·SSL 설정을 모두
`spring.data.redis.*` 프로퍼티에 위임해서 Spring Boot 자동설정이 만듭니다.

- **커맨드 타임아웃 5000ms** (`REDIS_COMMAND_TIMEOUT`, 기본값 60초에서 낮춤). 주석: "기본값(60s)이면
  연결 하나가 응답 없이 멈춰도 커맨드마다 60초씩 물고 있는다(#299)."
- **커넥션 풀링을 안 씁니다.** `commons-pool2` 의존성이 없어서 Lettuce 기본 단일 공유 연결을
  씁니다.
- **세션 저장소(`spring-boot-starter-session-data-redis`)가 같은 커넥션을 재사용합니다.**
  코드 주석에 "이 밑에 새 Lettuce/커넥션 설정을 추가하지 않는다(#294/#299)"라고 명시돼 있습니다 —
  Redis 커넥션을 둘로 쪼개려는 시도가 있었다가 의도적으로 막힌 것으로 보입니다.
- SSE 발행 전용 설정(`SseRedisConfig`)은 `RedisMessageListenerContainer`와 Lua 스크립트
  빈만 가지고 있고, 커넥션 팩토리는 파라미터로 주입받아 씁니다 — 별도 연결을 새로 열지 않습니다.
- Rate Limiter는 훨씬 더 짧은 전용 타임아웃(`RATE_LIMIT_REDIS_TIMEOUT`, 기본 200ms)을 씁니다.
  일반 커맨드와 요구 조건이 다르다는 뜻입니다.

## 왜 이 Redis 하나에 몰려 있는지

경매 판정(Lua 원자적 입찰), 마감 예약, 분산 락(ShedLock), SSE Pub/Sub, 세션 저장소,
Rate Limiter가 모두 이 인스턴스 하나를 씁니다. 각각의 자료구조·키 설계는
[Redis 도입 배경](Redis-도입-배경), [Redis 자료구조 선택](Redis-자료구조-선택),
[Redis Key 설계](Redis-Key-설계)에 있습니다. 이 페이지는 **어디에, 어떻게 띄웠는지**만
다룹니다.

## 주의할 점

- **커넥션 풀링이 없어서 동시 요청이 몰리면 단일 연결에 커맨드가 줄을 섭니다.** 얼마나
  버티는지는 부하 측정으로 확인된 적이 있는지 확인이 필요합니다.
- **세션 저장소가 같은 Redis를 씁니다.** Redis가 죽으면 경매 판정뿐 아니라 로그인 세션도
  같이 끊깁니다.
- AOF만으로 영속화하는지, 별도 스냅샷/백업이 있는지는 아직 확인 안 됨(TODO, 위 참고).
- `redis.conf`에서 기본값과 다르게 바꾼 값(`maxmemory`, `maxmemory-policy`, `appendfsync` 등)도
  아직 확인 안 됨(TODO).

---

[← 위키 홈으로](Home)
