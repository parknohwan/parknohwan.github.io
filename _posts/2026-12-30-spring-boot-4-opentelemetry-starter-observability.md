---
layout: post
title: "Spring Boot 4 OpenTelemetry 스타터 실전 계측…트레이스 10% 기본 샘플링과 OTLP 설정의 함정"
date: 2026-12-30 08:30:00 +0900
categories: [개발 노트]
tags: [SpringBoot4, OpenTelemetry, OTLP, Micrometer, Observability, Tracing, Metrics, Logging, Java25, SpringBoot42]
description: "Spring Boot 4.0의 spring-boot-starter-opentelemetry 하나면 Micrometer OTLP 레지스트리와 OpenTelemetry 트레이스 브리지를 함께 붙일 수 있습니다. 트레이스는 기본 10%만 샘플링되고 메트릭은 1분 주기로 내보내며, 로그는 엔드포인트만으로는 전송되지 않습니다. 4.2.1(2026년 12월 17일) 기준 설정과 막히는 지점을 공식 문서로 정리했습니다."
image: /assets/images/2026-12-30/blog-dev-20261230.png
image_alt: "세 갈래의 신호 흐름이 하나의 파이프로 모여 모니터링 대시보드로 들어가는 푸른색 기술 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2026-12-30/blog-dev-20261230.png' | relative_url }}" alt="세 갈래의 신호 흐름이 하나의 파이프로 모여 모니터링 대시보드로 들어가는 푸른색 기술 일러스트">
  <figcaption>Spring Boot 4는 Micrometer로 관측 신호를 만들고 OTLP로 내보냅니다. 메트릭·트레이스·로그의 경로가 서로 달라 설정을 따로 확인해야 합니다. (AI 생성 일러스트)</figcaption>
</figure>

Spring Boot 4.0에 새로 들어온 `spring-boot-starter-opentelemetry` 하나를 추가하면 Micrometer OTLP 레지스트리와 OpenTelemetry 트레이스 브리지가 함께 붙습니다. 4.2.1 기준 POM을 보면 `io.micrometer:micrometer-registry-otlp` 1.18.1, `io.micrometer:micrometer-tracing-bridge-otel` 1.8.1, `io.opentelemetry:opentelemetry-exporter-otlp` 1.68.0을 런타임 의존성으로 끌어옵니다.

설정을 시작하기 전에 기억해야 할 숫자가 세 가지 있습니다. 트레이스는 기본 **10%**만 샘플링되고(`management.tracing.sampling.probability` 기본값 0.1), 메트릭은 기본 **1분** 주기로 `localhost:4318/v1/metrics`에 전송되며(`management.otlp.metrics.export.step` 기본값 1m), 로그는 엔드포인트를 지정만 해서는 전송되지 않습니다. Spring Boot가 SDK는 준비하지만 Logback·Log4j2 appender는 포함하지 않기 때문입니다.

이 글은 2026년 12월 30일 확인한 Spring Boot 4.2.1 기준 공식 문서(Observability·Tracing·Metrics·Loggers·Common Application Properties), Spring 팀 블로그, Maven Central의 4.2.1 POM과 릴리스 노트를 정리한 정보 조사형 글입니다. 실제 서비스에 적용해 수치를 측정한 기록이 아니라 문서와 공개된 설정값을 바탕으로 한 정리이며, 코드는 공식 문서 예제를 바탕으로 한 설정 예시입니다.

## 4.2.1 기준선: 스타터가 끌어오는 것

| 항목 | 버전·날짜 | 확인 근거 |
| --- | --- | --- |
| Spring Boot 4.0.0 | 2025년 11월 20일 | Spring 팀 릴리스 안내 |
| Spring Boot 4.2.0 GA | 2026년 11월 19일 | Spring 블로그 |
| Spring Boot 4.2.1 | 2026년 12월 17일 | Spring 블로그, GitHub 릴리스 |
| `spring-boot-starter-opentelemetry` | 4.2.1 (Maven Central 최신) | Maven Central 메타데이터(2026년 12월 17일 갱신) |
| Micrometer `micrometer-registry-otlp` | 1.18.1 | 4.2.1 스타터 POM |
| Micrometer Tracing `micrometer-tracing-bridge-otel` | 1.8.1 | 4.2.1 스타터 POM |
| OpenTelemetry `opentelemetry-exporter-otlp` | 1.68.0 | 4.2.1 스타터 POM |
| OpenTelemetry Logback appender | 2.34.0-alpha (2026년 11월 19일 배포) | Maven Central 메타데이터 |

스타터 POM이 선언하는 의존성은 네 개의 컴파일 의존성(`spring-boot-starter`, `spring-boot-starter-micrometer-metrics`, `spring-boot-micrometer-tracing-opentelemetry`, `spring-boot-opentelemetry`)과 위 세 개의 런타임 의존성입니다. 여기에는 액추에이터의 웹 엔드포인트(헬스 체크, `/actuator/metrics` 등)나 Logback appender가 포함되지 않으므로, 필요하면 따로 추가해야 합니다.

4.2.1 릴리스에는 OpenTelemetry 관련 버그 수정 하나도 들어 있습니다. OTLP 내보내기 타임아웃을 0으로 설정했을 때 `long` 오버플로로 `ArithmeticException`이 나던 문제(#52895)가 4.2.1에서 고쳐졌습니다. 4.2.0 이하를 쓰고 있다면 4.2.1 이상으로 올리는 편이 안전합니다.

## 세 가지 OpenTelemetry 경로, 무엇을 고르나

Spring Boot 앱에 OpenTelemetry를 붙이는 방법은 크게 셋입니다. 이름이 비슷한 스타터가 두 개라 먼저 골라야 합니다.

| 방식 | 의존성·실행 | 설정 접두사 | 특징 |
| --- | --- | --- | --- |
| OpenTelemetry Java Agent | `-javaagent:opentelemetry-javaagent.jar` | `otel.*`, 환경 변수 | 코드 변경 없이 바이트코드 계측. 라이브러리 버전과의 호환 문제, GraalVM native-image·AOT 캐시 사용 시 추가 작업, 다른 에이전트와 충돌 가능성 |
| OpenTelemetry 커뮤니티 스타터 | `io.opentelemetry.instrumentation:opentelemetry-spring-boot-starter` | `otel.*` | OpenTelemetry 프로젝트가 관리. 스타터 자체는 안정 표시지만 일부 의존성이 alpha 버전 |
| Spring 팀 스타터 | `org.springframework.boot:spring-boot-starter-opentelemetry` | `management.*` | Boot 4.0 신규. Micrometer Observation API로 계측하고 OTLP로 전송. Spring 팀이 권장하는 기본 경로 |

Spring 팀 블로그는 세 방식을 비교하며 Java Agent의 장단점(버전 불일치 디버깅이 어렵고 native-image·AOT에서 추가 작업 필요)을 짚은 뒤, Spring 스타터를 "우리가 가장 좋아하는 방식"으로 소개합니다. CNCF 블로그(2026년 12월 17일)는 두 스타터가 계측 경로와 속성 이름이 모두 달라, 속성을 섞어 쓰면 대시보드가 비어 있는 채로 몇 시간을 허비하기 쉽다고 경고합니다. Spring 스타터를 고르면 `otel.*`가 아니라 `management.*`를 씁니다.

## 의존성 하나, 설정은 4.0·4.1과 4.2가 다릅니다

### pom.xml에는 의존성 한 줄만

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

Spring Boot BOM이 버전을 관리하므로 버전은 적지 않습니다. 기존 웹·메시징 스타터는 그대로 두고 위 의존성만 추가합니다.

### Boot 4.0·4.1: 신호별 엔드포인트를 각각 지정

```properties
# 트레이스
management.opentelemetry.tracing.export.otlp.endpoint=http://otel-collector:4318/v1/traces
# 메트릭 (접두사가 다릅니다)
management.otlp.metrics.export.url=http://otel-collector:4318/v1/metrics
# 로그 (엔드포인트만으로는 appender 없이는 전송되지 않음)
management.opentelemetry.logging.export.otlp.endpoint=http://otel-collector:4318/v1/logs
```

### Boot 4.2+: 공통 OTLP 설정으로 한 번에

4.2에서 `management.opentelemetry.otlp.*` 공통 설정이 추가됐습니다. HTTP 전송이면 경로(`/v1/traces`, `/v1/logs`, `/v1/metrics`)를 자동으로 붙여 줍니다.

```properties
spring.application.name=order-service
management.opentelemetry.otlp.endpoint=http://otel-collector:4318
management.opentelemetry.otlp.compression=gzip
management.opentelemetry.otlp.headers.Authorization=Bearer ${OTLP_TOKEN}
# 신호별 속성이 있으면 그 값이 공통 설정보다 우선합니다
management.opentelemetry.resource-attributes.service.name=order-service
```

우선순위 규칙은 이렇습니다. 신호별 속성(예: `management.opentelemetry.tracing.export.otlp.endpoint`)이 공통 설정보다 우선하고, 공통 설정을 쓸 때는 HTTP 경로가 자동으로 붙습니다. 헤더는 공통 헤더와 신호별 헤더가 합쳐지며 같은 키는 신호별 값이 이깁니다. 이는 OpenTelemetry SDK의 `OTEL_EXPORTER_OTLP_*` 환경 변수 동작을 그대로 따릅니다.

리소스 속성은 `management.opentelemetry.resource-attributes.*`로 지정합니다. 자동 구성된 속성은 `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_SERVICE_NAME` 환경 변수와 합쳐지고 설정 속성이 우선합니다. 직접 `Resource` 빈을 정의하면 자동 구성이 물러난다는 점도 기억해야 합니다. 다만 Micrometer의 `OtlpMeterRegistry`는 `Resource` 빈을 쓰지 않으므로, 메트릭에는 `OTEL_RESOURCE_ATTRIBUTES`·`OTEL_SERVICE_NAME`·설정 속성이 각각 반영된다는 공식 문서의 설명이 붙습니다.

### OpenTelemetry 환경 변수는 일부만 매핑됩니다

Spring Boot는 OpenTelemetry SDK 환경 변수의 일부를 시작 시 Boot 속성으로 매핑합니다. 대표적인 것만 보면 다음과 같습니다.

| 환경 변수 | Spring Boot 속성 |
| --- | --- |
| `OTEL_SDK_DISABLED` | `management.opentelemetry.enabled`(반대 값) |
| `OTEL_SERVICE_NAME` | 리소스의 `service.name` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | 신호별 엔드포인트(경로 자동 부착) |
| `OTEL_TRACES_SAMPLER_ARG` | `management.tracing.sampling.probability` |
| `OTEL_TRACES_SAMPLER` | `management.opentelemetry.tracing.sampler` |
| `OTEL_METRIC_EXPORT_INTERVAL` | `management.otlp.metrics.export.step` |
| `OTEL_METRICS_EXPORTER` / `OTEL_TRACES_EXPORTER` / `OTEL_LOGS_EXPORTER` | 각 OTLP 내보내기 사용 여부(값이 `otlp`일 때만 켜짐) |

매핑은 `management.opentelemetry.map-environment-variables=false`로 끌 수 있습니다. 목록에 없는 환경 변수는 효력이 없고, OpenTelemetry SDK의 모든 환경 변수를 그대로 쓰려면 직접 `OpenTelemetry` 빈을 등록해야 합니다. 이 경우 Spring Boot의 OpenTelemetry 자동 구성이 꺼져 내장 관측 기능이 깨질 수 있다고 문서는 경고합니다. `management.opentelemetry.enabled=false`로 두면 OpenTelemetry SDK를 쓰는 트레이스와 로그는 no-op이 되고 전파자는 계속 동작합니다. 다만 메트릭은 OpenTelemetry SDK가 아니라 Micrometer `OtlpMeterRegistry`를 쓰므로 이 설정과 별개로 계속 켜져 있을 수 있다고 공식 문서는 덧붙입니다.

## 트레이스: 기본은 10%만 보냅니다

Spring Boot의 기본 샘플링 확률은 **0.1(10%)**입니다. 운영 트래픽을 모두 보내면 백엔드가 받아내지 못할 수 있어서입니다. 로컬에서 트레이스가 매번 보이는지 확인하려면 1.0으로 올립니다.

```properties
management.tracing.sampling.probability=1.0
```

샘플러 자체는 `management.opentelemetry.tracing.sampler`로 고릅니다. 기본값은 `parent-based-trace-id-ratio`입니다. 지원하는 샘플러 여섯 가지는 아래와 같습니다.

| 샘플러 | 동작 |
| --- | --- |
| `always-on` | 모든 트레이스를 샘플링 |
| `always-off` | 모든 트레이스를 버림 |
| `trace-id-ratio` | `management.tracing.sampling.probability` 비율로 샘플링 |
| `parent-based-always-on` | 부모 스팬이 샘플링됐으면 그대로, 부모가 없으면 모두 샘플링 |
| `parent-based-always-off` | 부모 스팬이 샘플링됐으면 그대로, 부모가 없으면 모두 버림 |
| `parent-based-trace-id-ratio` | 부모 스팬이 샘플링됐으면 그대로, 부모가 없으면 지정 비율로 샘플링(기본) |

4.2.1 기준 트레이스 전송은 기본 HTTP(`management.opentelemetry.tracing.export.otlp.transport=http`)이고, 배치 전송 간격은 `management.opentelemetry.tracing.export.schedule-delay` 기본 5초입니다. gRPC로 보내려면 transport를 `grpc`로 바꾸고 gRPC 엔드포인트를 지정합니다. 스팬 크기는 `management.opentelemetry.tracing.limits.*`(예: `max-attributes`, `max-attribute-value-length`, `max-events`, `max-links`)로 제한하고, 더 세밀한 제어가 필요하면 `SpanLimits` 빈을 등록합니다. 내보내기 클라이언트를 더 손보려면 `OtlpHttpSpanExporterBuilderCustomizer`나 `OtlpGrpcSpanExporterBuilderCustomizer` 빈을 등록하는 방법이 문서에 나와 있습니다.

### 다른 서비스와 다른 스레드로 컨텍스트가 이어지게

트레이스가 끊기는 가장 흔한 원인은 직접 만든 HTTP 클라이언트입니다. Spring Boot가 자동 구성한 `RestClient.Builder`, `RestTemplateBuilder`, `WebClient.Builder`를 주입해 클라이언트를 만들면 W3C 트레이스 컨텍스트 헤더가 자동으로 전파됩니다. `new RestClient(...)`처럼 직접 생성하면 이 인프라가 빠져 컨텍스트가 전파되지 않습니다.

`@Async`나 별도 `Executor`에서도 같은 문제가 생깁니다. Spring Boot는 자동 구성한 `AsyncTaskExecutor`에 `ContextPropagatingTaskDecorator`가 있으면 설치해 주는데, `spring.task.execution.propagate-context` 속성을 켜거나(자동 구성 실행기를 쓸 때) 다음 빈을 등록합니다(실행기를 직접 구성할 때).

```java
@Configuration(proxyBeanMethods = false)
class ContextPropagationConfiguration {

    @Bean
    ContextPropagatingTaskDecorator contextPropagatingTaskDecorator() {
        return new ContextPropagatingTaskDecorator();
    }
}
```

Reactor를 쓴다면 `spring.reactor.context-propagation=auto`로 ThreadLocal 기반 컨텍스트가 리액터 연산자 사이에서도 이어지게 할 수 있습니다. 트레이스 ID를 응답 헤더에 넣어 두면 장애 문의를 받았을 때 해당 요청의 로그와 스팬을 한 번에 찾을 수 있습니다.

```java
@Component
class TraceIdFilter extends OncePerRequestFilter {

    private final Tracer tracer;

    TraceIdFilter(Tracer tracer) {
        this.tracer = tracer;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        TraceContext context = this.tracer.currentTraceContext().context();
        if (context != null) {
            response.setHeader("X-Trace-Id", context.traceId());
        }
        chain.doFilter(request, response);
    }
}
```

Micrometer Tracing이 클래스패스에 있으면 로그 패턴에도 트레이스·스팬 ID(기본 `[traceId-spanId]`)가 자동으로 붙습니다. 4.2에서는 `management.tracing.mdc.trace-id-key`와 `management.tracing.mdc.span-id-key`로 MDC 키 이름을 바꿀 수 있고, 기본 상관 ID 형식도 이를 따라갑니다. `logging.pattern.correlation`을 직접 지정하면 그 값이 우선합니다.

## 메트릭: Micrometer OTLP 레지스트리가 보냅니다

Spring Boot의 메트릭은 OpenTelemetry의 `SdkMeterProvider`가 아니라 Micrometer의 `OtlpMeterRegistry`가 내보냅니다. Spring Boot는 `SdkMeterProvider` 빈 자체를 만들지 않습니다. 공식 문서는 "OpenTelemetry 메트릭 API를 직접 쓸 거라면 내보내지지 않는다"고 분명히 적어 두었습니다. 마찬가지로 Micrometer 메트릭은 OpenTelemetry `MetricReader`에 붙은 테스트에는 잡히지 않습니다(CNCF 블로그). 메트릭 테스트는 Micrometer의 테스트 도구로 검증해야 합니다.

`OtlpMeterRegistry`의 기본값은 Micrometer OTLP 문서와 Boot 공통 속성 표에서 확인할 수 있습니다.

| 속성 | 기본값 | 설명 |
| --- | --- | --- |
| `management.otlp.metrics.export.url` | `localhost:4318/v1/metrics` | 수신 주소. 4.2에서는 공통 OTLP 엔드포인트로 대체 가능 |
| `management.otlp.metrics.export.step` | `1m` | 내보내기 주기 |
| `management.otlp.metrics.export.aggregation-temporality` | `cumulative` | 누적(cumulative) 또는 구간(delta) |
| `management.otlp.metrics.export.compression-mode` | `none` | `gzip` 또는 `none` |
| `management.otlp.metrics.export.batch-size` | `10000` | 요청 한 번에 보내는 측정값 수 |
| `management.otlp.metrics.export.enabled` | `true` | OTLP 메트릭 내보내기 사용 여부 |

히스토그램은 기본적으로 Histogram 데이터 포인트로 내보내지고, `management.metrics.distribution.percentiles-histogram.<meter>=true`나 `slo.<meter>`로 버킷을 조정합니다. `publishPercentiles`만 설정하면 레거시 Summary 데이터 포인트로 바뀝니다. 예시(exemplar)로 메트릭과 트레이스를 연결하려면 `ExemplarContextProvider` 빈이 필요한데, Micrometer Tracing이 있으면 자동 구성됩니다. 기본값은 `management.tracing.exemplars.include=sampled-traces`로, 샘플링된 트레이스만 예시로 붙습니다.

### 4.2의 의미 규약 전환: 대시보드 이름이 바뀝니다

4.2에서 가장 큰 메트릭 변화는 OpenTelemetry의 안정 의미 규약(semantic conventions)을 선택할 수 있게 된 것입니다. 기본값은 지금까지의 Micrometer 규약(`micrometer`)이고, `management.observations.conventions=open-telemetry`로 바꾸면 OpenTelemetry 규약을 씁니다. 이때 `management.observations.http.server.requests.name`처럼 미터 이름을 바꾸는 속성은 효력이 없어집니다(공식 문서).

이름이 어떻게 바뀌는지는 4.2.0-RC1을 실측한 외부 블로그(Ankur, 2026년 10월 22일)가 정리해 두었습니다. 일반 HTTP 서버 요청 기준으로 미터 이름은 `http.server.requests`에서 `http.server.request.duration`으로, 태그는 `method`→`http.request.method`, `status`→`http.response.status_code`, `uri`→`http.route`로 바뀝니다. `exception` 태그는 사라지고 `error.type`, `url.scheme`이 새로 붙습니다. 스팬 이름도 `http get /hello/{name}`에서 `GET /hello/{name}`으로 바뀝니다. 이 값은 RC1 실측 기준이므로 4.2.0 GA 이후 세부 이름은 백엔드와 라이브러리 버전에 따라 다시 확인하는 편이 좋습니다.

참고로 RC1에서는 문서에 적힌 `open-telemetry`(하이픈 표기)를 넣으면 `ServerRequestObservationConvention` 빈을 찾지 못해 애플리케이션이 기동하지 않는 버그가 있었습니다. 이 문제는 2026년 11월 4일 머지된 PR #52619에서 대시 표기를 허용하도록 고쳐졌고, 11월 19일 4.2.0 GA에 들어갔습니다. 4.2.0 RC를 쓰는 환경이 아니라면 하이픈 표기 그대로 동작합니다.

## 로그: OTLP 로그는 스위치만 켜면 안 됩니다

`management.opentelemetry.logging.export.otlp.endpoint`(또는 4.2 공통 엔드포인트)를 지정하면 `SdkLoggerProvider`와 OTLP 로그 내보내기가 자동 구성됩니다. 배치 간격 `management.opentelemetry.logging.export.schedule-delay` 기본값은 1초이고, `management.opentelemetry.logging.limits.max-attributes` 등으로 로그 레코드 크기를 제한할 수 있습니다.

하지만 Logback이나 Log4j2에 appender를 달지 않으면 로그는 한 건도 전송되지 않습니다. appender는 Spring Boot가 아니라 OpenTelemetry Java instrumentation 프로젝트의 산출물이고, 현재까지는 `-alpha` 버전만 있습니다(2026년 12월 30일 확인 기준 최신 `2.34.0-alpha`).

```xml
<!-- pom.xml: Logback appender 추가 (버전은 예시) -->
<dependency>
  <groupId>io.opentelemetry.instrumentation</groupId>
  <artifactId>opentelemetry-logback-appender-1.0</artifactId>
  <version>2.34.0-alpha</version>
</dependency>
```

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
  <include resource="org/springframework/boot/logging/logback/base.xml"/>

  <appender name="OTEL" class="io.opentelemetry.instrumentation.logback.appender.v1_0.OpenTelemetryAppender"/>

  <root level="INFO">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="OTEL"/>
  </root>
</configuration>
```

appender가 Spring Boot가 만든 `OpenTelemetry` 인스턴스를 쓰도록 시작 시 연결해 주는 작업도 필요합니다.

```java
@Component
class OpenTelemetryAppenderInitializer implements InitializingBean {

    private final OpenTelemetry openTelemetry;

    OpenTelemetryAppenderInitializer(OpenTelemetry openTelemetry) {
        this.openTelemetry = openTelemetry;
    }

    @Override
    public void afterPropertiesSet() {
        OpenTelemetryAppender.install(this.openTelemetry);
    }
}
```

이 연결을 빠뜨리면 appender는 붙어 있어도 로그가 나가지 않습니다. 로그에 트레이스 ID를 함께 실어 보내고 싶다면 앞서 본 MDC 상관 ID 설정이 그대로 적용됩니다.

## 커스텀 계측은 Observation API로 통일합니다

HTTP 요청, JDBC, 컨트롤러 같은 구간은 Spring Boot가 이미 Observation을 만들어 줍니다. 비즈니스 구간만 따로 보고 싶다면 `ObservationRegistry`를 주입해 Observation을 만들면 됩니다. Observation 하나가 메트릭(타이머)과 스팬을 동시에 만들어 냅니다.

```java
@Component
public class SettlementRecorder {

    private final ObservationRegistry registry;

    public SettlementRecorder(ObservationRegistry registry) {
        this.registry = registry;
    }

    public void settle(String channel, String requestId) {
        Observation.createNotStarted("settlement.process", registry)
                .lowCardinalityKeyValue("channel", channel)        // 메트릭 태그 + 스팬 속성
                .highCardinalityKeyValue("requestId", requestId) // 스팬 속성에만 추가
                .observe(() -> {
                    // 정산 처리 로직
                });
    }
}
```

`lowCardinalityKeyValue`는 메트릭과 트레이스 양쪽에 붙고, `highCardinalityKeyValue`는 트레이스에만 붙습니다. 사용자 ID나 요청 ID처럼 값이 끝없이 늘어나는 항목을 메트릭 태그로 넣으면 시계열이 폭발하므로, 공식 문서 예제처럼 값의 종류가 제한된 항목만 낮은 카디널리티 태그로 두고 요청 ID는 스팬 속성에만 남겨야 합니다. CNCF 블로그는 "이 계측이 무엇을 세는가"를 문장으로 먼저 적어 보라고 권합니다. 예를 들어 추천 개수를 세는 카운터를 `requests`라고 이름 붙이면, 실패율을 계산할 때 분모가 요청 수인지 추천 개수인지 헷갈리게 됩니다.

애노테이션(`@Observed`, `@Timed`, `@Counted`, `@MeterTag`, `@NewSpan`)을 쓰려면 `management.observations.annotations.enabled=true`와 `org.aspectj:aspectjweaver`(`spring-boot-starter-aspectj`에 포함)가 필요합니다. 다만 이미 자동 계측되는 컨트롤러나 Spring Data 리포지토리에 `@Observed`를 덧붙이면 관측이 두 번 생기므로, 자동 계측을 끄거나 애노테이션을 빼야 합니다. 모든 관측 항목에 공통 태그를 붙이려면 `management.observations.key-values.region=ap-northeast-2`처럼 지정하고, 특정 접두사 관측을 끄려면 `management.observations.enable.<prefix>=false` 또는 `ObservationPredicate` 빈을 씁니다.

## 로컬에서 확인하는 구성

Spring 팀 블로그의 예제 프로젝트(`mhalbritter/spring-boot-and-opentelemetry`)는 hello, greeting, user 세 서비스와 `grafana/otel-lgtm` 컨테이너 하나로 로그·메트릭·트레이스를 한 화면에서 확인합니다. `spring-boot-docker-compose` 모듈이 `compose.yaml`을 자동으로 감지해 컨테이너를 띄우고, 개발 환경에서는 내보내기 주소도 자동으로 연결해 줍니다. 운영에 배포할 때는 앞서 본 `management.*` 속성을 직접 지정해야 합니다.

```yaml
# 로컬 확인용 compose.yaml 예시
services:
  lgtm:
    image: grafana/otel-lgtm
    ports:
      - "4318:4318"
      - "3000:3000"
```

애플리케이션을 띄운 뒤 `curl -i http://localhost:8080/api/1`로 요청하면 응답 헤더의 `X-Trace-Id`로 트레이스를 찾을 수 있고, 로그 화면에서는 같은 trace ID로 세 서비스의 로그를 모아 볼 수 있습니다. 4.2.1 기준으로 로컬 확인 시에는 샘플링 1.0, 메트릭 주기는 짧게(예: `management.otlp.metrics.export.step=10s`) 두는 것이 눈으로 확인하기 좋습니다. 운영에서는 트래픽과 백엔드 용량을 보고 샘플링 비율을 정하세요.

## 자주 막히는 곳 체크리스트

1. **`otel.*` 속성을 Spring 스타터에 넣었습니다.** Spring 스타터는 `management.*`를 읽습니다. `otel.exporter.*`는 커뮤니티 스타터나 Java Agent의 속성입니다. 두 스타터를 섞어 쓰지 마세요.
2. **트레이스 엔드포인트만 설정했습니다.** 메트릭은 기본값 `localhost:4318/v1/metrics`로 계속 갑니다. `management.otlp.metrics.export.url`을 설정하거나 4.2에서는 공통 `management.opentelemetry.otlp.endpoint`를 쓰세요.
3. **로그 엔드포인트만 설정했습니다.** Logback·Log4j2 appender와 `OpenTelemetryAppender.install(openTelemetry)` 호출이 없으면 로그는 전송되지 않습니다.
4. **트레이스가 가끔씩만 보입니다.** 기본 샘플링이 10%입니다. 로컬에서는 `management.tracing.sampling.probability=1.0`.
5. **컨트롤러에 `@Observed`를 붙였습니다.** 자동 계측과 중복 관측이 생깁니다.
6. **요청 ID·사용자 ID를 `lowCardinalityKeyValue`로 넣었습니다.** 메트릭 시계열이 폭발합니다. 스팬 속성만 쓰세요.
7. **`new RestClient(...)`로 클라이언트를 만들었습니다.** 트레이스 컨텍스트가 다음 서비스로 전파되지 않습니다. 자동 구성된 빌더를 주입하세요.
8. **`@Async`나 별도 실행기에서 traceId가 사라졌습니다.** `ContextPropagatingTaskDecorator` 빈 또는 `spring.task.execution.propagate-context`를 확인하세요.
9. **OpenTelemetry `MeterProvider`로 직접 메트릭을 기록했습니다.** Spring Boot는 `SdkMeterProvider`로 내보내지 않습니다. Micrometer로 기록하세요.
10. **4.2.1 이전 버전에서 타임아웃을 0으로 설정했습니다.** `long` 오버플로 `ArithmeticException`(#52895)이 있었습니다. 4.2.1 이상으로 올리세요.
11. **4.2에서 규약을 바꿨는데 대시보드가 비었습니다.** `management.observations.conventions=open-telemetry`를 켜면 미터 이름과 태그가 바뀝니다. 쿼리와 알림을 함께 수정하세요.

## 자주 묻는 질문(FAQ)

**Q. Java Agent와 `spring-boot-starter-opentelemetry` 중 무엇을 써야 하나요?**
Spring 팀은 Boot 4 애플리케이션에 Spring 스타터를 권장합니다. Java Agent는 코드 변경 없이 라이브러리까지 계측하는 장점이 있지만, 라이브러리 버전과의 호환, native-image·AOT 캐시 사용 시 추가 작업, 다른 에이전트와의 충돌을 따져야 합니다. 둘 다 OTLP로 내보내므로 백엔드는 그대로 쓸 수 있습니다.

**Q. `spring-boot-starter-opentelemetry`와 `opentelemetry-spring-boot-starter`의 차이는 무엇인가요?**
앞이 Spring Boot 팀 스타터(`org.springframework.boot`), 뒤가 OpenTelemetry 커뮤니티 스타터(`io.opentelemetry.instrumentation`)입니다. 전자는 Micrometer Observation API와 `management.*` 속성을 쓰고, 후자는 OpenTelemetry 계측을 직접 붙이며 `otel.*` 속성을 씁니다. 둘의 속성을 섞으면 설정이 먹지 않습니다.

**Q. 액추에이터도 함께 넣어야 하나요?**
헬스 체크·`/actuator/metrics` 같은 엔드포인트가 필요하면 `spring-boot-starter-actuator`를 따로 추가해야 합니다. OTLP 스타터 POM에는 액추에이터 스타터가 포함되지 않습니다. OTLP로 내보내는 것만 목적이라면 스타터 하나로 충분합니다.

**Q. Spring Boot 4.1에서도 같은 설정을 쓰나요?**
스타터 자체는 4.0부터 있습니다. 다만 공통 OTLP 설정(`management.opentelemetry.otlp.*`)과 의미 규약 전환(`management.observations.conventions`), MDC 키 변경은 4.2에서 들어온 기능입니다. 4.0·4.1에서는 트레이스·메트릭·로그 엔드포인트를 신호별 속성으로 각각 지정하세요.

**Q. 4.2.1은 꼭 올려야 하나요?**
4.2.1은 2026년 12월 17일 배포됐고, OTLP 타임아웃 0 설정 시 `ArithmeticException`이 나던 버그(#52895)를 비롯한 수정과 보안 패치(CVE 4건)를 포함합니다. 4.2.0을 쓰고 있다면 올리는 편이 좋습니다.

**Q. 로그에 traceId가 안 보이거나 트레이스가 일부만 이어집니다.**
Micrometer Tracing이 클래스패스에 있는지, 다른 스레드로 넘길 때 `ContextPropagatingTaskDecorator`를 등록했는지, HTTP 클라이언트를 자동 구성 빌더로 만들었는지부터 확인하세요. 샘플링에서 떨어진 요청은 백엔드에 트레이스가 남지 않습니다.

**Q. 예전에 쓰던 `micrometer-tracing-bridge-otel`, `micrometer-registry-otlp`, `opentelemetry-exporter-otlp` 의존성은 어떻게 하나요?**
CNCF 블로그가 정리한 것처럼 이 세 의존성을 `spring-boot-starter-opentelemetry` 하나로 합칠 수 있습니다. 다른 코드가 직접 필요로 하는 의존성은 남기고, 의존성 그래프를 다시 확인하고, 예전 Java Agent가 아직 붙어 있지 않은지도 점검하세요.

## 핵심 정리

- Spring Boot 4.0의 `spring-boot-starter-opentelemetry` 하나로 Micrometer OTLP 레지스트리와 OpenTelemetry 트레이스 브리지를 함께 쓸 수 있습니다. 4.2.1 기준 Micrometer 1.18.1, Micrometer Tracing 1.8.1, OpenTelemetry 1.68.0이 딸려 옵니다.
- 트레이스는 기본 10%만 샘플링되고, 메트릭은 1분 주기로 `localhost:4318/v1/metrics`로, 로그는 appender를 달아야 전송됩니다.
- 4.2에서는 `management.opentelemetry.otlp.endpoint` 공통 설정으로 세 신호의 주소를 한 번에 잡을 수 있고, `management.observations.conventions=open-telemetry`로 OpenTelemetry 의미 규약을 선택할 수 있습니다.
- 메트릭은 `OtlpMeterRegistry`가 보내며 OpenTelemetry `SdkMeterProvider`는 쓰지 않습니다. 직접 만든 `MeterProvider` 메트릭은 내보내지지 않습니다.
- `@Observed` 등 애노테이션은 `management.observations.annotations.enabled=true`와 AspectJ가 필요하고, 이미 자동 계측되는 구간에 붙이면 관측이 중복됩니다.
- 4.2.1(2026년 12월 17일)은 OTLP 타임아웃 0 설정 시 오버플로 예외를 고친 버전입니다.

이전에 다룬 Spring Boot 4·Java 25 실전 주제는 [Spring Boot 4 마이그레이션 체크리스트]({{ '/posts/spring-boot-4-migration-checklist-jackson3-jspecify/' | relative_url }}), [Java 25 Scoped Values와 가상 스레드 MDC]({{ '/posts/java-25-scoped-values-virtual-threads-mdc/' | relative_url }}), [Spring Boot 4 + Java 25 StructuredTaskScope]({{ '/posts/spring-boot-4-java-25-structured-task-scope/' | relative_url }}) 글에서 이어서 볼 수 있습니다.

## 참고 자료 및 출처

- [Spring Blog — OpenTelemetry with Spring Boot (Moritz Halbritter, 2025.11.18)](https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot/)
- [Spring Boot Reference — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [Spring Boot Reference — Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)
- [Spring Boot Reference — Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Boot Reference — Loggers (OpenTelemetry)](https://docs.spring.io/spring-boot/reference/actuator/loggers.html)
- [Spring Boot — Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html)
- [Spring Boot 4.0 Release Notes — OpenTelemetry starter](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Spring Boot 4.2 Release Notes — Observability Improvements](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- [Spring Blog — Spring Boot 4.2.0 available now (2026.11.19)](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)
- [Spring Blog — Spring Boot 4.2.1 available now (2026.12.17)](https://spring.io/blog/2026/12/17/spring-boot-4-2-1-available-now/)
- [GitHub — Spring Boot v4.2.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1)
- [Maven Central — spring-boot-starter-opentelemetry 4.2.1 POM](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-opentelemetry/4.2.1/spring-boot-starter-opentelemetry-4.2.1.pom)
- [Maven Central — spring-boot-starter-opentelemetry maven-metadata.xml](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-opentelemetry/maven-metadata.xml)
- [Maven Central — opentelemetry-logback-appender-1.0 maven-metadata.xml](https://repo1.maven.org/maven2/io/opentelemetry/instrumentation/opentelemetry-logback-appender-1.0/maven-metadata.xml)
- [CNCF Blog — Instrumenting Spring Boot 4 with the OpenTelemetry starter and Micrometer (2026.12.17)](https://www.cncf.io/blog/2026/12/17/instrumenting-spring-boot-4-with-the-opentelemetry-starter-and-micrometer/)
- [Micrometer Reference — Micrometer OTLP](https://docs.micrometer.io/micrometer/reference/implementations/otlp.html)
- [Micrometer Reference — Observation](https://docs.micrometer.io/micrometer/reference/1.18/observation)
- [GitHub — spring-projects/spring-boot PR #52619 (의미 규약 표기 수정, 2026.11.04 머지)](https://github.com/spring-projects/spring-boot/pull/52619)
- [Ankur — Spring Boot 4.2 OpenTelemetry: Conventions, OTLP and MDC (4.2.0-RC1 실측, 2026.10.22)](https://ankurm.com/spring-boot-4-2-opentelemetry-semantic-conventions-shared-otlp-mdc/)
- [Dan Vega — OpenTelemetry with Spring Boot 4: The New Starter (2025.12.23)](https://www.danvega.dev/blog/opentelemetry-spring-boot)
- [GitHub — mhalbritter/spring-boot-and-opentelemetry (Spring 팀 예제 프로젝트)](https://github.com/mhalbritter/spring-boot-and-opentelemetry)
- [Grafana — otel-lgtm Docker 이미지 문서](https://grafana.com/docs/opentelemetry/docker-lgtm/)
- [W3C — Trace Context 명세 저장소](https://github.com/w3c/trace-context)
- [OpenTelemetry — Java Agent Getting Started](https://opentelemetry.io/docs/zero-code/java/agent/getting-started/)
- [OpenTelemetry — Spring Boot Starter (커뮤니티 스타터)](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/)
- [OpenTelemetry Java Instrumentation — Logback appender 1.0](https://github.com/open-telemetry/opentelemetry-java-instrumentation/tree/main/instrumentation/logback/logback-appender-1.0/library)
- [Spring Framework Reference — Observability](https://docs.spring.io/spring-framework/reference/7.1/integration/observability.html)

*위 외부 링크는 2026년 12월 30일 모두 HTTP 200 응답을 확인했습니다. 속성 이름과 기본값은 Spring Boot 4.2.1 공식 문서·POM 기준이며, 4.0·4.1에서는 일부 속성이 없거나 이름이 다를 수 있습니다.*
