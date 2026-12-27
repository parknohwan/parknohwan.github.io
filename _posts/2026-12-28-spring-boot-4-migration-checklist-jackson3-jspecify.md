---
layout: post
title: "Spring Boot 4 마이그레이션 체크리스트…Jackson 3 패키지 변경·JSpecify·Spring Security 7에서 먼저 막히는 곳"
date: 2026-12-28 08:30:00 +0900
categories: [개발 노트]
tags: [SpringBoot4, SpringFramework7, SpringSecurity7, Jackson3, JSpecify, Java25, 마이그레이션, API버저닝, RestTestClient, MockitoBean]
description: "Spring Boot 4.0은 Java 17+·Spring Framework 7·Jakarta EE 11(Servlet 6.1)·Jackson 3.0을 기준선으로 합니다. com.fasterxml.jackson→tools.jackson 패키지 변경, JsonMapperBuilderCustomizer 전환, JSpecify @Nullable, Spring Security 7의 authorizeRequests·AntPathRequestMatcher 제거, @MockBean 제거, API 버저닝까지 공식 문서를 기준으로 마이그레이션 순서를 정리했습니다."
image: /assets/images/2026-12-28/blog-dev-20261228.png
image_alt: "큼직한 소프트웨어 모듈 블록들이 작은 모듈로 재정리되고, 돋보기가 JSON 중괄호를 살펴보는 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2026-12-28/blog-dev-20261228.png' | relative_url }}" alt="큼직한 소프트웨어 모듈 블록들이 작은 모듈로 재정리되고, 돋보기가 JSON 중괄호를 살펴보는 일러스트">
  <figcaption>Spring Boot 4.0은 큰 모듈을 기술별 작은 모듈과 전용 스타터로 나누고, 기본 JSON 라이브러리를 Jackson 3로 바꿉니다. (AI 생성 일러스트)</figcaption>
</figure>

Spring Boot 4.0으로 올리면 컴파일이 가장 먼저 깨지는 곳은 **Jackson 패키지**(`com.fasterxml.jackson` → `tools.jackson`), **Spring Security 7의 설정 DSL**(`authorizeRequests`·`AntPathRequestMatcher` 제거), **테스트의 `@MockBean`**입니다. 기준선도 함께 올라갑니다. Java 17 이상(최신 LTS 권장), Spring Framework 7.x, Jakarta EE 11, Servlet 6.1(Tomcat 11·Jetty 12.1 이상), JPA 3.2·Hibernate ORM 7.1~7.2, Bean Validation 3.1·Hibernate Validator 9.x, Kotlin 2.2 이상, Jackson 3.0, JUnit 6이 Spring Boot 4.0의 기준입니다.

이 글은 Spring Boot 4.0 마이그레이션 가이드(2026년 12월 10일 개정판)와 Spring Framework 7.0·Spring Security 7.0 공식 문서, Spring 팀 블로그를 2026년 12월 28일 확인해 정리한 체크리스트입니다. 순서대로 막히는 지점과 해결 방법을 짚었습니다.

## Spring Boot 4.0 기준선 한눈에 보기

| 항목 | Spring Boot 4.0 기준 | 메모 |
| --- | --- | --- |
| Java | 17 이상 | 최신 LTS 사용 권장, GraalVM native-image는 25 이상 |
| Spring Framework | 7.x | Spring Boot 4.0은 Spring Framework 7.0 기반 |
| Jakarta EE | 11 | Servlet 6.1, WebSocket 2.2, JPA 3.2, Bean Validation 3.1 |
| 웹 컨테이너 | Tomcat 11.0, Jetty 12.1 | Undertow는 Servlet 6.1 미지원으로 지원 제거 |
| 영속성 | Hibernate ORM 7.1~7.2 | `hibernate-jpamodelgen` → `hibernate-processor` |
| JSON | Jackson 3.0 | Jackson 2는 deprecated, 당분간 공존 가능 |
| Kotlin | 2.2 이상 | Kotlin Serialization 모듈도 추가 |
| 테스트 | JUnit 6 | Spring TestContext의 JUnit 4 지원은 deprecated |
| 빌드 도구 | Gradle 8.14 이상 또는 Gradle 9 | Gradle 9 지원이 추가됨 |

Spring Framework 7.0은 JDK 17 기반을 유지하면서 JDK 25를 권장하고, Jakarta EE 11·Kotlin 2.2·GraalVM 25·JUnit 6·Netty 4.2를 새 기준으로 삼습니다. `javax.annotation`·`javax.inject` 패키지 애노테이션 지원도 제거됐으므로, 남아 있다면 `jakarta.annotation`·`jakarta.inject`로 먼저 옮겨 두어야 합니다.

## 첫 번째 관문: 모듈화와 스타터 이름이 바뀝니다

Spring Boot 4.0은 커다란 jar 몇 개를 쓰던 구조에서 **기술별로 작은 모듈**을 내놓는 구조로 바뀌었습니다. 규칙은 세 가지입니다. 모든 모듈은 `spring-boot-<technology>`(루트 패키지 `org.springframework.boot.<technology>`)이고, 모든 스타터는 `spring-boot-starter-<technology>`이며, 테스트 모듈은 `spring-boot-<technology>-test`·테스트 스타터는 `spring-boot-starter-<technology>-test`입니다. starter POM을 쓰지 않고 모듈을 직접 선언하는 프로젝트라면 의존성 수정이 필요할 수 있습니다. 기존에는 서드파티 의존성만 넣으면 됐던 Flyway·Liquibase도 이제는 `spring-boot-starter-flyway`, `spring-boot-starter-liquibase`를 써야 합니다.

| 기존 스타터·의존성 | Spring Boot 4.0 | 메모 |
| --- | --- | --- |
| `spring-boot-starter-web` | `spring-boot-starter-webmvc` | 기존 이름은 deprecated로 남음 |
| `spring-boot-starter-oauth2-client` | `spring-boot-starter-security-oauth2-client` | deprecated |
| `spring-boot-starter-oauth2-resource-server` | `spring-boot-starter-security-oauth2-resource-server` | deprecated |
| `spring-boot-starter-oauth2-authorization-server` | `spring-boot-starter-security-oauth2-authorization-server` | deprecated |
| `spring-boot-starter-aop` | `spring-boot-starter-aspectj` | 이름 변경, AspectJ 사용 여부 먼저 확인 |
| `spring-boot-starter-web-services` | `spring-boot-starter-webservices` | deprecated |
| Flyway / Liquibase | `spring-boot-starter-flyway` / `spring-boot-starter-liquibase` | 테스트용 스타터도 별도 |
| `spring-security-test`의 `@WithMockUser` | `spring-boot-starter-security-test` | 이 스타터가 없으면 `@WithMockUser`·`@WithUserDetails`가 제대로 동작하지 않음 |

업그레이드 직후 빨리 빌드를 통과시키고 싶다면 **클래식 스타터**를 임시 다리로 쓸 수 있습니다. `spring-boot-starter`는 `spring-boot-starter-classic`, `spring-boot-starter-test`는 `spring-boot-starter-test-classic`으로 바꾸면 이전 세대처럼 모든 모듈(전이 의존성 제외)이 클래스패스에 올라와 기존 자동 구성과 비슷한 환경이 됩니다. 임시 조치이므로 마이그레이션이 끝나면 기술별 스타터로 바꿔야 합니다. 테스트 스타터는 `spring-boot-starter-test`를 전이적으로 포함하므로 따로 선언할 필요가 없고, 테스트 대상 기술의 스타터 하나만 더하면 됩니다.

### Spring Boot 4.0에서 사라진 기능

- **Undertow 지원**: Servlet 6.1을 지원하지 않아 스타터와 내장 서버 지원이 제거됐습니다.
- **Pulsar Reactive**: Spring Pulsar의 리액터 지원 제거에 따라 관리와 자동 구성이 빠졌습니다.
- **임베디드 실행 스크립트**: `java -jar`로 실행 가능한 "fully executable" jar의 런치 스크립트 지원이 제거됐습니다.
- **Spring Session Hazelcast·MongoDB**: 직접 지원이 빠졌고 각 팀 주도로 넘어갔습니다.
- **Spock 통합**: Groovy 5 미지원으로 제거됐습니다.
- **클래식 uber-jar 로더**: 빌드 파일의 `loaderImplementation=CLASSIC` 설정을 제거해야 합니다.

그 밖에 Tomcat에 war로 배포한다면 `spring-boot-starter-tomcat`을 `spring-boot-starter-tomcat-runtime`으로 바꿔야 하고, `@EntityScan`은 `org.springframework.boot.persistence.autoconfigure.EntityScan`으로 import가 바뀌었습니다. `spring.dao.exceptiontranslation.enabled`는 `spring.persistence.exceptiontranslation.enabled`로 이름이 바뀌었고, Spring Session Data Redis 속성은 `spring.session.redis.*`에서 `spring.session.data.redis.*`로 옮겨졌습니다.

설정 속성 이름이 바뀐 부분은 **`spring-boot-properties-migrator`**를 런타임 스코프로 잠시 추가해 잡을 수 있습니다. 시작 시 진단 메시지를 출력하고 임시로 속성을 마이그레이션해 주는 모듈입니다. 마이그레이션이 끝나면 반드시 의존성에서 빼야 합니다.

## Jackson 3: 패키지·빈 타입·기본값이 한꺼번에 바뀝니다

가장 먼저 컴파일러가 알려 주는 변경은 패키지 이동입니다. Jackson 3는 그룹 ID와 패키지가 `com.fasterxml.jackson`에서 `tools.jackson`으로 바뀌었습니다. 예외는 `jackson-annotations`로, `@JsonProperty` 같은 애노테이션은 호환성을 위해 계속 `com.fasterxml.jackson.annotation` 패키지에 남아 있습니다.

두 번째는 매퍼 타입입니다. Jackson 2의 가변 `ObjectMapper`가 Jackson 3에서는 불변 `JsonMapper`(JSON 전용)로 바뀌었고, XML용 `XmlMapper`도 별도로 자동 구성됩니다. Spring Boot가 자동 구성한 매퍼를 교체하려면 이제 `ObjectMapper` 빈이 아니라 **`JsonMapper` 또는 `XmlMapper` 빈**을 정의해야 합니다. `ObjectMapper` 빈을 정의하는 방식은 더 이상 대체 수단이 되지 않습니다.

| Spring Boot 3 (Jackson 2) | Spring Boot 4 (Jackson 3) | 비고 |
| --- | --- | --- |
| `Jackson2ObjectMapperBuilderCustomizer` | `JsonMapperBuilderCustomizer` | 패키지 `org.springframework.boot.jackson.autoconfigure` |
| `@JsonComponent` | `@JacksonComponent` | JSON 전용이 아닌 Jackson 전반의 컴포넌트로 정리 |
| `@JsonMixin` | `@JacksonMixin` | 같은 이유 |
| `JsonObjectSerializer` | `ObjectValueSerializer` | 이름 변경 |
| `JsonValueDeserializer` | `ObjectValueDeserializer` | 이름 변경 |
| `spring.jackson.read.*` / `write.*` | `spring.jackson.json.read.*` / `write.*` | JSON 하위 네임스페이스로 이동 |
| `spring.jackson.parser.*` | `spring.jackson.json.read.*` | `JsonReadFeature`로 대응되는 항목 |
| `ObjectMapper` 빈으로 교체 | `JsonMapper` 빈으로 교체 | `XmlMapper`도 동일 |

Spring 팀 블로그가 보여 주는 설정 코드는 다음과 같습니다.

```java
import org.springframework.boot.jackson.autoconfigure.JsonMapperBuilderCustomizer;
import tools.jackson.databind.SerializationFeature;

@Bean
JsonMapperBuilderCustomizer jsonCustomizer() {
    return builder -> builder.enable(SerializationFeature.INDENT_OUTPUT);
}
```

기본값도 바뀌었습니다. 테스트가 깨지기 쉬운 항목은 두 가지입니다.

- **`MapperFeature.SORT_PROPERTIES_ALPHABETICALLY`가 `true`**가 되어 JSON 속성이 알파벳순으로 정렬됩니다. 직렬화 결과 문자열을 그대로 비교하는 테스트는 실패할 수 있습니다.
- **날짜 직렬화 기본값 변경**: `SerializationFeature.WRITE_DATES_AS_TIMESTAMPS`가 `DateTimeFeature.WRITE_DATES_AS_TIMESTAMPS`로 바뀌며 기본값이 `false`가 됐습니다. 날짜가 타임스탬프 숫자가 아니라 ISO-8601 문자열로 출력됩니다.

또 하나 중요한 변화는 모듈 등록입니다. Spring Boot 3에서는 "잘 알려진" 모듈만 자동 등록했지만, Spring Boot 4는 **클래스패스에 있는 모든 Jackson 모듈을 감지해 등록**합니다. 이 동작은 `spring.jackson.find-and-add-modules=false`로 끌 수 있습니다. 예전에 따로 등록했던 `parameter-names`나 `datatype-jsr310` 같은 모듈은 Jackson 3에 내장됐고, 그 밖의 모듈은 서비스 로더로 자동 발견됩니다.

단계적으로 옮기는 방법도 있습니다. 먼저 `spring.jackson.use-jackson2-defaults=true`를 켜면 자동 구성된 `JsonMapper`가 Spring Boot 3.x의 Jackson 2 기본값에 최대한 가깝게 동작합니다. 그래도 시간이 부족하다면 deprecated 모듈인 `spring-boot-jackson2`를 추가하고 `spring.jackson2.*` 속성을 쓰는 방법이 있지만, 향후 제거 예정인 임시 다리입니다. Jackson 2와 3는 한 클래스패스에서 공존할 수 있고, Jersey 4.0은 아직 Jackson 3를 지원하지 않아 Jersey로 JSON을 처리한다면 `spring-boot-jackson2`가 필요합니다.

## JSpecify: `@Nullable`과 `@NullMarked`로 옮깁니다

Spring Boot 4.0과 Spring Framework 7.0, Spring Data 4.0, Spring Security 7.0, Spring Batch 6.0, Spring Kafka 4.0, Spring Integration 7.0, Reactor 2025.0 등은 API 전반에 **JSpecify** 널 허용 애노테이션을 붙였습니다. Spring의 기존 `org.springframework.lang` 패키지 애노테이션(`@Nullable`, `@NonNull` 등)은 deprecated됐고, Actuator 엔드포인트 파라미터에서 `org.springframework.lang.Nullable`로 "선택 파라미터"를 표시하던 방식도 더 이상 통하지 않습니다.

```java
@NullMarked
package com.example.orders;

import org.jspecify.annotations.NullMarked;
```

애플리케이션 패키지에 `@NullMarked`를 선언하면 그 패키지 안에서는 기본이 non-null이 되고, null을 허용하는 곳에만 `org.jspecify.annotations.Nullable`을 붙입니다. Spring Framework 문서의 null-safety 마이그레이션 절차를 참고하면 됩니다.

Kotlin 프로젝트는 영향이 더 직접적입니다. Kotlin 2.2는 JSpecify 애노테이션을 Kotlin 널 허용 타입으로 자동 변환하므로, Spring API의 플랫폼 타입이 사라지고 널 안전성이 타입에 드러납니다. 컴파일 오류가 나면 이전에는 플랫폼 타입에 기대어 쓰던 코드를 점검해야 합니다. IntelliJ IDEA 2025.3부터는 JSpecify 애노테이션을 자동으로 우선 인식하고 빠른 수정을 제안합니다.

빌드 시점에 널 문제를 오류로 잡고 싶다면 NullAway를 JSpecify 모드로 설정할 수 있습니다. Spring 팀은 Java 25 툴체인 사용을 권장하며, Java 17 기반을 유지해야 한다면 Java 25 툴체인에 `--release 17`을 적용하는 방식을 안내합니다. NullAway JSpecify 모드는 최신 javac가 필요해 Java 25가 아니면 대부분의 JDK 21.0.8 이상 배포본(Oracle JDK 제외)에서 `-XDaddTypeAnnotationsToSymbol=true` 플래그를 지원합니다.

## Spring Security 7: 람다 DSL만 남고 요청 매처가 바뀝니다

Spring Security 6.5가 6.x 세대의 마지막 릴리스입니다. 공식 마이그레이션 문서는 6.5의 준비 단계를 먼저 적용해 7.0 방식을 미리 쓰도록 권장합니다. 7.0에서 바뀌는 핵심은 다음과 같습니다.

| Spring Security 6.x | Spring Security 7.0 | 대체 |
| --- | --- | --- |
| `.and()` 체이닝 | 제거 | 람다 DSL |
| `authorizeRequests(...)` | 제거 | `authorizeHttpRequests(...)` |
| `AntPathRequestMatcher`, `MvcRequestMatcher` | 제거 | `PathPatternRequestMatcher` |
| `new DaoAuthenticationProvider()`·`setUserDetailsService(...)` | 제거 | `new DaoAuthenticationProvider(userDetailsService)` 후 `setPasswordEncoder(...)` |
| `AuthorizationManager#check` | 제거 | `AuthorizationManager#authorize` |
| Access API (`AccessDecisionManager`·`AccessDecisionVoter`) | `spring-security-access` 모듈로 분리 | Authorization API |
| `SecurityJackson2Modules` | deprecated | `SecurityJacksonModules` + `PolymorphicTypeValidator` |
| OAuth2 password grant (`AuthorizationGrantType.PASSWORD`) | 제거 | — |
| `spring-authorization-server.version` 속성 | Spring Security에 통합 | `spring-security.version` |
| `PortResolver` | 제거 | — |

람다 DSL 설정은 다음과 같이 정리됩니다.

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/blog/**").permitAll()
            .anyRequest().authenticated())
        .formLogin(formLogin -> formLogin.loginPage("/login").permitAll());
    return http.build();
}
```

URL 매처는 `PathPatternRequestMatcher.withDefaults().matcher("/api/**")`처럼 만듭니다. Java DSL에서는 컨텍스트 루트를 뺀 절대 경로를 써야 하고, `/mvc` 같은 서블릿 경로 접두사가 있다면 `PathPatternRequestMatcher.withDefaults().basePath("/mvc")`로 별도로 지정합니다. 커스텀 `AuthorizationManager`가 `check(...)`를 구현하고 있었다면 `authorize(...)`로 옮겨야 컴파일됩니다.

Jackson 3 지원도 Spring Security에 들어왔습니다. Spring Boot 4에서는 `@WithMockUser`·`@WithUserDetails`를 쓰려면 `spring-boot-starter-security-test`가 있어야 합니다. Jackson 2 설정은 아래처럼 Jackson 3 방식으로 바꿉니다.

```java
ClassLoader loader = getClass().getClassLoader();
BasicPolymorphicTypeValidator.Builder typeValidatorBuilder = BasicPolymorphicTypeValidator.builder()
    .allowIfSubType(CustomGrantedAuthority.class);
JsonMapper mapper = JsonMapper.builder()
    .addModules(SecurityJacksonModules.getModules(loader, typeValidatorBuilder))
    .build();
```

Spring Security 7.0의 새 기능도 있습니다. 다중 인증(MFA)이 `@EnableMultiFactorAuthentication`과 `FactorGrantedAuthority`로 공식 지원됩니다. 인증 요인마다 `FACTOR_PASSWORD`, `FACTOR_X509` 같은 권한을 발급하고, `@PreAuthorize("hasAllAuthorities('FACTOR_PASSWORD', 'FACTOR_X509', 'ROLE_ADMIN')")`처럼 권한 규칙으로 다중 요인을 요구하는 방식입니다. Spring Authorization Server는 Spring Security 7.0에 합류했습니다. 로그인 페이지로 리다이렉트할 때 기본값도 상대 경로를 쓰도록 바뀌었고, 이전 동작이 필요하면 `LoginUrlAuthenticationEntryPoint#setFavorRelativeUris(false)`를 지정합니다.

## API 버저닝과 HTTP Service Client, RestTestClient

Spring Framework 7.0은 **API 버저닝을 프레임워크 기본 기능**으로 넣었고, Spring Boot 4.0은 `spring.mvc.apiversion.*`, `spring.webflux.apiversion.*` 속성으로 자동 구성을 제공합니다. 버저닝을 쓰지 않는다면 별도 설정 없이 기존처럼 동작합니다. 쓰려면 버전을 헤더·쿼리 파라미터·경로 세그먼트·미디어 타입 파라미터 중 어디서 읽을지 정해야 합니다.

```java
@Configuration
public class WebConfiguration implements WebMvcConfigurer {
    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useRequestHeader("API-Version");
    }
}
```

같은 설정을 속성으로 적으면 `spring.mvc.apiversion.use.header=API-Version`, `spring.mvc.apiversion.default=1.0`, `spring.mvc.apiversion.supported=1.0,1.1`처럼 됩니다. 컨트롤러에서는 `@GetMapping(path = "/orders", version = "1.0")`으로 버전을 매핑하고, `"1.1+"`처럼 기준선(baseline) 버전을 쓰면 1.1 이후 버전 요청을 모두 받을 수 있습니다. 버전을 경로 세그먼트에서 읽으려면 `/api/{version}`처럼 URI 변수로 선언해야 합니다.

동작도 알아 둘 만합니다. 기본 파서는 `SemanticApiVersionParser`로 버전을 major·minor·patch 정수로 해석하고, minor·patch가 없으면 0으로 채웁니다. 지원하지 않는 버전은 `InvalidApiVersionException`으로 400 응답이 되고, 버저닝이 켜진 상태에서 버전이 없는 요청은 기본적으로 `MissingApiVersionException`(400)이 됩니다. 기본 버전을 지정하면 버전이 없는 요청도 받습니다. 지원 버전은 기본적으로 컨트롤러 매핑에 선언된 값에서 자동 감지하고, `detect-supported`를 끄면 명시한 버전만 허용합니다.

`StandardApiVersionDeprecationHandler`를 설정하면 RFC 9745의 `Deprecation`, RFC 8594의 `Sunset`, `Link` 헤더로 폐기 예정 버전을 클라이언트에 알릴 수 있습니다. `RestClient`, `WebClient`, HTTP Service 클라이언트와 `MockMvc`, `WebTestClient`도 버전 지정을 지원합니다. Spring Boot 4.0은 `@HttpExchange` 인터페이스만으로 구현 클래스를 자동 생성하는 HTTP Service Client의 자동 구성과 속성도 추가했습니다.

테스트용으로는 Spring Framework 7.0과 Spring Boot 4.0에 **`RestTestClient`**가 새로 들어왔습니다. `@SpringBootTest`나 `@AutoConfigureMockMvc`를 쓰면 `MockMvc` 위에서 동작하는 `RestTestClient`를 주입받을 수 있고, 정의된 포트나 랜덤 포트의 `@SpringBootTest`에서는 실제 서버를 향하는 클라이언트로 쓸 수 있습니다. 기존 `TestRestTemplate`을 대체하는 용도로 안내되고 있습니다.

## 테스트 코드에서 컴파일이 깨지는 곳

| Spring Boot 3.5 | Spring Boot 4.0 | 메모 |
| --- | --- | --- |
| `@MockBean` / `@SpyBean` | `@MockitoBean` / `@MockitoSpyBean` | Boot의 Mockito 지원 제거 |
| `@SpringBootTest`의 MockMvc 자동 구성 | `@AutoConfigureMockMvc` 명시 | 이제 자동으로 제공되지 않음 |
| `@SpringBootTest`의 `WebClient`·`TestRestTemplate` | `@AutoConfigureTestRestTemplate`·`@AutoConfigureRestTestClient` | 빈도 자동 제공되지 않음 |
| `org.springframework.boot.test.web.client.TestRestTemplate` | `org.springframework.boot.resttestclient.TestRestTemplate` | `spring-boot-resttestclient` 의존성 필요 |
| `MockitoTestExecutionListener` | 제거 | Mockito의 `MockitoExtension` 사용 |
| `@PropertyMapping` (`org.springframework.boot.test.autoconfigure.properties`) | `org.springframework.boot.test.context` | `skip` 속성도 `PropertyMapping.Skip` |

`@MockitoBean`·`@MockitoSpyBean`은 `@Configuration` 클래스에 쓸 수 없습니다. 여러 테스트에서 같은 목을 공유하려면 테스트 클래스에 `@MockitoBean(types = {OrderService.class, UserService.class})`처럼 선언하거나 커스텀 메타 애노테이션으로 묶어야 합니다. `TestRestTemplate`은 import를 바꾸고 테스트 스코프에 `org.springframework.boot:spring-boot-resttestclient`, 런타임 스코프에 `org.springframework.boot:spring-boot-restclient`를 추가해야 합니다.

## 그 밖에 자주 걸리는 변경

- **설정 속성 정리**: `spring-boot-properties-migrator`를 잠시 추가해 바뀐 속성을 확인하고, 마이그레이션 후 제거합니다. 전체 변경 목록은 Spring Boot 4.0 Configuration Changelog에서 볼 수 있습니다.
- **`HttpHeaders`**: Spring Framework 7.0에서 `MultiValueMap` 상속이 제거됐습니다. 맵처럼 쓰던 코드는 `asMultiValueMap()` 같은 deprecated 대체 메서드 대신 `HttpHeaders` 전용 메서드로 바꾸는 편이 안전합니다.
- **`spring-jcl` 제거**: Apache Commons Logging 1.3.0으로 대체됐습니다. 로깅 API 호출은 대부분 그대로 동작합니다.
- **`RestTemplate` deprecated**: 7.0부터 참조 문서에서 deprecated로 표시되고, 7.1에서 공식 `@Deprecated`가 될 예정입니다. 새 코드는 `RestClient`를 씁니다.
- **SpEL 기본 제한**: Spring Framework 7.0.8부터 한 SpEL 표현식의 연산이 기본 10,000회를 넘으면 예외가 납니다. `spring.expression.maxOperations`나 `SpelParserConfiguration`으로 조정할 수 있습니다. 7.0.9부터 `SimpleEvaluationContext`는 기본적으로 표현식 컴파일을 지원하지 않고, 필요하면 `withCompilationSupported()`로 선택해야 합니다.
- **Spring Retry 의존성 관리 제거**: Retry 기능이 Spring Framework 코어(`org.springframework.core.retry`)로 옮겨졌습니다. Spring Retry를 계속 쓴다면 버전을 직접 지정해야 합니다.
- **Actuator·개발 도구 기본값**: liveness·readiness 프로브가 기본 활성화되고(`management.endpoint.health.probes.enabled=false`로 끔), DevTools LiveReload는 기본 비활성(`spring.devtools.livereload.enabled=true`로 켬)입니다. Logback 기본 문자셋은 UTF-8로 통일됐습니다.
- **Maven uber jar**: 선택적(optional) 의존성이 더 이상 uber jar에 포함되지 않습니다. 필요하면 `<includeOptional>true</includeOptional>`를 설정합니다.
- **Spring Batch**: 기본 `spring-boot-starter-batch`는 인메모리 모드로 동작하고, DB 메타데이터를 쓰려면 `spring-boot-starter-batch-jdbc`로 바꿔야 합니다.

## 실무 마이그레이션 순서

- **3.5.x 최신 패치로 먼저 올리기**: 4.0으로 가기 전에 Spring Boot 3.5의 최신 패치에서 deprecated 메서드와 속성을 모두 정리합니다. Spring Security는 6.5의 준비 단계(람다 DSL, `authorizeHttpRequests`, `PathPatternRequestMatcher`, `DaoAuthenticationProvider` 생성자)를 먼저 적용해 두면 7.0 전환이 훨씬 수월합니다.
- **속성 마이그레이터와 4.0 최신 패치 적용**: `spring-boot-properties-migrator`를 런타임에 추가하고 Spring Boot 4.0의 최신 패치로 올린 뒤, 시작 로그에서 이름이 바뀐 속성을 확인합니다.
- **클래식 스타터로 빌드부터 통과시키기**: 컴파일 오류가 한꺼번에 쏟아진다면 `spring-boot-starter-classic`·`spring-boot-starter-test-classic`으로 클래스패스를 확보한 뒤 import 오류를 정리하고, 기술별 스타터로 차례대로 교체합니다.
- **Jackson 3 전환**: 먼저 패키지를 `tools.jackson`으로 바꾸고, `JsonMapperBuilderCustomizer`와 `JsonMapper` 빈으로 정리합니다. 정렬·날짜 기본값 변경으로 깨지는 테스트를 고치고, 임시 조치가 필요할 때만 `spring.jackson.use-jackson2-defaults=true`나 `spring-boot-jackson2`를 씁니다.
- **JSpecify 정리**: `org.springframework.lang.Nullable`을 `org.jspecify.annotations.Nullable`로 바꾸고, 패키지 단위로 `@NullMarked`를 적용할지 정합니다. Kotlin 모듈은 컴파일 오류를 확인합니다.
- **Spring Security 7 전환**: 람다 DSL, `PathPatternRequestMatcher`, `DaoAuthenticationProvider` 생성자, `SecurityJacksonModules`로 바꾸고 `spring-boot-starter-security-test`를 추가합니다.
- **테스트 수정**: `@MockBean`을 `@MockitoBean`으로, `@SpringBootTest`에 `@AutoConfigureMockMvc`·`@AutoConfigureTestRestTemplate`·`@AutoConfigureRestTestClient`를 명시하고, `TestRestTemplate`의 패키지와 의존성을 고칩니다.
- **운영 점검**: 프로브 기본 활성화, LiveReload 기본 비활성화, Logback UTF-8, optional 의존성의 uber jar 포함 여부, 제거된 기능(Undertow·Pulsar Reactive·Spring Session Hazelcast/MongoDB·Spock)의 대체 여부를 확인합니다.

## 자주 묻는 질문(FAQ)

**Q. Spring Boot 3.5에서 미리 준비할 수 있는 것은 무엇인가요?**
Spring Security 6.5가 7.0 방식을 미리 쓰는 준비 단계를 제공합니다. 람다 DSL과 `authorizeHttpRequests`, `PathPatternRequestMatcher`, `DaoAuthenticationProvider(userDetailsService)` 생성자를 6.5에서 먼저 적용하고, deprecated 메서드를 정리해 두면 7.0 전환이 단순해집니다.

**Q. `spring-boot-starter-web`을 그대로 써도 되나요?**
기존 스타터는 당분간 남아 있지만 deprecated로 분류됩니다. 새 이름인 `spring-boot-starter-webmvc`로 바꾸는 것이 권장됩니다.

**Q. Jackson 2를 계속 쓰고 싶으면 어떻게 하나요?**
Spring Boot 4.0은 Jackson 2와 3의 공존을 지원합니다. 임시로 `spring-boot-jackson2` 모듈과 `spring.jackson2.*` 속성을 쓸 수 있지만 해당 모듈은 deprecated이고 향후 제거될 예정입니다. 기본값만 잠시 맞추려면 `spring.jackson.use-jackson2-defaults=true`를 씁니다.

**Q. API 버저닝을 설정하지 않았는데 동작이 바뀌나요?**
버저닝은 리졸버를 설정해 켠 경우에만 동작합니다. 설정하지 않으면 기존 요청 매핑과 같습니다.

**Q. `@MockBean`을 그대로 두면 되나요?**
제거됐습니다. `@MockitoBean`·`@MockitoSpyBean`으로 바꿔야 하며, `@Configuration` 클래스에는 쓸 수 없습니다. 공유 목은 테스트 클래스의 `@MockitoBean(types = {...})`나 메타 애노테이션으로 선언합니다.

**Q. Java 17이어도 Spring Boot 4.0을 쓸 수 있나요?**
네, 최소 요구 버전은 Java 17입니다. 다만 최신 LTS 사용이 권장되고, GraalVM native-image는 25 이상, Kotlin은 2.2 이상이 필요합니다. NullAway JSpecify 모드를 쓸 계획이라면 Java 25 툴체인을 권장합니다.

**Q. `spring-boot-starter-test`와 기술별 테스트 스타터는 어떻게 다른가요?**
기술별 테스트 스타터(`spring-boot-starter-<technology>-test`)가 `spring-boot-starter-test`를 전이적으로 포함합니다. 예를 들어 `@WithMockUser`를 쓰려면 `spring-boot-starter-security-test`를 추가하면 되고, `spring-boot-starter-test`를 따로 선언할 필요는 없습니다.

이전에 다룬 Spring Boot 4·Java 25 실전 주제는 [Spring AI 2.0 Tool Calling + Structured Output 실무 패턴]({{ '/posts/spring-ai-2-tool-calling-structured-output/' | relative_url }}), [Java 25 Scoped Values 실전 패턴]({{ '/posts/java-25-scoped-values-virtual-threads-mdc/' | relative_url }}), [Spring Boot 4 + Java 25 StructuredTaskScope 실전 패턴]({{ '/posts/spring-boot-4-java-25-structured-task-scope/' | relative_url }}) 글에서 이어서 볼 수 있습니다.

## 참고 자료 및 출처

- [Spring Boot 4.0 Migration Guide — spring-projects/spring-boot Wiki (2026-12-10 개정)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Boot 4.0 Release Notes — spring-projects/spring-boot Wiki (2026-09-16 개정)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Spring Boot 4.0 Configuration Changelog — spring-projects/spring-boot Wiki](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Configuration-Changelog)
- [Spring Framework 7.0 Release Notes — spring-projects/spring-framework Wiki (2026-11-23 개정)](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
- [Spring Security — Migrating to 7.0](https://docs.spring.io/spring-security/reference/migration/index.html)
- [Spring Security — Servlet Migrations: Authorization Changes](https://docs.spring.io/spring-security/reference/migration/servlet/authorization.html)
- [Spring Security 6.5 — Configuration Migrations (Lambda DSL)](https://docs.spring.io/spring-security/reference/6.5/migration-7/configuration.html)
- [Spring Security 6.5 — Web Migrations (PathPatternRequestMatcher)](https://docs.spring.io/spring-security/reference/6.5/migration-7/web.html)
- [Spring Security 7.0 — What's New](https://docs.spring.io/spring-security/reference/7.0/whats-new.html)
- [Spring Blog — Introducing Jackson 3 support in Spring (2025-10-07)](https://spring.io/blog/2025/10/07/introducing-jackson-3-support-in-spring/)
- [Spring Blog — Null-safe applications with Spring Boot 4 (2025-11-12)](https://spring.io/blog/2025/11/12/null-safe-applications-with-spring-boot-4)
- [Spring Blog — Modularizing Spring Boot (2025-10-28)](https://spring.io/blog/2025/10/28/modularizing-spring-boot/)
- [Spring Blog — Multi-Factor Authentication in Spring Security 7 (2025-10-21)](https://spring.io/blog/2025/10/21/multi-factor-authentication-in-spring-security-7/)
- [Spring Blog — API Versioning in Spring (2025-09-16)](https://spring.io/blog/2025/09/16/api-versioning-in-spring/)
- [Spring Blog — Spring Boot 4.0.0 available now (2025-11-20)](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now)
- [Spring Framework Reference — API Versioning](https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html)
- [Spring Framework Reference — API Version (MVC Config)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/api-version.html)
- [Spring Framework Reference — Null Safety](https://docs.spring.io/spring-framework/reference/core/null-safety.html)
- [Spring Framework Reference — RestTestClient](https://docs.spring.io/spring-framework/reference/testing/resttestclient.html)
- [Spring Boot Reference — JSON (Jackson 2 호환 포함)](https://docs.spring.io/spring-boot/reference/features/json.html)
- [JSpecify — User Guide](https://jspecify.dev/docs/user-guide/)

*위 외부 링크는 2026년 12월 28일 모두 HTTP 200 응답을 확인했습니다. 이 글의 설정 이름과 버전 기준은 2026년 12월 28일 확인한 공식 문서 기준이며, Spring Boot 4.0의 최신 패치와 프로젝트 의존성에 따라 세부 내용은 달라질 수 있습니다.*
