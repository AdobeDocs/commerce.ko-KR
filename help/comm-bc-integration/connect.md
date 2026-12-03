---
title: Commerce에 [!DNL Adobe Brand Concierge] 연결
description: 작성기 UI에서 [!DNL Adobe Brand Concierge]을(를) [!DNL Adobe Commerce] 저장소에 연결하고, 사전 구성된 Commerce 기술을 검토하고, 미리 보기에서 결과를 테스트합니다.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# Commerce에 [!DNL Adobe Brand Concierge] 연결

[!DNL Adobe Brand Concierge] 작성기 UI에서 [!DNL Adobe Brand Concierge]을(를) [!DNL Adobe Commerce] 구매자 MCP 서버에 연결합니다. 그런 다음 Commerce 스킬을 검토하고 미리 보기에서 테스트합니다.

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge] 작성기 UI에서 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce]에 대해서만 연결을 구성할 수 있습니다. [!DNL Adobe Commerce as a Cloud Service] 또는 [!DNL Adobe Commerce Optimizer]을(를) 사용하는 Commerce 프로젝트의 경우 [!DNL Adobe Commerce] 계정 관리자 및 Adobe 구현 팀에 문의하여 구성을 요청하십시오.

## 사전 요구 사항 {#prerequisites}

- 조직에 [!DNL Adobe Brand Concierge]이(가) 프로비전되었습니다. 액세스하려면 Adobe 계정 팀에 문의하십시오. [[!DNL Adobe Brand Concierge] 설명서](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home){target="_blank"}를 참조하세요.
- Commerce 배포에 [!DNL Catalog Service] 및 [!DNL Live Search]이(가) 모두 구성되어 있고 나머지 [구매자 MCP 서버 필수 구성 요소](/help/shopper-mcp/prerequisites.md)를 충족합니다.
- 연결하려는 Commerce 환경에 대한 환경 ID와 공개 Commerce 서비스 커넥터 API 키가 있습니다. Commerce 관리자는 두 가지를 모두 제공할 수 있습니다. [환경 식별](/help/shopper-mcp/connect.md#identify-environment)을 참조하세요.

## 구성 경로 선택 {#deployment}

구성 경로는 Adobe Commerce 프로젝트가 배포되는 위치에 따라 다릅니다.

- **[!DNL Adobe Commerce]클라우드 인프라 또는 온-프레미스:** [구매자 MCP 서버에 연결](#connect)합니다.
- **[!DNL Adobe Commerce as a Cloud Service]또는 [!DNL Adobe Commerce Optimizer]:** 연결 구성을 요청하려면 [!DNL Adobe Commerce] 계정 관리자에게 문의하십시오.  연결을 구성한 후 [Commerce 기술을 검토](#review-skills)합니다.

## 구매자 MCP 서버에 연결 {#connect}

1. [!DNL Adobe Brand Concierge] 작성기 UI에서 **[!UICONTROL Browse integrations]**&#x200B;을(를) 엽니다.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. **[!UICONTROL Commerce MCP]** 카드를 클릭합니다.

   **[!UICONTROL Commerce MCP]** 구성 패널이 열립니다.

   작성기 UI의 통합 찾아보기 페이지에 있는 ![Commerce MCP 구성 패널](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. 필드를 작성한 다음 **[!UICONTROL Done]**&#x200B;을(를) 클릭합니다. [연결 필드](#fields)를 참조하세요.

### 연결 필드 {#fields}

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| [!UICONTROL Instance name] | 예 | [!DNL Adobe Brand Concierge]에서 이 Commerce 연결을 식별하는 이름(예: `Commerce MCP`). |
| [!UICONTROL Environment ID] | 예 | Commerce 환경 ID. 입력한 후 **[!UICONTROL Fetch details]**&#x200B;을(를) 클릭하여 웹 사이트, 스토어 및 스토어 보기 옵션을 로드합니다. |
| [!UICONTROL Website code] | 예 | 연결할 웹 사이트입니다. 목록에서 선택합니다. |
| [!UICONTROL Store code] | 예 | 연결할 스토어입니다. 목록에서 선택합니다. |
| [!UICONTROL Store view code] | 예 | 연결할 스토어 보기입니다. 이 시각화는 쇼핑객이 보는 로케일과 관련 데이터를 결정합니다. 목록에서 선택합니다. |
| [!UICONTROL API key] | 예 | 동일한 환경에 대한 공개 Commerce 서비스 커넥터 API 키. 개인 키를 입력하지 마십시오. |
| [!UICONTROL Magento endpoint] | 아니요 | Commerce GraphQL URL(일반적으로 스토어 기본 URL과 `/graphql` 포함)입니다. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Commerce 스킬 검토 {#review-skills}

연결한 후 [!DNL Adobe Brand Concierge]이(가) 두 개의 Commerce 기술을 추가합니다. 둘 다 템플릿에서 미리 구성되어 있으므로 대부분의 경우 각 스킬을 검토하고 수락하기만 하면 됩니다.

![기술 검색 페이지의 Adobe Commerce 카탈로그 검색 및 Adobe Commerce 제품 비교 스킬 카드](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### 카탈로그 검색 기술 검토 {#catalog-discovery}

1. **[!UICONTROL Browse skills]** 페이지에서 **[!UICONTROL Adobe Commerce Catalog Discovery]**&#x200B;을(를) 클릭합니다.
1. 기술 설명 및 지침을 검토하고 경험에 다른 동작이 필요한 경우 편집합니다.
1. 구성을 수락합니다.

### 제품 비교 스킬 검토 {#product-comparison}

1. **[!UICONTROL Browse skills]** 페이지에서 **[!UICONTROL Adobe Commerce Product Comparison]**&#x200B;을(를) 클릭합니다.
1. 기술 설명 및 지침을 검토하고 경험에 다른 동작이 필요한 경우 편집합니다.
1. 구성을 수락합니다.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## 통합 테스트 {#test}

미리 보기를 사용하여 [!DNL Adobe Brand Concierge]이(가) 카탈로그에서 올바른 제품을 반환하는지 확인하십시오.

1. 미리보기를 엽니다.
1. `Show me running shoes under $100`과(와) 같은 제품 질문을 입력하십시오.
1. 반품된 제품이 연결된 매장 보기에 존재하는지, 제품 이름과 가격이 올바른지 확인합니다.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

검색 결과가 반환되지 않으면 [!DNL Live Search]이(가) 활성화되어 있고 카탈로그 데이터를 사용할 수 있는지 확인하십시오. 결과에 잘못된 제품 또는 스토어 데이터가 표시되면 환경 ID와 웹 사이트, 스토어 및 스토어 보기 코드를 확인합니다. 자세한 내용은 [연결 및 도구](/help/shopper-mcp/troubleshooting.md#connection)를 참조하세요.

## 관련 항목 {#related}

- [[!DNL Adobe Brand Concierge] 통합 개요](overview.md)
- [구매자 MCP 서버 개요](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge] 설명서](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)
