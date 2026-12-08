---
title: 상당한 사기 방지
description: Signifyd를 사용하여 [!DNL Payment Services]에 대해 자동화된 사기 방지를 사용하도록 설정합니다.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# 상당한 사기 방지

[Signifyd 확장](https://commercemarketplace.adobe.com/signifyd-module-connect.html)을(를) 사용하여 [!DNL Payment Services]에 대해 자동 사기 방지 기능을 활성화할 수 있습니다.

Adobe Commerce은 Signifyd 버전 5.4.0 이상을 지원합니다. [!DNL Payment Services]은(는) 사전 인증 및 사후 인증 Signifyd 흐름을 지원합니다.

Signifyd/[!DNL Payment Services] 통합은 신용 카드, 직불 카드, 저장된 카드, 관리자를 통한 체크아웃, PayPal 및 Apple Pay 결제 방법에 대한 적용 범위를 제공합니다. 일부 거래 내역은 Payment Services와 Signifyd 간에 공유되지 않지만 Signifyd는 모든 결제 수단에 대해 포괄적인 위험 범위를 제공하여 높은 수준의 보호를 보장합니다.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button)은(는) Signifyd와 호환되지 않습니다.

확장 설치 및 구성에 대한 자세한 내용은 [Signifyd 설명서](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension)를 참조하십시오.

## 온보딩

[!DNL Payment Services]에서 사용할 수 있도록 확장을 온보딩하기 위해 Signifyd와 직접 통신합니다. [!DNL Payment Services] 구성이 필요하지 않습니다. 설치 후 관리자에서 Signifyd 확장을 구성할 수 있습니다. Signifyd는 이 확장과 관련된 모든 지원을 관리합니다.

Signifyd로 온보딩할 때 다음을 수행해야 합니다.

1. 새 계정을 설정하려면 Signifyd에 문의하십시오.
1. 기본적으로 Signifyd는 현재 지원하지 않는 다른 결제 옵션에 대해 트리거되지 않도록 [허용 목록에추가된](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md)입니다. 특정 결제 방법을 제한하려면 변경해야 합니다.
1. Signifyd에 확인, PayPal에 상인의 사기 보호 설정을 통해 Signifyd에 의해 승인될 수있는 주문을 거부하지 않습니다.
1. [!DNL Payment Services]과(와) 호환되도록 Signifyd 확장을 활성화하십시오.
   * _Live_ 모드에서 [!DNL Payment Services]을(를) 사용하는 경우 Signifyd는 프로덕션 모드여야 합니다.
   * _샌드박스_ 모드에서 [!DNL Payment Services]을(를) 사용하는 경우 Signifyd는 테스트 모드여야 합니다.

## 구성

Signifyd는 주문에 대해 일부 조치를 취하므로 [!DNL Payment Services]에 대해 설정한 결제 조치를 기반으로 적절하게 작동하도록 확장을 구성해야 합니다.

이러한 구성 옵션은 결제 서비스 및 Signifyd 통합과 호환되지 않습니다.

* [!DNL Payment Services]이(가) `Authorize` 결제 작업 _과(와)_(으)로 구성된 경우 _[!UICONTROL Decline Guarantees]_&#x200B;옵션이&#x200B;**신용 메모 만들기**(으)로 설정된 Signifyd는 `PostAuth` 모드에 있습니다.

  이유: [!DNL Payment Services]은(는) Signifyd가 환불을 시도하는 인증 거래를 만듭니다.


* [!DNL Payment Services]이(가) `Authorize and Capture` 결제 동작 _을(를) 사용하여 구성되었습니다._ Signifyd는 `PostAuth` 모드에 있습니다. _[!UICONTROL Decline Guarantees]_&#x200B;옵션은&#x200B;**주문 취소**(으)로 설정되어 있습니다.

  이유: [!DNL Payment Services]은(는) Signifyd가 무효화하려고 시도하는 캡처 트랜잭션을 만듭니다.


[확장 구성](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension)에 대한 자세한 내용은 Signifyd 설명서를 참조하십시오.

[주문 워크플로우에 대해 자세히 알아보기](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works)하려면 Signifyd 설명서를 참조하십시오.
