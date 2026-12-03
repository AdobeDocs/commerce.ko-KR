---
title: 사용자 정의 도구 정의
description: 도구 스키마, 인증된 플래그, 예제 도구 및 지침을 포함하여 Shopper MCP Server 사용자 지정 도구 서버에 대한 사용자 지정 도구를 정의합니다.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# 사용자 정의 도구 정의

스키마와 핸들러를 사용하여 `actions/mcp-tool/tools.js`에서 각 사용자 지정 도구를 정의한 다음 `TOOLS` 배열에 추가하십시오. 시작하기 전에 [사용자 지정 도구 서버를 만듭니다](create-server.md).

## 도구 정의 필드 {#fields}

| 필드 | 유형 | 필수 | 설명 |
| --- | --- | --- | --- |
| `name` | 문자열 | 예 | `tools/call`에서 사용하는 이름입니다. |
| `title`, `description` | 문자열 | 아니요 | AI 모델과 클라이언트에 표시됩니다. 명확한 설명은 모델이 도구를 선택하는 데 도움이 됩니다. |
| `inputSchema` | 조드 생모양 | 아니요 | 도구 인수. SDK은 이러한 유효성을 검사하고 스키마를 JSON 스키마로 게시합니다. |
| `annotations` | 오브젝트 | 아니요 | 표준 MCP 힌트(예: `readOnlyHint`). |
| `authenticated` | 부울 | 아니요(기본값: `false`) | `true`일 때 처리기가 호출자의 `{ token, clientId, scopes }`을(를) `auth`(으)로 수신합니다. [인증된 플래그](#authenticated)를 참조하세요. |
| `handler` | 함수 | 예 | `({ args, auth, logger }) => CallToolResult` |

## 예: 사용자 지정 백엔드 호출 {#example}

다음 도구는 제품 SKU에 대한 사용자 지정 비즈니스 속성을 조회합니다. 백엔드 호출을 고유한 논리로 바꿉니다.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

`TOOLS`에 도구를 추가한 후 `tools/list`에서 다음 형식으로 게시합니다.

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## 인증된 플래그 {#authenticated}

`authenticated` 필드는 처리기가 호출자의 인증 컨텍스트를 수신하는지 여부를 제어합니다.

- `authenticated`이(가) `true`인 경우 사용자 지정 도구 서버가 호출자의 `{ token, clientId, scopes }`을(를) `auth`(으)로 처리기에 전달합니다.
- `authenticated`이(가) `false`이거나 생략된 경우 핸들러가 인증 컨텍스트를 받지 않습니다.
- 서버는 정의를 로드할 때 부울이 아닌 값을 거부합니다.

사용자 지정 도구 서버는 항상 `tools/list`의 플래그를 `_meta.authenticated`(으)로 게시하며 값은 `true` 또는 `false`입니다. 이것은 호출자의 인증 헤더를 전달해야 하는 도구를 구매자 MCP 서버에 알려줍니다. MCP SDK은 사용자 지정 데이터를 위해 `_meta`을(를) 예약하므로 `client.listTools()`과(와) 같은 SDK 클라이언트가 필드를 유지합니다.

>[!IMPORTANT]
>
>도구의 `authenticated` 플래그를 `false`(으)로 설정하면 해당 처리기가 호출자의 인증 컨텍스트를 수신하지 않습니다. 도구를 공개하지 않습니다: 모든 MCP POST 요청에는 여전히 IMS 인증이 필요합니다.

## 예제 도구 {#example-tools}

생성된 `tools.js` 파일에는 모델 및 연기 테스트 대상으로 사용할 수 있는 두 가지 예제가 포함되어 있습니다.

| 도구 | `authenticated` | 설명 |
| --- | --- | --- |
| `currentDate` | `false` | 런타임 시계에서 현재 날짜 및 시간을 반환합니다(선택적 IANA 시간대 형식 지정)(예: `Europe/Bucharest`). 기본 시간대는 UTC입니다. |
| `whoAmI` | `true` | 호출자의 IMS 클라이언트 ID, 사용자 ID, 토큰 유형 및 만료를 반환합니다. 토큰 자체를 반환하지 않습니다. 예가 활성화되면 포함됩니다. |

## 지침 {#guidelines}

- `auth.token`을(를) 다른 API로 전달하는 도구와 같이 호출자의 ID가 필요한 도구에 대해서만 `authenticated: true`을(를) 설정합니다.
- `auth.token`을(를) 기록하거나 반환하지 마십시오.
- 처리기에서 런타임 측 암호를 사용하려면 해당 암호를 `app.config.yaml`에 동작 입력으로 추가하고 동작 매개 변수에서 읽습니다.

## 다른 작업 보호 {#protect-action}

동일한 IMS 보호를 프로젝트의 다른 작업에 적용하려면 해당 처리기를 미들웨어 체인으로 래핑합니다.

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## 테스트 및 재배포 {#redeploy}

1. 생성된 테스트를 모델로 사용하여 `test/`에서 도구에 대한 단위 테스트를 추가합니다.
1. `npm test` 및 `npm run lint` 실행
1. `aio app deploy` 실행.
1. 서버가 이미 등록된 경우 [등록을 새로 고칩니다](register.md#manage). 따라서 Shopper MCP 서버가 변경된 도구 정의를 선택합니다.

## 다음 단계 {#next-step}

[사용자 정의 도구 등록](register.md)
