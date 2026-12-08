---
title: 인스턴스 연결
description: API 키 및 개인 키를 사용하여 Commerce 인스턴스를 연결하고 구성에서 데이터 공간을 지정합니다.
exl-id: 5038fd31-bac5-419e-a172-66919a9b5272
feature: Payments, Checkout, Configuration, Paas
badgePaas: label="PaaS만" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 0%
---

# 인스턴스 연결

API 키 및 개인 키를 사용하여 Commerce 인스턴스를 연결하고 [Commerce 서비스 커넥터](../landing/saas.md)를 사용하여 구성에 데이터 공간을 지정합니다. **이 연결을 한 번만 설정했습니다.**

>[!VIDEO](https://video.tv.adobe.com/v/3447835)

>[!INFO]
>
> 자세한 내용은 [[!DNL Adobe Commerce] 서비스 커넥터](https://experienceleague.adobe.com/en/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) 비디오를 참조하십시오.

* *이미 인스턴스에 연결*&#x200B;한 경우 API 자격 증명을 획득 및 사용하고 Commerce 서비스를 구성하면 [테스트 샌드박스 설정](sandbox.md)을 진행할 수 있습니다.
* *인스턴스에 연결해야 하는 경우* 이 항목에서 [API 자격 증명 가져오기](#obtain-api-credentials) 및 [Commerce 서비스 구성](#configure-commerce-services)에 대한 정보를 참조하십시오.
* 인스턴스가 연결되어 있는지 *확실하지 않은 경우* **시스템** > 서비스 > **Commerce 서비스 커넥터**&#x200B;로 이동하여 [!UICONTROL Sandbox Keys] 및 [!UICONTROL Production Keys] 섹션과 [!UICONTROL SaaS Identifier] 섹션의 *프로젝트* 및 *데이터 공간* 필드를 확인하십시오. 해당 값이 있으면 인스턴스가 연결됩니다.

>[!NOTE]
>
>결제 서비스를 받을 수 있는 모든 가맹점은 하나의 프로덕션 데이터 공간과 두 개의 테스트 데이터 공간을 사용할 수 있습니다.

## API 자격 증명 가져오기

Commerce SaaS 서비스를 사용하려면 샌드박스와 프로덕션에 모두 인스턴스의 API 키(Commerce 공개 API 키 및 개인 키)를 사용해야 합니다. 이 키는 [내 계정 대시보드](https://account.magento.com/customer/account/login)에서 만들고 관리합니다. [한 번에 한 쌍만 활발하게 사용할 수 있지만 Commerce 계정(샌드박스 계정과 프로덕션 계정)에 대해 키 쌍](https://experienceleague.adobe.com/en/docs/commerce-admin/config/services/saas)을 만들 수 있습니다.

>[!NOTE]
>
>[!UICONTROL My Account] 대시보드에 액세스하는 데 도움이 필요하십니까? [Commerce 계정 만들기](https://experienceleague.adobe.com/en/docs/commerce-admin/start/commerce-account/commerce-account-create)를 참조하세요.

공개 API 키가 생성되면 내 계정 대시보드에서 항상 사용할 수 있습니다. 필요에 따라 복사하거나 삭제할 수 있습니다. 샌드박스 또는 프로덕션용 공개 API 키를 만들면 개인 API 키가 표시됩니다. 이 키는 다음 대화 상자에서 복사하거나 저장하는 데만 사용할 수 있으며 나중에 액세스할 수 없습니다.

지정된 API 키 쌍은 환경의 모든 Commerce 서비스에 대해 유효하므로 인스턴스에 대해 Commerce 서비스가 이미 구성되어 있는 경우 API 키 쌍이 Commerce 서비스 커넥터에 이미 있습니다.

API 키가 손실된 경우 새 API 키 쌍은 관리자의 Commerce 서비스 커넥터 구성에 [생성](../landing/saas.md#genapikey) 및 [적용](../landing/saas.md#createsaasenv)되어야 합니다. 잘못된 키가 구성되었거나 구성에 아무 것도 없는 경우, 계정이 확인되지 않았음을 알리는 계정 확인 오류 대화 상자가 결제 서비스에 나타납니다.

[API를 사용하는 사용 가능한 Commerce 서비스 목록](../landing/saas.md#availableservices)을 참조하세요.

샌드박스 또는 프로덕션 환경에 대한 API 키를 생성하는 방법에 대해 알아보려면 [자격 증명](../landing/saas.md#apikey)을 참조하세요.

>[!IMPORTANT]
>
>API 키 쌍 *및*&#x200B;을(를) 다시 생성하지 않고 활성 프로덕션 인스턴스의 SaaS 식별자 및/또는 데이터 공간을 변경하는 것이 좋습니다. 인스턴스가 수정되면 해당 인스턴스의 데이터가 손실됩니다.

## Commerce 서비스 구성

인스턴스 간에 동일한 API 키를 사용할 수 있지만 각 인스턴스에는 고유한 [SaaS 데이터 공간](../landing/saas.md#saasenv)이 있어야 합니다.

>[!NOTE]
>
>판매자는 결제 권한에 대해 MageID에 대해 생성된 동일한 키를 사용해야 합니다.

자격 증명을 받았으므로 SaaS 프로젝트 및 Saas 데이터 공간을 구성할 수 있습니다.

1. _관리자_ 사이드바에서 **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**(으)로 이동합니다.
1. **[!UICONTROL Configure Commerce Services]**&#x200B;을(를) 클릭합니다.

   계정에 대해 Commerce 서비스를 아직 구성하지 않은 경우 이 옵션이 표시됩니다.

   Commerce 서비스 커넥터를 구성하려면 관리자 **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Commerce Services Connector]**&#x200B;의 구성 영역으로 이동됩니다.

1. Commerce 서비스를 구성하려면 [SaaS 구성](../landing/saas.md#saasenv)에 설명된 단계를 수행합니다.

   >[!INFO]
   >
   > 자세한 내용은 [[!DNL Adobe Commerce] 서비스 커넥터](https://experienceleague.adobe.com/en/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector#configuration-faqs) 비디오를 참조하십시오.

## 엔드포인트

[!DNL Payment Services]은(는) [Commerce 서비스 커넥터](../landing/saas.md)를 사용하여 Commerce 서비스에 연결하고 SaaS로 배포합니다. 이 [!DNL Commerce Services Connector]은(는) 다음 위치의 끝점을 통해 통신합니다.

* 샌드박스 환경용 `commerce-beta.adobe.io`
* `commerce.adobe.io for`(실시간 환경).
