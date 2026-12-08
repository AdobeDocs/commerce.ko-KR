---
title: 홈
description: 관리자의 [!DNL Payment Services] 홈을 사용하여 (ACCS 포함) 온보딩하고, 트랜잭션 보고를 열고, PaaS에서 주문 및 지급 진입점을 관리하고, 학습, 도움말 및 설정에 액세스하십시오.
role: Admin, User
level: Intermediate
exl-id: d7a4c87f-33cb-446a-b442-3cdf05b518a2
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 1%
---
# [!DNL Payment Services] 홈

Adobe Commerce 및 Magento Open Source용 [!DNL Payment Services]은(는) 확장을 설정하고 사용하는 데 필요한 정보가 있는 홈 보기를 제공합니다. 홈 맨 위의 옵션은 배포에 따라 다릅니다. Adobe Commerce 온 클라우드 또는 온-프레미스(PaaS) 또는 [!DNL Adobe Commerce as a Cloud Service] 또는 [!DNL Adobe Commerce Optimizer]&#x200B;(SaaS).

_관리자_ 사이드바에서 **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**(으)로 이동합니다.

>[!BEGINTABS]

>[!TAB 클라우드 및 온-프레미스의 Adobe Commerce]

![홈 보기](assets/home-view.png){width="700" zoomable="yes"}

>[!TAB Adobe Commerce as a Cloud Service 및 Commerce Optimizer]

온보딩을 완료할 때까지 **[!UICONTROL Home]**&#x200B;에 **[!UICONTROL ACCS Onboarding Required]**&#x200B;이(가) 표시됩니다. 알림은 [샌드박스 서비스 설정](sandbox.md#sandbox-onboarding)(테스트 PayPal 처리 계정 사용) 또는 [라이브 결제 활성화](production.md#enable-live-payments)(다른 환경에서 이미 테스트한 경우)로 연결됩니다.

결제 서비스 홈에서 ![ACCS 온보딩 필요](assets/payment-services-home-accs-onboarding.png){width="700" zoomable="yes"}

온보딩이 완료된 후(또는 이미 구성된 인스턴스에서) **[!UICONTROL Home]**&#x200B;은(는) 테이블 형식 보고서에 대해 **[!UICONTROL View Report]**&#x200B;이(가) 포함된 **[!UICONTROL Transactions]**&#x200B;과(와) **[!UICONTROL Learn]** 및 **[!UICONTROL Help]** 영역을 표시합니다.

![SaaS의 결제 서비스 홈](assets/payment-services-home-saas.png){width="700" zoomable="yes"}

>[!ENDTABS]

이 홈 보기에서 _홈_, [!DNL Payment Services]에 대한 _학습_&#x200B;에 액세스하거나, 확장 _설정_&#x200B;을 구성하거나, _도움말_&#x200B;을 받을 수 있습니다. **[!UICONTROL View Report]**(SaaS) 또는 **[!UICONTROL Orders]** 및 **[!UICONTROL Payouts]** 진입점(클라우드 및 온-프레미스의 Adobe Commerce)을 사용하여 보고를 엽니다. [보고](reporting.md)를 참조하십시오.

>[!NOTE]
>
>[!DNL Adobe Commerce as a Cloud Service] 및 [!DNL Adobe Commerce Optimizer]에서 [!DNL Payment Services] **대시보드**&#x200B;는 **선택됨** 보고만 표시합니다. **[!UICONTROL Home]**&#x200B;에서 [트랜잭션](reporting.md) 보고서를 가져옵니다(아래 SaaS 표 참조). 홈의 **[!UICONTROL Orders]** 및 **[!UICONTROL Payouts]** 영역, 차트 및 연결된 보고서는 클라우드와 온-프레미스([PaaS](#home))에만 적용됩니다. 배포 간 현금 흐름 보고서에 대한 개요는 [재무 보고](financial-reporting.md)를 참조하십시오.

## 홈

[!BADGE PaaS만]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."}

| 필드 | 설명 |
|---|---|
| [!UICONTROL Orders] | 이러한 보고서를 사용하면 주문 결제 상태를 빠르게 조회하고 잠재적인 문제를 식별할 수 있습니다. |
| [!UICONTROL Payouts] | 지급 보고서는 종합적인 지급 정보를 한눈에 표시하므로, 지급 금액, 처리 수량 및 재무 조정을 위한 거래 수준에 대한 상세한 보고를 완전히 투명하게 확인할 수 있습니다. |

[!BADGE SaaS만]{type=Positive url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service 및 Adobe Commerce Optimizer 프로젝트에만 적용됩니다(Adobe 관리 SaaS 인프라)."}

| 필드 | 설명 |
|---|---|
| [!UICONTROL Transactions] | 특정 거래의 결과를 이해하는 데 도움이 되는 거래 보고서를 요약합니다. **[!UICONTROL View Report]**&#x200B;을(를) 클릭하여 거래 그리드를 엽니다(예: order 및 PayPal 거래 ID, 결제 방법, 결과 및 응답 코드). [트랜잭션 보고서 보기](reporting.md#transactions-report-view)를 참조하세요. |

## 학습

| 필드 | 설명 |
|---|---|
| [!UICONTROL Read documentation] | [!DNL Payment Services]의 최신 사용자 및 개발자 문서를 참조하십시오. |
| [!UICONTROL How to onboard] | 설정하는 데 필요한 모든 항목을 찾아 [!DNL Payment Services] 기능을 사용해 보세요. |
| [!UICONTROL Understand financial reports] | [!DNL Payment Services]의 현금 흐름 관리 보고에 대한 자세한 설명입니다. |

## 도움말

| 필드 | 설명 |
|---|---|
| [!UICONTROL Visit help center] | [!DNL Adobe Commerce] 도움말 센터에 [!DNL Payment Services]에 대한 기술 자료 문서가 있습니다. |
| [!UICONTROL Get support] | [!DNL Payment Services]에 대한 지원이 필요하면 [!DNL Adobe Commerce] 지원 포털을 방문하십시오. |

## 설정

홈 보기에서 **[!UICONTROL Settings]**&#x200B;을(를) 클릭합니다. 자세한 내용은 [[!DNL Payment Services] 구성](configure-admin.md)을 참조하세요.

예를 들어 지원을 위해 세부 정보를 수집하는 경우 결제 서비스 영역의 바닥글에 **결제 서비스** 및 **결제 서비스 대시보드** 버전 레이블이 표시됩니다.
