---
title: 구매자 MCP 서버 사전 요구 사항
description: '[!DNL Adobe Commerce] 배포를 Shopper MCP 서버에 연결하기 위한 Commerce 서비스, 카탈로그 데이터 및 액세스 요구 사항을 검토하십시오.'
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# 사전 요구 사항

Shopper MCP Server는 카탈로그, 검색 및 권장 사항 서비스와 같은 Commerce 서비스에 대한 요청에 응답합니다. 설정하는 서비스 및 방법은 배포에 따라 다릅니다. 모든 배포에 대해 사용 사례에 필요한 서비스를 구성하고 사용 중이어야 합니다. 서비스를 설치하거나 포함하는 것만으로는 충분하지 않습니다.

다음 단계를 순서대로 완료합니다.

## 1단계: 배포 유형 식별 {#deployment}

| 배포 | Commerce 서비스 | 설정한 항목 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 포함됨 | [2단계](#catalog-data)를 건너뜁니다. 사용 사례에 필요한 서비스를 [구성](#services)합니다. |
| [!DNL Adobe Commerce Optimizer] | 포함됨 | [2단계](#catalog-data)를 건너뜁니다. 사용 사례에 필요한 서비스를 [구성](#services)합니다. |
| 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | 별도로 설치됨 | [카탈로그 데이터를 사용할 수 있도록 설정](#catalog-data)한 다음 사용 사례에 필요한 서비스를 [구성](#services)합니다. |

## 2단계: 카탈로그 데이터를 사용 가능하게 만들기 {#catalog-data}

이 단계는 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce]에만 적용됩니다. 다음 옵션 중 하나를 선택합니다.

| 옵션 | 사용 시기 |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | [!DNL Catalog Service]을(를) 이미 사용하거나 사용할 계획입니다. |
| [구매자 MCP 카탈로그 지원 모듈](install-enablement-module.md) | [!DNL Catalog Service]을(를) 설정하지 않고 카탈로그 데이터를 [!DNL Adobe Commerce] SaaS 서비스로 내보내려고 합니다. |

>[!IMPORTANT]
>
>Shopper MCP Catalog 지원 모듈은 제품, 속성, 가격 및 카테고리 등의 카탈로그 정보를 Adobe SaaS 서비스와 공유합니다. 설치하기 전에 조직에서 이 데이터 공유를 승인하는지 확인하십시오.

## 3단계: 필요한 서비스 구성 {#services}

Commerce 관리자에게 문의하여 사용 사례에 필요한 각 서비스를 구성하십시오.

| 서비스 | 지원 방식 | 사용한 사람 |
| --- | --- | --- |
| 카탈로그 데이터: [[!DNL Catalog Service]](/help/catalog-service/overview.md) 또는 [Shopper MCP 카탈로그 지원 모듈](#catalog-data)([!DNL Adobe Commerce] 클라우드 인프라 또는 온-프레미스). [!DNL Adobe Commerce as a Cloud Service] 및 [!DNL Adobe Commerce Optimizer]에 포함됩니다. | 제품, 카테고리 및 변형 데이터 | 모든 제품 검색 도구 |
| [[!DNL Live Search]](/help/live-search/overview.md)([!DNL Adobe Commerce]) 또는 [제품 검색](/help/optimizer/merchandising/rules/overview.md)([!DNL Adobe Commerce Optimizer]) | 제품 검색, 검색 패싯 및 카테고리 검색 | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. [4단계](#live-search)를 참조하세요. |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md)([!DNL Adobe Commerce]) 또는 [권장 사항](/help/optimizer/merchandising/recommendations/overview.md)([!DNL Adobe Commerce Optimizer]) | 제품 추천 | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md)([!DNL Adobe Commerce] 클라우드 인프라 또는 온-프레미스, [!DNL Adobe Commerce as a Cloud Service]) | 전자 지갑 결제(예: [!DNL Google Pay]) | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. [설정 [!DNL Google Pay]](payments-integration.md)을 참조하세요. |

## 4단계: 검색 설정 {#live-search}

검색 도구의 동작 방식은 검색 설정에 따라 다릅니다.

| 검색 설정 | 결과 |
| --- | --- |
| [!DNL Live Search] 또는 제품 검색이 구성되었습니다. | 구매자 MCP 서버는 패싯, 순위 및 머천다이징 규칙을 포함한 검색 구성을 사용합니다. AI 에이전트는 쇼핑객이 상점 앞에서 보는 것과 동일한 결과를 반환합니다. |
| 검색 서비스가 구성되지 않음 | 구매자 MCP 서버는 기본 검색으로 돌아갑니다. 결과는 상점과 다를 수 있습니다. |
| [!DNL Algolia]과(와) 같은 다른 검색 공급자를 사용합니다. | [!DNL Live Search]을(를) 설정할 필요가 없습니다. [조기 액세스](early-access.md)에 있는 [사용자 지정 도구](custom-tools/create-server.md)를 사용하여 공급자의 API를 구매자 MCP 서버로 가져옵니다. |

일관된 결과를 얻으려면 상점 첫 화면에서 사용하지 않더라도 Commerce 관리자에서 [!DNL Live Search]을(를) 구성하십시오.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## 5단계(선택 사항): Shopper MCP 인증 지원 모듈 설치 {#authentication}

에이전트가 인증된 체크아웃 등 로그인한 쇼핑객에 대해 조치를 취해야 하고 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce]에서만 조치를 취해야 하는 경우에만 이 모듈을 설치하십시오. 모듈이 카탈로그 데이터를 제공하지 않습니다. [이 모듈이 필요한 경우](authentication/install-module.md#when-needed)를 참조하세요.

- [!DNL Adobe Commerce as a Cloud Service]에 모듈의 기능이 포함되어 있습니다. [쇼핑객 인증 설정](authentication.md)(으)로 이동합니다.
- [!DNL Adobe Commerce Optimizer]은(는) 모듈을 사용하지 않습니다. [Adobe Commerce Optimizer에 대한 쇼핑객 인증 설정](authentication/aco-merchant.md)을 참조하십시오.

## 액세스 권한 얻기 {#request-access}

제품 검색 및 장바구니 관리는 일반적으로 사용할 수 있습니다. 조기 액세스 프로그램에 참여하는 고객은 체크아웃 및 사용자 정의 도구를 사용할 수 있습니다. 참가하려면 [조기 액세스](early-access.md)를 참조하세요.

Adobe은 테넌트 및 환경에 대한 엔드포인트 및 연결 세부 정보를 할당합니다. 다운로드하려면 [!DNL Adobe Commerce] 담당자에게 문의하세요. 프로덕션을 사용하기 전에 비프로덕션 환경에서 테스트합니다.

## 다음 단계 {#next-step}

| 배포 | 다음 단계 |
| --- | --- |
| 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | 2단계에서 모듈을 선택한 경우 [구매자 MCP 카탈로그 지원 모듈을 설치](install-enablement-module.md)합니다. 로그인한 구매자의 경우 [구매자 MCP 인증 지원 모듈을 설치](authentication/install-module.md)하십시오. [구매자 MCP 서버에 연결](connect.md)합니다. |
| [!DNL Adobe Commerce as a Cloud Service] | 로그인한 쇼핑객의 경우 [쇼핑객 인증을 설정](authentication.md)하십시오. [구매자 MCP 서버에 연결](connect.md)합니다. |
| [!DNL Adobe Commerce Optimizer] | [구매자 MCP 서버에 연결](connect.md). |
