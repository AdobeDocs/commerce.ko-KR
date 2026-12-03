---
title: Luma Storefront 로그인 페이지 준비
description: 쇼핑객이 Luma 상점 첫 화면에서 [!DNL Adobe Commerce] 로그인 페이지와 동의 화면을 통해 AI 에이전트에 로그인할 수 있도록 합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Luma 상점 첫 화면의 로그인 구성

[!BADGE PaaS만]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."}

Luma 상점 첫 화면에서 쇼핑객이 [!DNL Adobe Commerce] 페이지에 로그인하므로 로그인은 [!DNL Adobe Commerce] 고객 세션을 사용합니다.

1. [상점 첫 화면 설정](../authentication.md#storefront-settings)에서 제안된 **[!UICONTROL Sign-in URL]**, 기본 로그인 페이지(`customer/account/login`)를 유지하거나 Luma 상점 첫 화면의 다른 로그인 페이지를 입력하십시오. [!DNL Adobe Commerce] 고객 세션에 쇼핑객이 로그인해야 합니다.

1. 로그인 후 구매자는 승인 요청으로 돌아가서 동의 화면에서 요청된 액세스를 승인합니다. 쇼핑객이 고객에 대해 이미 승인한 범위에 대한 동의 화면이 다시 표시되지 않습니다.

## 다음 단계 {#next-step}

[구매자 인증 설정](../authentication.md#activate)(으)로 돌아가서 구매자 MCP를 활성화합니다.
