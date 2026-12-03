---
title: Adobe Commerce Optimizer에 대한 구매자 인증 설정
description: OAuth 2.0 인증 서버 및 클라이언트를 MCP 레지스트리에 등록하고, 로그인 결과를 MCP 인증 서버에 전달하고, 사용자 지정 도구에서 [!DNL Adobe Commerce Optimizer]에 구매자 로그인을 요청하도록 합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# [!DNL Adobe Commerce Optimizer]에 대한 쇼핑객 인증 설정

쇼퍼 인증을 사용하면 AI 에이전트가 로그인한 쇼퍼를 대신하여 사용자 지정 도구를 호출할 수 있습니다. [!DNL Adobe Commerce Optimizer]에 구매자가 **자신의** OAuth 2.0 인증 서버에 로그인합니다.

- Adobe은 쇼핑객의 비밀번호를 절대 보지 않습니다.
- Adobe은 구매자 토큰을 획득, 암호화, 저장 및 새로 고칩니다. 상담원은 쇼핑객 토큰을 받지 않습니다. 로그인 링크만 받습니다.
- 사용자 지정 도구는 `X-Tool-Authorization` 헤더에서 구매자의 액세스 토큰을 받고 API에 대한 다른 요청처럼 유효성을 검사합니다.

이 페이지는 판매자를 위한 것입니다. 에이전트 빌더는 [구매자 인증을 위한 AI 에이전트를 설정합니다](aco-agent.md) 후에 수행합니다.

## 구성 요소 {#components}

| 구성 요소 | 소유자 | 역할 |
| --- | --- | --- |
| 구매자 MCP 서버 | Adobe | 에이전트가 호출하는 `/mcp` 끝점입니다. 에이전트를 인증하고, 사용자 정의 도구를 호출하고, MCP 인증 서버에 구매자 토큰을 요청합니다. |
| MCP 레지스트리 | Adobe | OAuth 2.0 서버 및 클라이언트 등록, 사용자 지정 도구 런타임 및 에이전트 등록을 저장합니다. 이 API를 GraphQL API라고 합니다. |
| MCP 인증 서버 | Adobe | 인증 서버에 대해 PKCE를 사용하여 OAuth 2.0 인증 코드 흐름을 실행하고, 구매자 토큰을 저장, 암호화 및 새로 고치고, 에이전트에게 알립니다. |
| OAuth 2.0 인증 서버 | 판매자 | 구매자에 로그인하고 MCP 인증 서버에 토큰을 발급합니다. |
| 리디렉션 페이지(`redirect_uri`) | 판매자 | 로그인 후 인증 코드와 상태를 수신하고 MCP 인증 서버에 전달하며 쇼핑객에게 결과를 알려줍니다. |
| AI 에이전트 | 에이전트 빌더 | 쇼핑객 MCP 서버를 호출하고, 쇼핑객에게 로그인을 보내고, 알림을 받고, 다시 시도합니다. |

## 작동 방식 {#how-it-works}

1. 에이전트가 에이전트 자격 증명과 구매자의 세션 ID(`X-Session-Id`)를 사용하여 `/mcp`에서 사용자 지정 도구 중 하나를 호출합니다.
1. 구매자 MCP 서버는 사용자 정의 도구 런타임을 호출합니다. 호출에는 쇼퍼 토큰이 없으므로 런타임에서 HTTP `401`에 응답합니다.
1. 구매자 MCP 서버가 MCP 인증 서버에 이 테넌트, 에이전트 및 세션에 대한 토큰을 요청합니다. 아직 존재하지 않으므로 도구는 로그인 링크(`authorizationUrl`)와 함께 `auth_required`을(를) 반환합니다.
1. 상담원은 인증 서버에 로그인하고 동의하는 구매자에 대한 링크를 표시합니다.
1. 인증 서버에서 구매자를 `redirect_uri`(으)로 리디렉션합니다. 백엔드는 변경되지 않은 쿼리 문자열을 MCP 인증 서버 콜백에 전달합니다.
1. MCP 인증 서버는 토큰 끝점에서 코드를 교환하고 토큰을 저장하고 에이전트의 웹후크(`AUTHORIZED`)에 알립니다.
1. 에이전트는 동일한 `X-Session-Id`을(를) 사용하여 동일한 도구 호출을 다시 시도합니다. 구매자 MCP 서버가 `X-Tool-Authorization: Bearer <shopper-access-token>`(으)로 런타임을 다시 호출합니다. 런타임에서 토큰의 유효성을 검사하고 결과를 반환합니다.

나중에 동일한 세션 ID를 사용하여 를 호출하면 토큰을 재사용합니다. 서버에서 새로 고침 토큰을 발행하면 MCP 인증 서버가 액세스 토큰을 자동으로 새로 고침하므로 구매자가 다시 로그인할 필요가 없습니다.

>[!NOTE]
>
>쇼퍼 토큰은 테넌트 1명, 에이전트 1명, 쇼퍼 세션 1명에 바인딩됩니다.

## 시작하기 전에 {#before-you-begin}

- [!DNL Adobe Commerce Optimizer] 인스턴스가 Shopper MCP 서버에 온보딩되었습니다. [조기 액세스](../early-access.md)를 참조하세요.
- PKCE(`S256`) 및 비밀 클라이언트(HTTP Basic 클라이언트 인증)를 사용한 인증 코드 부여를 지원하는 쇼핑객용 OAuth 2.0 인증 서버가 있습니다.
- 리디렉션 페이지를 호스팅할 수 있는 공개 HTTPS 웹 사이트가 있습니다.
- 사용자 지정 도구 런타임을 배포했습니다. [사용자 지정 도구 서버 만들기](../custom-tools/create-server.md)를 참조하십시오.
- Adobe이 IMS 서비스 토큰을 가져오기 위해 제공하는 OAuth 서버 간 자격 증명이 있습니다. 이 토큰을 MCP 레지스트리 및 MCP 인증 서버 콜백으로 보냅니다.

### 필수 정보 {#required-information}

| 정보 | 설명 | 예 |
| --- | --- | --- |
| 임차인 ID | 에이전트가 `X-Environment-Id`에서 전송하는 [!DNL Adobe Commerce Optimizer] 인스턴스의 인스턴스 ID입니다. 모든 등록에서 동일한 값을 사용합니다. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| ID 보기 | [!DNL Adobe Commerce Optimizer] 보기 식별자(`X-View-Id`)입니다. | `<your-view-id>` |
| Storefront URL | 상점 앞(`websiteUrl`)의 공개 HTTPS URL입니다. | `https://www.example.com` |
| 인증 끝점 | 쇼핑객이 로그인하는 HTTPS URL입니다. | `https://login.example.com/oauth2/authorize` |
| 토큰 엔드포인트 | 토큰을 발급하는 HTTPS URL로서, 인터넷에서 접근 가능합니다. | `https://login.example.com/oauth2/token` |
| 클라이언트 ID 및 클라이언트 암호 | 구매자 MCP 서버에 대한 인증 서버에서 생성하는 기밀 클라이언트입니다. | `smcp-client` |
| 리디렉션 URI | 로그인 후 쇼핑객을 받는 사이트의 페이지입니다. [6단계](#redirect-page)를 참조하세요. | `https://www.example.com/oauth/smcp-callback` |
| 범위(선택 사항) | 사용자 지정 도구에 필요한 OAuth 2.0 범위입니다. | `openid orders:read` |
| 런타임 URL | [!DNL Adobe I/O Runtime]에서 사용자 지정 도구 런타임의 MCP 끝점입니다. [2단계](#custom-tools)를 참조하세요. | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| IMS 서비스 자격 증명 | MCP 레지스트리 및 MCP 인증 서버 콜백을 호출하기 위한 OAuth 서버 간 자격 증명입니다. | Adobe 제공 |

### 환경별 엔드포인트 {#endpoints}

| 서비스 | 프로덕션 | 샌드박스 |
| --- | --- | --- |
| 구매자 MCP 서버(에이전트) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| MCP 레지스트리 GraphQL API | EU: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP 인증 서버 콜백 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>샌드박스 환경에서 시작합니다. 등록은 환경마다 다릅니다. 라이브 준비가 되면 프로덕션에서 반복하십시오.

## 1단계: IMS 서비스 토큰 가져오기 {#ims-token}

Adobe이 [!DNL Adobe Developer Console]에서 제공하는 OAuth 서버 간 자격 증명으로 토큰을 요청합니다.

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

`Authorization: Bearer` 헤더에 토큰을 사용하여 모든 MCP 레지스트리 요청을 GraphQL `POST`(으)로 환경의 레지스트리에 보냅니다. 액세스 권한을 확인하려면 다음을 실행하십시오.

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

[3단계](#register-server)에서 인증 서버를 등록할 때까지 응답은 `null`을(를) 반환합니다. 비밀을 인라인이 아닌 GraphQL 변수로 전달합니다.

## 2단계: 사용자 정의 도구 등록 {#custom-tools}

사용자 지정 도구만 [!DNL Adobe Commerce Optimizer]에 구매자 로그인을 요청할 수 있습니다. 먼저 사용자 지정 도구 런타임의 MCP 끝점을 등록합니다.

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

레지스트리는 사용자가 제공한 정확한 URL을 사용하며 `/mcp`을(를) 추가하지 않습니다. 도구 변경 내용을 배포한 후 `refreshCustomTools(tenantId: "<tenant-id>")`을(를) 호출합니다.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## 3단계: OAuth 2.0 인증 서버 준비 {#prepare-server}

인증 서버에서 구매자 MCP 서버용 **기밀 클라이언트**&#x200B;를 만들고 다음 요구 사항을 확인하십시오.

| 요구 사항 | 세부 사항 |
| --- | --- |
| 인증 끝점 | PKCE `S256`에서 `response_type=code`을(를) 지원하는 절대 `https://` URL입니다. MCP 인증 서버가 추가하는 매개 변수(`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`)가 이미 없어야 하며 조각(`#`)을 포함해서는 안 됩니다. |
| 리디렉션 URI | 리디렉션 페이지([6](#redirect-page)단계)는 [5](#register-client)단계에서 등록하는 것과 정확히 같습니다. |
| 토큰 엔드포인트 | 공개 호스트의 절대 `https://` URL입니다. 비공개, 루프백, 링크 로컬 또는 기타 예약된 주소로 확인되는 호스트는 거부됩니다. `grant_type=authorization_code`(`code`, `redirect_uri` 및 `code_verifier` 포함) 및 `grant_type=refresh_token`에 대한 양식 본문으로 HTTP 기본 클라이언트 인증(`client_secret_basic`)을 허용합니다. 5초 이내에 응답합니다. |
| 토큰 응답 | 비어 있지 않은 `access_token` 및 `token_type` `Bearer`을(를) 포함합니다. 토큰이 만료되기 5분 전에 새로 고침되므로 `expires_in`은(는) 5분 이상이어야 합니다. `expires_in`이(가) 없으면 30분이 사용됩니다. `refresh_token`은(는) 선택 사항이지만 권장됨: 이 옵션을 사용하지 않으면 액세스 토큰이 만료될 때 쇼핑객이 다시 로그인합니다. `scope`은(는) 선택 사항이며, 존재하는 경우 공백으로 구분된 문자열이어야 합니다. 부여된 범위는 해당 범위에서 읽히거나 액세스 토큰(JWT)의 `scope` 클레임에서 읽힙니다. 서버에서 요청한 범위보다 적은 범위를 부여하면 부여된 범위로만 로그인이 성공합니다. |
| 범위(선택 사항) | `scopes_supported`을(를) 사용하여 `https://<storefront-host>/.well-known/oauth-authorization-server`에 인증 서버 메타데이터(RFC 8414)를 게시합니다. 범위를 등록할 때 레지스트리는 범위를 읽습니다([단계 5](#register-client)). 인증 서버가 Storefront가 아닌 다른 도메인에서 실행되는 경우 Storefront CDN에서 인증 서버로 `/.well-known/oauth-authorization-server`을(를) 라우팅합니다. |

## 4단계: OAuth 2.0 인증 서버 등록 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| 필드 | 필수 | 메모 |
| --- | --- | --- |
| `tenantId` | 예 | 테넌트 ID(`X-Environment-Id`)입니다. |
| `authorizationEndpoint` | 예 | 절대 `https://` URL. [3단계](#prepare-server)를 참조하세요. |
| `tokenEndpoint` | 예 | 공개 호스트의 절대 `https://` URL입니다. [3단계](#prepare-server)를 참조하세요. |
| `type` | `storefronts` 사용 | `ACO` |
| `storefronts` | 범위를 사용하는 경우 | [!DNL Adobe Commerce Optimizer] 보기당 하나의 항목입니다. 각 항목에는 `viewId`이(가) 필요합니다. 모든 URL은 절대 `https://` URL입니다. `websiteUrl`이(가) 있는 첫 번째 상점 전면은 범위 메타데이터를 읽는 데 사용됩니다. |
| `customerAccountType` | 아니요 | `GLOBAL` 또는 `WEBSITE`: 고객 계정을 공유하는 방법입니다. |

>[!CAUTION]
>
>동일한 테넌트에 대해 다시 등록하면 `createdAt`을(를) 제외한 모든 필드가 바뀝니다. 제외하는 필드는 지워지므로 항상 전체 등록을 보냅니다.

## 5단계: OAuth 2.0 클라이언트 등록 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri`은(는) Adobe URL이 아닌 **내** 리디렉션 페이지([6](#redirect-page)단계)입니다. 인증 서버의 클라이언트에 대해 구성된 리디렉션 URI와 일치해야 합니다.
- 클라이언트 암호는 저장되기 전에 암호화되며 반환되거나 기록되지 않습니다.
- `scopes`은(는) 선택 사항입니다. 각 범위는 인쇄 가능한 ASCII 문자 1-256개이며 공백, `"` 및 `\`은(는) 제외합니다. 최대 50개의 고유한 범위를 등록할 수 있습니다. 중복 항목은 제거되고 범위는 대/소문자를 구분합니다. 서버를 먼저 등록([단계 4](#register-server))하고 상점 `websiteUrl`: 모든 범위는 `https://<websiteUrl-host>/.well-known/oauth-authorization-server`의 `scopes_supported`에 나열되어야 하며, 이 값은 5초 제한 시간으로 읽으며 리디렉션 없이 읽습니다.
- 범위는 클라이언트 ID별로 고정됩니다. 변경하려면 인증 서버에서 새 클라이언트를 만들고 클라이언트 ID와 암호를 등록하십시오.

### 레지스트리 오류 {#registry-errors}

| 코드 | 의미 | 할 일 |
| --- | --- | --- |
| `BAD_REQUEST` | 필드가 누락되었거나 잘못되었습니다. 예를 들어 `https` URL, 잘못된 범위 또는 지원되지 않는 범위가 아닙니다. 메시지의 이름은 비밀이 아닌 필드로 지정됩니다. | 필드를 수정하고 요청을 다시 보냅니다. 저장된 항목이 없습니다. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` 또는 다른 서버 오류가 발생했습니다. | 나중에 다시 시도하십시오. 다시 시도하는 것이 안전합니다. |

## 6단계: 리디렉션 페이지 호스팅 {#redirect-page}

로그인 후 인증 서버는 `code` 및 `state` 또는 `error` 및 `state`을(를) 사용하여 구매자의 브라우저를 `redirect_uri`(으)로 리디렉션합니다. **서버**&#x200B;에서 페이지는 다음을 수행해야 합니다.

1. 쿼리 문자열 **unchanged**&#x200B;을(를) `Authorization: Bearer <ims-service-token>`을(를) 사용하여 MCP 인증 서버 콜백 `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`에 전달합니다.
1. URL이 **no** `code` 또는 `state`인 결과 페이지로 브라우저(`302`)를 리디렉션하고 결과를 기반으로 메시지를 표시합니다. 구매자를 위한 [메시지](#shopper-messages)를 참조하세요. 쇼핑객이 결과 페이지를 새로 고치면 콜백이 다시 전송되지 않습니다.

예제 리디렉션 핸들러(Node.js 및 Express):

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### 콜백 응답 {#callback-responses}

| 상황 | HTTP | 응답 | 의미 |
| --- | --- | --- | --- |
| 로그인됨 | `200` | `{"status":"AUTHORIZED"}` | 토큰이 저장되고 에이전트에게 알림이 전송됩니다. |
| 구매자 또는 인증 서버가 요청을 거부했습니다. | `200` | `{"status":"DENIED","error":"access_denied"}`(예) | 아무것도 저장되지 않고 에이전트에게 알립니다. `error`은(는) 서버가 반환한 OAuth 2.0 오류 코드입니다. 코드가 표준 OAuth 2.0 오류가 아닌 경우 생략됩니다. |
| 서버가 요청한 범위보다 적은 범위를 부여합니다. | `200` | `{"status":"AUTHORIZED"}` | 토큰은 부여된 범위와만 함께 저장되고 에이전트에게 알림이 전송됩니다. 사용자 지정 도구는 누락된 범위가 필요한 호출을 처리합니다([7](#custom-tool-responses)단계). 서버가 이 클라이언트에 부여하는 범위를 확인하십시오. |
| 누락, 반복 또는 추가 `code` 또는 `error` | `400` | `invalid_request` | 원래 쿼리 문자열을 변경하지 않고 전달합니다. |
| 알 수 없음, 만료 또는 사용 상태 | `400` | `invalid_state` | 로그인 링크는 10분 동안 유효하며 한 번 사용할 수 있습니다. 새 로그인을 시작합니다. |
| 토큰 종단점이 코드를 거부했습니다. | `400` | `invalid_grant` | 새 로그인을 시작합니다. |
| 클라이언트가 잘못 구성됨 | `502` | `server_error` | 등록 또는 인증 서버를 수정한 다음 새 로그인을 시작합니다. [문제 해결](#troubleshooting)을 참조하세요. |
| 종속성을 사용할 수 없음 | `503` | `temporarily_unavailable` | 새 로그인을 시작합니다. 다시 시도에서 `invalid_state`을(를) 반환하는 경우 이 시도가 이미 사용되었습니다. |

오류 응답(`4xx` 및 `5xx`)은 JSON, `{"error": "<code>", "error_description": "..."}`입니다. 이 표에서는 `error` 코드를 보여 줍니다.

### 쇼핑객을 위한 메시지 {#shopper-messages}

모든 결과에 대해 쇼핑객에게 메시지를 표시합니다.

| 결과 | 콜백 응답 | 제안 메시지 |
| --- | --- | --- |
| 로그인됨 | `"status": "AUTHORIZED"` | 로그인되었습니다. 대화로 돌아가시면 됩니다. |
| 거부됨 | `"status": "DENIED"` | 액세스가 거부되었습니다. 대화에서 다시 시도할 수 있습니다. |
| 링크가 만료되었거나 이미 사용됨 | `"error": "invalid_state"` | 이 링크는 만료되었거나 이미 사용 중입니다. 대화에서 새 이름을 요청합니다. |
| 기타 오류 또는 응답 없음 | 기타 오류 또는 시간 초과 | 로그인을 완료할 수 없습니다. 대화에서 다시 시도하십시오. |

## 7단계: 사용자 정의 도구에서 구매자 로그인을 요청하도록 만들기 {#custom-tool-responses}

구매자 MCP 서버의 각 요청에 다음과 같이 답변합니다.

| 요청 | 다음으로 응답 |
| --- | --- |
| `initialize`, `tools/list` | 정상적인 반응입니다. `initialize`의 `401`은(는) 쇼핑객 MCP 서버의 서비스 자격 증명이 거부되었음을 의미합니다.`401` |
| `X-Tool-Authorization`이(가) 없거나 토큰이 올바르지 않거나 만료된 도구 `tools/call` | HTTP 상태 `401`. 그런 다음 구매자 MCP 서버가 구매자 로그인을 시작합니다. |
| `tools/call`(`X-Tool-Authorization: Bearer <shopper-access-token>` 포함) | 인증 서버(서명 또는 자체 검사, 만료, 대상 및 범위)에 대해 토큰의 유효성을 검사하고, 그로부터 구매자를 식별하고, 결과를 반환합니다. |
| 도구에 필요한 범위가 없는 올바른 토큰이 있는 `tools/call` | 누락된 권한을 설명하는 일반적인 도구 결과입니다. 다시 로그인하면 동일한 범위가 부여되므로 `401`에 답하지 마십시오. |
| 쇼핑객이 필요하지 않은 도구의 경우 `tools/call` | 정상적인 결과입니다. |

>[!IMPORTANT]
>
>도구 인수가 아닌 검증된 토큰에서만 구매자를 식별합니다. 토큰으로 다시 시도할 때 런타임에서 `401`에 계속 응답하면 에이전트는 새 로그인 링크가 아닌 `auth_unavailable`을(를) 받습니다.

## 8단계: 설정 확인 {#verify}

1. 서버 등록을 쿼리하고 엔드포인트와 스토어를 확인합니다.

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. 범위를 사용하는 경우 `https://<storefront-host>/.well-known/oauth-authorization-server`에 나열되어 있는지 확인하십시오.

1. 에이전트 빌더를 사용하여 샌드박스에서 엔드 투 엔드 테스트를 실행합니다.

   1. 새 `X-Session-Id`(으)로 쇼핑객이 필요한 사용자 지정 도구를 호출합니다. `auth_required`이(가) 필요합니다.
   1. 브라우저에서 `authorizationUrl`을(를) 열고 테스트 구매자로 로그인합니다.
   1. 리디렉션 페이지에 성공 메시지가 표시되고 콜백에서 `AUTHORIZED`을(를) 반환했는지 확인합니다.
   1. 에이전트의 웹후크가 동일한 `state`을(를) 사용하여 `{"status": "AUTHORIZED"}`을(를) 수신하는지 확인하십시오.
   1. 동일한 `X-Session-Id`(으)로 도구 호출을 다시 시도하십시오. 쇼핑객의 데이터를 예상합니다.
   1. 나중에 동일한 `X-Session-Id`(으)로 도구를 다시 호출합니다. 새 로그인이 필요하지 않습니다.

   런타임에서 다시 시도 시에만 `X-Tool-Authorization`을(를) 받으며 에이전트에는 쇼핑객 토큰이 표시되지 않습니다.

## 등록 유지 {#maintain}

| 작업 | 방법 |
| --- | --- |
| 클라이언트 암호 회전(1년에 한 번 권장) | &#x200B;1. 인증 서버의 클라이언트에 새 암호를 추가하고 이전 암호를 유지합니다.<br>2. 이 테이블 뒤에 표시된 대로 `rotateOAuth2ClientSecret`을(를) 호출합니다. 이전 암호는 7일 동안 대체 암호로 사용됩니다.<br>3. 7일 이내에 인증 서버에서 이전 암호를 제거합니다. |
| 범위 변경 | 인증 서버에 새 클라이언트를 만들고 클라이언트 ID와 암호를 등록합니다([5단계](#register-client)). 이전 클라이언트에 발급된 토큰은 만료될 때까지 계속 작동합니다. |
| 엔드포인트 또는 상점 업데이트 | 전체 입력([단계 4](#register-server))으로 다시 등록하십시오. |
| 쇼핑객 인증 제거 | 이 표 다음에 표시된 대로 삭제 돌연변이를 호출합니다. |

클라이언트 암호 회전:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

쇼핑객 인증 및 사용자 지정 도구 등록 제거:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## 제한 및 시간 초과 {#limits}

| 항목 | 값 |
| --- | --- |
| 로그인 링크(`state`) | 10분 동안 유효합니다. 한 번 사용할 수 있습니다. |
| 액세스 토큰 새로 고침 | 만료 5분 전. `expires_in` 없이 30분을 가정합니다. |
| 새로 고침 토큰 유지 | 마지막으로 저장한 후 365일. |
| 토큰 엔드포인트 | 요청당 5초. 공개 호스트에 있어야 합니다. |
| 순환 후 클라이언트 암호 | 이전 비밀은 7일 동안 대체 비밀로 유지됩니다. |
| 범위 | 각각 1~256자인 최대 50개의 고유한 범위. |
| 사용자 정의 도구 검색 | 15초, 응답당 4MB, 총 8MB 및 1,000개의 툴 |

## 문제 해결 {#troubleshooting}

| 문제 | 솔루션 |
| --- | --- |
| `BAD_REQUEST`(으)로 범위를 등록하지 못했습니다. | 먼저 `websiteUrl`이(가) 있는 상점 첫 화면에서 서버를 등록합니다. `https://<websiteUrl-host>/.well-known/oauth-authorization-server`은(는) 리디렉션 없이 5초 이내에 응답해야 하며 `scopes_supported`에 모든 범위를 나열해야 합니다. 범위가 다른 동일한 클라이언트 ID의 등록은 거부됩니다. 새 클라이언트를 사용합니다. |
| 콜백이 `502` `server_error`을(를) 반환합니다. | 클라이언트 등록 또는 인증 서버가 잘못 구성되었습니다. 클라이언트 ID와 암호가 인증 서버와 일치하는지, 토큰 끝점이 공개 상태이고 `access_token`, `token_type` `Bearer` 및 5분 이상 `expires_in`에 응답하는지 확인하십시오. |
| 에이전트가 로그인 링크 대신 `auth_unavailable`을(를) 가져옵니다. | 인증 서버([4](#register-server)단계)와 클라이언트([5](#register-client)단계)가 모두 이 테넌트에 대해 등록되어 있고 인증 끝점에 조각(`#`)이 없고 `client_id` 또는 `scope`과(와) 같은 OAuth 2.0 매개 변수가 이미 포함되어 있지 않은지 확인하십시오. 다시 시도할 때 런타임에서 쇼퍼 토큰을 수락하는지 확인하십시오. |
| 콜백이 `invalid_state`을(를) 반환합니다. | 링크가 만료(10분)되었거나, 이미 사용되었거나, 요청이 두 번 전달되었습니다. 에이전트가 도구를 다시 호출하여 새 링크를 가져오도록 합니다. |

### FAQ {#faq}

**상담원이 쇼핑객의 암호나 토큰을 확인했습니까?**

아니. 구매자가 인증 서버에 로그인합니다. Adobe은 암호화된 토큰을 저장하고 사용자 지정 도구로만 전송합니다.

**구매자 로그인을 요청하는 도구는 무엇입니까?**

`tools/call`에서 HTTP `401`에 응답하는 사용자 지정 도구만 해당됩니다. [7단계](#custom-tool-responses)를 참조하세요.

**새로 고침 토큰이 필요합니까?**

아니요, 하지만 이 기능이 없으면 액세스 토큰이 만료될 때마다 쇼핑객이 다시 로그인합니다.

**토큰 끝점이 개인 네트워크에 있을 수 있습니까?**

아니. 공용 주소로만 확인하고 `https://`을(를) 사용하고 인터넷에서 연결할 수 있어야 합니다.

## 다음 단계 {#next-step}

테넌트 ID, 보기 ID 및 Shopper MCP 서버 엔드포인트를 [구매자 인증을 위한 AI 에이전트 설정](aco-agent.md)을(를) 따르는 에이전트 빌더와 공유합니다.
