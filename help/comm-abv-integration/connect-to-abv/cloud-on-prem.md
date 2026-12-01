---
title: '[!DNL Adobe Brand Visibility]에 [!DNL Adobe Commerce] 카탈로그 연결'
description: 기회를 검토하기 전에 클라우드 인프라, 온-프레미스 또는 Adobe Commerce as a Cloud Service의 Adobe Commerce 카탈로그를 [!DNL Adobe Brand Visibility]에 연결하세요.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility]에 [!DNL Adobe Commerce] 카탈로그 연결

[!DNL Adobe Brand Visibility]이(가) [!DNL Adobe Commerce] 카탈로그에 액세스할 수 있도록 저장소 보기 연결을 구성하십시오. 승인된 카탈로그 보강이 이 카탈로그의 제품 필드에 적용됩니다.

이러한 단계는 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] 및 [!DNL Adobe Commerce as a Cloud Service]에 대해 동일합니다.

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## 시작하기 전에 {#before-you-begin}

[필수 구성 요소](../prerequisites.md)를 완료하고 Commerce 관리자에게 다음 내용을 받으십시오.

- 보기 URL 저장
- 환경 ID
- 웹 사이트 코드, 스토어 코드 및 스토어 보기 코드
- API 키
- 환경에 필요한 경우 호스트 이름 및 [!DNL Adobe Commerce] 엔드포인트

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## 스토어 보기 추가 {#add-store-view}

1. [!DNL Adobe Brand Visibility]의 왼쪽 레일에서 **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**(으)로 이동합니다.
1. 구성할 브랜드를 찾은 다음 해당 연필 아이콘을 클릭합니다.

   ![연필 편집 아이콘이 강조 표시된 브랜드 관리의 브랜드 카드](../assets/brand-management-edit-icon.png)

1. **[!UICONTROL Manage connections]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL Commerce]** 탭을 선택한 다음 **[!UICONTROL Add Store View]**&#x200B;을(를) 클릭합니다.

   ![저장소 보기 URL, 환경 ID, 웹 사이트 코드, 저장소 코드 및 저장소 보기 코드 필드가 있는 Commerce 구성 양식](../assets/abv-commerce-paas-config.png)

1. 필드를 작성합니다. [필드 설명](#commerce-connection-fields)을 참조하세요.
1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

저장소 보기 구성을 제거하려면 해당 항목을 열고 **[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

## 필드 설명 {#commerce-connection-fields}

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 예 | `https://brand.example.com/fr/`과(와) 같은 로케일 또는 경로 접두사를 포함하는 스토어 보기용 Storefront URL입니다. |
| [!UICONTROL Environment ID] | 예 | [!DNL Adobe Brand Visibility]이(가) 연결된 [!DNL Adobe Commerce] 환경을 식별합니다. |
| [!UICONTROL Website Code] | 예 | [!DNL Adobe Commerce] 웹 사이트에 대한 코드입니다. |
| [!UICONTROL Store Code] | 예 | [!DNL Adobe Commerce] 저장소에 대한 코드입니다. |
| [!UICONTROL Store View Code] | 예 | [!DNL Adobe Commerce] 스토어 보기에 대한 코드입니다. |
| [!UICONTROL Host Name] | 아니요 | [!DNL Adobe Commerce] 인스턴스의 호스트 이름입니다. |
| [!UICONTROL Adobe Commerce Endpoint] | 아니요 | [!DNL Adobe Commerce] 인스턴스의 URL. |
| [!UICONTROL API Key] | 예 | [!DNL Adobe Commerce]개 API에 대한 요청을 인증합니다. **[!UICONTROL Copy]**&#x200B;을(를) 클릭하여 저장된 키를 복사합니다. |

## 다음 단계 {#next-steps}

[데이터 보강 기회 검토](../enrich-products/overview.md).
