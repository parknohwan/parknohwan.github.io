---
layout: post
title: "Java 25 Scoped Values 실전 패턴…가상 스레드에서 요청 ID·MDC·트레이스 전파하기"
date: 2026-12-23 08:45:00 +0900
categories: [개발 노트]
tags: [Java25, ScopedValue, 가상스레드, VirtualThreads, SpringBoot4, MDC, ThreadLocal, StructuredConcurrency, 로그전파, 백엔드]
description: "Java 25 LTS에서 ScopedValue가 JEP 506으로 정식 확정됐습니다. ThreadLocal과 무엇이 다른지, OncePerRequestFilter에서 요청 ID를 바인딩하고 Logback MDC로 브리지하는 코드, Executor·@Async 자식 스레드 전파, Spring Security·가상 스레드 설정과 함정 체크리스트를 정리했습니다."
image: /assets/images/2026-12-23/blog-dev-20261223.png
image_alt: "수많은 가상 스레드가 흐르는 파이프라인 위로 컨텍스트 카드가 지나가고, 로그 창과 방패 아이콘이 경계를 지키는 모습을 그린 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2026-12-23/blog-dev-20261223.png' | relative_url }}" alt="수많은 가상 스레드가 흐르는 파이프라인 위로 컨텍스트 카드가 지나가고, 로그 창과 방패 아이콘이 경계를 지키는 모습을 그린 일러스트">
  <figcaption>ScopedValue는 바인딩 범위가 코드의 블록으로 드러납니다. (AI 생성 일러스트)</figcaption>
</figure>

Java 25 LTS에서 `ScopedValue`가 JEP 506으로 정식 API가 됐습니다. `ScopedValue.where(KEY, value).run(...)`이나 `.call(...)` 블록이 끝나면 바인딩은 자동으로 사라지고, `set`·`remove`를 부를 필요가 없습니다. 다만 실무에서 바로 막히는 지점은 따로 있습니다. Logback의 MDC, Spring Security의 `SecurityContextHolder`, Micrometer의 트레이스 컨텍스트는 여전히 `ThreadLocal` 기반이라, `ScopedValue`에 요청 ID를 넣어도 `%X{requestId}` 패턴으로는 로그에 찍히지 않습니다. 자식 스레드로의 상속도 `StructuredTaskScope.fork()`에서만 자동입니다.

그래서 현실적인 조합은 이렇습니다. 요청 ID·사용자 ID·테넌트 ID처럼 요청 동안 변하지 않는 단방향 컨텍스트는 `ScopedValue`로 옮기고, MDC·SecurityContext·트레이스는 기존 `ThreadLocal` 기반을 그대로 두면서 경계 필터와 태스크 데코레이터에서 브리지합니다. 이 글은 Spring Boot 4(Spring Framework 7)·Java 25 환경을 기준으로, 필터 한 곳에서 `ScopedValue`를 바인딩하고 MDC까지 연결하는 코드부터 가상 스레드를 켰을 때의 함정까지 정리합니다.

## ThreadLocal을 버려야 하나 — JEP 506이 꼽은 세 가지 결함

JEP 506은 `ThreadLocal`을 폐기하는 것을 비목표(non-goal)로 분명히 적어 두었습니다. 모든 `ThreadLocal`을 `ScopedValue`로 바꾸라는 이야기가 아닙니다. JEP가 지적한 `ThreadLocal`의 설계 결함은 세 가지입니다.

- **제한 없는 가변성**: 어느 호출자든 `set()`으로 값을 바꿀 수 있어서, 값이 어디서 바뀌었는지 따라가기 어렵습니다.
- **끝나지 않는 수명**: `remove()`를 부르기 전까지 스레드가 살아 있는 동안 값이 남습니다. 스레드 풀을 재사용하면 이전 작업의 값이 다음 작업으로 새어 나갈 수 있습니다.
- **비싼 상속**: `InheritableThreadLocal`은 자식 스레드를 만들 때 부모의 스레드 로컬 맵 전체를 복사합니다.

가상 스레드에서는 이 결함의 무게가 달라집니다. 요청마다 새 가상 스레드를 만들고 요청이 끝나면 스레드가 사라지므로, 긴 수명으로 인한 누수는 덜 급해집니다. 대신 가상 스레드를 수만, 수십만 개 띄우면 스레드마다 스레드 로컬 값이 하나씩 생겨 메모리 사용량이 커지고, `ThreadLocal.withInitial()`로 요청 단위 캐시를 만들던 코드는 가상 스레드에서 캐시가 재사용되지 않아 매 요청 초기화 비용을 냅니다.

InfoQ가 2026년 7월 공개한 가상 스레드 벤치마크에서는 `ThreadLocal.withInitial()`로 초기화하는 캐시가 플랫폼 스레드에서 200회, 가상 스레드에서 443,267회 초기화됐습니다(2,216배). 해당 벤치마크는 8 vCPU 장비에서 500명 동시 사용자·60초 조건의 단일 실험이므로 모든 서비스에 일반화할 수는 없지만, "스레드가 재사용된다"는 전제 위에 만든 코드가 가상 스레드에서 조용히 깨진다는 점은 분명히 보여 줍니다.

| 항목 | ThreadLocal | ScopedValue |
| --- | --- | --- |
| 생성 | `ThreadLocal.withInitial(...)` | `ScopedValue.newInstance()` |
| 읽기·쓰기 | `get`·`set`·`remove` | `get`·`orElse`·`isBound` (읽기 전용) |
| 값 변경 | 언제든 가능 | 불가. 중첩 `where`로 재바인딩만 가능 |
| 수명 | 스레드 종료 또는 `remove()`까지 | `run`·`call` 블록이 끝나면 자동 해제 |
| 자식 스레드 상속 | `InheritableThreadLocal`이 값 테이블 복사 | `StructuredTaskScope.fork()`에 자동 상속 |
| 메모리 | 스레드마다 값 복사 | 바인딩을 포인터처럼 공유 |
| 어울리는 용도 | 프레임워크 내부 상태, 양방향 상태, 캐시 | 요청 ID·사용자 ID·테넌트 ID 같은 단방향 불변 컨텍스트 |
| 도입 시점 | Java 1.2부터 | Java 25 정식(JEP 506) |

정리하면 판단 기준은 "값을 바꿀 일이 있는가"와 "얼마나 오래 살아야 하는가"입니다. 요청을 시작할 때 정한 값이 호출 체인 끝까지 그대로 전달되기만 하면 되는 데이터가 `ScopedValue`에 맞습니다.

## ScopedValue 기본 API와 요청 컨텍스트 record

`ScopedValue`는 보통 `private static final` 필드로 선언합니다. Javadoc은 이를 "역량(capability)"에 비유합니다. 바인딩할 수 있는 코드가 제한되어야 값이 새어 나가지 않기 때문입니다. 여러 값을 각각 `ScopedValue`로 선언하기보다 관련 값을 record 하나로 묶어 단일 `ScopedValue`에 바인딩하는 편이 좋습니다. Javadoc의 구현 설명에 따르면 바인딩된 스코프 값을 찾는 조회 결과를 작은 스레드 로컬 캐시에 저장하는데, 스코프 값을 여러 개 번갈아 쓰면 캐시 적중률이 떨어지기 때문입니다.

```java
package com.example.demo.context;

import java.util.concurrent.Callable;

public final class RequestContext {

    public record Info(String requestId, String userId, String tenantId) {
        public static final Info ANONYMOUS = new Info("-", "anonymous", "default");
    }

    private static final ScopedValue<Info> CURRENT = ScopedValue.newInstance();

    private RequestContext() {
    }

    public static Info current() {
        return CURRENT.isBound() ? CURRENT.get() : Info.ANONYMOUS;
    }

    public static void run(Info info, Runnable work) {
        ScopedValue.where(CURRENT, info).run(work);
    }

    public static <T> T call(Info info, Callable<T> work) throws Exception {
        return ScopedValue.where(CURRENT, info).call(work::call);
    }
}
```

처음 쓸 때 헷갈리는 API 규칙을 짚어 두면 다음과 같습니다.

- `ScopedValue.where(KEY, value)`는 `Carrier`를 반환합니다. `Carrier.run(Runnable)`은 반환값이 없을 때, `Carrier.call(...)`은 반환값이 있을 때 씁니다. 둘 다 블록이 끝나면 바인딩을 자동으로 해제합니다.
- 바인딩되지 않은 상태에서 `get()`을 부르면 `NoSuchElementException`이 납니다. 값이 있을 수도 없을 수도 있다면 `isBound()`로 먼저 확인하거나 `orElse(defaultValue)`를 쓰세요. Java 25에서 `orElse(null)`은 허용되지 않고, `where(KEY, null)`도 `NullPointerException`을 던집니다.
- 스코프 안에서 같은 키를 다시 `where`로 묶으면 중첩 스코프가 되어 안쪽에서만 새 값이 보이고, 빠져나오면 이전 값으로 돌아갑니다. "값을 바꾼다"기보다 "더 좁은 범위에 새 바인딩을 씌운다"고 이해하면 됩니다.
- `ScopedValue`에는 `ThreadLocal`의 `set`처럼 언제든 바꾸는 메서드가 없습니다. 그래서 바인딩한 값을 수정 가능한 객체로 두면 Javadoc의 경고대로 데이터 경합이 생길 수 있습니다. `Info`처럼 불변 record를 넣어야 합니다.

## 스프링 MVC 필터에서 바인딩하고 MDC로 브리지하기

요청마다 한 번 바인딩하는 자리는 서블릿 필터가 적당합니다. 아래는 `OncePerRequestFilter`에서 요청 ID·사용자 ID·테넌트 ID를 모아 `ScopedValue`로 묶고, 같은 범위에서 Logback `MDC`에 값을 복사하는 코드입니다.

```java
package com.example.demo.context;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Map;
import java.util.Optional;
import java.util.UUID;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RequestContextFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        RequestContext.Info info = new RequestContext.Info(
                requestId(request),
                Optional.ofNullable(request.getRemoteUser()).orElse("anonymous"),
                Optional.ofNullable(request.getHeader("X-Tenant-Id"))
                        .filter(v -> !v.isBlank())
                        .orElse("default"));

        try {
            ScopedValue.where(RequestContext.CURRENT, info).call(() -> {
                Map<String, String> previous = MDC.getCopyOfContextMap();
                MDC.put("requestId", info.requestId());
                MDC.put("userId", info.userId());
                try {
                    filterChain.doFilter(request, response);
                } finally {
                    restoreMdc(previous);
                }
                return null;
            });
        } catch (Exception e) {
            if (e instanceof ServletException se) {
                throw se;
            }
            if (e instanceof IOException ioe) {
                throw ioe;
            }
            throw new ServletException(e);
        }
    }

    private static void restoreMdc(Map<String, String> previous) {
        if (previous == null) {
            MDC.clear();
        } else {
            MDC.setContextMap(previous);
        }
    }

    private static String requestId(HttpServletRequest request) {
        String header = request.getHeader("X-Request-Id");
        return (header == null || header.isBlank())
                ? UUID.randomUUID().toString()
                : header.trim();
    }
}
```

몇 가지 의도가 코드에 들어 있습니다. 첫째, `filterChain.doFilter()`는 `ServletException`과 `IOException`을 던지므로 반환값이 없는 `run()` 대신 `call()`을 쓴 뒤 예외를 원래 타입으로 다시 던졌습니다. 둘째, `MDC`에 값을 넣을 때 이전 맵을 복사해 두고 `finally`에서 복원합니다. 바깥 필터나 트레이싱 에이전트가 이미 넣어 둔 값이 있어도 지워지지 않습니다. 셋째, 요청 ID 헤더가 비어 있으면 UUID를 새로 만들어 `null` 바인딩을 피했습니다.

MDC 브리지가 필요한 이유는 Logback의 기본 `MDC`가 `ThreadLocal` 기반이기 때문입니다. Logback 프로젝트가 2026년 4월에 공개한 `logback-scoped-mdc` 모듈의 설명에도 "Logback의 내장 MDC는 ThreadLocal 기반이라 `StructuredTaskScope`로 포크한 가상 스레드에는 전달되지 않는다"고 적혀 있습니다. 그 모듈은 `ScopedValue` 기반 `ScopedMDC`를 제공해서 `ScopedMDC.put("requestId", "abc-123").run(...)`처럼 쓰고, 로그 패턴에서는 `%scopedContext{requestId}`나 `%Y` 변환어로 값을 읽습니다. MDC와 별개로 자식 스레드까지 로그 컨텍스트가 자동으로 이어진다는 점이 장점이지만, 아직 나온 지 얼마 안 된 모듈이라 인터넷 서비스에 넣기 전에는 버전과 유지보수 상태를 확인하는 편이 안전합니다. 기존 `%X{requestId}` 패턴과 로그 수집 파이프라인을 그대로 쓰고 싶다면 위 코드처럼 경계에서 MDC로 복사하는 방식이 가장 보수적입니다.

## 자식 스레드로의 전파 — 무엇이 자동이고 무엇이 아닌가

`ScopedValue`가 자동으로 상속되는 경로는 하나뿐입니다. Javadoc에 따르면 `StructuredTaskScope`를 만들 때 바인딩이 캡처되고, 그 안에서 `fork()`로 시작한 스레드가 상속합니다. `ExecutorService`, `CompletableFuture`, `Thread.ofVirtual().start()`, `@Async`로 띄운 작업은 일반 스레드라서 상속되지 않습니다. 자식 스레드에서 `CURRENT.isBound()`가 `false`가 되고, `current()`를 부르면 `ANONYMOUS`가 돌아옵니다.

```java
// JDK 25 LTS에서는 StructuredTaskScope가 프리뷰(JEP 505)라 --enable-preview 필요
// JDK 28에서 정식 기능으로 확정될 예정(JEP 543)
public Response handle(String userId) throws Exception {
    RequestContext.Info info = RequestContext.current();
    return RequestContext.call(info, () -> {
        try (var scope = StructuredTaskScope.open()) {
            var user = scope.fork(() -> userClient.fetch(info.userId()));
            var orders = scope.fork(() -> orderClient.fetch(info.userId()));
            scope.join();
            return new Response(user.get(), orders.get());
        }
    });
}
```

여기서 현실적인 제약이 하나 있습니다. Java 25 LTS에서 `StructuredTaskScope`는 아직 프리뷰 API(JEP 505)이고 `--enable-preview`를 켜야 컴파일·실행됩니다. JDK 26의 6차 프리뷰(JEP 525), JDK 27의 7차 프리뷰(JEP 533)를 거쳐, JDK 28로 예정된 JEP 543에서 정식 기능으로 통합됐습니다(2026년 10월 기준 OpenJDK JEP 상태 기준). 운영 서비스가 Java 25 LTS에 머무는 동안에는 프리뷰 플래그를 켜는 대신, `ExecutorService`로 돌린 작업 안에서 컨텍스트를 명시적으로 다시 바인딩하는 편이 안전합니다.

| 실행 방식 | ScopedValue 상속 | MDC 전파 | 대응 |
| --- | --- | --- | --- |
| 같은 요청 스레드(필터→컨트롤러→서비스) | 바인딩 그대로 | 브리지 후 유지 | 경계 필터에서 한 번 바인딩 |
| `StructuredTaskScope.fork()` | 자동 상속 | 안 됨(ThreadLocal) | JDK 25에서는 프리뷰. 작업 안에서 MDC도 브리지 |
| `ExecutorService.submit`·`CompletableFuture` | 안 됨 | 안 됨 | 제출 시 컨텍스트 캡처 후 작업 안에서 재바인딩 |
| `@Async`·`@Scheduled` | 안 됨 | 데코레이터·설정 필요 | 커스텀 `TaskDecorator`, `spring.task.execution.propagate-context` |
| `Thread.ofVirtual().start()` | 안 됨 | 안 됨 | 작업 안에서 재바인딩 |
| WebFlux(Reactor) | 해당 없음 | `spring.reactor.context-propagation=auto` | Reactor Context 또는 Micrometer Context Propagation 사용 |

`@Async`와 커스텀 실행기에는 `TaskDecorator`를 붙입니다. 제출 시점에 `RequestContext.Info`와 MDC 맵을 캡처해 두고, 작업이 실행되는 스레드에서 다시 바인딩하는 방식입니다.

```java
import org.springframework.core.task.TaskDecorator;

@Bean
TaskDecorator scopedContextTaskDecorator() {
    return task -> {
        RequestContext.Info info = RequestContext.current();
        Map<String, String> callerMdc = MDC.getCopyOfContextMap();
        return () -> RequestContext.run(info, () -> {
            Map<String, String> previous = MDC.getCopyOfContextMap();
            if (callerMdc == null) {
                MDC.clear();
            } else {
                MDC.setContextMap(callerMdc);
            }
            try {
                task.run();
            } finally {
                if (previous == null) {
                    MDC.clear();
                } else {
                    MDC.setContextMap(previous);
                }
            }
        });
    };
}
```

Spring Framework가 제공하는 `ContextPropagatingTaskDecorator`는 Micrometer Context Propagation 라이브러리에 등록된 `ThreadLocalAccessor`로 MDC·Observation 컨텍스트를 전파합니다. 하지만 `ScopedValue`는 Micrometer Context Propagation이 아직 지원하지 않습니다(마이크로미터 프로젝트의 Structured Concurrency 지원 이슈 #419가 2026년 4월까지 열려 있음). 그래서 `ScopedValue`용 데코레이터는 직접 만들고, MDC·트레이스를 함께 전파하려면 `CompositeTaskDecorator`로 두 데코레이터를 합치는 편이 깔끔합니다. Spring Boot 4.1부터는 AutoConfiguration이 `spring.task.execution.propagate-context=true`로 `ContextPropagatingTaskDecorator`를 등록하고, `TaskDecorator` 빈이 여러 개면 `CompositeTaskDecorator`로 묶어 줍니다.

## Spring Security·트레이스는 어떻게 두나

Spring Security의 `SecurityContextHolder`는 기본 전략이 `ThreadLocal`입니다. `SecurityContextHolderFilter`가 요청을 처리하기 전에 컨텍스트를 불러오고 요청이 끝나면 비웁니다. 서블릿 가상 스레드는 요청 하나를 처리하고 바로 종료되므로, 요청 스레드의 `SecurityContextHolder`를 그대로 써도 스레드 풀 재사용에서 오는 값 누수가 생기지 않습니다. 굳이 `ScopedValue`로 바꿀 이유가 크지 않습니다.

Spring Security 프로젝트에도 `ScopedValue` 기반 `SecurityContextHolderStrategy`를 추가하는 PR(#19468)이 올라와 있지만, 2026년 12월 17일 갱신 기준 상태가 `waiting-for-triage`로 공식 병합되지 않았습니다. 운영 코드에서 커스텀 전략을 직접 만드는 것은 권장하기 어렵고, 아래 두 경우만 신경 쓰면 됩니다.

- `@Async`나 `ExecutorService`로 넘어가는 작업에서는 `DelegatingSecurityContextExecutor`나 `DelegatingSecurityContextTaskDecorator`로 `SecurityContext`를 전파합니다.
- 요청 컨텍스트에 사용자 식별자만 필요하다면 `RequestContext.Info.userId`처럼 불변 값으로 넘기고, 권한 검사는 SecurityContext에 맡기는 식으로 역할을 나눕니다.

트레이스 컨텍스트도 비슷합니다. Micrometer Tracing과 Observation은 `ThreadLocal` 기반 컨텍스트를 `ContextPropagation` 라이브러리로 전파하므로, `ContextPropagatingTaskDecorator`와 `spring.task.execution.propagate-context`를 켜 두면 `@Async` 작업에서도 traceId가 이어집니다. `ScopedValue`를 도입해도 traceId까지 직접 옮기기보다는, 요청 ID를 `ScopedValue`로 바인딩하고 MDC·Observation에는 기존 경로로 흘려보내는 이원 구조가 유지보수하기 쉽습니다.

## Spring Boot 4에서 가상 스레드 켜기 — 설정과 주의점

Spring Boot에서 가상 스레드를 켜는 설정은 한 줄입니다. 공식 문서는 가상 스레드에 Java 21 이상이 필요하고, 최상의 경험을 위해 Java 24 이상을 강하게 권장한다고 안내합니다. Java 25 LTS는 이 조건을 충분히 만족합니다.

```properties
spring.threads.virtual.enabled=true
spring.main.keep-alive=true
```

`spring.threads.virtual.enabled=true`를 켜면 Tomcat의 요청 처리 스레드, auto-configured `AsyncTaskExecutor`(Spring MVC 비동기 요청 처리와 `@Async`), `@Scheduled` 스케줄러가 가상 스레드를 사용합니다. 이때 `spring.task.execution.pool.*` 같은 스레드 풀 설정은 효력이 없어집니다. 또 하나, 가상 스레드는 데몬 스레드라서 `@Scheduled` 작업만 남으면 JVM이 종료될 수 있으므로, 서비스가 유지되길 원하면 `spring.main.keep-alive=true`를 함께 두는 편이 좋습니다.

Java 21에서 가상 스레드를 괴롭히던 `synchronized` 블록 핀닝은 JDK 24의 JEP 491로 거의 해소됐습니다. Java 25 LTS에는 이 변경이 들어 있습니다. 다만 JNI·네이티브 프레임, 클래스 로딩, 리눅스의 일부 로컬 파일 I/O처럼 남아 있는 핀닝 지점이 있고, JDK Flight Recorder의 `jdk.VirtualThreadPinned` 이벤트나 `jcmd`로 확인할 수 있습니다. 그리고 더 자주 부딪히는 병목은 스레드가 아니라 그 아래 자원입니다. 가상 스레드가 늘어난다고 DB 커넥션이 늘어나는 것이 아니므로 HikariCP의 `maximumPoolSize`, 외부 API의 rate limit, 파일 디스크립터 한도가 실질적인 동시성 상한이 됩니다.

| 확인 항목 | 흔한 증상 | 대응 |
| --- | --- | --- |
| `synchronized` 핀닝 | 화면은 멈추는데 CPU는 노는 현상 | JDK 24+에서는 대부분 해소. JFR `jdk.VirtualThreadPinned`로 잔여 지점 확인 |
| `ThreadLocal.withInitial()` 캐시 | 가상 스레드에서 초기화 횟수 급증, GC 압박 | 요청 단위 캐시로 쓰지 말고 `ScopedValue` 또는 명시적 지역 캐시로 대체 |
| DB·외부 API 병목 | 동시 요청을 늘려도 응답 시간 그대로 | 커넥션 풀·rate limit·타임아웃을 함께 조정 |
| MDC·보안 컨텍스트 | 비동기 구간에서 로그의 requestId 공백 | 경계 필터에서 브리지, 자식 작업에서 재바인딩, `DelegatingSecurityContext` |
| JVM 종료 | `@Scheduled`만 있는 서비스가 내려감 | `spring.main.keep-alive=true` |
| 스레드 풀 설정 | 처리량이 기대와 다름 | 가상 스레드에서는 풀 설정이 무시됨을 전제로 타임아웃·동시성 제한을 별도로 둠 |

`ThreadLocal`도 완전히 없앨 필요는 없습니다. 요청마다 생성되고 폐기되는 가상 스레드에서는 긴 수명 누수 위험이 작고, 프레임워크 내부에서 양방향 상태를 다루는 용도로는 여전히 적합합니다. 바꿀 대상은 "요청 동안 변하지 않는 값인데 호출 깊숙이 전달해야 하는 데이터"입니다.

## 도입 체크리스트

- `ScopedValue`는 `private static final`로 선언했는가. 여러 값은 하나의 불변 record로 묶었는가.
- `get()`을 부르기 전에 `isBound()`나 `orElse()`로 미바인딩을 처리했는가. `orElse(null)`과 `where(KEY, null)`을 쓰지 않았는가.
- 바인딩은 서블릿 필터 같은 경계 한 곳에서 하고, 예외가 나도 자동 해제되는지 확인했는가.
- Logback `MDC`는 경계에서 복사·복원했는가. `logback-scoped-mdc`를 쓴다면 `%scopedContext{requestId}` 패턴과 모듈 성숙도를 확인했는가.
- `@Async`·`ExecutorService`·`CompletableFuture` 작업은 캡처 후 재바인딩했는가. `ContextPropagatingTaskDecorator`와 함께 쓸 때는 `CompositeTaskDecorator`로 합쳤는가.
- `StructuredTaskScope`는 JDK 25에서 프리뷰다. 운영 서비스라면 JDK 28 정식화(JEP 543)를 기다리거나 일반 실행기와 명시적 재바인딩을 쓴다.
- Spring Security의 `SecurityContextHolder`는 기본 `ThreadLocal` 전략을 유지하고, 비동기 구간에는 `DelegatingSecurityContextExecutor`를 쓴다.
- `spring.threads.virtual.enabled=true`를 켰다면 `spring.main.keep-alive=true`와 커넥션 풀·rate limit을 함께 점검했는가.
- 가상 스레드가 실제로 쓰이는지 `Thread.currentThread().toString()`이 `VirtualThread[...]`로 찍히는지 확인했는가.

## 자주 묻는 질문

**Q. ThreadLocal을 전부 ScopedValue로 바꿔야 하나요?**
A. 아닙니다. JEP 506도 ThreadLocal 폐기를 비목표로 둡니다. 요청 ID·사용자 ID·테넌트 ID처럼 요청 동안 바뀌지 않고 호출 체인 아래로만 전달되는 값이 바꿀 대상입니다. 캐시나 양방향 상태처럼 값을 수정해야 하는 용도는 ThreadLocal이 맞습니다.

**Q. ScopedValue에 값을 넣었는데 `MDC`의 `%X{requestId}`가 비어 있어요.**
A. Logback의 기본 MDC는 ThreadLocal 기반이라 ScopedValue와 자동으로 연결되지 않습니다. 필터에서 `MDC.put("requestId", ...)`로 복사하고 finally에서 복원하거나, `logback-scoped-mdc`의 `%scopedContext{requestId}` 변환어를 쓰세요. 자식 스레드에서는 MDC도 별도로 전파해야 합니다.

**Q. `StructuredTaskScope`로 포크한 작업에는 왜 값이 자동으로 보이나요? 반대로 `ExecutorService`에서는 왜 안 보이나요?**
A. ScopedValue의 상속은 `StructuredTaskScope`가 스코프를 만들 때 바인딩을 캡처해 fork한 스레드에 넘기도록 설계됐기 때문입니다. ExecutorService와 CompletableFuture는 부모-자식 관계를 보장하지 않아 상속 대상이 아닙니다. 실행기로 넘기는 코드에서는 제출 시점에 값을 캡처해 작업 안에서 `ScopedValue.where(...)`로 다시 바인딩해야 합니다.

**Q. Spring Security의 SecurityContext를 ScopedValue로 옮기면 좋을까요?**
A. 아직은 이르습니다. 2026년 12월 기준 Spring Security의 ScopedValue 기반 SecurityContextHolderStrategy는 PR 단계입니다. 서블릿 가상 스레드는 요청마다 새로 만들어졌다가 사라지므로 기존 ThreadLocal 전략도 값 누수 면에서 안전하고, 비동기 작업에는 `DelegatingSecurityContextExecutor`를 쓰는 편이 검증된 방법입니다.

**Q. Java 25에서 StructuredTaskScope를 지금 써도 되나요?**
A. Java 25 LTS에서는 JEP 505 프리뷰이고 `--enable-preview`가 필요합니다. JDK 26·27에서도 프리뷰가 이어졌고 JDK 28의 JEP 543에서 정식 기능으로 통합됐습니다. 운영 서비스는 정식화 이후에 도입하고, 그 전에는 ExecutorService와 명시적 재바인딩을 쓰는 편이 안전합니다.

**Q. `spring.threads.virtual.enabled=true`만 켜면 ScopedValue도 자동으로 적용되나요?**
A. 아닙니다. 이 설정은 요청 처리와 비동기 실행에 가상 스레드를 쓰도록 바꿀 뿐이고, 컨텍스트 전파 방식은 별개입니다. MDC·Observation은 `spring.task.execution.propagate-context=true`와 `ContextPropagatingTaskDecorator`로, ScopedValue는 필터와 커스텀 TaskDecorator로 직접 연결해야 합니다.

---

Java 25에서 가상 스레드와 ScopedValue를 함께 쓸 때 가장 작은 단위의 변경은 두 가지입니다. 요청 경계 필터에서 불변 `Info` record를 `ScopedValue`로 바인딩하고, 같은 자리에서 MDC로 복사한 뒤 finally에서 복원하는 것입니다. 그다음 `@Async`나 실행기로 넘어가는 작업에 재바인딩 데코레이터를 붙이면, 요청 ID와 사용자 ID가 동기·비동기 구간 모두에서 로그에 남습니다. `ThreadLocal`을 한꺼번에 걷어내기보다, 단방향 불변 컨텍스트부터 옮겨 가는 편이 안전합니다.

## 📚 참고 자료

- [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
- [Java SE 25 API — ScopedValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html)
- [Java SE 25 Core Libraries — Scoped Values](https://docs.oracle.com/en/java/javase/25/core/scoped-values.html)
- [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
- [JEP 525: Structured Concurrency (Sixth Preview)](https://openjdk.org/jeps/525)
- [JEP 533: Structured Concurrency (Seventh Preview)](https://openjdk.org/jeps/533)
- [JEP 543: Structured Concurrency](https://openjdk.org/jeps/543)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [Spring Boot Reference — SpringApplication (Virtual threads)](https://docs.spring.io/spring-boot/reference/features/spring-application.html)
- [Spring Boot Reference — Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Boot Reference — Observability (Context Propagation)](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [Spring Framework Reference — Observability](https://docs.spring.io/spring-framework/reference/integration/observability.html)
- [Spring Framework API — ContextPropagatingTaskDecorator](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/task/support/ContextPropagatingTaskDecorator.html)
- [qos-ch/logback-scoped-mdc — README](https://github.com/qos-ch/logback-scoped-mdc)
- [InfoQ — Virtual Threads after JDK 24: What Changed for Production Java](https://www.infoq.com/articles/virtual-threads-after-jdk24/)
- [Spring Security PR #19468 — Introduce Scoped Value-based SecurityContextHolderStrategy](https://github.com/spring-projects/spring-security/pull/19468)
- [Spring Security Issue #19259 — ScopedValue-based implementation of SecurityContextHolderStrategy](https://github.com/spring-projects/spring-security/issues/19259)
- [Micrometer Context Propagation Issue #419 — Basic support for Structured Concurrency for existing applications](https://github.com/micrometer-metrics/context-propagation/issues/419)
- [ThreadLocal to ScopedValue: Request IDs and MDC in Java 25](https://gowthammuthuvel.hashnode.dev/replace-threadlocal-with-scopedvalue-java-25)
