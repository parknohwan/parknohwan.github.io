---
layout: post
title: "Spring Boot 4 + Java 25 StructuredTaskScope 실전 패턴…CompletableFuture.allOf 대신 쓰는 병렬 호출·타임아웃·취소 제어"
date: 2026-12-25 08:35:00 +0900
categories: [개발 노트]
tags: [Java25, StructuredConcurrency, StructuredTaskScope, JEP505, SpringBoot4, 가상스레드, VirtualThreads, CompletableFuture, HikariCP, 백엔드]
description: "Java 25(JEP 505)의 StructuredTaskScope는 Java 21~24 프리뷰와 API가 완전히 바뀌었습니다. open()·Joiner·withTimeout()으로 여러 외부 API와 DB를 병렬 호출하면서 실패 시 자동 취소, 인터럽트 전파, HikariCP 커넥션 풀·Semaphore 동시성 제한까지 챙기는 실전 패턴을 코드와 비교표로 정리했습니다."
image: /assets/images/2026-12-25/blog-dev-20261225.png
image_alt: "하나의 요청 노드에서 세 개의 가상 스레드 스트림이 나뉘어 병렬 실행된 뒤 타이머 링이 달린 출력 박스로 깔끔하게 합쳐지는 백엔드 아키텍처 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2026-12-25/blog-dev-20261225.png' | relative_url }}" alt="하나의 요청 노드에서 세 개의 가상 스레드 스트림이 나뉘어 병렬 실행된 뒤 타이머 링이 달린 출력 박스로 깔끔하게 합쳐지는 백엔드 아키텍처 일러스트">
  <figcaption>한 요청 안에서 쪼갠 하위 작업은 그 요청의 블록이 끝날 때 반드시 함께 끝납니다. (AI 생성 일러스트)</figcaption>
</figure>

한 API 요청 안에서 가격 서비스, 재고 서비스, 할인 정책을 동시에 불러와 합치는 코드는 백엔드 실무에서 흔합니다. 그동안은 `CompletableFuture.allOf(...)`에 스레드 풀을 넘겨 해결했지만, 가격 API가 먼저 **500 에러**를 내도 재고 API 호출은 백그라운드에서 계속 돌고, 호출자가 타임아웃으로 끊어 버려도 자식 작업에는 취소가 전해지지 않는 문제가 늘 따라다녔습니다.

Java 25 LTS의 **`StructuredTaskScope` (JEP 505, 5차 프리뷰)**는 이 구조를 코드의 블록(`try`-with-resources)으로 묶어 버립니다. Java 21~24 예제 코드에서 보던 `new StructuredTaskScope.ShutdownOnFailure()` 같은 공개 생성자와 하위 클래스는 사라졌고, **`StructuredTaskScope.open(joiner, config)`** 정적 팩토리와 **`Joiner`** 인터페이스로 API가 전면 개편됐습니다. 이 글에서는 Spring Boot 4 + Java 25 환경에서 바로 쓸 수 있는 병렬 팬아웃(fan-out) 패턴과 타임아웃, 인터럽트 복구, 커넥션 풀 병목 방지 체크리스트를 정리합니다.

## CompletableFuture·ExecutorService·StructuredTaskScope 비교

세 도구 모두 여러 작업을 동시에 돌리지만, **누가 스레드 수명을 책임지고 실패했을 때 나머지 작업을 어떻게 처리하는지**가 완전히 다릅니다.

| 비교 항목 | ExecutorService | CompletableFuture | StructuredTaskScope (Java 25) |
| --- | --- | --- | --- |
| 스레드 수명 | Executor 종료 시점까지 | 각 단계 완료 시점까지 | **`try` 블록(스코프) 종료 시점까지** |
| 작업 하나가 실패하면 | 나머지 작업 계속 실행 | 직접 취소하지 않으면 계속 실행 | **나머지 미완료 작업 자동 취소(인터럽트)** |
| 호출 스레드 인터럽트 | 전파되지 않음 | 전파되지 않음 | **모든 자식 작업에 자동 취소 전파** |
| 코드 스타일 | 블로킹 `Future.get()` | 콜백·체이닝 비동기 | **블로킹·순차 코드처럼 읽힘** |
| Java 25 상태 | 정식(Final) | 정식(Final) | **프리뷰(`--enable-preview` 필요)** |
| 적합한 용도 | 장수 워커 풀 | 의존 단계가 복잡한 비동기 파이프라인 | **단일 요청 내 병렬 팬아웃(fan-out)** |

> **핵심 주의**: Java 21~24 시절의 `StructuredTaskScope.ShutdownOnFailure()`·`throwIfFailed()` 예제는 Java 25에서 **컴파일되지 않습니다**. 반드시 JEP 505 기준의 `StructuredTaskScope.open(...)` + `Joiner` 조합으로 작성해야 합니다.

## Spring Boot 4 + Java 25 기본 예제: 서로 다른 타입 2~3개 병렬 호출

서로 다른 타입(`PriceView`, `InventoryView`)을 병렬로 가져와 합칠 때는 `Joiner.awaitAllSuccessfulOrThrow()`를 쓰고, `config -> config.withTimeout(...)`으로 요청 전체의 시간 예산을 겁니다.

```java
package com.example.order.service;

import java.time.Duration;
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public final class QuoteService {

    private final PriceClient priceClient;
    private final InventoryClient inventoryClient;

    public QuoteService(PriceClient priceClient, InventoryClient inventoryClient) {
        this.priceClient = priceClient;
        this.inventoryClient = inventoryClient;
    }

    public QuoteView loadQuote(String sku) throws InterruptedException {
        try (var scope = StructuredTaskScope.open(
                Joiner.awaitAllSuccessfulOrThrow(),
                config -> config
                        .withName("quote-load")
                        .withTimeout(Duration.ofSeconds(2)))) {

            var price = scope.fork(() -> priceClient.getPrice(sku));
            var stock = scope.fork(() -> inventoryClient.getStock(sku));

            scope.join();
            return new QuoteView(price.get(), stock.get());
        } catch (StructuredTaskScope.FailedException e) {
            throw new UpstreamCallException(e.getCause());
        } catch (StructuredTaskScope.TimeoutException e) {
            throw new UpstreamDeadlineException(e);
        }
    }
}
```

이 코드에서 놓치기 쉬운 동작 세 가지는 꼭 기억해야 합니다.

1. **타임아웃 시계는 `open()` 시점부터 흐릅니다.** `join()`을 부른 시점이 아니라 스코프를 연 순간부터 2초입니다.
2. **하위 작업의 `get()`은 반드시 `join()` 성공 이후에만 부릅니다.** JEP 505에서 `Subtask.get()`은 예전 인큐베이터 시절의 `Future.resultNow()`처럼 동작하며, 실패하거나 취소된 상태에서 호출하면 예외가 납니다.
3. **`close()`는 취소된 자식 스레드가 실제로 멈출 때까지 기다립니다.** `priceClient`나 `inventoryClient`가 인터럽트에 반응하지 않는 블로킹 I/O를 쓰고 있다면, 타임아웃이 걸려도 스코프를 빠져나오지 못하고 계속 매달려 있게 됩니다. HTTP 클라이언트에 반드시 connect/read timeout을 함께 걸어 두어야 합니다.

## 상황에 따라 골라 쓰는 Java 25 `Joiner` 5가지

완료 정책은 하위 클래스 상속이 아니라 **`Joiner` 팩토리 메서드**로 선택합니다. `Joiner`는 상태를 가질 수 있으므로 **반드시 스코프를 열 때마다 새로 생성**하고 재사용하지 않습니다.

| `Joiner` 메서드 | `join()` 반환값 | 동작 정책 | 추천 실무 시나리오 |
| --- | --- | --- | --- |
| `awaitAllSuccessfulOrThrow()` | `Void` | 전부 성공해야 정상 반환, 하나라도 실패하면 나머지 취소 후 예외 | **서로 다른 타입**의 API 2~3개 결과 합치기 |
| `allSuccessfulOrThrow()` | `Stream<Subtask<T>>` | 전부 성공하면 스트림 반환, 하나라도 실패하면 취소 후 예외 | **같은 타입**의 상품 ID 목록 병렬 조회 |
| `anySuccessfulResultOrThrow()` | `T` | **가장 먼저 성공한 1개** 반환 후 나머지 즉시 취소 | 복제된 미러 서버·이중화 외부 API 경쟁 호출(hedge) |
| `awaitAll()` | `Void` | 성공·실패 무관하게 전부 끝날 때까지 대기 | 일부 실패해도 부분 응답(fallback)을 조립할 때 |
| `allUntil(Predicate)` | `Stream<Subtask<T>>` | 전부 끝나거나 조건식(`isDone`)이 참이 되면 취소 후 반환 | 정족수(quorum) 확보 등 커스텀 종료 조건 |

컨트롤러 계층에서는 `InterruptedException`을 삼키지 말고 현재 스레드의 인터럽트 플래그를 반드시 복구한 뒤 적절한 HTTP 상태 코드(예: `503 Service Unavailable`)로 변환하는 편이 안전합니다.

```java
@GetMapping("/quotes/{sku}")
QuoteView quote(@PathVariable String sku) {
    try {
        return quoteService.loadQuote(sku);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new ResponseStatusException(
                HttpStatus.SERVICE_UNAVAILABLE, "request interrupted", e);
    }
}
```

## Spring Boot 4에서 가상 스레드를 켰을 때 진짜 병목 3가지

Spring Boot 4에서는 설정 한 줄로 웹 요청(Tomcat/Jetty), `@Async`, `@Scheduled`, 메시징 리스너가 가상 스레드 위에서 돕니다.

```properties
spring.threads.virtual.enabled=true
spring.main.keep-alive=true
spring.datasource.hikari.maximum-pool-size=30
spring.datasource.hikari.connection-timeout=5000
```

`spring.main.keep-alive=true`는 가상 스레드가 데몬 스레드이기 때문에 붙이는 안전장치입니다. 웹 서버 없이 스케줄러만 도는 배치·워커 앱에서 JVM이 바로 종료되는 일을 막아 줍니다. 그리고 `StructuredTaskScope`와 가상 스레드를 함께 쓸 때 **실제 장애가 나는 곳**은 가상 스레드 자체가 아니라 아래 세 군데입니다.

- **DB 커넥션 풀 고갈(HikariCP)**: 가상 스레드는 수천 개의 요청을 가볍게 받아들이지만, DB는 수천 개의 동시 커넥션을 버티지 못합니다. 무작정 `maximum-pool-size`를 키우기보다 DB가 감당할 수 있는 크기로 유지하고 `connection-timeout`과 지표 모니터링을 걸어 두어야 합니다.
- **외부 API 동시성 폭주(`Semaphore`)**: 예전 플랫폼 스레드 환경에서는 톰캣 스레드 풀 크기(예: 200)가 암묵적인 동시성 제한 장치였습니다. 가상 스레드에서는 그 안전벨트가 사라지므로, 호출량 제한이 있는 외부 API 클라이언트 앞에는 `Semaphore`로 동시 호출 상한을 직접 걸어 두는 편이 안전합니다.
- **인터럽트를 무시하는 레거시 드라이버**: 앞서 언급했듯 `StructuredTaskScope`는 취소할 때 인터럽트를 보냅니다. 소켓 타임아웃이 없거나 JNI/네이티브 코드에서 블로킹되는 호출은 JEP 491(Java 24에서 `synchronized` 핀닝 해소) 이후에도 여전히 캐리어 스레드를 묶거나 스코프 종료를 늦춥니다.

## 운영 도입 전 체크리스트

- **빌드·테스트·실행 옵션**: JEP 505는 Java 25에서 프리뷰이므로 컴파일러(`--enable-preview`), 테스트, JVM 실행 인자 모두에 `--enable-preview`가 들어가야 합니다. 프리뷰 API를 프로덕션 핵심 경로에 넣기 싫다면, 서비스 인터페이스 뒤에 감싸 교체 비용을 줄여 두는 것이 좋습니다.
- **스코프 소유 스레드 규칙**: `open()` → `fork()` → `join()` → `get()` → `close()`는 모두 스코프를 연 **같은 소유 스레드**에서 호출해야 합니다. `open()`이 있는 메서드에 `@Async`를 붙이거나 스코프 객체를 다른 스레드로 넘기지 않습니다.
- **ScopedValue와의 시너지**: 이전 글 [Java 25 Scoped Values 실전 패턴…가상 스레드에서 요청 ID·MDC·트레이스 전파하기]({{ '/posts/java-25-scoped-values-virtual-threads-mdc/' | relative_url }})에서 다룬 `ScopedValue`는 `StructuredTaskScope.fork()`를 호출할 때 자식 가상 스레드로 **자동 상속**됩니다. 요청 ID·테넌트 ID 전파와 병렬 호출을 한 세트로 묶으면 코드가 훨씬 깨끗해집니다.
- **관측성 지표 분리**: 결과별로 성공, 의존 서비스 실패(`FailedException`), 타임아웃(`TimeoutException`), 요청 인터럽트 카운터를 Micrometer로 나눠 찍어 두면 어느 외부 의존성이 발목을 잡는지 바로 드러납니다.

## 자주 묻는 질문(FAQ)

**Q. `StructuredTaskScope`는 `spring.threads.virtual.enabled=true`를 꺼도 동작하나요?**
네, 동작합니다. `StructuredTaskScope`는 Spring의 `TaskExecutor`에 의존하지 않고 내부적으로 기본 가상 스레드를 직접 생성해 자식 작업을 실행합니다. 다만 스레드 이름이나 프로퍼티를 커스터마이징하고 싶다면 `withThreadFactory(...)`로 지정할 수 있습니다.

**Q. CPU 연산이 무거운 작업에도 써도 되나요?**
적합하지 않습니다. 재귀적 분할이 필요한 CPU 바운드 병렬 연산에는 기존 `ForkJoinPool`이나 병렬 스트림이 맞습니다. `StructuredTaskScope`는 네트워크 호출·DB 조회처럼 대기 시간이 긴 I/O 팬아웃에 특화되어 있습니다.

**Q. `Joiner`를 스프링 빈(Singleton)으로 등록해 두고 여러 요청에서 재사용해도 되나요?**
절대 안 됩니다. `Joiner`는 개별 스코프 안의 완료 상태를 추적하므로, 스코프마다 반드시 새로 만들어 넘겨야 합니다.

**Q. Java 25에서 `--enable-preview` 없이 쓸 수는 없나요?**
없습니다. JEP 505(5차 프리뷰) 단계이므로 컴파일·테스트·런타임에 모두 `--enable-preview` 플래그가 필요합니다. 정식 확정 전까지는 추상화 계층 뒤에 두어 향후 JDK 업그레이드 시 변경 범위를 한 파일로 제한하는 것을 권장합니다.

## 참고 자료 및 출처

- [OpenJDK JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
- [Oracle Java 25 Documentation — Structured Concurrency](https://docs.oracle.com/en/java/javase/25/core/structured-concurrency.html)
- [DevDojo — StructuredTaskScope in Java 25 with Spring Boot (2026-08-23)](https://devdojo.academy/en/blog/structuredtaskscope-java-25-fan-out-in-spring-boot/)
- [Şükrü Çakmak — Virtual Threads in Spring Boot with Java 25 (2026-11-19)](https://www.sukrucakmak.com/en/blog/spring-boot-virtual-threads)
- [HowToDoInJava — Java Structured Concurrency with StructuredTaskScope (Java 25)](https://howtodoinjava.com/java/multi-threading/structured-concurrency/)
- [A N M Bazlur Rahman — Java Structured Concurrency: Understanding the JEP 505 Changes](https://bazlur.com/2025/05/25/javas-structured-concurrency-finally-finding-its-footing/)
