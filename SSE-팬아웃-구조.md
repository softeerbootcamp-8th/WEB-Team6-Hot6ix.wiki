# 4.5 비동기 SSE 브로드캐스트 전환

> **상태**: 완료 · **담당**: 최서지
>
> 느린 SSE 구독자가 다른 구독자의 이벤트 전달을 지연시키는 문제를 해결하기 위해 SSE 브로드캐스트를 비동기화하고, 비동기화 과정에서 발생한 이벤트 순서 보장 문제를 해결하기 위해 Emitter별 큐를 도입한 과정을 설명합니다.

## 배경

4.4에서는 Redis Pub/Sub을 통해 여러 서버 인스턴스에 SSE 이벤트를 전파하고, 서버 내부에서는 Redis 메시지를 하나의 디스패치 스레드(`sse-dispatch-1`)에서 순차적으로 처리하도록 구성했습니다.

단일 디스패치 스레드를 사용한 이유는 동일한 서버에서 Redis 메시지를 여러 스레드가 동시에 처리하면서 이벤트 순서가 뒤섞이는 것을 방지하기 위해서였습니다.

하지만 이 구조에서 새로운 문제가 발견되었습니다.

`SseEmitter.send()`는 클라이언트의 네트워크 상태에 따라 블로킹될 수 있습니다. 하나의 디스패치 스레드가 방 안의 모든 Emitter에 순차적으로 `send()`를 호출하기 때문에, 특정 클라이언트가 느려지면 뒤에 있는 다른 클라이언트도 이벤트 전달을 기다리게 됩니다.

```
Redis 메시지
    ↓
sse-dispatch-1
    ├─ A.send()  ← 느린 클라이언트, 여기서 블로킹
    ├─ B.send()  ← A가 끝날 때까지 대기
    └─ C.send()  ← A, B가 끝날 때까지 대기
```

즉, 기존 구조는 **이벤트 순서는 보장하지만 slow subscriber가 다른 subscriber의 전송까지 막는 문제**가 있었습니다.

따라서 다음 두 가지 요구사항을 동시에 만족하는 구조가 필요했습니다.

- **구독자 간 병렬성**: 느린 클라이언트 A가 B, C의 이벤트 전달을 막지 않아야 합니다.
- **구독자 내 순서 보장**: 동일한 클라이언트에게 전달되는 이벤트는 발생 순서대로 전달되어야 합니다.

---

## 검토한 방안

### 방안 1: 이벤트 리스너 전체를 `@Async`로 전환

`DomainEventSseListener.on()` 전체를 비동기로 실행하는 방법입니다.

```java
@Async
public void on(DomainEvent event) {
    sendBroadcast(event);
}
```

기존 코드 변경이 가장 적지만, `sendBroadcast()` 내부에서는 여전히 Emitter를 순회하며 `send()`를 순차 호출합니다. A가 느려지면 비동기 스레드 하나가 A의 `send()`에서 블로킹되고, 같은 작업 안에 있는 B와 C도 기다려야 합니다.

**채택하지 않은 이유**: 리스너를 하나의 비동기 작업으로 전환해도 그 안에서 Emitter를 순차적으로 처리하는 for문 구조는 바뀌지 않습니다. 구독자 간 병렬성을 확보하려면 각 Emitter의 `send()`가 서로 다른 스레드에서 실행되어야 합니다.

| 항목 | 결과 |
|---|---|
| 구독자 간 병렬성 | ✗ — for문 안에서 여전히 순차 처리 |
| 구독자 내 순서 보장 | ✓ |
| slow subscriber 문제 해결 | ✗ |

---

### 방안 2: Emitter별 `send()` 비동기화

각 Emitter의 `send()` 자체를 별도의 비동기 작업으로 분리하는 방법입니다.

```
sendBroadcast()
  ├─ Async → A.send()
  ├─ Async → B.send()
  └─ Async → C.send()
```

A가 느려도 B와 C는 독립적으로 `send()`를 수행할 수 있습니다. **slow subscriber 문제는 해결할 수 있습니다.**

하지만 이벤트가 연속해서 발생하면 동일한 Emitter에 대한 두 `send()`가 서로 다른 스레드에서 동시에 실행될 수 있습니다.

```
입찰 이벤트 1 → T1 → Emitter.send(1)
입찰 이벤트 2 → T2 → Emitter.send(2)  ← T2가 먼저 실행되면 2 → 1 순서로 도착
```

**채택하지 않은 이유**: 구독자 간 병렬성은 확보되지만, 동일 Emitter에 대한 여러 `send()` 호출이 서로 다른 스레드에서 동시에 실행될 수 있어 이벤트 도착 순서를 보장할 방법이 없습니다. `Last-Event-ID`는 재연결 시 누락 이벤트를 복구하는 용도이지 실시간 전송 순서를 보장하는 수단이 아닙니다.

| 항목 | 결과 |
|---|---|
| 구독자 간 병렬성 | ✓ |
| 구독자 내 순서 보장 | ✗ — 동일 Emitter에 동시 send() 가능 |
| slow subscriber 문제 해결 | ✓ |

순서 문제를 해결하기 위해 큐 도입을 검토했습니다.

---

### 방안 3: 방별 큐

방에 들어온 이벤트를 순서대로 큐에 저장하고, 이전 이벤트의 전송이 완료된 뒤 다음 이벤트를 처리하는 방식입니다.

```
Room Queue
    ↓
Event 1 → A.send(), B.send(), C.send() 완료 후
    ↓
Event 2 → A.send(), B.send(), C.send()
```

방 내 이벤트 순서는 보장되지만 A가 느린 경우 Event 1 전체가 완료될 때까지 Event 2는 대기해야 합니다.

**채택하지 않은 이유**: 이벤트 순서를 보장하는 단위를 방 전체로 잡았기 때문에, slow subscriber 한 명이 방 전체의 다음 이벤트 전달을 막는 문제가 그대로 남습니다. 격리해야 하는 단위(Emitter)와 순서를 보장하는 단위(방)가 불일치합니다.

| 항목 | 결과 |
|---|---|
| 구독자 간 병렬성 | ✗ — slow subscriber가 방 전체 블로킹 |
| 구독자 내 순서 보장 | ✓ |
| slow subscriber 문제 해결 | ✗ |

---

### 방안 4: Emitter별 큐 ✓ 채택

방 단위가 아니라 **Emitter 단위로 큐를 분리**하는 방안입니다.

```
sse-dispatch-1
    ├─ A Queue → A.send() (느림)
    ├─ B Queue → B.send() (정상)
    └─ C Queue → C.send() (정상)
```

A의 큐와 B의 큐가 독립적이어서 A가 느려도 B·C에 영향이 없습니다. 같은 Emitter의 큐는 단일 소비자가 순서대로 꺼내기 때문에 순서도 보장됩니다.

결국 우리가 원했던 것은 **방 단위 직렬화가 아니라 Emitter 단위 직렬화**였습니다.

| 항목 | 결과 |
|---|---|
| 구독자 간 병렬성 | ✓ — A가 느려도 B·C 영향 없음 |
| 구독자 내 순서 보장 | ✓ — 큐를 단일 소비자가 순차 처리 |
| slow subscriber 문제 해결 | ✓ |

---

## 채택한 구현

### SubmissionPublisher

Emitter마다 직접 `Queue + Worker` 구조를 구현할 수도 있었지만, 이벤트 버퍼링과 소비 스케줄링, backpressure 처리까지 직접 관리해야 했습니다. Java의 `SubmissionPublisher`를 활용하면 필요한 특성이 이미 내장되어 있습니다.

- Subscriber별 bounded 버퍼 내장
- drain 태스크를 동시에 최대 1개만 실행하도록 보장 → 구독자 내 순서 보장
- `request(1)`을 이용한 순차적인 소비 제어
- 큐에 항목이 있을 때만 executor에 태스크를 제출 → idle 연결은 스레드 미점유

실제로는 Emitter마다 `EmitterDispatcher`를 두고, 그 안에서 `SubmissionPublisher`와 `EmitterSubscriber`를 관리합니다.

```
sse-dispatch-1
    ↓ enqueue (논블로킹)
EmitterDispatcher A         EmitterDispatcher B         EmitterDispatcher C
    ↓                           ↓                           ↓
SubmissionPublisher         SubmissionPublisher         SubmissionPublisher
    ↓                           ↓                           ↓
EmitterSubscriber           EmitterSubscriber           EmitterSubscriber
    ↓                           ↓                           ↓
Virtual Thread              Virtual Thread              Virtual Thread
    ↓                           ↓                           ↓
A.send()                    B.send()                    C.send()
```

`sse-dispatch-1`은 각 `EmitterDispatcher`에 이벤트를 전달하는 역할만 하고, 실제 네트워크 I/O는 각 Emitter의 독립적인 실행 흐름에서 처리합니다.

### Virtual Thread

`SseEmitter.send()`는 blocking I/O입니다. 고정 스레드풀을 쓰면 스레드 수보다 많은 Emitter에 동시에 이벤트가 몰릴 때 executor queue에서 대기가 발생하고, 이는 slow subscriber 문제와 구조적으로 동일합니다.

Virtual Thread는 blocking I/O에서 carrier thread를 반환하므로 플랫폼 스레드를 Emitter 수만큼 만들 필요가 없습니다.

| executor | 장점 | 단점 | 채택 |
|---|---|---|---|
| 고정 스레드풀 | 동작 예측 쉬움, pinning 없음 | 스레드 수 초과 시 대기 발생, 적정 크기 결정 어려움 | ✗ |
| Virtual Thread | blocking I/O에 적합, Emitter 수 증가에 유연함 | pinning 발생 시 carrier thread 고갈 가능 | ✓ |
| Virtual Thread + Semaphore | carrier thread 고갈 방지 | 추가 복잡도, N값 결정 필요 | 후보 |

**고정 스레드풀을 채택하지 않은 이유**: 스레드 수보다 많은 Emitter에 이벤트가 몰리면 executor queue 대기가 발생하여 slow subscriber 문제와 본질적으로 같은 상황이 재현됩니다. 실제 부하 테스트에서 pool=4 고정 스레드풀은 VUS=100에서 delivery 53.9%로 이벤트 절반이 유실됐습니다. → [4.6 Fixed Pool 비교](4.6-sse-load-test.md)

**Semaphore는 현재 미적용 상태**입니다. `SseEmitter.send()` 내부의 `synchronized`에서 pinning이 얼마나 발생하는지 부하 테스트에서 확인했을 때 VUS=400까지 carrier thread 고갈이 관찰되지 않았습니다. 필요하다면 `Semaphore(N)`을 추가하여 blocking 구간의 동시 실행 수를 제한하는 방안을 검토합니다.

---

## 구현

### 이벤트 처리 흐름

```
Redis 메시지
    ↓
SseEventSubscriber.onMessage()  [sse-dispatch-1]
    ↓
RoomSseManager.deliverLocal()
    ├─ EmitterDispatcher A → publisher.offer()  (논블로킹)
    ├─ EmitterDispatcher B → publisher.offer()
    └─ EmitterDispatcher C → publisher.offer()
                                    ↓
                         EmitterSubscriber.onNext()  [Virtual Thread]
                                    ↓
                             SseEmitter.send()
```

`EmitterSubscriber.onNext()`의 핵심 흐름:

```java
public void onNext(QueuedSseDispatchTask queuedTask) {
    sseMetrics.recordQueueWait(eventName, queuedTask.enqueuedAtNanos());
    sseMetrics.recordSendAttempt(eventName);

    try {
        send(queuedTask.task());
        sseMetrics.recordSendSuccess(eventName);
    } catch (IOException | IllegalStateException e) {
        abort(e);   // 끊긴 연결 — dispatcher 종료 + emitter completeWithError
        return;
    } catch (RuntimeException e) {
        abort(e);   // 코드 오류
        return;
    }

    subscription.request(1);  // 다음 이벤트 요청
}
```

`SubmissionPublisher`가 drain 태스크를 동시에 1개만 실행하므로 같은 Emitter에 대한 `onNext()`가 겹쳐 실행되는 일은 없습니다. 이것이 구독자 내 순서 보장의 핵심입니다.

### 연결 종료 처리

연결 종료는 여러 경로에서 발생하지만, 모두 동일한 `completeWithError()` 로직으로 수렴하도록 구성했습니다.

| 경로 | 트리거 |
|---|---|
| 클라이언트 연결 종료 | `send()`에서 `IOException` / `IllegalStateException` → `abort()` |
| Emitter 타임아웃 | Spring `onTimeout` 콜백 → `completeWithError()` |
| 서버에서 방 종료 | `RoomSseManager.closeRoom()` → 모든 dispatcher 종료 |
| 큐 포화 | `publisher.offer()` 실패 → `emitter.completeWithError(QueueSaturatedException)` |

> `EmitterSubscriber.onError()`에서 Emitter 정리가 누락되면 Publisher는 종료됐지만 `RoomSseManager`에는 Emitter가 남는 좀비 상태가 발생할 수 있습니다. `onError()`에서도 `completeWithError()`를 호출하여 모든 예외 경로가 같은 정리 로직으로 수렴하도록 수정이 필요합니다.

### Backpressure 정책

큐가 가득 찼을 때의 정책을 결정해야 했습니다.

| 정책 | 동작 | 장점 | 단점 |
|---|---|---|---|
| DROP | 새 이벤트를 버림 | 연결 유지 | 클라이언트가 손실 여부를 알 수 없음 |
| LATEST_ONLY | 기존 이벤트를 버리고 최신만 유지 | 최신 상태 유지 | 중간 이벤트 손실 |
| **DISCONNECT** | 연결 종료, EventSource가 재연결 | 재연결 시 Last-Event-ID로 누락 이벤트 replay | 클라이언트 재연결 필요 |

**DISCONNECT를 채택**했습니다. 큐가 포화됐다는 것 자체가 클라이언트가 정상적으로 이벤트를 소비하지 못하고 있다는 신호입니다. 연결을 유지하면서 이벤트를 버리는 것보다, 끊고 재연결 시 Redis 버퍼에서 replay하는 방식이 클라이언트 입장에서 더 일관된 상태를 보장합니다.

```java
publisher.offer(QueuedSseDispatchTask.now(task), (subscriber, dropped) -> {
    sseMetrics.recordQueueSaturated();
    emitter.completeWithError(new QueueSaturatedException());
    return false;
});
```

큐 용량 기본값은 128입니다. 적정 용량 실측 결과는 [4.6](4.6-sse-load-test.md)을 참고합니다.

---

## 결과

실측 검증은 **[4.6 SSE 부하 테스트](4.6-sse-load-test.md)**에서 다룹니다.

요약하면, VUS=50~400 전 구간에서 broadcast가 1ms로 고정됐고(Sync 대비 VUS=400에서 22배 차이), delivery 100%, Full GC 0회를 달성했습니다. VT의 실질적 한계는 CPU가 아닌 인스턴스 메모리였습니다.

---

[← 위키 홈으로](Home)
