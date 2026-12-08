---
title: 결제 옵션
description: 스토어 고객이 사용할 수 있는 방법을 사용자 지정하려면 결제 옵션을 설정하십시오.
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# 결제 옵션

[!DNL Adobe Commerce] 및 [!DNL Magento Open Source] [!DNL Payment Services]을(를) 사용하면 여러 결제 옵션을 사용할 수 있습니다.

[홈 설정](payments-home.md) 또는 [스토어 구성](configure-admin.md)에서 이러한 결제 옵션을 구성할 수 있습니다(레거시 결제 옵션 또는 다중 스토어 설정에 권장).

체크아웃 프로세스의 위치에 따라 각 결제 방법마다 다른 동작이 있습니다.

* 제품 페이지 - 항목에 대한 제품 페이지
* 미니 장바구니 - 제품이 장바구니에 추가되었을 때 장바구니 아이콘을 클릭하면 사용할 수 있습니다.
* 장바구니—미니 장바구니에서 _장바구니 보기 및 편집_&#x200B;을 클릭하면 사용할 수 있습니다.
* 체크아웃 보기—미니 장바구니 또는 장바구니에서 _체크아웃 진행_&#x200B;을 클릭하면 사용할 수 있습니다.

>[!IMPORTANT]
>
>결제를 처리하려면 [!DNL Payment Services] 온보딩을 완료해야 합니다.

## 표준 및 고급 결제 경험

[!DNL Payment Services]은(는) 운영하는 국가에 따라 **고급**(전체 지원) 및 **표준**(빠른 체크아웃) 결제 옵션과 온보딩 흐름을 제공합니다.

* **고급** - 현재 [완전히 지원되는 국가](compatibility.md#standard-vs-advanced-payment-services-experience)에서 사용 가능한 모든 [결제 옵션](../payment-services/payments-options.md)을 사용할 수 있습니다. 실시간 결제를 활성화하려면 온보딩 중에 [고급 온보딩 옵션](../payment-services/production.md#advanced-onboarding)을 선택하세요.

* **표준** - 일부 결제 옵션(빠른 체크아웃)(PayPal 신용 카드 및 직불 카드)은 사용 가능한 다른 지원 국가에서 사용할 수 있습니다. 이 온보딩 옵션에는 [신용 카드 필드](#credit-card-fields) 및 [Apple 결제](#apple-pay-button)를 사용할 수 없습니다. 실시간 결제를 사용하려면 온보딩 중에 [표준 온보딩 옵션](../payment-services/production.md#standard-onboarding)을 선택하세요.

고급 및 표준 온보딩 완료에 대한 자세한 내용은 [프로덕션에 대해  [!DNL Payment Services] 사용](../payment-services/production.md#complete-merchant-onboarding)을 참조하세요.

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields]에서 신용 카드 또는 직불 카드 결제 방법을 간단하고 안전하게 체크아웃할 수 있습니다. 쇼핑객이 신용 카드 필드를 사용하여 체크아웃할 때 구매자의 이름, 청구 주소 및 신용 또는 직불 카드 정보를 입력하여 주문합니다. 고객 정보는 구매 세션 중에 안전하게 사용되어 체크아웃 과정을 원활하게 안내합니다.

![체크아웃 중인 신용 카드 필드](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### [!DNL Fastlane] 단추

[!DNL Fastlane]은(는) 빠르고 안전하며 번거롭지 않은 온라인 결제 방법을 제공합니다. **게스트 체크아웃**&#x200B;을 수행하는 동안 향후에 더욱 빠른 구매를 위해 카드와 배송 세부 정보를 안전하게 저장할 수 있습니다.

>[!NOTE]
>
> [Hyvä 테마](hyva-themes.md#availability-and-limitations) 또는 [Hyvä 체크아웃](hyva-checkout.md#availability-and-limitations) 호환성 모듈은 Fastlane을 지원하지 않습니다.

* **인증된 쇼핑객을 즉시 액세스**: 수백만 명의 재방문 고객을 인식하여 몇 초 만에 원활한 결제를 수행할 수 있습니다.
* **매출 증대**: 더 완료된 구매를 통해 전환율과 인증률을 향상시킵니다.
* **체크아웃 가속화**: 안전하고 암호가 없는 로그인 환경을 통해 체크아웃 프로세스를 간소화합니다.

[!DNL Fastlane]이(가) 활성화되면 기본적으로 [!UICONTROL Credit Card Fields] 옵션이 비활성화됩니다.

>[!NOTE]
>
> 샌드박스 인스턴스에서 Fastlane 트랜잭션은 트랜잭션 활동 보기에 배송 주소를 표시하지 않습니다.

자세한 내용은 [Fastlane by PayPal](https://www.paypal.com/us/fastlane){target=_blank} 항목을 참조하십시오.

### [!DNL Apple Pay] 단추

[!DNL Apple Pay]을(를) 사용하면 가맹점은 안전하고 간소화된 체크아웃 환경(가맹점 계정당 최대 99개의 도메인)을 제공하여 전환을 늘릴 수 있습니다.

* **Safari(macOS 및 iOS)** — [!DNL Apple Pay] 버튼은 체크아웃(빠른 체크아웃) 시작 및 최종 체크아웃 페이지에서 고객의 Apple 디바이스에서 직접 저장된 결제, 연락처 및 배송 세부 정보를 자동으로 채웁니다.
* **Chrome, Firefox 및 Microsoft Edge** — 구매자는 **빠른 체크아웃** 및 **최종 체크아웃 단계** 동안 모두 [!DNL Apple Pay]을(를) 사용할 수 있습니다. 데스크톱에서 **QR 코드**&#x200B;가 표시되므로 쇼핑객이 지갑 흐름을 열기 위해 카메라 앱을 사용하여 **iPhone**(iOS 18 이상)의 Apple Pay 시트에서 결제를 완료합니다.

이 흐름에 대한 Apple 개요는 [전자 지갑의 새로운 기능 및 [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank}(Apple 개발자, WWDC24)을 참조하십시오.

미니카트의 ![Apple 결제 단추](assets/applepay-button.png){width="500" zoomable="yes"}

사용하도록 설정하면 제품 페이지, 미니 장바구니, 장바구니 및 체크아웃 보기에서 [!DNL Apple Pay] 단추가 표시됩니다. 저장소 구성 또는 확장의 홈에서 [!DNL Apple Pay]을(를) 구성할 수 있습니다.

고객은 [!DNL Apple Pay] 빠른 체크아웃 중에 **단일 장바구니 가격 규칙(쿠폰) 코드**&#x200B;을(를) 적용하거나 제거할 수 있습니다.

>[!NOTE]
>
> Apple Pay 도메인 인증 인증서가 이미 [!DNL Payment Services] 코드에 포함되어 있습니다. `/.well-known/apple-developer-merchantid-domain-association` 경로가 200 응답 코드를 반환하는지 확인하십시오. Apple Pay와 통합하려면 [PayPal 개발자 설명서](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file)를 참조하세요.

**Apple Pay 도메인 확인** 인증서에 대한 자세한 내용을 보려면 여기를 클릭하십시오.

자세한 내용은 [설정](configure-admin.md#apple-pay)을 참조하세요.

#### [!DNL Apple Pay] Express 제한 사항

[!DNL Apple Pay] 페이시트의 **프로모션 코드**

* [!DNL Apple Pay] 지불표에 입력한 프로모션 코드는 빠른 흐름에만 적용됩니다. 표준 체크아웃 페이지에서 [!DNL Apple Pay]을(를) 선택한 경우에는 적용되지 않습니다.
* [!DNL Apple Pay] 페이시트당 **one** 프로모션 코드만 적용할 수 있습니다.
* [!DNL Apple Pay] 검토 페이지가 없습니다. 구매자가 급부표에서 직접 구매를 완료합니다.
* 쇼핑객이 [!DNL Apple Pay] 페이시트를 닫았다가 다시 열면 이전에 입력한 프로모션 코드가 기억되지 않습니다. 할인 금액만 합계에 반영됩니다.

**비Safari 브라우저**

* [!DNL Apple Pay] 단추가 빠른 체크아웃 흐름 또는 표준 체크아웃 흐름의 Android 장치에서 렌더링되지 않습니다.
* **가상 제품**&#x200B;의 경우 [!DNL Apple Pay] 결제 시트에 배송 주소를 묻는 메시지가 표시됩니다. 쇼핑객이 결제를 승인할 때까지 Apple에서 청구 주소를 제공하지 않기 때문에 이 주소는 합계를 계산하기 위한 청구 주소의 최적 예상 비용으로 사용됩니다.

### [!DNL Google Pay] 단추

[!DNL Google Pay]을(를) 체크아웃 환경에 통합하면 판매자는 구매자의 Google 계정에서 저장된 결제, 연락처 및 배송 정보를 수집하여 지원되는 브라우저와 앱 전반에서 편리하고 능률적인 체크아웃을 제공할 수 있습니다.

[!DNL Google Pay]은(는) 특정 국가 또는 지역 및 특정 장치에서만 사용할 수 있습니다. 자세한 내용은 [[!DNL Google Pay] 설명서](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration)를 참조하세요.

![체크아웃의 Google 결제 단추](assets/google-pay-button.png){width="500" zoomable="yes"}

사용하도록 설정하면 제품 페이지, 미니 장바구니, 장바구니 및 체크아웃 보기에서 [!DNL Google Pay] 단추가 표시됩니다. 자세한 내용은 [설정](configure-admin.md)을 참조하세요.

[!DNL Google Pay] **express** 체크아웃은 Google 결제 시트에 **배송 방법을 표시하고** 선택적 **검토** 단계를 지원하고(**[검토 건너뛰기](configure-admin.md#google-pay)** 구성) 체크아웃 중에 **홍보 코드** 필드를 포함할 수 있습니다.

>[!NOTE]
>
> [!DNL Google Pay] API는 보안 컨텍스트의 웹 사이트에서만 사용할 수 있습니다. 자세한 내용은 [문제 해결](https://developers.google.com/pay/api/web/support/troubleshooting) 설명서를 참조하십시오.

#### [!DNL Google Pay] Express 제한 사항

**급여표에서 배송**

* **시트 내 배달** 동작(클라이언트측 배달 콜백)은 [Google 결제 구성](configure-admin.md#google-pay)에서 **[!UICONTROL Skip Review]**&#x200B;이(가) `Yes`(으)로 설정된 경우에만 사용할 수 있습니다.

[!DNL Google Pay] 페이시트의 **프로모션 코드**

* [!DNL Google Pay] 지불표에 입력한 프로모션 코드는 빠른 흐름에만 적용됩니다. 표준 체크아웃 페이지에서 [!DNL Google Pay]을(를) 선택한 경우에는 적용되지 않습니다.
* 스토어에서 주문당 여러 개의 쿠폰을 허용하는 경우에도 [!DNL Google Pay] 페이시트당 **one** 프로모션 코드만 적용할 수 있습니다. (여러 쿠폰은 표준 장바구니 및 체크아웃에서 계속 지원됩니다.)
* 프로모션 코드는 기프트 카드 상품에 적용 할 수 없습니다.
* 프로모션 코드 필드가 **Android 장치에서 지원되지 않음**.
* [!DNL Google Pay] 페이시트에 추가된 코드는 Commerce 장바구니 페이지가 아닌 페이시트에서만 제거할 수 있습니다.
* Adobe Commerce 2.4.4-2.4.6에서 플랫폼 제한으로 인해 [!DNL Google Pay] 급여 시트의 할인 라인에 값이 표시되지 않을 수 있습니다.
* Adobe Commerce 2.4.7에서는 GraphQL 응답의 플랫폼 제한으로 인해 할인 값이 일부 제품(주로 다운로드 가능한 제품)의 [!DNL Google Pay] 페이시트에 표시되지 않을 수 있습니다.
* 자동 [장바구니 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart)이 적용되는 경우(예: &quot;$50 off when spending us $200&quot;), 이 규칙은 쇼핑객이 급여시트에서 적용하는 모든 코드와 결합됩니다. [!DNL Google Pay] 지불 시트에 표시되는 합계는 주문 요약과 다를 수 있습니다.

### [!DNL PayPal Payment Buttons]

[!DNL PayPal payment buttons]을(를) 사용하면 쇼핑객이 저장된 결제 방법 또는 PayPal 오퍼를 사용하여 체크아웃할 수 있습니다. PayPal은 향후 구매를 위해 배송 및 청구 주소와 결제 세부 정보를 저장할 수 있습니다.

![PayPal 단추](assets/paypal-button.png){width="350" zoomable="yes"}

저장소 구성 또는 [!DNL Payment Services] 홈에서 [!UICONTROL PayPal payment buttons]을(를) 구성할 수 있습니다.

PayPal의 [결제 방법 설명서](https://developer.paypal.com/payment-methods)에서 국가별 결제 방법의 사용 가능 여부에 대해 알아보세요.

#### [!DNL PayPal] 단추

고객은 PayPal 버튼을 사용하여 쉽고 안전하게 체크아웃할 수 있습니다

제품 페이지, 미니 장바구니, 장바구니 및 체크아웃 보기에서 [!DNL PayPal] 단추를 볼 수 있습니다.

#### PayPal Express 검토 페이지

[!DNL Payment Services] 2.17.0 이상에서는 상인이 PayPal Express 체크아웃에 대한 선택적 상인의 검토 페이지를 구성할 수 있습니다. 이 페이지는 PayPal 결제 모달과 별개이며 고객이 주문을 하기 전에 최종 주문 총액과 해당 약관을 검토할 수 있습니다.

이 단계를 제어하려면 [PayPal 결제 단추 구성](configure-admin.md#paypal-payment-buttons)에서 **[!UICONTROL Skip Review]**&#x200B;을(를) 사용합니다.

* `No` - 구매자가 PayPal 결제 양식을 완료한 후 가맹점 리뷰 페이지로 돌아가서 주문을 확인하기 전에 주문을 확인합니다.
* `Yes`—판매자 검토 페이지를 건너뛰었습니다.

리뷰-페이지 설정은 적용 가능한 규제 요구 사항을 충족시키기 위한 판매자의 책임을 대체하지 않는다. 기존 [Google 결제 검토 페이지 설정](configure-admin.md#google-pay)이 별도로 구성되어 있습니다.

#### [!DNL Venmo] 단추

고객은 제품 페이지, 미니 장바구니, 장바구니 및 체크아웃 보기에서 볼 수 있는 [Venmo](https://venmo.com/) 단추를 사용하여 체크아웃할 수 있습니다.

#### PayPal 직불 또는 신용카드 단추

고객은 PayPal 직불 또는 신용카드 버튼을 사용하여 체크아웃할 수 있습니다.

PayPal 직불 또는 신용 카드 버튼은 체크아웃 페이지에서 볼 수 있습니다.

이 옵션은 신용카드 통합에 대한 대안으로 PayPal 호스팅 버튼을 사용하여 구매자에게 직불 또는 신용카드 결제 옵션을 제공하는 데 사용할 수 있습니다.

#### [!DNL Pay Later] 단추

고객에게 단기, 무이자 결제 및 기타 금융 옵션을 제공하여 지금 구입하고 나중에 [!DNL Pay Later] 버튼을 사용하여 결제할 수 있도록 하십시오.

제품 페이지, 미니 장바구니, 장바구니 및 체크아웃 보기에서 [!DNL Pay Later] 단추를 볼 수 있습니다.

PayPal 개발자 설명서에서 [나중에 결제 오퍼](https://developer.paypal.com/pay-later/overview#us)에 대한 정보를 참조하십시오. **국가 또는 지역** 드롭다운을 사용하여 관심 지역을 선택하십시오.

[설정](configure-admin.md#paypal-payment-buttons) 구성을 업데이트하여 [!DNL Pay Later] 메시지를 사용하지 않도록 설정하거나 사용하도록 설정하는 방법에 대해 알아봅니다.

##### 선택 사항입니다. 나중에 결제 메시지 구성

[나중에 결제](configure-admin.md#paypal-payment-buttons)에 대한 **메시지 구성**&#x200B;을 통해 판매자는 이 결제 옵션의 기본 스타일을 수정할 수 있습니다. [설정](configure-admin.md#paypal-payment-buttons) 구성에서 **[!UICONTROL Display Pay Later Message]**&#x200B;을(를) `Yes`(으)로 설정하면 **[!UICONTROL PayPal Pay Later messaging]**&#x200B;의 스타일을 설정할 수 있도록 **[!UICONTROL Configure Messaging]** 모달 단추가 표시됩니다.

![나중에 결제 메시지](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### PayPal 결제 버튼에 대한 서버측 배송 콜백

PayPal, Pay Later 및 Venmo 결제 방법에서는 PayPal이 Commerce 인스턴스와 직접 통신하여 배송 옵션을 검색하고 합계를 실시간으로 계산할 수 있는 [서버측 배송 콜백](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module)을 사용합니다.

배송비와 세금은 콜백을 통해 동적으로 계산되기 때문에 구매자는 업데이트된 배송 옵션과 합계를 PayPal 또는 Venmo 결제 모달에서 직접 볼 수 있습니다. PayPal Express Checkout의 경우 선택적 [가맹점 리뷰 페이지](#paypal-express-review-page)는 **[!UICONTROL Skip Review]**&#x200B;에서 제어하는 PayPal 결제 양식 뒤에 별도의 단계입니다.

>[!NOTE]
>
>콜백 끝점은 공개적으로 사용할 수 있어야 하며 5초 이내에 응답해야 합니다. 응답 시간이 이 제한을 초과하면 PayPal이 팝업에 오류 메시지를 표시합니다. 이러한 지불 방법을 로컬에서 테스트하는 방법에 대한 자세한 내용은 [로컬 개발 환경에서 테스트](test-validate.md#test-on-local-development-environments)를 참조하십시오.

### PayPal 결제 버튼만 사용

스토어를 프로덕션 모드로 빠르게 전환하려면 PayPal 신용카드 결제 옵션을 사용하는 대신 _only_ PayPal 결제 버튼(Venmo, PayPal 등)을 구성할 수 있습니다.

이를 통해 다음을 수행할 수 있습니다.

* Venmo 및 PayPal 버튼을 포함한 다양한 결제 옵션을 제공하여 PayPal 호스팅 카드 필드를 비활성화하고 기존 신용카드 제공업체를 사용할 수 있습니다.
* PayPal의 기타 결제 옵션을 사용하면서 신용 카드 결제를 위해 기존 신용카드 제공업체를 이용하십시오.
* PayPal이 신용 카드를 지원하지 않는 지역의 PayPal 결제 버튼을 결제 옵션으로 사용합니다.

**PayPal 결제 버튼(_PayPal 신용카드 결제 옵션 없음_)을 사용하여 _전용_으로 결제 캡처**:

1. 스토어가 [프로덕션 모드](configure-admin.md#general-configuration)에 있는지 확인하십시오.
1. 설정에서 [원하는 PayPal 결제 단추를 구성하십시오](configure-admin.md#paypal-payment-buttons).
1. _[!UICONTROL Payment buttons]_&#x200B;섹션에서&#x200B;**[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;옵션을_&#x200B;끄기&#x200B;_합니다.

**기존 신용 카드 공급자 _및_ PayPal 결제 단추**&#x200B;로 결제를 캡처하려면:

1. 스토어가 [프로덕션 모드](configure-admin.md#general-configuration)에 있는지 확인하십시오.
1. [원하는 PayPal 결제 단추를 구성하십시오](configure-admin.md#paypal-payment-buttons).
1. _[!UICONTROL Payment buttons]_&#x200B;섹션에서&#x200B;**[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;옵션을_&#x200B;끄기&#x200B;_합니다.
1. _[!UICONTROL Credit card fields]_&#x200B;섹션에서&#x200B;**[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;옵션을_&#x200B;해제&#x200B;_하고 [기존 신용 카드 공급자 계정](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/payments/payments#payments)을 사용하세요.

## 로컬 결제 방법

로컬 결제 방법(LPM)은 기존 카드 기반 옵션과 함께 은행 송금 및 현지화된 결제 솔루션과 같은 지역별 및 로컬 결제 방법을 지원합니다. 판매자는 Commerce 구성 내에서 직접 사용 가능한 LPM을 활성화하거나 비활성화할 수 있습니다. LPM은 Adobe의 결제 기능을 확장하고, 유럽 시장의 요구를 지원하며, 체크아웃 현지화를 개선하고, 전환, 판매자 채택 및 구매자 만족도를 높이는 데 도움을 줍니다.

사용 가능한 LPM은 다음과 같습니다.

| 결제 방법 | 국가 | 통화 |
|----------------|-----------|----------|
| 반접점 | 벨기에 | EUR |
| 블릭 | 폴란드 | 계획됨 |
| eps | 오스트리아 | EUR |
| 아이딜 | 네덜란드 | EUR |
| 마이뱅크 | 이탈리아 | EUR |
| 프르젤레위24 | 폴란드 | EUR, 계획된 |

LPM은 청구 주소 및 웹 사이트의 기본 통화에 따라 고객에게 표시됩니다. 결제 방법은 두 조건이 모두 결제 방법의 요구 사항과 일치하는 경우에만 나타납니다.

자세한 내용은 [로컬 결제 방법 구성](configure-admin.md#local-payment-methods)을 참조하십시오.

## 빠른 체크아웃 단추

더 빠른 체크아웃 경험을 장려하기 위해 체크아웃 플로우 시작 시 빠른 결제 옵션을 사용할 수 있습니다. 고객은 PayPal, PayPal Pay Later, Venmo, Apple Pay 또는 Google Pay를 사용하여 구매를 완료할 수 있습니다.

활성화되면 체크아웃 프로세스 초기에 빠른 체크아웃 버튼이 표시돼 디지털 지갑 결제수단을 선호하는 고객에게 더 빠른 구매경로를 제공한다.

빠른 체크아웃 버튼을 사용하려면 각 결제 방법을 개별적으로 구성하십시오.

* **PayPal 및 나중에 결제**: [PayPal 결제 단추](configure-admin.md#paypal-payment-buttons) 설정에서 **[!UICONTROL Show buttons at start of checkout]**&#x200B;을(를) 사용하도록 설정합니다.

* **Apple 결제**: [Apple 결제](configure-admin.md#apple-pay) 설정에서 **[!UICONTROL Show Apple Pay at start of checkout]**&#x200B;을(를) 활성화합니다.

* **Google 결제**: [Google 결제](configure-admin.md#google-pay) 설정에서 **[!UICONTROL Show Google Pay at start of checkout]**&#x200B;을(를) 활성화합니다.

>[!NOTE]
>
>결제 방법 사용 가능 여부는 구매자의 위치에 따라 다릅니다. 샌드박스 테스트를 위해 다른 지역을 시뮬레이션하려면 [구매자의 국가](sandbox.md#buyers-country) 구성을 사용합니다. 예를 들어 벤모는 미국에서만 사용할 수 있습니다. 후불 결제는 미국과 영국에서 이용 가능합니다.

## 체크아웃 옵션

구매자의 결제 방식을 일치시키려면 [!DNL Payment Services]&#x200B;(으)로 Adobe Commerce 체크아웃 환경을 구성하십시오. 신용 카드 [보관](vaulting.md) 및 주문 자동 무효화와 같은 기능을 통해 고객을 위한 원활하고 번거로운 트랜잭션을 수행할 수 있습니다.

Adobe Commerce 및 Magento Open Source [!DNL Payment Services]을(를) 사용하면 여러 체크아웃 경험을 사용할 수 있습니다. 체크아웃 프로세스의 위치에 따라 각 결제 방법마다 다른 동작이 있습니다.

* 제품 페이지 - 항목에 대한 제품 페이지

* 미니 장바구니 - 제품이 장바구니에 추가되었을 때 장바구니 아이콘을 클릭하면 사용할 수 있습니다.

* 장바구니 - 미니 장바구니에서 보기를 클릭하고 장바구니를 편집할 때 사용할 수 있습니다

* 체크아웃 보기 - 미니 카트 또는 장바구니에서 체크아웃 진행 을 클릭하면 사용할 수 있습니다.

### 주문 다시 계산

고객이 미니 장바구니, 장바구니 또는 제품 페이지에서 PayPal 체크아웃 플로우를 입력하면 PayPal 결제 모달에서 선택한 배송 주소를 검토할 수 있습니다. 고객이 배송 방법을 선택한 후 주문 금액이 다시 계산되고 고객은 배송 비용과 세금을 볼 수 있습니다. PayPal Express Checkout의 경우 선택적 [가맹점 리뷰 페이지](#paypal-express-review-page)를 사용하면 고객이 주문을 하기 전에 최종 총계 및 적용 가능한 약관을 검토할 수 있습니다.

고객이 체크아웃 페이지에서 체크아웃 플로우를 입력하면 시스템에서 배송 주소와 최종 계산된 금액을 이미 알고 있으며 합계가 적절히 표시됩니다.

납세의무자, 운송비, 판매세는 장소마다 매우 다양할 수 있다. [!DNL Payment Services]이(가) 배송 주소 및 요금을 받은 후 적용 가능한 모든 비용을 빠르게 다시 계산하고 마지막 체크아웃 단계에서 적절하게 표시합니다.

[PayPal의 결제 방법](https://developer.paypal.com/payment-methods){target=_blank} 설명서에서 국가별 결제 방법을 사용할 수 있는지 알아보세요.
