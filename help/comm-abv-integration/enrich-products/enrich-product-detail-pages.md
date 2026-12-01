---
title: 제품 세부 사항 페이지 강화
description: '[!DNL Adobe Brand Visibility]이(가) 연결된 카탈로그를 사용하여 AI 에이전트에서 숨겨진 제품 세부 정보를 찾고 CDN 에지에서 보강된 제품 페이지를 전달하는 방법에 대해 알아봅니다.'
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# 제품 세부 사항 페이지 보강

PDP(Product Detail Page) 보강 기회는 AI 에이전트가 연결된 카탈로그에 있는 모든 제품 세부 정보에 액세스할 수 없는 제품 페이지를 찾습니다. AI 에이전트가 읽을 수 있는 상점 내 콘텐츠를 카탈로그 데이터와 비교하고 누락된 속성, 변형 및 제품 특성을 표시합니다.

PDP 최적화를 배포하면 CDN 에지에서 [Edge에서 최적화](https://experienceleague.adobe.com/ko/docs/brand-visibility/using/resources/optimize-at-edge/overview)를 통해 전달되고 AI 에이전트에만 제공됩니다. 구매자는 페이지가 변경되지 않은 상태로 표시되고 카탈로그, 상점 코드 및 상거래 백엔드가 수정되지 않습니다.

PDP 보강은 모든 [카탈로그 원본](../overview.md#supported-sources)에 대해 동일한 방식으로 작동합니다.

제안을 검토하고 배포하려면 [!DNL Adobe Brand Visibility] 설명서의 [제품 세부 정보 페이지 강화](https://experienceleague.adobe.com/ko/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages)를 참조하십시오.

## 배포된 최적화 확인 {#verify}

1. [!DNL Adobe Brand Visibility]에서 영업 기회를 열고 **[!UICONTROL Fixed Suggestions]**(으)로 이동합니다.
1. **[!UICONTROL Optimized]** 상태의 페이지를 찾은 다음 **[!UICONTROL View Live]**&#x200B;을(를) 클릭합니다.
1. 구매자 대면 제품 페이지를 스팟 확인하여 변경되지 않았는지 확인합니다.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## 최적화 롤백 {#rollback}

[!DNL Adobe Brand Visibility]에서 최적화를 롤백합니다. 에지는 강화 버전의 제공을 중단하고 AI 에이전트는 원래 페이지를 수신합니다.
