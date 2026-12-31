---
layout: post
title: "Spring AI MCP 서버·클라이언트 실전 구축…SSE 대신 Streamable HTTP, 2026-07-28 'Modern'과 OAuth 2.0 보안 함정"
date: 2027-01-01 08:30:00 +0900
categories: [개발 노트]
tags: [SpringAI, MCP, ModelContextProtocol, StreamableHTTP, SpringBoot4, Java25, OAuth2, McpTool, SpringSecurity, ModernMCP]
description: "Spring AI 2.x에서 spring.ai.mcp.server.protocol을 비워 두면 deprecated SSE가 선택됩니다. 2027-01-01 기준 Spring AI 2.1.1(2.0 라인은 2.0.4)과 MCP Java SDK 2.2.1을 기준으로 Streamable HTTP·STATELESS·MODERN(2026-07-28)의 차이, @McpTool과 McpModernRequestContext, 기본 /mcp의 인증·Origin 검증 공백, mcp-security의 McpServerOAuth2Configurer(WebMVC 전용·validateAudienceClaim/RFC 8707), OAuth 2.0 3가지 플로우와 싱글턴 Mcp-Session-Id 공유 함정을 공식 문서로 정리했습니다."
image: /assets/images/2027-01-01/blog-dev-20270101.png
image_alt: "방패와 자물쇠가 달린 보안 게이트웨이 타워에서 여러 도구 노드로 데이터 통로가 뻗은 청록색 기술 일러스트"
---

<figure class="post-figure post-figure--lead">
  <img src="{{ '/assets/images/2027-01-01/blog-dev-20270101.png' | relative_url }}" alt="방패와 자물쇠가 달린 보안 게이트웨이 타워에서 여러 도구 노드로 데이터 통로가 뻗은 청록색 기술 일러스트">
  <figcaption>MCP 서버는 전송 계층만으로는 인증과 Origin 검증을 해 주지 않습니다. 게이트 앞에 별도의 보안 경계를 세워야 합니다. (AI 생성 일러스트)</figcaption>
</figure>

Spring AI 2.x에서 MCP 서버를 만들 때 `spring.ai.mcp.server.protocol`을 지정하지 않으면 WebMVC·WebFlux 스타터는 **이미 deprecated된 SSE 전송**을 선택합니다. 세션을 쓰는 Streamable HTTP 서버는 `STREAMABLE`, 세션이 없는 서버는 `STATELESS`, 2026년 7월 28일에 개정된 무세션 프로토콜은 `MODERN`을 명시해야 합니다. 다만 `MODERN`과 `server/discover`, `Mcp-Method` 헤더, MRTR 같은 2026-07-28 기능은 **Spring AI 2.1.x(Spring Boot 4.2 기반, MCP Java SDK 2.2.0 이상)**부터 지원됩니다. Spring AI 2.0.x(Spring Boot 4.1 기반)에서는 `STREAMABLE`과 `STATELESS`까지만 고를 수 있습니다.

두 번째 함정은 보안입니다. HTTP 기반 MCP 서버는 기본 설정에서 **인증도 `Origin` 검증도 없이** `/mcp` 엔드포인트를 열어 둡니다. 로컬호스트에만 바인딩해도 브라우저 페이지가 DNS 리바인딩으로 접근할 수 있어, Spring 공식 문서는 보안 계층을 반드시 앞에 두라고 못 박습니다. 커뮤니티 프로젝트 `mcp-security`의 `McpServerOAuth2Configurer`를 쓰면 OAuth 2.0 리소스 서버를 붙일 수 있지만, 이 모듈은 WebMVC 서버 전용이고 SSE를 지원하지 않습니다. 클라이언트 쪽에서는 자동 구성된 싱글턴 클라이언트가 `Mcp-Session-Id` 하나를 애플리케이션 전체와 공유한다는 점도 놓치기 쉽습니다.

이 글은 2027년 1월 1일 확인한 Spring AI 공식 레퍼런스(MCP·Security·Upgrading), Spring 블로그, MCP 명세(2026-07-28), MCP Java SDK 문서와 GitHub 릴리스, Maven Central 메타데이터를 정리한 정보 조사형 글입니다. 코드는 공식 문서 예제를 바탕으로 한 설정 예시이며, 운영 환경에 배포해 부하·보안 침투 테스트를 수행한 결과가 아닙니다.

## 2027-01-01 기준선: 2.0.4와 2.1.1, 어디에 서 있나

| 항목 | 버전 | 날짜 | 확인 근거 |
| --- | --- | --- | --- |
| Spring AI 2.1 라인 최신 | 2.1.1 | 2026-12-17 | GitHub 릴리스, Maven Central `spring-ai-bom` 메타데이터 |
| Spring AI 2.0 라인 최신 | 2.0.4 | 2026-12-17 | GitHub 릴리스, 같은 메타데이터 |
| Spring AI 2.1.0 / 2.0.3 GA | 2.1.0, 2.0.3 | 2026-11-20 | Spring 블로그, GitHub 릴리스 |
| Spring Boot 기준선 | 2.1 → Boot 4.2, 2.0 → Boot 4.1 | — | Spring AI "Upgrading to 2.1" |
| MCP Java SDK 최신 | 2.2.1 | 2026-12-10 | GitHub 릴리스, Maven Central `mcp-core` 메타데이터 |
| MCP 2026-07-28 지원 시작 | 2.2.0 (SDK), Spring AI 2.1.0 | 2026-11-16 / 2026-11-20 | SDK 릴리스 노트, Spring AI 릴리스 노트 |

Spring AI 2.1.0은 2.0.0 GA 이후 다섯 달 만에 나온 버전으로, 86명의 기여자가 보낸 430개 이상의 커밋을 담고 있습니다. 2.1.0과 2.0.3에는 보안 수정 13건(CVE)이 함께 들어갔습니다. 2.1.0 릴리스 노트를 보면 2026-07-28 서버 지원은 2.1.0-RC2(PR #7284), 모던 클라이언트 연결은 2.1.0(PR #7385), 모던 STDIO 연결은 2.1.1(PR #7484)에서 들어왔습니다. 즉 Java 25·Spring Boot 4.1.x 위에서 Spring AI 2.0.x를 쓰는 프로젝트라면 2.0.4로 패치할 수는 있지만 `MODERN`은 없고, `MODERN`을 쓰려면 Spring Boot 4.2 + Spring AI 2.1.x로 올려야 합니다.

Spring AI 2.0에서는 전송 구현의 소속도 바뀌었습니다. `mcp-spring-webmvc`·`mcp-spring-webflux`가 MCP Java SDK에서 Spring AI 프로젝트로 옮겨와 그룹 ID가 `io.modelcontextprotocol.sdk`에서 `org.springframework.ai`로 바뀌었고, 패키지도 `org.springframework.ai.mcp.server.*.transport`, `org.springframework.ai.mcp.client.*.transport`로 이동했습니다. 스타터만 쓰면 자동 구성이 내부에서 처리하지만, 전송 빈을 직접 만드는 코드라면 import를 고쳐야 합니다.

## protocol 속성: 비워 두면 deprecated SSE가 선택됩니다

| 값 | 전송 방식 | 세션 | MCP 리비전 | 최소 버전 | 특징 |
| --- | --- | --- | --- | --- | --- |
| `SSE` | HTTP + SSE | 있음 | 2024-11-05 | Spring AI 2.0에서 deprecated | 2.0.0부터 deprecated, 삭제 예정. **protocol 미설정 시 기본값** |
| `STREAMABLE` | Streamable HTTP | 있음 | 2025-03-26 이후(레거시) | Spring AI 2.0 | 세션 기반 권장값. POST+GET, 선택적 SSE 스트리밍 |
| `STATELESS` | 세션 없는 Streamable HTTP | 없음 | 레거시 | Spring AI 2.0 | 세션 상태 없음. 양방향 요청 불가, `McpSyncRequestContext` 메서드 스킵 |
| `MODERN` | POST 전용 Streamable HTTP | 없음 | 2026-07-28 | Spring AI 2.1.x + MCP SDK 2.2.0+ | `server/discover`, MRTR, `subscriptions/listen` |

WebMVC 서버를 Streamable HTTP로 띄우는 최소 설정은 다음과 같습니다.

```yaml
spring:
  ai:
    mcp:
      server:
        name: inventory-mcp
        protocol: MODERN        # Spring AI 2.0.x라면 STREAMABLE
        modern:
          mcp-endpoint: /mcp    # 기본값 /mcp, POST 전용
```

레거시 Streamable HTTP의 엔드포인트는 `spring.ai.mcp.server.streamable-http.mcp-endpoint`(기본 `/mcp`)이고, `STATELESS` 서버는 이 값을 그대로 읽습니다. `MODERN`은 별도로 `spring.ai.mcp.server.modern.*` 속성을 씁니다. 기본값 가운데 운영에서 문제가 되는 것만 꼽으면 이렇습니다.

| 속성 | 기본값 | 주의점 |
| --- | --- | --- |
| `modern.mcp-endpoint` | `/mcp` | WebMVC·WebFlux 전용, POST만 받음 |
| `modern.supported-versions` | `2026-07-28` | `_meta`에서 허용하고 `server/discover`가 광고하는 버전 |
| `modern.discover-ttl` / `list-ttl` | `0` | 0이면 캐싱 비활성 |
| `modern.request-state-secret` | 랜덤(인스턴스별) | 최소 32바이트. 로드밸런서 뒤에서는 **모든 인스턴스에 같은 값**을 설정해야 MRTR 재시도가 같은 인스턴스로 가지 않아도 된다 |
| `modern.request-state-ttl` | `10m` | 봉인된 `requestState`의 유효 시간 |
| `modern.keep-alive-interval` | `30s` | 스트리밍 응답의 keep-alive 주석 간격 |
| `modern.max-request-size` | `16MB` | 요청 본문 최대 크기 |
| `modern.subscriptions` | `true` | `subscriptions/listen` 제공 여부 |
| `modern.resource-subscribe` | `false` | 리소스별 구독 지원 광고 여부 |

## Modern(2026-07-28)과 Legacy(2025-11-25): 두 세대는 서로 통하지 않습니다

MCP는 지금 두 세대가 공존합니다. Legacy는 2025-11-25 리비전과 그 이전이고, Modern은 2026-07-28 리비전입니다. Legacy가 deprecated된 것은 아니며 두 세대를 한 애플리케이션에서 함께 쓸 수 있습니다. 다만 **서로 말이 통하지 않습니다.** 모던 클라이언트는 레거시 서버를 호출할 수 없고, 레거시 클라이언트는 모던 서버를 호출할 수 없습니다. 연결할 상대가 말하는 세대를 먼저 확인해야 합니다.

| 항목 | Legacy(2025-11-25 이하) | Modern(2026-07-28) |
| --- | --- | --- |
| 수명 주기 | `initialize` 핸드셰이크 후 세션 | 핸드셰이크 없음. 모든 요청이 `_meta`에 프로토콜 버전과 클라이언트 기능을 싣는다 |
| 사용자 입력 | 서버가 elicitation·sampling·roots 요청을 클라이언트로 보냄 | 서버가 `InputRequiredResult`로 답하고, 클라이언트가 답을 담아 같은 호출을 다시 보냄(MRTR). Spring AI 클라이언트는 elicitation을 지원하고 sampling은 지원하지 않음 |
| 서버 확장 | 세션이 서버 프로세스에 존재(stateless 서버 제외) | 어느 인스턴스가 어느 요청이든 처리 |
| 연결당 클라이언트 | 모든 요청이 클라이언트 하나를 공유 | 기본은 요청당 클라이언트 하나(`client-scope`) |
| 서버 설정 | `spring.ai.mcp.server.protocol`=`STREAMABLE`(권장)·`STATELESS`·`SSE`(deprecated) 또는 `stdio=true`. 미설정 시 deprecated SSE | `spring.ai.mcp.server.protocol=MODERN`(WebMVC·WebFlux·STDIO) |
| 클라이언트 설정 | 모든 연결이 레거시 | Streamable HTTP 또는 STDIO 연결에 `protocol: MODERN` |

2026-07-28 리비전의 설계 변경을 요약하면 이렇습니다. 세션과 `initialize` 핸드셰이크가 사라지고, POST만 받으며, 응답은 JSON 문서 또는 진행 알림을 먼저 밀어 줄 때만 짧게 열리는 `text/event-stream`입니다. 클라이언트는 `server/discover`로 서버가 무엇을 제공하는지 배웁니다. 목록 변경과 리소스 갱신 알림은 `subscriptions/listen` 스트림으로 전달됩니다. ping과 호출 중 elicitation·sampling은 없어졌고, 로깅은 요청 단위로 deprecated되어 클라이언트가 `_meta`의 `io.modelcontextprotocol/logLevel` 키로 요청한 요청의 스트림에서만 서버가 로그를 보낼 수 있습니다.

요청 헤더 규칙도 엄격해졌습니다. 클라이언트는 `Mcp-Method`, `MCP-Protocol-Version`과, `tools/call`·`prompts/get`·`resources/read`에는 `Mcp-Name` 헤더를 본문과 일치시켜 보내야 합니다. 어긋나면 JSON-RPC 오류 `-32020`으로 거절됩니다. 도구가 `requiredCapabilities`로 선언한 클라이언트 기능(예: `SAMPLING`)이 요청에 없으면 메서드가 실행되기 전에 `-32021 Missing required client capability`로 거절됩니다.

클라이언트 설정은 연결 이름별로 `protocol`을 붙입니다. 레거시와 모던 연결을 한 애플리케이션에 섞어 둘 수 있고, 자동 구성된 `SyncMcpToolCallbackProvider` 빈은 둘의 도구를 함께 돌려줍니다.

```yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            billing:
              url: http://localhost:8081            # 레거시(기본 LEGACY)
            tickets:
              url: http://localhost:8080
              protocol: MODERN
```

모던 연결에는 클라이언트 전용 속성이 따로 있습니다. `client-scope`는 `PER_REQUEST`(기본, 도구를 해석할 때마다 클라이언트 생성)·`SHARED`(애플리케이션 전체가 한 클라이언트 사용)·`CUSTOM`(애플리케이션의 `SyncModernMcpClientScope` 빈이 요청별 클라이언트 선택) 가운데 고릅니다. `listen`(기본 `false`)을 켜면 목록 변경 스트림을 유지해 서버가 도구 변경을 알리면 캐시된 목록을 버립니다. `request-timeout`은 기본 20초, `modern.unreachable-cool-down`은 기본 30초로, 연결 실패·타임아웃·5xx·408·429 응답을 받은 서버의 도구를 일정 시간 목록에서 뺍니다. 401·403·404는 이 쿨다운에 들어가지 않고 호출자에게 오류가 전달됩니다.

주소 해석에서도 차이가 있습니다. 모던 연결은 `endpoint`(기본 `/mcp`)를 `url` 뒤에 붙이고 경로를 유지합니다. `host/api`와 `/mcp`가 만나면 `host/api/mcp`입니다. 레거시 JDK `HttpClient` 전송은 `url`이 이미 전체 주소이므로, 기존에 `host/mcp`로 설정해 둔 연결을 `protocol: MODERN`으로 바꾸면 요청이 `host/mcp/mcp`로 나가고 시작 시 경고가 찍힙니다. 모던으로 바꿀 때는 `url`을 호스트까지만 적어야 합니다. 모던 STDIO 연결은 Spring AI 2.1.1부터 지원됩니다.

## 서버 코드: @McpTool·@McpResource·@McpPrompt·@McpComplete

의존성은 다른 MCP 서버와 같습니다. WebMVC 서버라면 `spring-ai-starter-mcp-server-webmvc`, WebFlux라면 `spring-ai-starter-mcp-server-webflux`, STDIO라면 `spring-ai-starter-mcp-server`입니다. 스타터를 추가하면 MCP 어노테이션 모듈(`spring-ai-mcp-annotations`)과 어노테이션 스캐너가 함께 붙습니다.

```java
@Component
public class InventoryTools {

  @McpTool(name = "stock-level", description = "Look up the stock level of a product",
           generateOutputSchema = true,
           annotations = @McpTool.McpAnnotations(
               title = "Stock level",
               readOnlyHint = true,
               destructiveHint = false,
               idempotentHint = true))
  public StockLevel stockLevel(
      @McpToolParam(description = "Product SKU", required = true) String sku) {
    return inventory.find(sku);
  }

  @McpTool(name = "reserve",
           description = "Reserve stock for an order",
           annotations = @McpTool.McpAnnotations(destructiveHint = true))
  public String reserve(
      @McpToolParam(description = "Product SKU") String sku,
      @McpToolParam(description = "Quantity", required = true) int quantity) {
    if (quantity <= 0) {
      // RuntimeException은 오류 CallToolResult로 변환되어 모델에 전달된다.
      throw new IllegalArgumentException("Quantity must be positive");
    }
    return orderService.reserve(sku, quantity);
  }
}
```

`@McpTool`의 `generateOutputSchema=true`는 기본형이 아닌 반환 타입에 JSON 출력 스키마를 자동 생성합니다. `annotations`의 `readOnlyHint`·`destructiveHint`·`idempotentHint`·`openWorldHint`는 클라이언트용 힌트이고, `requiredCapabilities`는 모던 서버에서만 의미가 있습니다. 예외 규칙은 Spring AI `@Tool`과 같습니다. `RuntimeException`은 오류 `CallToolResult`로 바뀌어 모델이 보고 재시도할 수 있습니다. 체크 예외나 `Error`는 도구 호출 자체를 실패시켜 모델에 전달되지 않습니다. 실패를 모델에 숨기고 싶다면 체크 예외를 선언해 던지면 됩니다. `McpError`는 어느 경우든 프로토콜 계층으로 전파됩니다.

리소스와 프롬프트도 같은 방식입니다. 리소스의 `ttlMs`(기본 0, 캐시 불가)와 `cacheScope`(기본 `PRIVATE`)는 모던 서버에서만 전송되고, 레거시 서버에서는 시작 시 경고와 함께 무시됩니다.

```java
@McpResource(uri = "catalog://products", name = "products",
             description = "Product catalog",
             ttlMs = 60_000, cacheScope = CacheScope.PUBLIC)
public String products() {
  return catalog.asJson();
}

@McpPrompt(name = "restock-summary", description = "Summarize low-stock items")
public String restockSummary(
    @McpToolParam(description = "Warehouse code") String warehouse) {
  return "Summarize items below reorder point in " + warehouse + ".";
}
```

가장 많이 걸리는 지점은 **요청 컨텍스트 파라미터**입니다. 세션 기반 서버의 `McpSyncServerExchange`·`McpSyncRequestContext`·`McpAsyncRequestContext`는 모던 서버에 존재하지 않는 세션을 전제로 하므로, 모던 서버는 이 파라미터를 선언한 메서드를 경고와 함께 건너뜁니다. `STATELESS` 서버 역시 양방향 컨텍스트 파라미터를 선언한 메서드를 스킵하며, 경고를 로그로 남깁니다. 2026년 초에는 `McpSyncRequestContext`를 선언한 도구가 경고 없이 등록되지 않는 이슈(#5373)가 올라와 있었고, 이후 문서에 경고 동작이 명시됐습니다.

| 파라미터 | 사용할 수 있는 서버 | 용도 |
| --- | --- | --- |
| `McpSyncRequestContext`, `McpAsyncRequestContext` | 레거시 세션 서버(`STREAMABLE` 등) | 요청·교환·전송 컨텍스트, 로깅·진행·sampling·elicitation·roots |
| `McpSyncServerExchange`, `McpAsyncServerExchange` | 레거시 세션 서버 | 레거시 교환 객체 |
| `McpTransportContext` | `STATELESS` 등 세션 없는 서버 | 헤더 등 전송 계층 컨텍스트만 |
| `McpModernRequestContext`(별칭 `McpModernSyncRequestContext`) | `MODERN`(Spring AI 2.1+) | 프로토콜 버전, 클라이언트 기능·정보, `_meta`, 진행 토큰, 전송 컨텍스트, MRTR 입력 |
| `McpSyncNotifier` / `McpAsyncNotifier` | `MODERN` | 진행 알림 스트리밍 |

모던 서버에서 진행 알림을 보내는 도구는 `McpSyncNotifier`를 선언합니다. 이 파라미터가 있으면 응답이 항상 `text/event-stream`으로 나가고, 없으면 일반 JSON 결과가 됩니다. 알림은 요청 `_meta`에 `progressToken`이 있을 때만 전달됩니다.

```java
@McpTool(name = "reindex", description = "Reindex the given paths")
public String reindex(McpSyncNotifier notifier,
    @McpToolParam(description = "Paths to index") List<String> paths) {
  for (int i = 0; i < paths.size(); i++) {
    notifier.progress(i + 1, (double) paths.size(), paths.get(i));
    indexer.index(paths.get(i));
  }
  return "Indexed " + paths.size() + " paths";
}
```

사용자 확인이 필요한 도구는 `InputRequiredResult`로 답하고, 클라이언트가 보낸 답을 다시 호출받아 처리합니다. `inputResponse(key, type)`는 첫 호출에서는 `null`을 돌려줍니다. 서버가 붙인 `requestState`는 서버가 봉인해 재시도 시 변조 여부를 검증합니다.

```java
@McpTool(name = "book", description = "Books a table")
public CallToolOutcome book(McpModernRequestContext ctx,
    @McpToolParam(description = "Guests") int guests) {
  ElicitResult confirmation = ctx.inputResponse("confirm", ElicitResult.class);
  if (confirmation == null) {
    return InputRequiredResult.builder()
        .elicit("confirm", ElicitFormRequest.builder(
            "Book a table for " + guests + "?",
            Map.of("type", "object",
                   "properties", Map.of("ok", Map.of("type", "boolean")))).build())
        .requestState("guests=" + guests)
        .build();
  }
  boolean booked = confirmation.action() == ElicitResult.Action.ACCEPT
      && Boolean.TRUE.equals(confirmation.content().get("ok"));
  return CallToolResult.builder()
      .addContent(TextContent.builder(booked ? "Booked" : "Not booked").build())
      .build();
}
```

모던 서버는 SYNC가 기본이고 `spring.ai.mcp.server.type=ASYNC`로 바꾸면 `Mono`를 반환하는 메서드를 받습니다. `Flux`를 반환 타입으로 선언한 메서드는 시작 시 거절됩니다. MCP 요청 하나에는 결과가 하나이기 때문입니다. 모던 서버에서는 `McpModernRequestContext`가 차단 호출을 하지 않아 SYNC·ASYNC 양쪽에서 같은 타입을 씁니다. 응답 타입은 모던 전용 타입(`CallToolOutcome`, `ReadResourceOutcome`, `GetPromptOutcome`, `CompleteResult`)을 직접 쓰거나, 레거시 `McpSchema` 타입을 쓰면 서버가 모던 스키마로 변환해 줍니다.

## 클라이언트 코드: 레거시는 싱글턴 세션을 공유합니다

MCP 서버의 도구를 `ChatClient`에 붙일 때는 자동 구성된 `SyncMcpToolCallbackProvider` 빈을 `defaultToolCallbacks(...)`에 넘깁니다. `getToolCallbacks()`로 한 번 꺼내 빈 생성 시점에 고정하면 그 시점 클라이언트에 묶이므로 피해야 합니다.

```java
@Bean
ChatClient chatClient(ChatModel chatModel, SyncMcpToolCallbackProvider mcpTools) {
  return ChatClient.builder(chatModel)
      .defaultToolCallbacks(mcpTools)
      .build();
}
```

레거시 연결에서는 자동 구성된 `McpSyncClient`·`McpAsyncClient` 빈이 애플리케이션 스코프 싱글턴입니다. 서버 연결마다 빈 하나가 만들어지고, 그 빈이 그 애플리케이션이 처리하는 모든 요청에 공유됩니다. 클라이언트 하나가 MCP 프로토콜 세션 하나를 나타내며, `Mcp-Session-Id`는 서버가 404로 종료하거나 클라이언트를 닫기 전까지 빈의 수명 내내 유지됩니다.

요청마다 사용자 토큰을 실어 보내더라도 프로토콜 세션은 공유됩니다. `initialize`와 `tools/list`는 클라이언트가 연결할 때 가능한 신원으로 한 번만 수행되고, 그 뒤 사용자가 바뀌어도 다시 수행되지 않습니다. 서버가 세션을 키로 사용자별 상태를 두면 그 상태는 모든 사용자가 공유합니다. sampling·elicitation 같은 서버 발 요청도 공유 스트림으로 도착해 사용자 귀속이 사라집니다. Spring AI 문서는 MCP 세션을 사용자나 테넌트의 경계로 삼지 말라고 명시합니다. 서버가 신원에 따라 도구 목록을 거르거나 세션에 사용자 상태를 두거나 사용자별 감사·속도 제한을 한다면, 주체별로 전송과 클라이언트를 직접 만들어 닫아야 합니다. 자동 구성 빈은 이 용도에 맞지 않고, Spring AI는 사용자별 클라이언트 풀을 제공하지 않습니다.

모던 연결은 세션이 없어 이 문제를 피합니다. 기본 `client-scope=PER_REQUEST`면 `ChatClient` 요청마다 클라이언트가 하나씩 생기고, `CUSTOM`이면 사용자별 클라이언트를 애플리케이션이 직접 고릅니다. 호출자 신원은 `McpClientCustomizer<McpClient.SyncBuilder>`로 `transportContextProvider`를 설정하고, `McpHttpRequestCustomizer` 빈이 그 컨텍스트를 HTTP 헤더로 바꿔 전달합니다.

```java
@Bean
McpClientCustomizer<McpClient.SyncBuilder> callerCustomizer() {
  return (connectionName, builder) -> {
    // PER_REQUEST면 요청마다 실행된다. SHARED면 시작 시 한 번만 실행되므로
    // 호출자를 캡처하지 말고 매 호출 시 읽어야 한다.
    McpTransportContext caller = McpTransportContext.create(
        Map.of("user", CurrentUser.name()));
    builder.transportContextProvider(() -> caller);
  };
}

@Bean
McpHttpRequestCustomizer accessTokenCustomizer(TokenService tokens) {
  return McpHttpRequestCustomizer.fromSync((request, headers, context) ->
      headers.set("Authorization", "Bearer "
          + tokens.accessToken((String) context.get("user"))));
}
```

`McpHttpAuthorizationErrorHandler` 빈을 정의하면 401·403 응답을 다시 보낼지 결정할 수 있습니다. 정의하지 않으면 그 응답은 호출을 실패시키고, 도구 목록 조회 때였다면 `getToolCallbacks()`가 실패해 애플리케이션이 사용자에게 재로그인을 요청할 수 있습니다. 서버가 호출자마다 다른 도구 목록을 준다면 클라이언트를 공유하면 안 됩니다. 공유 클라이언트가 첫 호출자의 목록을 계속 돌려줄 수 있기 때문입니다.

## 보안 공백 ①: 기본 /mcp는 인증도 Origin 검증도 없습니다

Spring AI 문서는 HTTP 기반 서버 전송(SSE·Streamable HTTP·Stateless)이 기본적으로 인증되지 않은 JSON-RPC 엔드포인트를 노출한다고 설명합니다. 스타터는 인증·인가를 스스로 적용하지 않으므로, 엔드포인트에 닿을 수 있는 클라이언트는 등록된 모든 도구·리소스·프롬프트를 나열하고 호출할 수 있습니다. 기본값은 `POST /mcp` 요청을 모두 받습니다. 문서는 로컬호스트에만 듣는 서버라도 보안 경계를 세우라고 씁니다. 로컬 브라우저에서 연 웹 페이지가 교차 출처 요청과 DNS 리바인딩으로 로컬 서버에 닿을 수 있기 때문입니다. STDIO 전송은 네트워크에 노출되지 않으므로 이 경고에서 빠집니다.

`Origin` 검증도 기본으로는 꺼져 있습니다. MCP 명세는 DNS 리바인딩을 막기 위해 서버가 `Origin` 헤더를 검증해야 한다고 요구합니다. 대응 방법은 세 가지입니다. 보안 계층(Spring Security, `mcp-security`)이나 리버스 프록시에서 `Origin`을 검증하거나, 전송 빈을 직접 만들어 검증기를 붙이거나, 모던 서버의 기본 검증기를 교체하는 것입니다.

레거시 Streamable HTTP WebMVC 서버라면 자동 구성 대신 `WebMvcStreamableServerTransportProvider` 빈을 직접 선언하면서 `securityValidator(...)`에 `DefaultServerTransportSecurityValidator`를 넘깁니다. 허용 `Origin`은 없고 허용 `Host`가 비어 있으면 `Host` 검증은 켜지지 않는다는 점을 기억해야 합니다. 허용 목록은 정확 일치와 포트 와일드카드(`http://localhost:*`, `example.com:*`)를 지원합니다. 허용하지 않는 `Origin`은 HTTP 403, 허용하지 않는 `Host`는 HTTP 421로 거절됩니다.

```java
@Bean
WebMvcStreamableServerTransportProvider mcpTransportProvider() {
  return WebMvcStreamableServerTransportProvider.builder()
      .jsonMapper(McpJsonDefaults.getMapper())
      .mcpEndpoint("/mcp")
      .securityValidator(DefaultServerTransportSecurityValidator.builder()
          .allowedOrigin("http://localhost:*")
          .allowedHost("localhost:*")
          .build())
      .build();
}
```

모던 서버는 다르게 동작합니다. Spring AI의 모던 HTTP 전송은 기본으로 SDK의 `DefaultServerTransportSecurityValidator`로 헤더를 검사하는데, 이 기본 검증기는 허용 `Origin`이 하나도 없습니다. 그래서 `Origin` 헤더가 붙은 요청, 예를 들어 브라우저 페이지에서 온 요청은 403으로 거절됩니다. 반면 `Origin` 헤더가 없는 비브라우저 요청은 통과하고, `Host`는 허용 목록을 설정하지 않는 한 검사하지 않습니다. 브라우저 기반 MCP 클라이언트를 받아야 하거나 `Host`까지 검사하려면 `ServerHttpHeaderValidator` 빈으로 기본 검증기를 교체합니다. 검사를 끄려면 `ServerHttpHeaderValidator.NOOP`을 등록합니다.

```java
@Bean
ServerHttpHeaderValidator mcpHeaderValidator() {
  return DefaultServerTransportSecurityValidator.builder()
      .allowedOrigin("https://mcp-client.example.com")
      .allowedHost("mcp.example.com")
      .build();
}
```

## 보안 공백 ②: mcp-security로 OAuth 2.0 — McpServerOAuth2Configurer

`mcp-security`는 Spring AI 프로젝트 밖에서 커뮤니티가 유지하는 별도 프로젝트입니다. Spring AI 지원·보안 정책의 적용을 받지 않고, 문서·API가 바뀔 수 있습니다. 2027년 1월 1일 기준 최신은 0.2.0이고, 호환 범위는 다음과 같습니다.

| `mcp-security` | Spring AI | 비고 |
| --- | --- | --- |
| 0.2.0 (현재) | 2.1.x | 모던 프로토콜 `requestState`의 사용자 바인딩, 클라이언트 DCR·CIMD·scope step-up 등 |
| 0.1.15 | 2.0.x, 2.1.x | `McpServerOAuth2Configurer` 기반 OAuth 2.0·API 키 |
| 0.0.6 | 1.1.x | 구버전 |

서버 보안 모듈의 제약부터 봐야 합니다. OAuth 2.0과 API 키 인증은 **WebMVC 기반 서버만** 지원합니다. Origin 검증만 WebFlux에서도 동작합니다. deprecated SSE 전송은 지원하지 않으므로 Streamable HTTP나 stateless 전송을 써야 하고, 불투명(opaque) 토큰은 지원하지 않으므로 JWT를 써야 합니다. 모던 프로토콜(`MODERN`)은 0.2.0에서 WebMVC 서버의 `requestState`를 사용자에게 바인딩하는 기능으로 지원됩니다.

```xml
<dependency>
  <groupId>org.springaicommunity</groupId>
  <artifactId>mcp-server-security</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```java
@Configuration
@EnableWebSecurity
class McpServerConfiguration {

  @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
  private String issuerUrl;

  @Bean
  SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .with(McpServerOAuth2Configurer.mcpServerOAuth2(), mcp -> {
          mcp.authorizationServer(issuerUrl);                 // 필수
          mcp.resource(ResourceIdentifier.uri("https://mcp.example.com/mcp"));
          mcp.validateAudienceClaim(true);                    // 기본값 false
        })
        .build();
  }
}
```

`validateAudienceClaim(true)`는 JWT의 `aud` 클레임에 이 MCP 서버의 리소스 식별자(RFC 8707 리소스 인디케이터)가 들어 있는 토큰만 받습니다. 같은 인가 서버를 쓰는 다른 MCP 서버가 받은 토큰을 이 서버에 재생하는 것을 막는 장치입니다. 기본값은 `false`라서 켜지 않으면 검증하지 않습니다. 리소스 식별자 기본값은 `ResourceIdentifier.path("/mcp")`인데, 이 경우 스킴·호스트·포트를 요청의 `Host` 헤더나 전달된 `X-Forwarded-*` 헤더에서 가져옵니다. 클라이언트가 그 헤더를 고를 수 있으므로, `validateAudienceClaim(true)`와 함께 기본값을 쓰면 다른 서버용으로 발급된 토큰을 `Host` 헤더만 바꿔 통과시킬 수 있습니다. 공개 URL을 `ResourceIdentifier.uri(...)`로 명시하고, URL은 그대로 `aud`와 비교되므로 퍼센트 인코딩해 적어야 합니다. 애플리케이션이 시작 시 실패하는 이유도 여기에 있습니다.

도구 호출에만 보안을 걸 수도 있습니다. `authorizeHttpRequests`에서 `/mcp`를 `permitAll()`로 열고 `@EnableMethodSecurity`와 `@McpTool` 메서드의 `@PreAuthorize("isAuthenticated()")`로 도구 실행만 막는 구성입니다. 이때도 도구 메서드 안에서 `SecurityContextHolder.getContext().getAuthentication()`으로 인증 주체를 읽을 수 있습니다. 다만 Spring AI 레퍼런스의 이 예제에는 설정자 이름이 `McpResourceServerConfigurer.mcpServerOAuth2()`로 적혀 있는데, `mcp-security` 0.1.15·0.2.0 문서에는 `McpServerOAuth2Configurer`로 나옵니다. 버전에 따라 클래스명이 다를 수 있으니 의존성의 실제 API를 확인하는 편이 안전합니다.

Boot 자동 구성 모듈(`mcp-server-security-spring-boot`)을 쓰면 `spring.security.oauth2.resourceserver.jwt.issuer-uri`만 설정해도 기본 `SecurityFilterChain`이 생깁니다. 이 모듈은 `Origin` 검증을 기본으로 켜고 로컬 출처만 허용하며, `spring.ai.mcp.server.security.resource-identifier`로 리소스 식별자를 지정할 수 있습니다. 단, 이 속성은 식별자만 정하고 감사 검증을 켜지는 않으므로 `Customizer<McpServerOAuth2Configurer>` 빈에서 `validateAudienceClaim(true)`를 호출해야 합니다. 애플리케이션이 자체 `SecurityFilterChain` 빈을 정의하면 자동 구성이 물러나고 MCP 서버를 보호하지 않으며 `Origin` 검증도 꺼집니다. 이 경우 직접 설정자에 `allowedOrigins(...)`를 지정해야 합니다. 허용 목록을 바꾸면 기본 로컬 출처가 대체되므로 필요하면 다시 넣어야 합니다.

API 키 인증도 있습니다. `mcpServerApiKey()` 설정자와 `ApiKeyEntityRepository` 구현이 필요하고, 기본 헤더는 `X-API-key`입니다. 샘플로 제공되는 `InMemoryApiKeyEntityRepository`는 API 키를 bcrypt로 저장해 계산 비용이 크므로 트래픽이 많은 운영에는 쓰지 말라고 문서가 경고합니다.

## OAuth 2.0 클라이언트 3가지 플로우와 Mcp-Session-Id 공유

클라이언트 보안 모듈(`mcp-client-security`)은 `McpSyncClient`만 지원합니다. HttpClient 기반(`spring-ai-starter-mcp-client`)과 WebClient 기반(`spring-ai-starter-mcp-client-webflux`) 클라이언트 모두에 쓸 수 있고, 토큰을 얻는 OAuth 2.0 플로우는 세 가지입니다.

| 플로우 | 사용할 때 | HttpClient 커스터마이저 | WebClient 필터 |
| --- | --- | --- | --- |
| Authorization Code | 사용자 단위 권한이 있고 모든 MCP 요청이 사용자 요청 맥락 안에서 일어날 때 | `OAuth2AuthorizationCodeSyncHttpRequestCustomizer` | `McpOAuth2AuthorizationCodeExchangeFilterFunction` |
| Client Credentials | 사람이 개입하지 않는 기계 대 기계 | `OAuth2ClientCredentialsSyncHttpRequestCustomizer` | `McpOAuth2ClientCredentialsExchangeFilterFunction` |
| Hybrid | 시작 시 사용자 없이 도구 목록을 조회하지만 도구 호출에는 사용자 권한이 필요할 때 | `OAuth2HybridSyncHttpRequestCustomizer` | `McpOAuth2HybridExchangeFilterFunction` |

문서는 Spring Boot 프로퍼티로 MCP 클라이언트를 구성한다면 Hybrid 플로우를 쓰라고 권합니다. 도구 탐색이 사용자가 없는 애플리케이션 시작 시점에 일어나기 때문입니다. 설정은 `spring.security.oauth2.client.registration.*`과 `provider.*.issuer-uri`를 쓰고, `SecurityFilterChain`에 `.oauth2Client(Customizer.withDefaults())`를 켠 뒤, `McpClientCustomizer<McpClient.SyncSpec>`으로 `AuthenticationMcpTransportContextProvider`를 `transportContextProvider`에 달아 줍니다.

```java
@Bean
McpClientCustomizer<McpClient.SyncSpec> syncClientCustomizer() {
  return (name, syncSpec) ->
      syncSpec.transportContextProvider(new AuthenticationMcpTransportContextProvider());
}

@Bean
McpSyncHttpClientRequestCustomizer requestCustomizer(
    OAuth2AuthorizedClientManager clientManager) {
  return new OAuth2AuthorizationCodeSyncHttpRequestCustomizer(clientManager, "authserver");
}
```

여기서 다시 세션 이야기로 돌아옵니다. 이 플로우들은 요청마다 토큰을 붙이지만 사용자마다 별도의 MCP 프로토콜 세션을 주지는 않습니다. 문서는 "자동 구성된 MCP 클라이언트는 애플리케이션 스코프 싱글턴이고 상태 저장 전송은 클라이언트 빈의 수명 동안 `Mcp-Session-Id`를 유지하므로, 그 빈의 모든 사용자가 하나의 MCP 세션을 공유한다. MCP 세션으로 사용자를 격리하려 하지 말고, 호출하는 MCP 서버도 그러지 않도록 하라"고 적습니다. 사용자별 프로토콜 격리가 필요하면 클라이언트를 직접 만들어 관리하거나, 세션이 없는 `STATELESS` 서버나 모던 연결(`PER_REQUEST`·`CUSTOM`)로 옮겨야 합니다. `mcp-security` 0.2.0 클라이언트 모듈은 `McpClientOAuth2Configurer`와 Boot 자동 구성을 제공하고, 동적 클라이언트 등록(DCR), 클라이언트 ID 메타데이터 문서(CIMD), 스코프 step-up을 지원합니다.

## 실무 체크리스트

1. `spring.ai.mcp.server.protocol`을 명시했는지 확인합니다. 비워 두면 deprecated SSE가 선택됩니다.
2. MCP 2026-07-28 기능이 필요한지, 상대가 레거시인지 모던인지 먼저 정합니다. 두 세대는 서로 호출할 수 없습니다.
3. `MODERN`을 쓴다면 Spring AI 2.1.x(Spring Boot 4.2)와 MCP Java SDK 2.2.0 이상인지 확인합니다. Spring AI 2.0.x에는 `MODERN`이 없습니다.
4. `STREAMABLE`에서 쓰던 `McpSyncRequestContext`·`McpSyncServerExchange`를 모던 서버 메서드에 그대로 두지 않았는지 확인합니다. 스킵됩니다.
5. 모던 연결에서 `url`에 `/mcp`를 넣지 않았는지 확인합니다. `endpoint`가 뒤에 붙어 `/mcp/mcp`가 됩니다.
6. 로드밸런서 뒤 모던 서버라면 `modern.request-state-secret`(32바이트 이상)을 모든 인스턴스에 같은 값으로 설정합니다.
7. `/mcp` 엔드포인트 앞에 인증 경계(Spring Security 또는 `mcp-security`)를 두었는지 확인합니다.
8. `Origin`·`Host` 검증을 켰는지 확인합니다. 레거시는 전송 빌더의 `securityValidator(...)`, 모던은 `ServerHttpHeaderValidator` 빈입니다.
9. OAuth 2.0을 쓴다면 `validateAudienceClaim(true)`와 명시적 `ResourceIdentifier.uri(...)`를 함께 설정했는지 확인합니다.
10. `mcp-security`를 쓴다면 WebMVC 서버인지, JWT인지, SSE가 아닌지 확인합니다.
11. 부팅 시 도구 목록을 조회한다면 Hybrid 또는 Client Credentials 플로우를 검토합니다.
12. 다중 사용자 서비스라면 레거시 싱글턴 클라이언트의 `Mcp-Session-Id` 공유를 전제로 설계하지 않았는지 점검합니다.
13. 모던 클라이언트는 `ChatClient.defaultToolCallbacks(provider)`로 등록하고 `getToolCallbacks()` 스냅샷을 보관하지 않습니다.
14. `mcp-security`는 커뮤니티 프로젝트이므로 버전 호환표(0.2.0 ↔ Spring AI 2.1.x)와 변경 로그를 릴리스마다 확인합니다.

## 자주 묻는 질문(FAQ)

**Q. Spring AI 2.0.3에서 `protocol: MODERN`을 쓰면 되나요?**
아닙니다. `MODERN`은 Spring AI 2.1.0(Spring Boot 4.2 기반)부터 지원되고, MCP Java SDK 2.2.0 이상이 필요합니다. 2.0.x에서는 `STREAMABLE` 또는 `STATELESS`를 쓰고, 모던이 필요하면 2.1.x로 올려야 합니다.

**Q. `STREAMABLE`과 `STATELESS`는 무엇이 다른가요?**
둘 다 레거시 리비전의 Streamable HTTP를 쓰지만, `STREAMABLE`은 서버에 세션을 두고 `STATELESS`는 두지 않습니다. `STATELESS`는 양방향 요청을 지원하지 않아 `McpSyncRequestContext`나 `McpSyncServerExchange`를 선언한 메서드를 건너뛰고, 목록 변경 알림도 보내지 않습니다.

**Q. 모던 서버에서 진행 알림을 보내려면 어떻게 하나요?**
`@McpTool` 메서드가 `McpSyncNotifier`(ASYNC면 `McpAsyncNotifier`)를 선언하게 합니다. 그러면 그 메서드의 응답은 항상 `text/event-stream`이 됩니다. 알림은 요청에 `progressToken`이 있을 때만 실제로 전달됩니다.

**Q. 처음 만든 `/mcp`가 그대로 열려 있으면 어떤 위험이 있나요?**
네트워크에 닿는 누구나 등록된 도구·리소스·프롬프트를 나열하고 호출할 수 있습니다. 로컬호스트만 듣는 경우에도 브라우저 페이지가 DNS 리바인딩으로 접근할 수 있어 Spring 문서는 로컬이라도 보안 경계를 두라고 합니다.

**Q. `mcp-security`를 WebFlux 서버에 쓸 수 있나요?**
OAuth 2.0과 API 키 인증은 WebMVC 전용입니다. WebFlux에서는 `Origin` 검증만 지원됩니다.

**Q. OAuth 2.0 클라이언트가 사용자별 세션을 만들어 주나요?**
아닙니다. 토큰은 요청마다 붙지만 레거시 자동 구성 클라이언트는 싱글턴이라 `Mcp-Session-Id`를 모든 사용자가 공유합니다. 사용자별 세션 격리는 클라이언트를 직접 관리하거나, 무세션 모던 연결의 `client-scope=CUSTOM`으로 구현해야 합니다.

**Q. 모던 서버에서 elicitation은 어떻게 동작하나요?**
서버가 `InputRequiredResult`로 필요한 입력을 요청하고, 클라이언트가 답을 담아 같은 호출을 다시 보내는 MRTR 방식입니다. 서버는 재시도에서 `inputResponse(key, type)`로 답을 읽고, 붙여 둔 `requestState`의 변조 여부를 검증합니다.

## 핵심 정리

- `spring.ai.mcp.server.protocol`을 지정하지 않으면 WebMVC·WebFlux 스타터는 deprecated SSE를 선택합니다. 세션 기반 Streamable HTTP는 `STREAMABLE`, 세션 없는 레거시는 `STATELESS`, 2026-07-28 프로토콜은 `MODERN`입니다.
- `MODERN`은 Spring AI 2.1.x(Spring Boot 4.2)와 MCP Java SDK 2.2.0 이상에서만 동작합니다. 2027-01-01 기준 최신은 Spring AI 2.1.1과 2.0.4(둘 다 2026-12-17), MCP Java SDK 2.2.1(2026-12-10)입니다.
- 레거시(2025-11-25 이하)와 모던(2026-07-28)은 서로 호출할 수 없습니다. 모던 서버에서는 `McpSyncRequestContext` 대신 `McpModernRequestContext`와 `McpSyncNotifier`·`McpAsyncNotifier`를 씁니다.
- HTTP MCP 서버는 기본으로 인증 없이 `/mcp`를 열고 `Origin`도 검증하지 않습니다. 레거시는 `securityValidator(...)`와 `DefaultServerTransportSecurityValidator`, 모던은 `ServerHttpHeaderValidator` 빈으로 막습니다.
- `mcp-security`의 `McpServerOAuth2Configurer`는 WebMVC 전용이고 SSE·불투명 토큰을 지원하지 않습니다. `validateAudienceClaim(true)`와 명시적 `ResourceIdentifier.uri(...)`를 함께 설정해야 RFC 8707 감사 검증이 제대로 동작합니다.
- OAuth 2.0 클라이언트는 Authorization Code·Client Credentials·Hybrid 세 플로우를 제공하지만, 레거시 싱글턴 클라이언트의 `Mcp-Session-Id`는 사용자 경계가 아닙니다.

이전에 다룬 Spring AI·Spring Boot 4 실전 주제는 [Spring AI 2.0 Tool Calling + Structured Output 실무 패턴]({{ '/posts/spring-ai-2-tool-calling-structured-output/' | relative_url }}), [Spring Boot 4 마이그레이션 체크리스트]({{ '/posts/spring-boot-4-migration-checklist-jackson3-jspecify/' | relative_url }}), [Spring Boot 4 OpenTelemetry 스타터 실전 계측]({{ '/posts/spring-boot-4-opentelemetry-starter-observability/' | relative_url }}) 글에서 이어서 볼 수 있습니다.

## 참고 자료 및 출처

- [Spring AI Reference — Model Context Protocol (MCP)](https://docs.spring.io/spring-ai/reference/mcp/index.html)
- [Spring AI Reference — MCP Server Boot Starter](https://docs.spring.io/spring-ai/reference/mcp/server/index.html)
- [Spring AI Reference — Streamable-HTTP MCP Servers](https://docs.spring.io/spring-ai/reference/mcp/server/streamable-http.html)
- [Spring AI Reference — Stateless Streamable-HTTP MCP Servers](https://docs.spring.io/spring-ai/reference/mcp/server/stateless.html)
- [Spring AI Reference — STDIO and SSE MCP Servers](https://docs.spring.io/spring-ai/reference/mcp/server/stdio-sse.html)
- [Spring AI Reference — MCP 2026-07-28 ("Modern") Servers](https://docs.spring.io/spring-ai/reference/mcp/server/modern.html)
- [Spring AI Reference — MCP Client Boot Starter](https://docs.spring.io/spring-ai/reference/mcp/client/index.html)
- [Spring AI Reference — MCP Client Transports](https://docs.spring.io/spring-ai/reference/mcp/client/transports.html)
- [Spring AI Reference — MCP 2026-07-28 ("Modern") Connections](https://docs.spring.io/spring-ai/reference/mcp/client/modern.html)
- [Spring AI Reference — MCP Annotations](https://docs.spring.io/spring-ai/reference/mcp/annotations/index.html)
- [Spring AI Reference — MCP Server Annotations](https://docs.spring.io/spring-ai/reference/mcp/annotations/server.html)
- [Spring AI Reference — Special Parameters](https://docs.spring.io/spring-ai/reference/mcp/annotations/special-params.html)
- [Spring AI Reference — MCP Security](https://docs.spring.io/spring-ai/reference/mcp/security.html)
- [Spring AI Reference — MCP Changes in Spring AI 2.0](https://docs.spring.io/spring-ai/reference/upgrading/mcp-2-0.html)
- [Spring AI Reference — Upgrading to 2.1](https://docs.spring.io/spring-ai/reference/upgrading/spring-ai-2-1.html)
- [Spring AI Reference — Build and Use an MCP Server tutorial](https://docs.spring.io/spring-ai/reference/tutorials/mcp.html)
- [Spring AI Reference — Community Support](https://docs.spring.io/spring-ai/reference/integrations/community/index.html)
- [Spring Blog — Spring AI 2.1.0 GA and 2.0.3 GA Available Now (2026.11.20)](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/)
- [Spring Blog — Spring AI 2.0.0 GA available now (2026.06.12)](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now)
- [Spring Blog — Securing MCP Servers with Spring AI (2025.09.30)](https://spring.io/blog/2025/09/30/spring-ai-mcp-server-security/)
- [GitHub — spring-projects/spring-ai v2.1.0 release](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0)
- [GitHub — spring-projects/spring-ai v2.1.1 release](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.1)
- [GitHub — spring-projects/spring-ai v2.0.3 release](https://github.com/spring-projects/spring-ai/releases/tag/v2.0.3)
- [GitHub — spring-projects/spring-ai issue #5373 (stateless 모드에서 컨텍스트 파라미터 도구 스킵)](https://github.com/spring-projects/spring-ai/issues/5373)
- [GitHub — spring-ai-community/mcp-security](https://github.com/spring-ai-community/mcp-security)
- [GitHub — mcp-security 0.2.0 MCP Server Security 문서](https://github.com/spring-ai-community/mcp-security/blob/main/docs/0.2.0/mcp-server.md)
- [GitHub — mcp-security 0.1.15 MCP Server Security 문서](https://github.com/spring-ai-community/mcp-security/blob/main/docs/0.1.15/mcp-server.md)
- [GitHub — mcp-security v0.2.0 release](https://github.com/spring-ai-community/mcp-security/releases/tag/v0.2.0)
- [Model Context Protocol — Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [Model Context Protocol — Specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)
- [Model Context Protocol — Authorization (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html)
- [GitHub — modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk)
- [GitHub — MCP Java SDK v2.2.0 release](https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.2.0)
- [GitHub — MCP Java SDK docs/server-modern.md](https://github.com/modelcontextprotocol/java-sdk/blob/main/docs/server-modern.md)
- [GitHub — MCP Java SDK docs/server.md](https://github.com/modelcontextprotocol/java-sdk/blob/main/docs/server.md)
- [GitHub — MCP Java SDK docs/client-modern.md](https://github.com/modelcontextprotocol/java-sdk/blob/main/docs/client-modern.md)
- [javadoc.io — DefaultServerTransportSecurityValidator (mcp-core 2.2.0)](https://javadoc.io/static/io.modelcontextprotocol.sdk/mcp-core/2.2.0/io/modelcontextprotocol/server/transport/DefaultServerTransportSecurityValidator.html)
- [javadoc.io — WebMvcStreamableServerTransportProvider.Builder (Spring AI 2.1.1)](https://docs.spring.io/spring-ai/docs/current/api/org/springframework/ai/mcp/server/webmvc/transport/WebMvcStreamableServerTransportProvider.Builder.html)
- [Spring Security Reference — OAuth 2.0 Resource Server](https://docs.spring.io/spring-security/reference/7.0/servlet/oauth2/resource-server/index.html)
- [Maven Central — spring-ai-bom maven-metadata.xml](https://repo1.maven.org/maven2/org/springframework/ai/spring-ai-bom/maven-metadata.xml)
- [Maven Central — mcp-core maven-metadata.xml](https://repo1.maven.org/maven2/io/modelcontextprotocol/sdk/mcp-core/maven-metadata.xml)

*위 외부 링크는 2027년 1월 1일 모두 HTTP 200 응답을 확인했습니다. 버전·기본값은 2027년 1월 1일 기준 Spring AI 2.1.1 문서와 Maven Central 메타데이터를 따랐으며, Spring AI 2.0.x에서는 `MODERN` 관련 속성·타입이 없습니다.*
