---
title: Hyvä Checkout용 [!DNL Payment Services] 설치
description: Hyvä Checkout용 결제 서비스 호환성 모듈을 설치하고 구성합니다.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="PaaS만" type="Informative" url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Hyvä Checkout용 [!DNL Payment Services] 설치

[!DNL Payment Services] 호환성 모듈을 설치하여 클라우드 또는 온-프레미스 또는 [!DNL Magento Open Source]에서 [!DNL Adobe Commerce]의 Hyvä Checkout에서 [!DNL Payment Services]을(를) 사용합니다.

## 요구 사항

| 구성 요소 | 필수 버전 |
| --- | --- |
| [!DNL Adobe Commerce] 또는 [!DNL Magento Open Source] | 2.4.6 이상 |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 이상 |
| 휘바 체크아웃 | 1.3.6 이상 |
| PHP | 설치된 Commerce 버전에서 지원하는 버전 |

호환성 모듈을 설치하기 전에:

* [설치 [!DNL Payment Services]](install.md), [온보딩](onboard.md)을 완료한 다음 [확장을 구성](configure-admin.md)합니다.
* Hyvä Checkout이 활성화되어 있는지 확인합니다.
* Magento 및 Hyvä 저장소에 대한 Composer 액세스 권한이 있는지 확인합니다.

## 모듈 설치

Commerce 프로젝트 루트에서 다음 명령을 실행합니다.

클라우드 인프라의 [!DNL Adobe Commerce]에 대해 이러한 변경 내용을 프로젝트의 빌드 및 배포 워크플로우에 통합합니다. 클라우드 및 온-프레미스 설치 규칙용 [확장 설치 [!DNL Payment Services] 2&rbrace;를 참조하세요.](install.md)

1. 패키지를 설치합니다.

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. 모듈을 활성화하고 데이터베이스를 업데이트합니다.

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. 프로덕션 모드에서만 종속성 삽입을 컴파일하고 정적 콘텐츠를 배포합니다.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   `en_GB`을(를) 배포에 사용되는 로케일 또는 로케일로 바꾸십시오.

1. 캐시를 지웁니다.

   ```bash
   bin/magento cache:clean
   ```

## 결제 방법 구성

1. _관리자_ 사이드바에서 **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**(으)로 이동합니다.
1. 왼쪽 패널에서 **[!UICONTROL Sales]**&#x200B;을(를) 확장하고 **[!UICONTROL Payment Methods]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**&#x200B;을(를) 확장한 다음 **[!UICONTROL Payment Services]**&#x200B;을(를) 확장합니다.
1. 제품 페이지, 미니 장바구니 및 장바구니 페이지에서 제공할 결제 방법 및 배치를 구성합니다. 나중에 지불 및 Venmo를 포함하여 [Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay) 및 [PayPal 결제 단추](configure-admin.md#paypal-payment-buttons)를 참조하세요.
1. 변경 내용을 저장하려면 **[!UICONTROL Save Config]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**(으)로 이동한 다음 **[!UICONTROL Flush Cache]**&#x200B;을(를) 클릭하여 모든 잘못된 캐시를 새로 고칩니다.

필요한 경우 **[!UICONTROL Hyvä Checkout Messages]**&#x200B;을(를) 조정할 수도 있습니다. 기본적으로 모든 메시지가 활성화되고 메시지 지속 시간은 5초입니다.

## 가용성 및 제한 사항

* Fastlane은 Hyvä 호환성 모듈에서 지원되지 않으며 Hyvä Checkout에서 자동으로 숨겨집니다.
* 전자 지갑 단추는 구매자의 디바이스, 브라우저, 국가 및 전자 지갑이 적합한 경우에만 나타납니다.
* Apple Pay를 사용하려면 해당 단추가 사용되는 각 도메인을 확인해야 합니다. [Apple 결제 구성](configure-admin.md#apple-pay)을 참조하세요.

결제 설정의 유효성을 검사하려면 [테스트 및 유효성 검사](test-validate.md)를 참조하세요.
