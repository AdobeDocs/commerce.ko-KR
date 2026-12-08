---
title: 빈 공간
description: Void를 사용하면 구매 금액에 대한 승인이 차단되거나 보류된 신용 카드 또는 직불 카드 계정의 자금을 확보할 수 있습니다.
exl-id: 029a7038-2812-46ce-b188-929a7a758d89
feature: Payments, Checkout, Paas, Saas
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
source-wordcount: '244'
ht-degree: 0%
---
# 빈 공간

[!DNL Payment Services]은(는) 트랜잭션 무효화를 위한 Commerce의 기존 기능을 지원합니다. 무효는 구매 금액에 대한 승인이 보유 중인 신용 또는 직불 카드 계좌에서 자금을 릴리즈합니다. 결제가 아직 포착되지 않은 경우에만 거래를 무효화할 수 있습니다.

* 스토어가 판매 시점에 펀드만 승인(캡처하지 않음)하도록 [구성](https://experienceleague.adobe.com/ko/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"}된 경우 스토어에서 구매하면 Commerce 관리자에서 `Processing` 상태의 주문이 발생합니다.

* 송장이 발행되지 않은 주문을 [취소](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/point-of-purchase/assist/customer-account-create-order){target="_blank"}할 수도 있습니다. 해당 취소 프로세스의 일부로 캡처되지 않은 승인도 무효화됩니다.

>[!NOTE]
>
>주문을 취소하면 공백도 생성되지만, 주문을 취소하면 취소가 트리거되지 않습니다.

주문의 기본 단계에 대한 자세한 내용은 핵심 사용 안내서의 [주문 워크플로](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/order-management/orders/order-processing){target="_blank"} 항목을 참조하십시오.

무효 기능과 주문 트랜잭션을 무효화하는 방법에 대한 자세한 내용은 핵심 사용 안내서의 [주문 처리](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/order-management/orders/order-processing#process-an-order){target="_blank"}를 참조하십시오.
