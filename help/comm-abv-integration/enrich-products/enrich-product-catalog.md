---
title: 제품 카탈로그 강화
description: '[!DNL Adobe Brand Visibility]이(가) 제품 이름과 설명을 보강하는 방법, 카탈로그의 업데이트를 확인하는 방법 및 다른 수집 프로세스가 이러한 이름과 상호 작용하는 방법을 알아봅니다.'
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# 제품 카탈로그 강화

제품 카탈로그 보강 기회는 LLM(큰 언어 모델)이 해석하기에 이름과 설명이 너무 일반적이거나, 기술적이거나, 애매한 제품을 찾습니다. [!DNL Adobe Brand Visibility]은(는) 연결된 카탈로그 데이터를 사용하여 보다 명확하고 풍부한 제안을 생성합니다.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

제안을 검토하고 배포하려면 [!DNL Adobe Brand Visibility] 설명서에서 [제품 카탈로그 강화](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)를 참조하세요. 이 페이지에서는 배포 후 카탈로그에서 발생하는 작업을 설명합니다.

## 배포된 데이터 보강 위치 {#where-enrichment-goes}

| 카탈로그 소스 | 결과 |
| --- | --- |
| 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce] 또는 [!DNL Adobe Commerce as a Cloud Service] | 보강된 이름과 설명은 [!DNL Adobe Commerce] 카탈로그의 제품에 적용됩니다. |
| [!DNL Adobe Commerce Optimizer] | 보강된 값은 [!DNL Adobe Brand Visibility] 계층에 저장됩니다. 기본 카탈로그가 변경되지 않았습니다. |
| 서드파티 상거래 플랫폼 | 보강된 값은 [!DNL Adobe Commerce Optimizer]의 [!DNL Adobe Brand Visibility] 레이어에 저장됩니다. [다시 동기화 통합](../connect-to-abv/third-party/sync-back.md)에서 플랫폼에 씁니다. |

## 카탈로그 업데이트 확인 {#verify-catalog-updates}

[!DNL Adobe Brand Visibility]에서 데이터 보강 기능을 배포한 후 카탈로그에서 제품을 확인하십시오.

### [!DNL Adobe Commerce] 카탈로그 {#verify-commerce}

이 단계는 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce] 및 [!DNL Adobe Commerce as a Cloud Service]에 적용됩니다.

1. [!DNL Adobe Commerce] 관리자에 로그인합니다.
1. **[!UICONTROL Catalog]** > **[!UICONTROL Products]**(으)로 이동합니다.
1. 필요에 따라 필터 및 스토어 보기 선택기를 사용하여 SKU를 검색합니다.
1. 제품을 편집 모드로 엽니다.

   제품 양식에 보강된 제품 이름이 표시됩니다.

   [!DNL Adobe Brand Visibility] 데이터 보강 후 ![제품 이름 필드](../assets/abv-admin-name.png)

1. **[!UICONTROL Content]**&#x200B;을(를) 확장하고 설명 필드를 찾습니다.

   설명 변경을 배포한 경우 보강된 설명이 나타납니다.

   [!DNL Adobe Brand Visibility] 데이터 보강 후 ![설명 필드](../assets/abv-admin-description.png)

데이터 보강 대신 수동으로 입력한 값을 유지하려면 **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** 또는 **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**&#x200B;을(를) 선택하십시오.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

[!DNL Adobe Brand Visibility] 계층이 포함된 카탈로그 보기를 통해 제품을 읽습니다. 응답은에서 병합된 보강된 이름과 설명과 함께 기본 카탈로그를 반환합니다. 예제 쿼리는 [보강된 제품 읽기](../connect-to-abv/third-party/sync-back.md#build-sync-back-app)를 참조하십시오.

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### 서드파티 상거래 플랫폼 {#verify-third-party}

1. 이전 섹션에 설명된 대로 [!DNL Adobe Commerce Optimizer]에서 보강된 값을 확인합니다.
1. 다시 동기화 통합이 카탈로그 이벤트를 수신하고 플랫폼에서 선택한 필드에 보강된 값을 작성했는지 확인합니다.

### 상점 첫 화면 {#verify-storefront}

상점에서 SKU를 검색하고 제품 세부 사항 페이지를 엽니다. 이름 및 설명이 승인된 보강과 일치하는지 확인합니다. 또한 동일한 카탈로그 필드를 사용하는 다운스트림 채널을 확인하십시오.

## 데이터 보강 롤백 {#rollback}

[!DNL Adobe Brand Visibility]에서 데이터 보강 작업을 롤백합니다.

- **[!DNL Adobe Commerce Optimizer]및 타사** [!DNL Adobe Commerce Optimizer]은(는) 레이어 값을 제거하므로 카탈로그 보기에서 원래 기본 값을 반환합니다. 서드파티 플랫폼의 경우, sync-back 통합은 원래 값을 다시 기록합니다. [롤백 처리](../connect-to-abv/third-party/sync-back.md#handle-rollback)를 참조하십시오.
- 클라우드 인프라 또는 온-프레미스에 있는 **[!DNL Adobe Commerce]또는 [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## 카탈로그 재정의 및 수집 {#overrides-ingestion}

[!DNL Adobe Commerce] 카탈로그의 경우 REST API 호출, CSV 가져오기, PIM 피드 및 관리자의 수동 편집과 같은 다른 프로세스에서 [!DNL Adobe Brand Visibility]과(와) 동일한 제품 필드를 업데이트할 수 있습니다.

| 다음 단계 | 결과 |
| --- | --- |
| 외부 프로세스에서 **이전** 배포에 있었던 값을 보냅니다. | [!DNL Adobe Brand Visibility]을(를) 통해 배포된 값이 계속 적용됩니다. 영업 기회는 자동으로 되돌릴 수 없습니다. |
| 외부 프로세스에서 **new** 값을 보냅니다. | [!DNL Adobe Commerce]이(가) 새 값을 허용합니다. [!DNL Adobe Brand Visibility]은(는) 일반적으로 기회를 **[!UICONTROL Stale]**(으)로 표시합니다. |
| 누군가 책임자에서 값을 수동으로 편집함 | 관리자 값이 우선합니다. [!DNL Adobe Brand Visibility]이(가) 기회를 **[!UICONTROL Stale]**(으)로 표시합니다. 분석이 다시 실행되면 영업 기회의 기준을 다시 지정하거나 새 제안을 수락할 수 있습니다. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## 우수 사례 {#best-practices}

- PIM 또는 피드 작업과의 충돌을 방지하기 위해 제품 이름과 설명을 소유한 시스템을 문서화합니다.
- SEO 및 브랜드 팀과 벌크 배포를 조정합니다.
- 주요 카탈로그 가져오기 후 다시 동기화하거나 재분석하여 영업 기회에 현재 카탈로그가 반영되도록 합니다.

## 데모에서 사용해 보기 {#demo}

[Frescopa 데모 환경](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)에서 제품 카탈로그 강화 기회를 확인하십시오.

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
