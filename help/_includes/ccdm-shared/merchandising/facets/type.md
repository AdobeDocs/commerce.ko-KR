---
source-git-commit: 09c4e7afffa9cc12bcd7b61bd0678815093d43e6
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.ko-KR/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# 패싯 유형

패싯은 다양한 유형으로 제공되며 관련성이 있을 때만 *필터* 목록에 표시됩니다. 사용 가능한 패싯 목록은 반환된 제품에 따라 변경됩니다. 다음은 프레젠테이션과 동작에 영향을 주는 특성입니다.

- 고정 패싯 - 가장 일반적으로 사용되는 패싯을 목록 맨 위에 고정할 수 있습니다. 나머지 패싯은 고정된 패싯 다음에 *정렬 형식* 순서로 나열됩니다.
- 동적 패싯 - [Adobe AI](https://business.adobe.com/kr/ai.html)이(가) 제품 집합 및 쿼리와 가장 관련이 있는 제품 특성입니다. 이 계산은 전체 카탈로그의 속성 메타데이터를 고려하고 쿼리 시간에 쿼리에 가장 적합한 패싯을 결정합니다.
- 가격 패싯 - 가격 범위별로 제품을 반환합니다. [*설정*](https://experienceleague.adobe.com/ko/docs/commerce/optimizer/settings) 작업 영역에서 각 가격 범위의 선택 횟수와 간격 값을 지정하십시오. 기본값은 간격 값이 5인 선택 항목 8개입니다. 업데이트된 설정이 상점 앞에 표시되는 데에는 약 15분이 소요됩니다.

## Facet 레이블

[Faceting 작업 영역](https://experienceleague.adobe.com/ko/docs/commerce/optimizer/merchandising/facets/workspace)에서 Facet 레이블을 편집할 수 있습니다.

## 정렬 유형

상점 앞에 대해 렌더링된 모든 패싯은 알파벳순 또는 개수별로 정렬됩니다.

| 정렬 유형 | 설명 |
|--- |--- |
| 알파벳 | 상점 *필터* 목록에서 패싯은 알파벳순으로 정렬됩니다. |
| 계수 | 패싯은 현재 반환된 제품 세트에서 패싯당 찾은 값의 수로 정렬할 수도 있습니다. |
