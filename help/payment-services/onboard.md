---
title: '[!DNL Payment Services] 흐름 온보딩'
description: PaaS, 온-프레미스 및 SaaS에 대한 샌드박스 및 프로덕션 단계를 사용하여 Adobe Commerce 배포에 대한 온보딩을 완료하여 인스턴스를 [!DNL Payment Services]에 연결합니다.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# [!DNL Payment Services] 흐름 온보딩

[!DNL Payment Services] 사용을 시작하려면 몇 가지 온보딩 단계를 완료해야 합니다. 지침을 보려면, 조직의 인스턴스 및 버전에 가장 적합한 아래의 Adobe Commerce 옵션을 선택하십시오.

이 흐름 다이어그램은 모든 버전에서 [!DNL Payment Services] 온보딩에 대한 일반 프로세스를 보여 줍니다.

![온보딩 흐름](assets/flow-payment-services.png){width="700" zoomable="yes"}

[!DNL Payment Services]을(를) 사용하여 온보딩할 특정 Adobe Commerce 버전에 대해서는 아래를 참조하십시오.

## Hyvä 구현

스토어에서 Hyvä를 사용하는 경우 호환성 모듈을 설치하기 전에 [!DNL Payment Services] 설치, 온보딩 및 구성을 완료하십시오. 요구 사항 및 설치 지침은 [Hyvä 테마](hyva-themes.md) 및 [Hyvä 체크아웃](hyva-checkout.md)을 참조하십시오.

## 인스턴스 및 버전 식별

### Adobe Commerce 또는 Magento Open Source | v2.4.7+

이 흐름 다이어그램은 v2.4.7 이상의 Adobe Commerce 또는 Magento Open Source을 사용하여 [!DNL Payment Services]을(를) 온보딩하는 일반적인 프로세스를 보여 줍니다.

>[!BEGINTABS]

>[!TAB 샌드박스]

이 흐름 다이어그램은 v2.4.7 이상의 Adobe Commerce 또는 Magento Open Source을 사용하는 온보딩 샌드박스 프로세스를 보여 줍니다. 여기서 [!DNL Payment Services]은(는) Adobe Commerce에 포함됩니다.

![온보딩 흐름](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**버전 v2.4.7에 대한 온보딩 단계+ 1부: 샌드박스**

1. Commerce 서비스에 [인스턴스 연결](connect.md#configure-commerce-services). 이 연결은 Commerce 인스턴스당 한 번만 완료되어야 합니다. [!BADGE PaaS만]{type=Informative tooltip="Adobe Commerce on Cloud 프로젝트에만 적용됩니다(Adobe 관리 PaaS 인프라)."}
1. [샌드박스 서비스 설정](sandbox.md#sandbox-onboarding)
1. [샌드박스](sandbox.md#test-in-sandbox-environment) 환경에서 결제를 테스트합니다.

[![자세히 알아보기](assets/learn-more-button.svg)](https://helpx.adobe.com/kr/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 프로덕션]

이 흐름 다이어그램은 [!DNL Payment Services]을(를) 사용하도록 설정하는 데 필요한 프로덕션 단계를 보여 줍니다.

![온보딩 흐름](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**버전 v2.4.7에 대한 온보딩 단계+ 2부: 프로덕션**

1. 테스트 결제 처리를 시작하려면 샌드박스 모드에서 [결제 방법으로 설정 [!DNL Payment Services] 합니다](production.md#set-payment-services-as-payment-method).
1. [결제 권한을 요청](production.md#request-payments-entitlement-from-adobe)하여 실시간 온보딩을 사용하도록 설정하십시오.
1. [판매자 온보딩 완료](production.md#complete-merchant-onboarding)를 통해 Commerce 웹 사이트에 대한 실시간 결제를 사용할 수 있습니다.
1. [판매자 ID를 가져와서 [!DNL Payment Services] 판매자 ID를](production.md#configure-pricing-tier)판매처에 제공하여 올바른 가격 책정 계층을 구성하세요.
1. [실시간 결제 처리를 시작하려면 [!DNL Payment Services] 실시간 모드에서 사용](production.md#enable-live-payments)하세요.
1. [샌드박스](sandbox.md#test-in-sandbox-environment) 및 [프로덕션](production.md#test-in-production) 환경에서 결제를 테스트합니다.

[![자세히 알아보기](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe Commerce 또는 Magento Open Source | v2.4.0-2.4.6 [!BADGE PaaS만 해당]{type=Informative tooltip="Adobe Commerce on Cloud 프로젝트에만 적용됩니다(Adobe 관리 PaaS 인프라)."}

이 흐름 다이어그램은 Adobe Commerce 또는 Magento Open Source 버전 2.4.0에서 2.4.6으로 [!DNL Payment Services]을(를) 온보딩하는 일반 프로세스를 보여 줍니다. 온보딩을 시작하려면 [!DNL Payment Services]을(를) 다운로드하여 설치하십시오.

>[!BEGINTABS]

>[!TAB 샌드박스]

이 흐름 다이어그램은 Adobe Commerce 또는 Magento Open Source 버전 2.4.0에서 2.4.6으로 [!DNL Payment Services]을(를) 온보딩하는 데 필요한 샌드박스 단계를 보여 줍니다.

![온보딩 흐름](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**버전 v2.4.0-2.4.6의 온보딩 단계 1부: 샌드박스**

1. 필요한 경우 [확장 [!DNL Payment Services] 설치](install.md#get-payment-services)하세요.
1. [API 자격 증명 가져오기](connect.md#obtain-api-credentials).
1. Commerce 서비스에 [인스턴스 연결](connect.md#configure-commerce-services). 이 연결은 Commerce 인스턴스당 한 번만 완료되어야 합니다.
1. [샌드박스 서비스 설정](sandbox.md#sandbox-onboarding)
1. [샌드박스](sandbox.md#test-in-sandbox-environment) 환경에서 결제를 테스트합니다.

[![자세히 알아보기](assets/learn-more-button.svg)](https://helpx.adobe.com/kr/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 프로덕션]

이 흐름 다이어그램은 Adobe Commerce 또는 Magento Open Source 버전 2.4.0부터 2.4.6까지의 프로덕션 환경에서 [!DNL Payment Services]을(를) 활성화하는 일반적인 프로세스를 보여 줍니다.

![온보딩 흐름](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**버전 v2.4.0-2.4.6의 온보딩 단계 2부: 프로덕션**

1. 테스트 결제 처리를 시작하려면 샌드박스 모드에서 [결제 방법으로 설정 [!DNL Payment Services] 합니다](production.md#set-payment-services-as-payment-method).
1. [결제 권한을 요청](production.md#request-payments-entitlement-from-adobe)하여 실시간 온보딩을 사용하도록 설정하십시오.
1. [판매자 온보딩 완료](production.md#complete-merchant-onboarding)를 통해 Commerce 웹 사이트에 대한 실시간 결제를 사용할 수 있습니다.
1. [판매자 ID를 가져와서 [!DNL Payment Services] 판매자 ID를](production.md#configure-pricing-tier)판매처에 제공하여 올바른 가격 책정 계층을 구성하세요.
1. [실시간 결제 처리를 시작하려면 [!DNL Payment Services] 실시간 모드에서 사용](production.md#enable-live-payments)하세요.
1. [샌드박스](sandbox.md#test-in-sandbox-environment) 및 [프로덕션](production.md#test-in-production) 환경 모두에서 결제를 테스트합니다.

[![자세히 알아보기](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>관리자(1부)에서 Commerce 서비스를 구성하지 않으면 샌드박스 또는 라이브 결제를 설정할 수 없습니다.

>[!MORELIKETHIS]
>
> * [문제 해결 [!DNL Payment Services] 설치](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [PayPal 샌드박스 계정이 확인되지 않음](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [지연 [!DNL Payment Services] 보고서 데이터](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [샌드박스 환경에서 결제를 처리할 때 PayPal로 신용 카드 테스트 실패](https://experienceleague.adobe.com/ko/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [확장 사용 안 함 [!DNL Payment Services] 확장 사용 안 함](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)