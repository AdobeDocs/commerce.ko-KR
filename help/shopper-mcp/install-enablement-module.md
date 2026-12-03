---
title: 구매자 MCP 카탈로그 지원 모듈 설치
description: 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce]에 Shopper MCP 카탈로그 지원 모듈을 설치하여 Shopper MCP 서버에 대한 카탈로그 데이터를 내보냅니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# 쇼퍼 MCP 카탈로그 지원 모듈 설치

Shopper MCP 카탈로그 지원 모듈은 클라우드 인프라 또는 온-프레미스 배포의 [!DNL Adobe Commerce]이(가) Shopper MCP 서버에서 카탈로그 데이터를 사용할 수 있도록 하는 선택적 방법입니다. Commerce 인스턴스의 카탈로그 데이터를 [!DNL Adobe Commerce] SaaS 서비스로 내보냅니다. 이미 [!DNL Catalog Service]을(를) 사용하고 있다면 이 모듈은 필요하지 않습니다.

모듈은 카탈로그 데이터만 제공합니다. [!DNL Live Search] 또는 [!DNL Product Recommendations]을(를) 구성하지 않습니다. [필요한 서비스 구성](prerequisites.md#services)을 참조하세요.

## 시작하기 전에 {#before-you-begin}

- 조직에서 Adobe SaaS 서비스와 제품, 속성, 가격 및 카테고리를 포함한 카탈로그 정보를 공유하는 것을 승인하는지 확인합니다.
- Cron 작업 및 인덱서가 실행 중인지 확인하십시오.

## 모듈 설치 {#install}

1. 모듈을 추가하고 설치합니다.

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Commerce 서비스 커넥터 API 키를 구성합니다.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. 초기 카탈로그 동기화 시작:

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

초기 동기화는 카탈로그 크기 및 복잡성에 따라 약 30분에서 몇 시간 정도 소요될 수 있습니다.

모듈이 사용자 지정 제품 유형을 처리하는 방법에 대한 자세한 내용은 [SaaS 카탈로그 데이터 내보내기에서 사용자 지정 제품 유형 지원](/help/data-export/custom-product-types.md)을 참조하십시오.

## 다음 단계 {#next-step}

[구매자 MCP 서버에 연결](connect.md)
