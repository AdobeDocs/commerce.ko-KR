---
title: '[!DNL Payment Services] 안내서'
description: '[!DNL Adobe Commerce]용 [!DNL Payment Services] 설명서의 의도된 대상자'
seo-title: Adobe Commerce Payments Services Audience
seo-description: Describes contents of the [!DNL Payment Services] for Adobe Commerce documentation
exl-id: 30b23f26-9aac-4a24-a607-2431455fc935
feature: Payments, Checkout, Paas, Saas
recommendations: noCatalog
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
source-wordcount: '553'
ht-degree: 1%
---

# [!DNL Payment Services] 안내서

Adobe Commerce 및 Magento Open Source용 [!DNL Payment Services]은(는) Commerce 대시보드인 한 곳에서 모든 상점의 결제 및 주문 데이터를 효율적으로 감독할 수 있는 완전히 통합된 결제 솔루션입니다.

간단한 배포, 자동 업데이트 및 직관적인 인터페이스를 통해 결제 관리가 쉬워진 적이 없습니다.  이 간소화된 시스템은 운영 복잡성을 줄일 뿐만 아니라 빠르고 안정적이며 안전한 결제 옵션을 제공하여 고객 경험을 향상시킵니다. 상인은 [!DNL Payment Services]을(를) 활용하여 고객에게 원활하고 신뢰할 수 있는 체크아웃 환경을 제공하면서 비즈니스 성장에 집중할 수 있습니다.

이 안내서에서는 서비스 구성 및 관리에 대한 세부 지침을 포함하여 필수 온보딩 및 구현 정보와 함께 [!DNL Payment Services]의 기능 및 이점에 대한 개요를 제공합니다.

이 안내서에서는 다음 주제를 다룹니다.

보고 기능 및 보안 규정 준수와 같은 목적, 이점 및 주요 기능에 대한 개요를 ![확인](assets/icon-check.png)합니다.

![확인](assets/icon-check.png) 호환성 및 사용 가능한 결제 환경 옵션(지역에 따라 결정됨) 및 지원되는 결제 방법.

온보딩, 구성 옵션, 샌드박스 설정(테스트용) 및 프로덕션 설정(라이브 결제 처리용)에 대한 ![확인](assets/icon-check.png)단계별 설명서입니다.

![확인](assets/icon-check.png) 재무 보고, 환불 처리 및 공백을 포함하여 결제를 관리하고 모니터링하기 위한 도구입니다.

![확인](assets/icon-check.png) 진행 중인 업데이트에 대한 모범 사례, 지원 채널 및 릴리스 정보와 같은 추가 리소스를 확인합니다.

## [!DNL Payment Services] 설명서 살펴보기

[!DNL Payment Services]이(가) 상거래 작업을 어떻게 변화시킬 수 있는지 궁금하거나 Adobe Commerce 및 Magento Open Source에 대한 [!DNL Payment Services]에 대한 추가 기술 지침이 필요한 경우 이 안내서에서 다루도록 했습니다.

기능 및 혜택을 포함한 즉시 사용 가능한 결제 솔루션에 대한 개요를 보려면 [주요 이점](introduction.md)으로 시작하십시오. 구현에 대한 단계별 지침을 보려면 [온보딩](onboard.md)(으)로 건너뜁니다.

Hyvä를 사용하는 스토어의 경우 [Hyvä 테마](hyva-themes.md) 및 [Hyvä 체크아웃](hyva-checkout.md)의 설치 지침을 참조하십시오.

<table style="table-layout:fixed">
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="introduction.md">
      <img alt="결제 서비스" src="assets/benefits.jpg">
      <strong >주요 이점</strong>
      </a>
   </div>
   <p>
      <em>결제 서비스를 통해 비즈니스를 혁신할 수 있는 방법을 알아봅니다. 주요 기능 및 이점에 대해 자세히 알아보기</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="compatibility.md">
      <img alt="결제 서비스" src="assets/compatibility.jpg">
      <strong>호환성</strong>
      </a>
   </div>
   <p>
      <em>시장 가용성, 지원되는 결제 방법, Adobe의 보안 및 규정 준수 표준 살펴보기</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="onboard.md">
      <img alt="결제 서비스" src="assets/onboard.jpg">
      <strong>온보딩</strong>
      </a>
   </div>
   <p>
      <em>설정 및 온보딩에 도움이 되는 단계별 안내서와 기술 문서를 봅니다</em>
   </p>
</td>
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="configure-admin.md">
      <img alt="결제 서비스" src="assets/configuration.jpg">
      <strong>구성</strong>
      </a>
   </div>
   <p>
      <em>구성을 사용자 지정하고 체크아웃 환경을 테스트하여 실시간 결제 처리를 시작하십시오</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="reporting.md">
      <img alt="결제 서비스" src="assets/reporting.jpg">
      <strong>보고</strong>
      </a>
   </div>
   <p>
      <em>보고서를 액세스하여 모든 주문 및 결제 방법에서 작업을 관리하고 성과를 추적할 수 있습니다</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="release-notes.md">
      <img alt="결제 서비스" src="assets/resources.jpg">
      <strong>리소스</strong>
      </a>
   </div>
   <p>
      <em>고객 지원 센터에 문의하는 방법에 대한 유용한 링크, 비디오 튜토리얼 및 지침을 찾아보세요</em>
   </p>
</td>
</table>

>[!MORELIKETHIS]
>
> * [[!DNL Adobe Commerce] 2.4 사용 안내서](https://experienceleague.adobe.com/ko/docs/commerce-admin/user-guides/home) - [!DNL Adobe Commerce] 및 [!DNL Magento Open Source]에 대한 판매자 중심의 설명서
> * [[!DNL Adobe Commerce] 2.4 사용 안내서](https://experienceleague.adobe.com/ko/docs/commerce-admin/user-guides/home) - [!DNL Adobe Commerce] 또는 [!DNL Magento Open Source]을(를) 빌드하고 사용자 지정하는 데 사용되는 개발자 중심의 설명서입니다.
> * [릴리스 정보](release-notes.md) - 예정된 릴리스, 제품 세부 정보 및 [!DNL Payment Services] 확장을 지원하는 Adobe Commerce 버전에 대해 자세히 알아봅니다.
> * [도움말 센터](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/overview)—기술 자료에서 [!DNL Payment Services] 관련 문제 해결 문서를 검색합니다.
> * [지원 티켓](https://experienceleague.adobe.com/ko/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) - Commerce 고객은 추가 지원을 받기 위해 티켓을 제출할 수 있습니다.

## 지원

[!DNL Payment Services]에 대해 이 안내서에서 다루지 않은 정보가 필요하거나 질문이 있는 경우 [!DNL Payment Services] 영업 담당자에게 문의하거나 [!DNL Payment Services] 홈에서 사용할 수 있는 리소스를 사용하십시오.

>[!VIDEO](https://video.tv.adobe.com/v/3448234?captions=kor)

[어떤 [!DNL Payment Services] 옵션이 적절합니까?](compatibility.md#which-payment-services-option-is-right-for-you)를 참조하십시오. 사용자에게 가장 적합한 [!DNL Payment Services] 옵션을 확인하는 항목입니다.
