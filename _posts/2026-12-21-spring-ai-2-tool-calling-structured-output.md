---
layout: post
title: "Spring AI 2.0 Tool Calling + Structured Output 실무 패턴…Spring Boot 4·Java 25에서 record로 받는 에이전트 응답"
date: 2026-12-21 08:30:00 +0900
categories: [개발 노트]
tags: [SpringAI, SpringBoot4, Java25, ToolCalling, StructuredOutput, ChatClient, Gemini, 백엔드, 에이전트]
description: "Spring AI 2.0에서는 도구 호출 루프가 ChatClient의 ToolCallingAdvisor로 옮겨가고, 최종 응답은 .entity(record)와 validateSchema()·useProviderStructuredOutput() 두 스위치로 받는 것이 기본값입니다. @Tool·ToolContext 예제, 호출 한도 설정, 자주 겪는 함정과 체크리스트를 정리했습니다."
image: /assets/images/2026-12-21/blog-dev-20261221.png
image_alt: "채팅 말풍선, 도구 상자, 구조화된 문서 카드가 화살표로 연결된 AI 에이전트 워크플로 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2026-12-21/blog-dev-20261221.png' | relative_url }}" alt="채팅 말풍선, 도구 상자, 구조화된 문서 카드가 화살표로 연결된 AI 에이전트 워크플로 일러스트">
  <figcaption>도구 호출은 애플리케이션이 소유하고, 모델은 이름과 인자만 보냅니다. (AI 생성 일러스트)</figcaption>
</figure>

Spring AI 2.0에서 에이전트를 만들 때 가장 먼저 바뀌는 생각은 "도구 호출 루프는 내가 돌린다"가 아니라 "ChatClient가 자동 등록한 ToolCallingAdvisor가 루프를 돌리고, 나는 도구와 최종 응답 타입만 정의한다"입니다. 최종 응답은 `.entity(SomeRecord.class)`로 받고, 실무에서는 `.entity(SomeRecord.class, spec -> spec.useProviderStructuredOutput().validateSchema())`처럼 요청 측 스키마 제약과 응답 측 검증 재시도를 함께 켜는 조합이 기본값에 가깝습니다. Spring Boot 4(Spring Framework 7)와 Java 25 조합에서는 record와 JSpecify `@Nullable`을 그대로 쓸 수 있어 도구 입출력 타입을 깔끔하게 유지할 수 있습니다.

이 글은 사내 회원 조회 서비스에 Spring AI 2.0.3을 붙이는 상황을 가정해, `@Tool`과 `ToolContext`, 구조화 출력 스위치 두 개, 호출 한도 설정, 자주 막히는 지점을 코드와 함께 정리합니다.

## Spring AI 2.0에서 달라진 점: 루프의 주인이 ChatModel에서 ChatClient로

Spring AI 1.x에서는 각 ChatModel 구현이 내부에 도구 실행 루프를 갖고 있었습니다. 2.0에서는 그 루프가 ChatClient의 advisor 체인 위로 올라와 `ToolCallingAdvisor`라는 일급 컴포넌트가 됐고, 실제 실행은 `ToolCallingManager`가 맡습니다. ChatClient가 자동으로 등록해 주므로 평소에는 의식할 필요가 없지만, `ChatModel`을 직접 호출하는 경로는 달라졌습니다.

| 구분 | Spring AI 1.x | Spring AI 2.0 |
| --- | --- | --- |
| 도구 실행 루프 | 각 ChatModel 내부에 구현 | ChatClient의 ToolCallingAdvisor + ToolCallingManager |
| ChatModel 직접 호출 | 응답의 도구 호출을 자동 실행 | 도구 정의만 보내고 실행은 하지 않음(직접 루프를 돌려야 함) |
| Function 빈 이름 해석 | SpringBeanToolCallbackResolver로 이름 기반 해석 | 제거됨. 명시적 ToolCallback 빈으로 등록 |
| advisor 합성 | 도구 호출 중간에 다른 advisor가 끼기 어려움 | advisor 순서로 메모리·관측·재시도와 합성 |

실무에서 이 차이가 드러나는 대표적인 경우가 두 가지입니다. 하나는 테스트에서 `ChatModel`을 주입받아 직접 호출했을 때 도구가 실행되지 않아 당황하는 것이고, 다른 하나는 기존 `Function` 빈을 `toolNames(...)`로 이름만 넘기던 코드가 2.0에서 동작하지 않는 것입니다. ChatClient를 쓰고, 도구는 `@Tool` 인스턴스나 `ToolCallback` 빈으로 넘기면 두 문제 모두 사라집니다.

## 실무 예제: 읽기 전용 @Tool과 ToolContext로 회원 조회 감싸기

가장 안전한 시작은 기존 Service를 수정하지 않고 조회 메서드만 `@Tool`로 감싸는 것입니다. 도구 설명에는 "무엇을 하는지"보다 "언제 이 도구를 호출해야 하는지"를 적는 것이 중요합니다.

```java
package com.example.demo.ai;

import org.springframework.ai.chat.model.ToolContext;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class MemberTools {

    private final MemberService memberService;

    public MemberTools(MemberService memberService) {
        this.memberService = memberService;
    }

    @Tool(description = "회원 ID로 이름, 등급, 휴면 여부를 조회한다. 회원에 관한 사실은 추측하지 말고 이 도구로 확인한다.")
    public MemberSummary findMember(
            @ToolParam(description = "회원 ID. 예: user123") String memberId,
            @ToolParam(description = "조회 사유(감사 로그용)", required = false) String reason,
            ToolContext toolContext) {

        String tenantId = (String) toolContext.getContext().get("tenantId");
        Member member = memberService.findById(tenantId, memberId);
        return new MemberSummary(member.getName(), member.getGrade(), member.isDormant());
    }
}

record MemberSummary(String name, String grade, boolean dormant) {}
```

몇 가지가 눈에 띕니다. 첫째, `ToolContext` 파라미터는 JSON 스키마에 포함되지 않고 모델에도 전달되지 않습니다. 테넌트 ID나 요청자 ID처럼 모델이 알아서는 안 되는 값을 서버 코드에서 넣어 줄 수 있습니다. 둘째, 모든 파라미터는 기본이 필수이고, `@ToolParam(required = false)`나 JSpecify `@Nullable`을 붙여야 선택 파라미터가 됩니다. 필수로 표시했는데 모델이 값을 알 수 없으면 그럴듯한 값을 지어내므로, 필수 여부를 정확히 적는 것이 환각을 줄이는 가장 값싼 방법입니다. 셋째, 도구는 record를 그대로 반환해도 됩니다. 기본 결과 변환기가 Jackson으로 직렬화해 모델에 넘깁니다. 다만 `Optional`, `Mono`, `Flux`, `CompletableFuture` 같은 타입은 도구 파라미터나 반환 타입으로 지원되지 않으니, 값이 없을 때는 `@Nullable`을 쓰거나 예외를 던져야 합니다.

ChatClient는 Spring Boot 스타터가 자동 구성해 주는 `ChatClient.Builder`로 만듭니다. 위험한 도구는 `defaultTools()`에 넣지 말고 요청마다 `.tools()`로 명시하는 편이 안전합니다.

```java
@Configuration
class AiConfig {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder
                .defaultSystem("너는 사내 회원 조회 도우미다. 확인이 필요한 사실은 제공된 도구로 먼저 확인한다.")
                .build();
    }
}
```

## Structured Output: .entity(record)와 두 개의 안전 스위치

도구 호출로 근거를 모았다면 마지막 응답은 텍스트가 아니라 타입으로 받아야 후속 코드가 분기하기 쉽습니다. 이때 쓰는 것이 `.entity(...)`입니다. Spring AI가 record를 JSON 스키마로 바꿔 프롬프트에 넣고, 모델 응답을 다시 record로 역직렬화합니다.

```java
public record MemberAnswer(
        String summary,
        String grade,
        boolean dormant,
        List<String> checkedBy) {}

MemberAnswer answer = chatClient.prompt()
        .user("user123 회원의 등급과 휴면 여부를 알려줘")
        .tools(memberTools)
        .toolContext(Map.of("tenantId", tenantId))
        .call()
        .entity(MemberAnswer.class, spec -> spec
                .useProviderStructuredOutput()
                .validateSchema());
```

기본 `.entity(MemberAnswer.class)`만으로는 모델이 JSON 대신 설명문을 섞거나 필드를 빠뜨렸을 때 파싱 예외로 바로 실패합니다. 이를 보완하는 스위치가 `EntityParamSpec`에 두 개 있습니다.

| 스위치 | 역할 | 동작 방식 | 주의할 점 |
| --- | --- | --- | --- |
| `validateSchema()` | 응답 측 검증과 자동 재시도 | 스키마 위반 시 오류 메시지를 프롬프트에 붙여 최대 3회까지 재호출 | 스트리밍에서는 사용 불가 |
| `useProviderStructuredOutput()` | 요청 측 스키마 강제 | 스키마를 프로바이더 API 필드로 보내 런타임이 위반 응답 자체를 막음 | 네이티브 지원 모델에서만 동작. 미지원 모델은 조용히 기본 방식으로 대체 |
| 두 스위치 조합 | API 제약 + 잔여 오류 재시도 | 상호 보완적이라 함께 켤 수 있음 | 호출 한도와 토큰 비용을 함께 고려 |

`useProviderStructuredOutput()`은 OpenAI(GPT-4o 이상), Anthropic(Claude 3.5 Sonnet 이상), Google GenAI(Gemini 1.5 Pro 이상), Mistral, 일부 Ollama 모델에서 지원됩니다. 다만 프로바이더마다 받아들이는 JSON 스키마 범위가 달라 `$ref`, 깊게 중첩된 배열, `oneOf`·`anyOf`, 정규식 패턴, 재귀 타입에서 제약이 생길 수 있습니다. OpenAI는 최상위 배열 스키마를 받지 않으므로 `List<MemberAnswer>`를 네이티브 구조화 출력으로 요청하면 오류가 납니다. 이때는 `record MemberAnswerList(List<MemberAnswer> answers) {}`처럼 컨테이너 record로 감싸면 됩니다. `.entity(new ParameterizedTypeReference<List<MemberAnswer>>() {})`는 기본(프롬프트 기반) 방식에서는 그대로 잘 동작합니다.

토큰 사용량이나 원본 `ChatResponse`도 함께 필요하면 `.responseEntity(MemberAnswer.class)`를 쓰면 됩니다. `validateSchema()` 재시도가 일어난 경우 사용량은 여러 시도의 합계로 집계됩니다.

정리하면 선택 기준은 이렇습니다. 모든 프로바이더에서 동일하게 동작하는 기본형이 필요하면 `.entity(Type.class)`, 모델이 JSON을 어길 때 자동으로 고쳐 받고 싶으면 `validateSchema()`, 응답 형식을 API 수준에서 강제하고 싶으면 `useProviderStructuredOutput()`, 둘 다 필요하면 조합하면 됩니다. `.entity(...)`는 `.call()` 전용이고 `.stream()`에서는 쓸 수 없다는 점도 기억해야 합니다. 화면에 스트리밍이 꼭 필요하면 텍스트로 받아 보여 주고, 최종 요약만 별도 호출로 `.entity()`에 받는 식으로 나누는 편이 단순합니다.

## Spring Boot 4 · Java 25 환경 설정

의존성은 Spring AI BOM 2.0.3과 Gemini 스타터를 쓰는 구성이 무료 티어로 시작하기 좋습니다. Spring Boot 4.0은 Spring Framework 7.0 위에서 Java 25를 1급으로 지원하면서 Java 17 호환도 유지하므로, 프로젝트를 Java 25로 올려 두어도 문제가 없습니다.

```groovy
dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:2.0.3"
    }
}

dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai'
}
```

설정 파일에는 도구 호출의 안전장치를 함께 넣습니다. 도구가 예외를 던졌을 때 호출자에게 그대로 던지지 않고 모델에게 오류 메시지로 돌려주면 모델이 다른 방법을 시도하거나 사용자에게 정중히 안내할 수 있습니다. 무한 루프를 막기 위해 도구별 호출 수와 전체 호출 수에도 상한을 둡니다.

```yaml
spring:
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}
        chat:
          model: gemini-3.5-flash-lite
          temperature: 0.2
    tools:
      throw-exception-on-error: false
      limits:
        max-calls-per-tool-default: 5
        max-total-tool-calls: 10
```

Spring AI 2.0에서는 `chat.options` 세그먼트가 제거되어 `spring.ai.google.genai.chat.model`처럼 바로 모델과 temperature를 지정합니다. 1.x에서 쓰던 `.options` 키는 2.0에서 deprecated 별칭으로만 남아 있어 새 설정에는 쓰지 않는 편이 좋습니다.

`throw-exception-on-error: false`는 기본값이지만, 런타임 예외의 메시지가 모델에게 그대로 전달된다는 점을 잊으면 안 됩니다. DB 접속 문자열이나 내부 식별자가 예외 메시지에 섞여 외부 API로 나가지 않도록, 도구 메서드 안에서 예외를 잡아 안전한 문구로 바꿔 반환하거나 별도 예외 타입을 쓰는 편이 좋습니다. 체크 예외와 `Error`는 설정과 무관하게 다시 던져집니다.

관측이 필요하면 `logging.level.org.springframework.ai.model.tool: DEBUG`를 개발 환경에서만 켜서 어떤 도구가 어떤 인자로 호출됐는지 확인합니다. 운영에서는 프롬프트와 도구 응답에 개인정보가 남지 않도록 로그 레벨을 내리고, Micrometer 관측은 도구 호출 단위로 자동 기록되는 지표를 활용합니다.

## 자주 겪는 함정과 체크리스트

- **도구 설명에 "언제"를 적었는가**: 설명이 없으면 모델은 메서드 이름만 보고 판단합니다. "회원 조회"보다 "회원 ID로 이름·등급·휴면 여부를 조회한다. 회원 관련 사실은 추측하지 말고 이 도구로 확인한다"가 호출률과 정확도를 동시에 올립니다.
- **필수/선택 파라미터를 정확히 표시했는가**: 기본은 전부 필수입니다. 모델이 알 수 없는 값은 optional로 두거나 서버의 `ToolContext`에서 채우세요.
- **ToolContext를 빠뜨리지 않았는가**: `ToolContext` 파라미터를 선언한 도구는 요청에 `toolContext`가 비어 있으면 예외가 납니다. `.toolContext(Map.of("tenantId", tenantId))`처럼 서버 코드에서 채워 넣고, 테넌트 ID는 프롬프트가 아니라 인증 정보에서 가져옵니다.
- **defaultTools에 위험한 도구를 넣지 않았는가**: 같은 `ChatClient.Builder`에서 만든 모든 요청에 기본 도구가 공유됩니다. 조회 도구만 기본으로 두고, 상태를 바꾸는 도구는 호출마다 명시하세요.
- **변경 도구의 승인 단계가 있는가**: 도구 호출 승인(`requiresConfirmation`)은 Spring AI 2.1.0에서 추가된 기능입니다. 2.0.3에서는 쓰기 도구를 모델에 바로 노출하지 말고, 승인 대기열에 초안만 쌓거나 조회 전용 도구로 범위를 좁히는 설계가 현실적입니다.
- **호출 한도를 걸었는가**: `spring.ai.tools.limits.max-calls-per-tool-default`와 `max-total-tool-calls`로 한 턴의 도구 호출 수를 제한해 비용과 지연을 통제합니다.
- **도구 결과 타입이 직렬화 가능한가**: `Optional`, `Flux`, `Mono`, `CompletableFuture`, 함수형 타입은 도구 입출력으로 쓸 수 없습니다. `void`를 반환하면 기본 변환기가 "Done" 문자열을 돌려줍니다.
- **returnDirect를 오해하지 않았는가**: 도구 결과를 모델의 추가 추론 없이 바로 최종 답으로 받고 싶을 때만 `returnDirect = true`를 씁니다. 한 번에 여러 도구를 호출한 경우 모두 `returnDirect = true`여야 적용됩니다.
- **스트리밍과 구조화 출력을 섞지 않았는가**: `.entity()`는 `.call()` 전용입니다. `.stream()`으로 텍스트를 보여 주고 마지막 요약만 `.entity()`로 받으세요.
- **구조화 출력 스키마를 단순하게 유지했는가**: 중첩이 깊거나 유니온 타입이 많으면 프로바이더 네이티브 제약에 걸립니다. 작은 record 여러 개로 나누는 편이 안정적입니다.

## 자주 묻는 질문

**Q. `.entity()` 호출이 갑자기 파싱 예외를 던집니다.**
A. 모델이 JSON 앞뒤에 설명문을 붙이거나 필수 필드를 빠뜨린 경우입니다. `validateSchema()`를 켜서 오류를 프롬프트에 붙여 재시도하게 하거나, 네이티브 지원 모델이면 `useProviderStructuredOutput()`을 함께 켜세요. 그래도 불안정하면 스키마를 단순한 record로 나누고 `.responseEntity()`로 원문과 사용량을 확인합니다.

**Q. ChatModel에 tools를 넘겼는데 도구가 실행되지 않습니다.**
A. Spring AI 2.0부터 ChatModel은 도구 정의만 전달하고 호출은 실행하지 않습니다. ChatClient를 쓰면 자동 등록된 ToolCallingAdvisor가 ToolCallingManager로 실행합니다. 직접 루프를 돌려야 하는 특별한 요구가 아니라면 ChatClient 경로를 권장합니다.

**Q. 툴이 반환한 record를 모델이 또 요약합니다. 원문 그대로 받고 싶습니다.**
A. 도구에 `returnDirect = true`를 붙이면 결과가 모델을 거치지 않고 호출자에게 반환됩니다. 다만 여러 도구가 동시에 호출될 때는 모두 `returnDirect = true`여야 적용되므로, 최종 응답 하나만 도구로 결정할 때 쓰는 것이 안전합니다.

**Q. 도구 호출 결과를 구조화 출력으로도 받을 수 있나요?**
A. 도구 호출의 인자는 이미 스키마에 맞는 구조화 데이터이고, 도구의 반환값도 Jackson으로 직렬화돼 모델에 전달됩니다. `StructuredOutputConverter`는 도구 호출에는 쓰이지 않습니다. 최종 답을 record로 받고 싶을 때만 `.entity()`를 사용하세요.

**Q. 무료 Gemini 티어에서도 네이티브 구조화 출력을 켤 수 있나요?**
A. Gemini 1.5 Pro 이상 모델은 지원 목록에 들어 있습니다. 다만 모델과 요금제에 따라 지원 범위가 달라질 수 있으므로 실제 사용하는 모델에서 한 번 테스트하고, 문제가 있으면 `validateSchema()`만으로도 충분히 운영할 수 있습니다.

---

Spring AI 2.0에서 에이전트 코드의 뼈대는 세 가지로 줄어듭니다. `@Tool`로 감싼 읽기 전용 도구, 서버가 채우는 `ToolContext`, 그리고 `.entity(record, spec -> spec.useProviderStructuredOutput().validateSchema())`로 닫는 마무리입니다. 기존 서비스에서 조회 API 하나만 골라 이 틀로 옮겨 보고, 호출 한도와 예외 처리 문구를 함께 정해 두면 사내 업무에 붙일 수 있는 최소한의 안전장치가 갖춰집니다.

## 📰 참고 문서

- [Spring AI Reference — Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [Spring AI Reference — Defining Tools](https://docs.spring.io/spring-ai/reference/tools/defining.html)
- [Spring AI Reference — The Tool Calling Loop](https://docs.spring.io/spring-ai/reference/tools/loop.html)
- [Spring AI Reference — Tool Specification Reference](https://docs.spring.io/spring-ai/reference/tools/reference.html)
- [Spring AI Reference — Structured Output](https://docs.spring.io/spring-ai/reference/api/structured-output.html)
- [Spring AI Reference — Schema Validation & Self-Correction](https://docs.spring.io/spring-ai/reference/api/structured-output/validation.html)
- [Spring AI Reference — Provider-Native Structured Output](https://docs.spring.io/spring-ai/reference/api/structured-output/native.html)
- [Spring AI Reference — Upgrading to 2.0](https://docs.spring.io/spring-ai/reference/upgrading/spring-ai-2-0.html)
- [Spring Blog — Spring Boot 4.0.0 available now](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now/)
- [Spring Blog — Spring Framework 7.0 General Availability](https://spring.io/blog/2025/11/13/spring-framework-7-0-general-availability/)
