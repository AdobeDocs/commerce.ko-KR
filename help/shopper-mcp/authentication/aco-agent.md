---
title: Adobe Commerce Optimizer에서 쇼핑객 인증을 위한 AI 에이전트 설정
description: MCP 레지스트리를 사용하여 AI 에이전트를 온보딩하고, 구매자 MCP 서버로 에이전트 자격 증명과 구매자 세션을 보내고, 로그인 요청을 처리하고, 웹후크 알림을 받고, [!DNL Adobe Commerce Optimizer] 판매자에 대한 도구 호출을 다시 시도합니다.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# 쇼핑객 인증을 위한 AI 에이전트 설정

이 안내서를 사용하여 [!DNL Adobe Commerce Optimizer] 판매자의 구매자 MCP 서버를 호출하는 AI 에이전트에 구매자 로그인을 추가하십시오. 에이전트를 온보딩하고 자격 증명과 쇼핑객 세션 ID를 요청에 포함하는 방법을 알아봅니다. 이 안내서에서는 로그인 요청 처리, 알림 수신 및 다시 시도 호출 방법에 대해서도 설명합니다

흐름이 작동하는 방식과 판매자가 설정하는 방법은 [작동 방법](aco-merchant.md#how-it-works)을 참조하세요.

## 시작하기 전에 {#before-you-begin}

- Adobe이 MCP 레지스트리 API에 대한 IMS 서비스 토큰을 가져오기 위해 제공하는 OAuth 서버 간 자격 증명이 있습니다. [IMS 서비스 토큰 가져오기](aco-merchant.md#ims-token)를 참조하세요.
- Webhook 알림을 받을 수 있는 공개 HTTPS 끝점이 있습니다.
- 비밀 관리자와 같은 비밀(에이전트 API 키)을 저장할 위치가 있습니다.
- 판매자의 테넌트 ID(`X-Environment-Id`)와 보기 ID(`X-View-Id`)가 있습니다.

구매자 MCP 서버 및 MCP 레지스트리 URL에 대해서는 [끝점 가져오기](../connect.md#get-endpoint) 및 [지역 및 환경별 끝점 가져오기](../connect.md#endpoints)를 참조하십시오.

## 1단계: 에이전트 등록 {#register-agent}

Webhook URL을 사용하여 MCP 레지스트리에서 `onboardAgent`을(를) 호출합니다.

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl`은(는) 공개 호스트의 절대 `https://` URL이며 최대 2,048자입니다. [4단계](#webhook)를 참조하세요.
- 응답에 `agentId` 및 `apiKey`(64개의 소문자 16진수 문자)가 포함되어 있습니다. 항상 반환된 대로 키를 정확히 전송하십시오.
- 대행자 등록은 한 상인에 연결되어 있지 않습니다. 모든 [!DNL Adobe Commerce Optimizer] 테넌트에 대해 동일한 자격 증명을 사용합니다.

>[!WARNING]
>
>API 키는 한 번만 표시됩니다. 비밀 관리자에 저장합니다. 소스 제어, URL 또는 로그에 넣지 마십시오.

## 2단계: 에이전트 자격 증명 및 쇼핑객 세션 보내기 {#headers}

구매자 MCP 서버 호출마다 다음 헤더를 보냅니다.

| 머리글 | 필수 | 값 |
| --- | --- | --- |
| `X-Agent-ID` | 항상 | 내 `agentId`. |
| `X-Agent-Key` | 항상 | 등록 시 반환된 대로 정확히 `apiKey`입니다. |
| `X-Environment-Id` | 항상 | 판매자의 테넌트 ID입니다. |
| `X-View-Id` | 항상 | 판매자의 [!DNL Adobe Commerce Optimizer] 보기 ID입니다. [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 호출을 라우팅하는 데 필요합니다. |
| `X-Session-Id` | 공구에 쇼핑객이 필요한 경우 | 쇼핑객 대화용 ID: `A-Z`, `a-z`, `0-9`, `.`, `_` 및 `-`에서 최소 32자. 그 대화의 모든 전화에 그것을 보내세요. |
| `X-Mcp-Registry` | 항상 | `true`. 그런 다음 구매자 MCP 서버는 MCP 레지스트리에서 판매자의 등록을 읽습니다. 이 헤더가 없으면 가맹점의 사용자 지정 도구가 로드되지 않고 쇼핑객 로그인을 사용할 수 없습니다. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- 보안 임의 생성기로 세션 ID를 생성합니다(예: `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`(43자).
- 세션 ID를 세션 쿠키처럼 취급합니다. 추측 불가능하고, URL 또는 로그에 기록하지 않으며, 쇼핑객 간에 공유하지 않습니다.
- 세션 ID는 에이전트에 속합니다. 다른 에이전트가 동일한 세션 ID를 전송하는 경우 별도의 세션과 자체 로그인을 받습니다.
- 동일한 세션 ID를 재사용하여 구매자의 로그인을 재사용합니다. 액세스 토큰이 만료 후 5분 내에 있으면 다음 호출에서 액세스 토큰을 새로 고치거나 사용할 수 있는 새로 고침 토큰이 없으면 쇼핑객에게 다시 로그인하도록 요청합니다. 새 세션 ID를 사용하여 다시 시작하십시오. 예를 들어 쇼핑객이 로그아웃하거나 다른 쇼핑객이 에이전트를 사용하는 경우가 있습니다.
- 누락되었거나 잘못된 에이전트 자격 증명이 HTTP `401`을(를) `{"error": "unauthorized", "message": "Invalid agent credentials."}`(으)로 반환합니다.

## 3단계: 로그인 요청 처리 {#sign-in-requests}

로그인한 쇼핑객 없이 도구를 실행할 수 없는 경우 도구 결과에 `isError: true`이(가) 있고 텍스트 콘텐츠가 JSON 개체입니다.

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | 날짜 | 할 일 |
| --- | --- | --- |
| `auth_required` | 쇼핑객이 아직 로그인하지 않았거나 다시 로그인해야 합니다. | 쇼핑객에게 `authorizationUrl`을(를) 표시합니다. 10분 후 `expiresAt`에 만료됩니다. 이 대화에 대해 `state`을(를) 기억하고 웹후크([4](#webhook)단계)를 기다립니다. |
| `session_id_required` | `X-Session-Id`이(가) 없거나 형식이 잘못되었습니다. | 올바른 `X-Session-Id`을(를) 보내고 다시 시도하십시오. |
| `auth_unavailable` | 로그인을 일시적으로 사용할 수 없거나 가맹점의 런타임으로 구매자의 토큰이 거부되었습니다. | 나중에 다시 시도하십시오. 오류가 지속되면 판매자에게 문의하십시오. |

>[!NOTE]
>
>쇼핑객 토큰을 직접 전달하지 마십시오. 도구에서 `auth_token` 인수를 허용하지 않으며 전송한 `Authorization` 헤더가 [!DNL Adobe Commerce] 또는 사용자 지정 도구에 전달되지 않습니다.

## 4단계: 웹후크 알림 수신 {#webhook}

로그인이 완료되면 MCP 인증 서버는 다음을 전송합니다.

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | 날짜 | `error` |
| --- | --- | --- |
| `AUTHORIZED` | 쇼핑객이 로그인하고 토큰이 저장됩니다. | 없음 |
| `DENIED` | 구매자 또는 판매자의 인증 서버가 요청을 거부했습니다. | OAuth 2.0 오류 코드(예: `access_denied` 또는 `invalid_scope`). 인증 서버가 비표준 코드를 반환하면 이(가) 없습니다. |
| `FAILED` | 로그인을 완료할 수 없습니다. | `invalid_grant`, `temporarily_unavailable` 또는 `server_error` |

- 5초 이내에 `2xx`(으)로 응답합니다. 총 3회 시도 및 0.5초부터 지수 백오프로 `5xx`개의 응답, 시간 초과 및 연결 오류가 다시 시도됩니다. `3xx` 및 `4xx` 응답은 다시 시도되지 않으며 리디렉션이 따르지 않습니다.
- 전달이 가장 좋습니다. 알림이 도달하지 않으면 구매자가 완료 사실을 알리고 다시 시도합니다.
- `tenantId` 및 `state`을(를) 사용하여 대화를 찾으십시오.

>[!IMPORTANT]
>
>알림은 서명되지 않으며 토큰 또는 세션 ID를 포함하지 않습니다. 로그인 증명이 아닌 재시도 신호로 처리합니다.

## 5단계: 도구 호출 다시 시도 {#retry}

| 알림 | 다음 단계 |
| --- | --- |
| `AUTHORIZED` | 동일한 `X-Session-Id` 및 헤더를 사용하여 동일한 도구 호출을 다시 시도하십시오. 이제 구매자 MCP 서버가 구매자 토큰을 사용자 지정 도구에 전달합니다. |
| `DENIED` | `error` 확인. `access_denied`의 경우 오류가 없으면 쇼핑객에게 로그인이 취소되었다고 알리십시오. 도구를 다시 호출하면 새 로그인이 시작됩니다. `temporarily_unavailable`의 경우 나중에 다시 시도하십시오. 다른 코드(예: `invalid_scope`, `unauthorized_client` 또는 `server_error`)의 경우 판매자가 먼저 구성을 수정해야 합니다. 루프에서 다시 시도하지 마십시오. |
| `FAILED` | `invalid_grant` 또는 `temporarily_unavailable`의 경우 새 로그인을 시작하려면 도구를 다시 호출하십시오. `server_error`의 경우 판매자가 먼저 구성을 수정해야 합니다. |

## 에이전트 자격 증명 관리 {#manage}

API 키 회전:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

새 키가 한 번만 표시됩니다. 이전 키는 캐시된 유효성 검사가 만료될 때까지 최대 약 2분(120초) 동안 계속 작동합니다.

에이전트를 삭제합니다.

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## 문제 해결 {#troubleshooting}

| 문제 | 솔루션 |
| --- | --- |
| 에이전트가 HTTP `401` `Invalid agent credentials.`을(를) 가져옵니다. | `X-Agent-ID`과(와) `X-Agent-Key`을(를) 모두 확인하고 키가 회전되지 않았으며 에이전트가 삭제되지 않았는지 확인하십시오. |
| `onboardAgent` 또는 `rotateAgentApiKey`이(가) `Agent key generation is temporarily unavailable`(으)로 실패합니다. | 에이전트 또는 키를 만들거나 변경하지 않았습니다. 나중에 호출을 다시 시도하십시오. |
| 판매자의 사용자 지정 도구가 `tools/list`에 없습니다. | `X-Mcp-Registry: true` 전송. 사용자 지정 도구는 MCP 레지스트리에서만 로드됩니다. |
| 에이전트가 로그인 링크 대신 `auth_unavailable`을(를) 가져옵니다. | `X-Mcp-Registry: true`을(를) 보냈는지 확인하세요. 그럴 경우 판매자의 등록 또는 런타임이 잘못 구성됩니다. [판매자 문제 해결](aco-merchant.md#troubleshooting)을 참조하세요. |
| 웹후크는 절대 도착하지 않아요. | 웹후크 URL이 공개 `https://` URL인지 확인하고 5초 이내에 `2xx`에 응답하고 리디렉션하지 않습니다. 전달이 최선이므로 도구 호출을 다시 시도하십시오. |

## 제한 {#limits}

| 항목 | 값 |
| --- | --- |
| 로그인 링크(`state`) | 10분 동안 유효합니다. 한 번 사용할 수 있습니다. |
| `X-Session-Id` | `A-Z`, `a-z`, `0-9`, `.`, `_` 및 `-`에서 최소 32자. |
| Webhook | 3회 시도, 각 5초, 0.5초에서 지수 백오프. |
| Webhook URL | `https://`, 공용 호스트입니다(최대 2,048자). |

## 다음 단계 {#next-step}

[구매자 MCP 서버에 연결](../connect.md) 및 판매자의 사용자 지정 도구가 `tools/list`에 표시되는지 확인합니다.
