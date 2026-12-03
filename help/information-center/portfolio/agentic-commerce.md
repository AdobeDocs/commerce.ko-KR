---
title: Agentic Commerce 기능
description: AI 제품 검색, 대화형 쇼핑, 제품 데이터 보강 및 브랜드 가시성을 위한 [!DNL Adobe Commerce] Agentic Commerce 기능을 살펴보십시오.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Agentic commerce 기능

아젠틱 커머스는 AI 에이전트를 활용해 쇼핑객이 상품을 검색·평가하고 구매로 이동할 수 있도록 돕는다. 구매자는 작업의 일부를 위임하고 결정을 내려야 할 때 제어할 수 있습니다. [!DNL Adobe Commerce] 기능은 에이전트 연결, 대화형 쇼핑, 제품 데이터 보강 및 브랜드 가시성을 통해 이 여정의 다양한 부분을 지원합니다. 사용 가능한 작업은 제품 및 배포에 따라 다릅니다.

## AI 에이전트 연결

[!DNL Adobe Commerce] 구매자 MCP 서버(MCP(Model Context Protocol) 기반)는 호환 가능한 AI 클라이언트를 위한 도구로 [!DNL Adobe Commerce] 카탈로그 및 상점 기능을 노출합니다. 상담원은 이러한 도구를 사용하여 제품을 검색하고 제품 세부 정보를 검색하며 지원되는 경우 카트를 관리할 수 있습니다. 이렇게 하면 클라이언트가 REST 또는 GraphQL API를 직접 호출하지 않고도 [!DNL Adobe Commerce]을(를) 사용할 수 있습니다. 사용 가능한 도구는 배포 및 테넌트 구성에 따라 다릅니다.

[구매자 MCP 서버](../../shopper-mcp/overview.md)에 대해 자세히 알아보세요.

## 대화형 쇼핑 지원

[!DNL Brand Concierge]은(는) 제품 검색 및 비교에 Shopper MCP 서버 도구를 사용할 수 있습니다. 카탈로그 수집을 통해 [!DNL Brand Concierge]은(는) 제품 정보를 사용할 수 있으며, Shopper MCP Server는 카탈로그를 검색하고 제품 세부 정보를 검색하는 도구를 제공합니다. 현재 [!DNL Adobe Commerce] 통합에서 구매자는 상점 앞으로 계속 이동하여 장바구니에 제품을 추가하고 체크아웃을 완료합니다.

[[!DNL Brand Concierge] Commerce과 통합](../../comm-bc-integration/overview.md)에 대해 자세히 알아보세요.

## 브랜드 가시성 개선

[!DNL AI Product Discovery]은(는) AI 검색을 위해 제품 정보를 보강하는 기본 [!DNL Adobe Commerce] 기능입니다. PDP(Product Detail Page) 보강은 AI 웹 크롤러를 위해 속성, 변형, 옵션, 카테고리 관계, 가격 책정 및 가용성과 같은 구조화된 제품 팩트를 준비합니다. 쇼핑객 대상 매장을 변경하지 않고 [!DNL Optimize at Edge]을(를) 사용합니다. 카탈로그 보강은 구매자 의도에 맞게 제품 이름과 설명을 개선합니다. 판매자는 [!DNL Adobe Commerce] 카탈로그에 적용하기 전에 제안을 검토하고 승인할 수 있으며 브랜드 거버넌스 규칙이 제안된 사본을 안내할 수 있습니다. [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/ko/docs/commerce-admin/ai-product-discovery/guide-overview)에 대해 자세히 알아보세요.

[!DNL Adobe Brand Visibility]은(는) 가맹점이 AI 검색 경험에서 브랜드 및 제품 가시성 기회를 검토할 수 있도록 지원하는 [!DNL Adobe Commerce]과의 통합입니다. 통합은 카탈로그 아키텍처에 따라 다릅니다. 판매자는 [!DNL Adobe Commerce] 카탈로그를 직접 연결하거나 [!DNL Adobe Commerce Optimizer]을(를) 서드파티 카탈로그의 중개자로 사용할 수 있습니다. [[!DNL Adobe Brand Visibility] Commerce과 통합](../../comm-abv-integration/overview.md)에 대해 자세히 알아보세요.

## 기능 적합성

이러한 기능은 고객 여정의 다양한 단계를 지원합니다. AI 제품 검색 및 [!DNL Adobe Brand Visibility]은(는) 판매자가 제품 정보를 준비하고 AI 검색 경험에서 제품 가시성을 향상시키는 데 도움이 됩니다. Shopper MCP Server는 지원되는 [!DNL Adobe Commerce] 함수를 에이전트에 노출하며, [!DNL Brand Concierge]은(는) 제품 데이터와 Shopper MCP Server 도구를 사용하여 대화형 제품 검색을 지원합니다. 또한 검색 및 참여를 지원하여 고객이 상점에서 제품을 찾고 궁극적으로 구매할 수 있도록 지원합니다.

더 광범위한 아키텍처 지침을 보려면 [쇼핑객 및 AI 에이전트를 위한 상거래 플랫폼 디자인](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md)을 참조하십시오.
