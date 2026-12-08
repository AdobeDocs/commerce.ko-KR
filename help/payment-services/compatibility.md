---
title: '[!DNL Payment Services]에 대한 호환성'
description: '[!DNL Payment Services]을(를) 해당 국가에서 사용할 수 있는지 여부 및 해당 버전이 Adobe Commerce 버전과 호환되는지 알아봅니다.'
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# [!DNL Payment Services]에 대한 호환성

[!DNL Payment Services]은(는) [!DNL Adobe Commerce as a Cloud Service], 지원되는 모든 버전의 [!DNL Adobe Commerce on Cloud]과(와) 온-프레미스 및 Magento Open Source에서 사용할 수 있습니다. 버전별 정보는 [라이프사이클 정책](https://experienceleague.adobe.com/ko/docs/commerce-operations/release/planning/lifecycle-policy) 페이지를 참조하세요.

## 사전 요구 사항

[!DNL Payment Services]을(를) 사용하려면 먼저 Commerce 인스턴스에 연결해야 합니다. **이 연결은 한 번만 수행합니다**.

1. 인스턴스가 연결되어 있는지 확실하지 않은 경우 **시스템** > 서비스 > **Commerce 서비스 커넥터**(으)로 이동하여 API 키 및 SaaS 식별자 세부 정보를 보십시오. 해당 값이 있으면 인스턴스가 연결됩니다.

1. 인스턴스를 계속 연결해야 하는 경우 [Commerce 서비스 커넥터](../landing/saas.md) 페이지에서 지침을 확인하십시오.

   >[!TIP]
   >
   > 자세한 내용은 [Adobe Commerce 서비스 커넥터](https://experienceleague.adobe.com/ko/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) 튜토리얼 비디오를 참조하십시오.

1. 인스턴스를 이미 연결한 경우 다음 단계를 위해 [온보딩](onboard.md) 페이지로 이동하십시오.

>[!IMPORTANT]
>
> [!DNL Payment Services]의 권한이 있는 모든 판매자는 **하나의 프로덕션 데이터 공간** 및 **두 개의 테스트 데이터 공간**&#x200B;을 사용할 수 있습니다.

## Hyvä 호환성

호환성 모듈은 [!DNL Adobe Commerce] 및 [!DNL Magento Open Source]에서 Hyvä 테마 및 Hyvä Checkout에 사용할 수 있습니다. 지원되는 버전 및 필수 구성 요소는 [Hyvä 테마 요구 사항](hyva-themes.md#requirements) 및 [Hyvä 체크아웃 요구 사항](hyva-checkout.md#requirements)을 참조하십시오.

## 표준 및 고급 [!DNL Payment Services] 경험

[!DNL Payment Services]은(는) 운영하는 국가에 따라 **표준**(빠른 체크아웃) 및 **고급**(전체 지원) 결제 옵션 및 온보딩 흐름을 제공합니다.

>[!NOTE]
>
> [!DNL Payment Services]은(는) 온보딩 중 [&#128279;](../payment-services/production.md#complete-merchant-onboarding)사용 가능한 다른 국가에 대해 [빠른 체크아웃 기능](../payment-services/payments-options.md)(결제 옵션 하위 집합)을 제공합니다.

### 어떤 [!DNL Payment Services] 옵션이 적합합니까?

>[!VIDEO](https://video.tv.adobe.com/v/3447925?captions=kor)

[!DNL Payment Services] 확장 설정에 대한 자세한 내용은 [연결](connect.md)을 참조하세요.

>[!BEGINTABS]

>[!TAB 표준(빠른 체크아웃)]

![확인](assets/icon-check.png) PayPal 체크아웃

![확인](assets/icon-check.png) PayPal 직불 또는 신용 카드 단추

![확인](assets/icon-check.png) 사용자 지정 체크 아웃 구성

![확인](assets/icon-check.png) 표준 가격

![확인](assets/icon-check.png) **200개 이상의 국가에서 사용 가능**

[![자세히 알아보기](assets/learn-more-button.svg)](onboard.md)

>[!TAB 고급(전체 지원)]

직불 카드 ![확인](assets/icon-check.png)

![확인](assets/icon-check.png) PayPal 크레딧

신용 카드 필드 ![확인](assets/icon-check.png)

![확인](assets/icon-check.png) Apple 결제 단추

![확인](assets/icon-check.png) Google 결제 단추

![확인](assets/icon-check.png) PayPal 결제 단추

![확인](assets/icon-check.png) 벤 단추

![확인](assets/icon-check.png) PayPal 직불 또는 신용 카드 단추

![확인](assets/icon-check.png) 나중에 결제 단추

![확인](assets/icon-check.png) 사용자 지정 체크 아웃 구성

![확인](assets/icon-check.png) 사용자 지정 가격

![확인](assets/icon-check.png)(L2/L3 가격 기능 - 미국만 해당)

![확인](assets/icon-check.png) 호주, 오스트리아, 벨기에, 불가리아, 캐나다, 중국, 키프로스, 체코, 덴마크, 에스토니아, 핀란드, 프랑스, 독일, 그리스, 홍콩, 헝가리, 아일랜드, 이탈리아, 일본, 라트비아, 리히텐슈타인, 리투아니아, 룩셈부르크, 몰타, 멕시코, 네덜란드, 노르웨이, 폴란드, 포르투갈, 루마니아, 싱가포르, 슬로바키아, 슬로베니아, 스페인, 스웨덴, 영국, 미국 등 37개국에서 사용 가능합니다. **미국(미국), 캐나다(CA), 호주(AU), 프랑스(FR), 영국(GB), 이탈리아(IT), 네덜란드(NL), 독일(DE)에서 협상 가능 요금**

[![자세히 알아보기](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

릴리스 및 버전별 정보는 [라이프사이클 정책](https://experienceleague.adobe.com/ko/docs/commerce-operations/release/planning/lifecycle-policy) 및 [[!DNL Payment Services] 릴리스 정보](release-notes.md) 페이지를 참조하세요.

전체 지침을 받고 온보딩 프로세스를 시작하려면 [시작하기 [!DNL Payment Services]](onboard.md)를 참조하세요.

### 허용된 신용 카드 및 통화

[!DNL Payment Services]은(는) 사용 가능한 국가의 통화를 수락합니다. 환율 설정에 대한 자세한 내용은 [통화 구성](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration)을 참조하십시오.

PayPal 제품 및 서비스에서 사용할 수 있는 통화 및 결제 방법에 대한 자세한 내용은 다음 페이지를 참조하십시오.

* [지원되는 통화 설명서](https://developer.paypal.com/reports/reference/supported-currencies).

* [결제 방법 설명서](https://developer.paypal.com/payment-methods).
