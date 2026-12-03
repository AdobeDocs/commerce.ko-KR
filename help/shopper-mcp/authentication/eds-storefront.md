---
title: Commerce Storefront 로그인 페이지 준비
description: AI 에이전트에 대한 OAuth 2.0 핸드오프를 [!DNL Edge Delivery Services]에서 제공하는 Commerce Storefront의 로그인 및 계정 만들기 블록에 추가합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Commerce Storefront 로그인 페이지 준비

로그인 페이지는 에이전트가 쇼핑객을 보내는 페이지입니다. 페이지가 쿼리 문자열에서 OAuth 2.0 요청 매개 변수(`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`)를 받습니다.

[!DNL Edge Delivery Services]에서 제공하는 Commerce Storefront에서 OAuth 2.0 핸드오프가 `commerce-login` 및 `commerce-create-account` 블록에서 실행됩니다. 상점이 [Commerce 보일러 플레이트](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491)에 구축된 경우 [로그인하거나 OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/)으로 AI 에이전트 계정을 만들어 이러한 블록을 업데이트하십시오.

## 다음 단계 {#next-step}

[구매자 인증 설정](../authentication.md#activate)(으)로 돌아가서 구매자 MCP를 활성화합니다.
