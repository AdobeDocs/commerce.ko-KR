---
title: '[!DNL Adobe Brand Visibility]에 [!DNL Adobe Commerce Optimizer] 카탈로그 연결'
description: 타사 상거래 카탈로그를 포함하는 Adobe Commerce Optimizer 카탈로그를 [!DNL Adobe Brand Visibility]에 연결합니다.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility]에 [!DNL Adobe Commerce Optimizer] 카탈로그 연결

[!DNL Adobe Brand Visibility]에서 스토어 보기를 추가한 다음 기술 계정 관리자와 협력하여 [!DNL Adobe Commerce Optimizer] 테넌트에 연결합니다. 승인된 카탈로그 보강은 [!DNL Adobe Commerce Optimizer]에 [!DNL Adobe Brand Visibility]&#x200B;(이)라는 계층으로 저장됩니다. 기본 카탈로그가 변경되지 않았습니다.

>[!IMPORTANT]
>
>카탈로그가 타사 상거래 플랫폼에서 제공되는 경우 [타사 설정](third-party/overview.md#implementation-lifecycle)의 마지막 단계입니다. [1단계: 카탈로그 수집](third-party/ingest-catalog.md)을 완료하고 [2단계: 보강된 데이터를 다시 동기화](third-party/sync-back.md)합니다.

## 시작하기 전에 {#before-you-begin}

- [필수 구성 요소](../prerequisites.md)를 완료합니다.
- [!DNL Adobe Commerce Optimizer]에서 카탈로그를 사용할 수 있고 동기화되었는지 확인하십시오.
- [!DNL Commerce Cloud Manager]의 [!DNL Adobe Commerce Optimizer] 테넌트 ID, 지역 및 환경 유형(샌드박스 또는 프로덕션)이 있어야 합니다.

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## 스토어 보기 추가 {#add-store-view}

1. [!DNL Adobe Brand Visibility]의 왼쪽 레일에서 **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**(으)로 이동합니다.
1. 구성할 브랜드를 찾은 다음 해당 연필 아이콘을 클릭합니다.

   ![연필 편집 아이콘이 강조 표시된 브랜드 관리의 브랜드 카드](../assets/brand-management-edit-icon.png)

1. **[!UICONTROL Manage connections]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL Commerce]** 탭을 선택한 다음 **[!UICONTROL Add Store View]**&#x200B;을(를) 클릭합니다.

   ![Commerce 구성 양식](../assets/abv-commerce-config.png)

1. 필드를 작성합니다. [필드 설명](#field-descriptions)을 참조하세요.
1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

저장소 보기 구성을 제거하려면 해당 항목을 열고 **[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

## 테넌트 연결 {#connect-tenant}

1. 기술 계정 관리자와 함께 [!DNL Adobe Commerce Optimizer] 카탈로그를 [!DNL Adobe Brand Visibility] 테넌트에 연결합니다.
1. 저장소 보기에 대해 카탈로그 또는 감사 결과를 사용하기 전에 초기 동기화 또는 유효성 검사 작업이 완료될 때까지 기다리십시오.
1. [!DNL Adobe Brand Visibility]에서 카탈로그 및 상점 데이터를 사용할 수 있는지 확인하십시오.

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## 필드 설명 {#field-descriptions}

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 예 | `https://brand.example.com/` 또는 `https://brand.example.com/fr/`과(와) 같은 로케일 또는 경로 접두사를 포함하는 스토어 보기용 Storefront URL입니다. [!DNL Adobe Brand Visibility]은(는) 이 URL을 카탈로그 및 감사 워크플로우의 범위로 처리합니다. |
| [!UICONTROL Environment ID] | 예 | [!DNL Adobe Brand Visibility]이(가) 연결된 [!DNL Adobe Commerce Optimizer] 환경을 식별합니다. |
| [!UICONTROL Limit maximum characters for product name] | 아니요 | 생성된 제품 이름 제안에 대한 최대 문자 수. |
| [!UICONTROL Limit maximum characters for product description] | 아니요 | 생성된 제품 설명 제안에 대한 최대 문자 수입니다. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## 다음 단계 {#next-steps}

[데이터 보강 기회 검토](../enrich-products/overview.md).
