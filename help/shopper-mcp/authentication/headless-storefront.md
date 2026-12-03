---
title: Headless Storefront 로그인 페이지 준비
description: '[!DNL Adobe Commerce] GraphQL API를 사용하여 사용자 지정 Headless 저장소의 로그인 및 계정 만들기 페이지에서 AI 에이전트에 대한 OAuth 2.0 핸드오프를 구현합니다.'
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# 헤드리스 상점 첫 번째 로그인 페이지 준비

[!DNL Edge Delivery Services]이(가) 제공하는 Commerce Storefront에 스토어프론트가 빌드되지 않은 경우 로그인 및 계정 만들기 페이지에서 이 계약을 구현하십시오. 페이지가 [!DNL Adobe Commerce] GraphQL API를 사용하여 OAuth 2.0 요청을 완료합니다.

1. 로그인 페이지의 쿼리 문자열에서 요청 매개 변수를 읽습니다.

   | 매개 변수 | 필수 | 설명 |
   | --- | --- | --- |
   | `response_type` | 예 | `code`이어야 합니다. |
   | `client_id` | 예 | Commerce 관리에 등록된 OAuth 2.0 클라이언트의 ID입니다. |
   | `redirect_uri` | 예 | 클라이언트에 등록된 리디렉션 URI와 정확히 일치해야 합니다. |
   | `code_challenge` | 예 | PKCE 코드 챌린지. |
   | `code_challenge_method` | 예 | `S256`이어야 합니다. |
   | `scope` | 아니요 | 공백으로 구분된 범위입니다. 이 기능이 없으면 클라이언트가 허용하는 범위가 적용됩니다. |
   | `state` | 아니요 | 가 변경되지 않은 상태로 클라이언트에 반환되었습니다. |

1. 구매자가 로그인하거나 계정을 만드는 동안 매개 변수를 유지합니다(예: 현재 브라우저 탭에 대한 `sessionStorage`). 비밀이 하나도 없다.

1. 평소대로(예: `generateCustomerToken` 돌연변이가 있는 경우) 쇼핑객에 로그인합니다.

1. `Authorization: Bearer` 헤더에 고객 토큰을 사용하여 HTTPS를 통해 `issueOauthAuthorizationCode` 돌연변이를 호출합니다.

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. 브라우저를 `redirect_url`에게 보냅니다(예: `window.location.assign()` 포함). URL은 에이전트가 처리하는 `code`, `state` 및 `iss` 또는 OAuth 2.0 `error`을(를) 전달합니다. 이 코드는 한 번 사용할 수 있으며 5분 후에 만료됩니다.

돌연변이가 GraphQL 오류를 반환하는 경우 리디렉션하지 마십시오. 대신 쇼핑객에게 오류를 표시하십시오. 이 문제는 클라이언트 또는 리디렉션 URI가 잘못되었거나, 요청이 HTTPS를 사용하지 않거나, 토큰이 고객 토큰이 아닐 때 발생합니다.

구매자가 연결된 에이전트(예: 계정 페이지)를 확인하고 제거하려면 `customerOauthAuthorizations` 쿼리와 `revokeOauthAuthorization(client_id)` 돌연변이를 사용하십시오.

## 다음 단계 {#next-step}

[구매자 인증 설정](../authentication.md#activate)(으)로 돌아가서 구매자 MCP를 활성화합니다.
