---
title: '[!DNL Adobe Brand Concierge] 통합 개요'
description: '[!DNL Adobe Brand Concierge]이(가) Shopper MCP 서버를 사용하여 [!DNL Adobe Commerce] 카탈로그를 대화형 제품 검색 및 비교에 가져오는 방법에 대해 알아봅니다.'
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# [!DNL Adobe Brand Concierge] 통합 개요

[!DNL Adobe Brand Concierge]은(는) 웹 사이트에서 브랜드 기반 대화 경험을 구축하기 위한 Adobe 애플리케이션입니다. 쇼핑객은 자연어로 질문하고 [!DNL Adobe Brand Concierge]은(는) 브랜드의 콘텐츠와 제품에 답합니다. 자세한 내용은 [[!DNL Adobe Brand Concierge] 설명서](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)를 참조하세요.

[!DNL Adobe Commerce]을(를) [!DNL Adobe Brand Concierge]과(와) 통합하여 다음 작업을 수행합니다.

- 크고 복잡한 제품 카탈로그를 맞춤화된 검색 및 참여에 사용할 수 있도록 합니다.
- 정확한 가격 및 재고 데이터를 실시간으로 제공하여 쇼핑객은 정보에 입각한 구매 결정을 내릴 수 있습니다.
- 컨텍스트 내 체크 아웃([예정](#upcoming))을 사용하여 마찰 없는 전환을 유도하십시오.
- 구매 후 지원 및 향후 권장 사항을 통해 장기적인 브랜드 충성도를 구축하십시오([예정](#upcoming)).

이 통합을 통해 구매자는 라이브 제품 데이터를 사용하여 카탈로그에서 제품을 찾고 대화에서 제품을 비교할 수 있습니다.

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge] 작성기 UI는 클라우드 인프라 또는 온프레미스에서 [!DNL Adobe Commerce]에 대해서만 연결을 구성할 수 있습니다. [!DNL Adobe Commerce as a Cloud Service] 또는 [!DNL Adobe Commerce Optimizer]을(를) 사용하는 경우 직접 연결을 구성하지 마십시오. [!DNL Adobe Commerce] 계정 관리자에게 연락하면 Adobe 구현 팀이 연결을 구성합니다.

## 통합 작동 방식 {#how-it-works}

[!DNL Adobe Brand Concierge]이(가) [구매자 MCP 서버](/help/shopper-mcp/overview.md)를 통해 [!DNL Adobe Commerce]에 연결합니다. Brand Concierge은 서버의 MCP(Model Context Protocol) 도구를 사용하여 카탈로그 데이터를 검색합니다. 기본 REST 또는 GraphQL API를 직접 호출하지 않습니다.

[!DNL Adobe Brand Concierge]은(는) 에이전트가 수행할 수 있는 작업을 *스킬*(으)로 구성합니다. 각 Commerce 스킬은 하나 이상의 구매자 MCP 서버 도구를 사용합니다.

![[!DNL Adobe Commerce]이(가) 구매자 MCP 서버를 통해 [!DNL Adobe Brand Concierge]에 연결](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## 사용 가능한 스킬 {#skills}

| 스킬 | 쇼핑객을 위한 혜택 | 구매자 MCP 서버 도구 |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | 키워드나 특성별로 제품을 찾고, 변형을 찾은 다음 제품에 대한 전체 세부 정보를 반환합니다. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | 둘 이상의 제품을 나란히 비교합니다. | `product_data` |

카탈로그 검색에서 검색 도구를 사용하므로 [!DNL Live Search]을(를) 구성해야 합니다. [구매자 MCP 서버 필수 구성 요소](/help/shopper-mcp/prerequisites.md#live-search)를 참조하십시오.

카탈로그 검색 기술은 검색 도구를 사용하여 Commerce 카탈로그에서 제품을 검색합니다. 이러한 도구는 [!DNL Live Search]을(를) 사용합니다. 이 도구를 사용하려면 먼저 구성해야 합니다. [구매자 MCP 서버 필수 구성 요소](/help/shopper-mcp/prerequisites.md#live-search)를 참조하십시오.

## 예정된 기능 {#upcoming}

Adobe은 [!DNL Adobe Brand Concierge]에 대한 Commerce 통합에 다음 기능을 추가할 계획입니다.

- 대화 중 카트 및 체크아웃
- 구매 후 지원
- 제품 추천

지금은 구매자가 상점 앞에서 구매를 완료합니다. 구매할 준비가 되면 [!DNL Adobe Brand Concierge]에서 제품을 제품 페이지로 연결하여 장바구니에 항목을 추가하고 체크아웃할 수 있습니다.

## 다음 단계 {#next-step}

[Commerce에  [!DNL Adobe Brand Concierge] 연결](connect.md)
