---
title: 구매자 MCP 인증 지원 모듈 설치
description: 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce]에 Shopper MCP 인증 지원 모듈을 설치하여 OAuth 2.0 서버를 추가하고 Shopper MCP 서버에 스토어를 등록합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# 구매자 MCP 인증 지원 모듈 설치

[!BADGE PaaS만]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."}

Shopper MCP 인증 활성화 모듈은 AI 에이전트에서 로그인할 수 있도록 해주는 [!DNL Adobe Commerce] OAuth 2.0 서버를 추가하고 Shopper MCP 서버에 스토어를 등록할 수 있도록 합니다. [쇼핑객 인증 설정](../authentication.md)의 첫 번째 단계입니다.

## 이 모듈이 필요할 때 {#when-needed}

| 에이전트 대상 | 모듈이 필요하십니까? |
| --- | --- |
| 제품 검색, 검색 및 비교 | 아니요 |
| 게스트 카트 관리 | 아니요 |
| 로그인한 구매자의 장바구니, 주문, 주소, 프로필 또는 위시리스트 읽기 또는 업데이트 | 예, 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce]에서 |

모듈이 카탈로그 데이터를 제공하지 않습니다. [필수 구성 요소](../prerequisites.md#catalog-data)를 참조하십시오.

[!DNL Adobe Commerce as a Cloud Service]에 이러한 기능이 포함되어 있으므로 모듈을 설치할 필요가 없습니다.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## 시작하기 전에 {#before-you-begin}

- [필수 구성 요소](../prerequisites.md)를 완료합니다.
- 연결할 프로덕션 또는 샌드박스 환경에 대한 Commerce Services 커넥터 API 키를 구성합니다. [Commerce 서비스 커넥터](https://experienceleague.adobe.com/ko/docs/commerce/user-guides/integration-services/saas)를 참조하십시오.

## 모듈 설치 {#install}

1. 모듈을 추가합니다. 또한 [!DNL Adobe Commerce] OAuth 2.0 서버(`adobe-commerce/module-oauth2-server`)도 설치합니다.

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. 프로덕션 모드에서 코드를 컴파일하고 정적 콘텐츠를 배포합니다.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

모듈이 설치되자마자 OAuth 2.0 서버가 활성화됩니다.

## 다음 단계 {#next-step}

[쇼핑객 인증 설정](../authentication.md)
