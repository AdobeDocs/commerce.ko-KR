---
title: '[!DNL Payment Services]에서 체크아웃'
description: 고객의 요구 사항에 맞게 [!DNL Payment Services] 체크아웃을 사용자 지정합니다.
feature: Payments, Checkout, Paas, Saas
exl-id: 47df165f-2145-4e0e-b272-54b8e768cf19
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 0%
---

# [!DNL Payment Services]에서 체크아웃

쇼핑객에게 가장 적합한 Adobe Commerce [!DNL Payment Services]에 대한 체크아웃을 구성할 수 있습니다. [주문 자동 무효화](#order-auto-voided-if-error) 및 [신용 카드 보관](#credit-card-vaulting)과 같은 기능을 통해 쇼핑객이 원활한 사용자 경험을 할 수 있습니다.

스토어에서 Hyvä Checkout을 사용하는 경우 호환성 모듈 요구 사항 및 설정을 보려면 [Hyvä Checkout용 설치 [!DNL Payment Services] 설치](hyva-checkout.md)를 참조하십시오.

## 오류 발생 시 자동 무효화된 주문

체크아웃 중에 오류가 발생하면 [!DNL Payment Services]에서 자동으로 주문을 보이드/취소합니다.

구매자의 체크아웃 페이지에 오류 메시지가 표시됩니다. 메시지는 다를 수 있습니다.

![확인하는 동안 오류 발생](assets/user-checkout-error.png "체크 아웃하는 동안 오류 발생"){width="600" zoomable="yes"}

취소된 주문과 관련된 댓글도 특정 [주문](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/orders?lang=en)의 관리자에 표시됩니다.

![주문 관리에서 주문 주석을 취소함](assets/admin-checkout-error.png "주문 관리에서 주문 주석을 취소함"){width="600" zoomable="yes"}

구매자가 주문에 대한 인증을 받았지만 주문이 만들어지지 않고 `Capture`(으)로 변환된 경우 주문이 자동 무효화됩니다. 이 프로세스는 구매자의 신용 카드에 크레딧이 예약되지 않도록 하며 표준 29일 기간이 끝날 때 승인이 무효화될 때 발생하는 결제 제공업체 수수료를 방지합니다.

>[!NOTE]
>
>주문 자동 무효화는 고객이 `Authorize and Capture` 모드가 아닌 `Authorize` 모드로 설정된 결제 방법을 사용하는 경우에만 발생합니다.

## 제품 페이지에서 체크아웃

고객이 제품 페이지에서 직접 체크아웃할 때 PayPal 또는 [!DNL Pay Later] 단추를 사용하면 현재 제품 페이지에 표시된 항목만 구입됩니다. 고객의 장바구니에 이미 있는 항목은 체크아웃 플로우에 추가되지 않으며 구매되지 않습니다.

이 기능을 사용하면 고객은 이전에 장바구니에 추가한 항목을 그대로 유지하면서 현재 보고 있는 항목을 빠르게 구매할 수 있습니다.
고객이 주문을 취소하면 현재 제품 페이지의 항목이 고객의 장바구니에 추가됩니다.

고객이 제품 페이지에서 체크아웃 플로우를 입력하면 체크아웃 페이지가 간소화되며 보기에는 주문 관련 데이터와 옵션만 표시됩니다.

## 신용 카드 보관

구매자는 웹 사이트 수준(동일한 가맹점 계정 내 모든 매장)에서 향후 구매를 위해 신용 카드 정보를 저장(저장)할 수 있습니다.

자세한 내용은 [신용 카드 보관](vaulting.md)을 참조하세요.
