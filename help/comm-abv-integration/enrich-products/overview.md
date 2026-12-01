---
title: 데이터 보강 개요
description: '[!DNL Adobe Brand Visibility]에서 Commerce 기회를 찾고, 지표와 제안 상태를 읽고, 제품 카탈로그 및 제품 세부 정보 페이지 강화를 비교하는 방법에 대해 알아봅니다.'
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# 데이터 보강 개요

[상거래 카탈로그에 연결](../connect-to-abv/overview.md)한 후 [!DNL Adobe Brand Visibility]에서 두 개의 Commerce 기회를 제공합니다.

| 영업 기회 | 기능 | 승인된 변경 사항 이동 위치 |
| --- | --- | --- |
| [제품 카탈로그 보강](enrich-product-catalog.md) | 사본이 얇거나, 모호하거나, 일관성이 없는 경우 더 명확한 제품 이름과 설명을 제안합니다. | 카탈로그. 대상은 [카탈로그 원본](../overview.md#supported-sources)에 따라 다릅니다. |
| [제품 세부 정보 페이지 보강](enrich-product-detail-pages.md) | AI 에이전트가 상점에서 액세스할 수 없는 제품 세부 정보를 식별합니다. | [Edge에서 최적화](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview)를 통해 CDN 에지에서 AI 에이전트에 제공됩니다. 쇼핑객 대면 매장은 변함이 없다. |

## Commerce 기회 열기 {#open-opportunities}

1. [!DNL Adobe Brand Visibility]의 왼쪽 레일에서 **[!UICONTROL Opportunities]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL Commerce Opportunity]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL Product Catalog Enrichment]** 또는 **[!UICONTROL Product Detail Page Enrichment]**&#x200B;을(를) 선택하십시오.

![Commerce 기회 필터 및 최적화 유형](../assets/abv-opportunities.png)

## 영업 기회 지표 {#metrics}

| 영업 기회 | 나열된 항목 |
| --- | --- |
| 제품 카탈로그 강화 | 데이터 보강 품질에 대해 평가된 URL |
| 제품 세부 사항 페이지 보강 | 카탈로그 데이터 가시성 차이가 있는 제품 페이지 |

두 보기 모두 AI 에이전트가 시작한 방문과 상호 작용을 보고하는 **에이전트 트래픽**&#x200B;을 포함합니다.

## 제안 상태 {#suggestion-states}

두 기회 모두 제안을 다음과 같은 보기로 구성합니다.

| 보기 | 다음 포함 |
| --- | --- |
| [!UICONTROL Current Suggestions] | 검토할 새 항목 또는 활성 항목입니다. |
| [!UICONTROL Fixed Suggestions] | 배포했거나 해결한 항목. 제품 카탈로그 보강에 **[!UICONTROL Applied]** 상태가 표시됩니다. 제품 세부 정보 페이지 보강에 **[!UICONTROL Optimized]** 상태 및 **[!UICONTROL View Live]** 작업이 표시됩니다. |
| [!UICONTROL Ignored Suggestions] | 처리하지 않기로 선택한 항목. |

배포된 카탈로그 제안이 라이브 카탈로그 값이 제안 사항과 더 이상 일치하지 않는 경우(예: 관리자의 가져오기 또는 수동 편집 후)에는 **[!UICONTROL Stale]**(으)로 표시됩니다. [카탈로그 재정의 및 수집](enrich-product-catalog.md#overrides-ingestion)을 참조하세요.

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

[!DNL Adobe Brand Visibility] 인터페이스에서 검토, 배포 및 롤백 단계는 [[!DNL Adobe Brand Visibility] 기회 설명서](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)를 참조하십시오.
