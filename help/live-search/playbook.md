---
title: '[!DNL Live Search] 문제 해결'
description: 순위, 중복 결과, 오류 코드, 패싯 및 동기화 타이밍을 포함한 일반적인 [!DNL Live Search] 문제를 해결하십시오.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# [!DNL Live Search] 문제 해결

이 항목에서는 판매자가 [!DNL Live Search]에서 가장 자주 직면하는 문제, 이러한 문제가 발생하는 이유 및 해결 방법에 대해 설명합니다. 관련성 문제를 조사할 때 [모범 사례](best-practice.md)와 함께, 머천다이징 구성을 위해 [규칙 추가](rules-add.md)와 함께 사용하십시오.

각 문제는 증상, 원인 및 해결 방법과 동일한 패턴을 따릅니다.

## 검색 관련성 및 순위 {#relevance}

이러한 문제는 검색이 올바른 제품을 잘못된 순서로 반환하거나 느슨하게 연관된 제품을 반환하는 경우 발생합니다.

### 기본 제품은 자체 액세서리 아래에 있습니다. {#primary-below-accessories}

**증상:** 쇼핑객은 특정 제품을 SKU 또는 모델 이름으로 검색하지만 관련 액세서리 또는 낮은 값의 변형은 그 위에 있습니다.

**예:** 판매자가 모델 번호 `LH2569`에서 플래그십 LED 라이트 바를 판매합니다. `LH2569`을(를) 검색하면 `LH2569` 자체 앞에 표시등 막대 표지와 다른 표시등 막대 모델이 반환됩니다.

**원인:** 기본적으로 [!DNL Live Search]은(는) 쇼핑객 의도가 아닌 키워드 기반 텍스트 관련성을 기준으로 순위를 매깁니다. 다음과 같은 몇 가지 요인이 일반적으로 결합되어 이를 유발합니다.

- **필드 길이 정규화:** 짧은 제품 이름은 액세서리의 일반적인 이름이며, 긴 이름이 더 일치하는 경우에도 설명적인 이름보다 높거나 높을 수 있습니다.
- **키워드 빈도:** 검색어가 기본 제품보다 액세서리 이름 및 설명에 더 자주 나타나는 경우 빈도 기반 채점은 액세서리를 선호합니다.
- **가상 동작 데이터:** *가장 많이 구입함* 및 *가장 많이 본 항목*&#x200B;과 같은 지능형 순위 신호가 기본 SKU에 대해 아직 누적되지 않은 경우 텍스트 관련성에 영향을 주는 요소가 없습니다.
- **기본 제품과 액세서리를 구별하는 특성이 없습니다.** 증폭, 규칙 또는 전용 특성이 없으면 [!DNL Live Search]에 둘 중 하나를 선호할 신호가 없습니다.

텍스트 관련성은 점수가 무제한으로 제한되어 있는 반면, 행동 영향은 제한되어 있기 때문에 종종 순위를 지배합니다. [지능형 순위 상승](rules-add.md#intelligent-ranking-boost)을 참조하세요.

**해상도:**

1. **[!UICONTROL Test your rule]** 창에서 쿼리를 실행하여 상위 결과의 순위를 확인합니다. [규칙 추가](rules-add.md)를 참조하십시오.

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. 키워드 중복을 줄입니다. 액세서리 이름과 설명이 상위 제품의 모델 번호를 불필요하게 반복하지 않도록 하십시오.
1. 자체 쿼리에 대한 기본 SKU를 고정하거나 높이기 위해 타깃팅된 [검색 머천다이징 규칙](rules-add.md)을(를) 만듭니다.
1. 행동 신호가 누적될 수 있도록 지능형 순위 및 이벤트가 올바르게 구성되었는지 확인합니다. [제품 메타데이터 활용](best-practice.md#leverage-product-metadata) 및 [[!DNL Live Search] 이벤트](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)을 참조하세요.
1. **[!UICONTROL Test your rule]** 창에서 다시 테스트하고 [성능 작업 영역](performance.md)에서 **[!UICONTROL Avg. click position]**&#x200B;을(를) 모니터링합니다.

### 부분 단어 및 형태소 일치 기능은 밀접하게 연관된 제품을 반환합니다. {#partial-word-stemming}

**증상:** 단어 일부만 일치하는 제품을 검색하거나 다른 형식의 단어를 검색합니다.

**예:**

- **복합 용어:** &quot;아이스크림&quot;을 검색하면 아이스크림 제품이 아니더라도 &quot;아이스크림&quot; 또는 &quot;크림&quot;만 포함된 제품이 반환됩니다.
- **줄바꿈:** [!DNL Live Search]은(는) 단어를 루트 형식으로 줄여 &quot;걷기&quot;와 &quot;걷기&quot;를 모두 &quot;걷기&quot;와 일치시킵니다. 때때로 한 단어가 관련 없는 제품과 일치하는 짧은 조각으로 이어집니다.

**원인:** [!DNL Live Search]은(는) 복합 단어를 분할하여 부분 일치를 지원하도록 해당 루트 형식으로 단어를 가져옵니다. 어떤 용어로, 이것은 관련 없는 제품을 표시합니다.

**해상도:**

1. 정확한 검색어와 영향을 받는 제품으로 비헤이비어를 확인합니다.
1. 특정 용어가 지속적으로 잘못 실행되는 경우 분할 및 결합된 양식을 매핑하는 [동의어](synonyms-add.md)를 추가하거나 검색 규칙을 조정하여 영향을 줄이십시오.
1. 문제가 고가치 검색어에 영향을 주는 경우 정확한 쿼리와 현재 및 예상 결과가 포함된 지원 티켓을 엽니다. 지원에서는 특정 용어에 대해 타겟팅된 스테밍 예외를 적용할 수 있습니다.

### 모델 이름 및 번호 변형이 예기치 않은 결과를 반환합니다. {#model-variations}

**증상:** 쇼핑객이 카탈로그 데이터와 다른 형식으로 모델 이름이나 식별자를 입력하면 관련 없는 결과가 검색됩니다.

**예:** 쇼핑객이 `1855pro2`을(를) 검색하지만 제품은 `18-55 Pro II`(으)로 저장됩니다.

**원인:** 간격, 구두점 및 로마 숫자의 차이로 인해 카탈로그에 표시되는 식별자와 쿼리가 일치하지 않을 수 있습니다. 따라서 검색은 관련 없는 제품을 반환하거나 의도한 제품을 생략할 수 있습니다.

**해상도:**

- 형식을 매핑하는 [동의어](synonyms-add.md)(예: `1855pro2`에서 `18-55 Pro II`)를 추가하십시오.
- 많은 제품에 변형이 필요한 경우 `1855pro2`, `18-55 Pro II` 및 `18 55 Pro 2`과(와) 같은 일반 별칭을 포함하는 검색 가능한 제품 특성을 만드십시오.

  1. 특성에 대한 **[!UICONTROL Storefront Properties]**&#x200B;에서 **[!UICONTROL Use in Search]**&#x200B;을(를) **[!UICONTROL Yes]**(으)로 설정합니다.
  1. 관련 제품에서 일치시킬 검색어를 추가합니다.
  1. 다음 동기화 및 색인 주기를 기다립니다.

  이제 제품이 추가 약관에 대해 표시됩니다.

## 검색 결과 정확도 {#accuracy}

이러한 문제는 결과에 중복 제품이 포함되거나 제품이 제외되거나 상점 표면 간에 차이가 있을 때 발생합니다.

### 동일한 제품이 두 번 이상 표시됩니다. {#duplicate-results}

**증상:** 결과에 동일한 제품이 두 번 이상 나타납니다.

**원인:** 가장 일반적으로 제품의 SKU는 제품을 사용하는 동안 변경되었습니다.

**해상도:**

1. SKU를 원래 값으로 되돌립니다.
1. 제품을 비활성화하고 저장합니다.
1. 제품이 더 이상 검색 결과에 나타나지 않을 때까지 기다립니다.
1. SKU를 새 값으로 업데이트합니다.
1. 제품을 다시 활성화하고 저장합니다.

이를 방지하려면 SKU를 변경하기 전에 항상 제품을 비활성화하고 동기화를 기다린 다음 업데이트하여 활성화하십시오.

### 검색, 카테고리 또는 목록 페이지에서 제품이 누락되었습니다. {#missing-products}

**증상:** 예상보다 적은 수의 제품이 나타납니다. 예를 들어 페이지 크기가 12이면 11개의 제품만 반환됩니다.

**원인 및 해결 방법:**

- **재고 부족 구성 불일치:** **[!UICONTROL Enable Product Listing Widgets]**&#x200B;이(가) **[!UICONTROL No]**(으)로 설정되고 **[!UICONTROL Display Out of Stock Products]**&#x200B;이(가) **[!UICONTROL No]**(으)로 설정된 경우 [!DNL Live Search] API에서 재고 부족 제품을 반환하지만 스토어프론트에서 페이지를 렌더링할 때 이를 제거합니다. 재고 상태 변경 사항이 동기화되었는지 확인하고 Commerce 페이지 캐시를 플러시합니다. 결과도 최대 15분 동안 캐시됩니다. **[!UICONTROL Display Out of Stock Products]**&#x200B;은(는) [!DNL Adobe Commerce as a Cloud Service] 관리자에서 사용할 수 없습니다. [재고 부족 제품 관리](manage-out-of-stock-products.md)를 참조하세요.
- **먼저 제품을 사용하지 않도록 설정하지 않고 SKU를 변경했습니다.** 참조: [동일한 제품이 두 번 이상 나타남](#duplicate-results).

문제를 해결하려면 카탈로그 색인에 대해 직접 GraphQL 쿼리를 실행하고 결과를 상점 첫 페이지에 표시되는 결과와 비교합니다. [GraphQL](graphql.md)을(를) 참조하세요.

### 팝오버와 결과 페이지에 서로 다른 결과가 표시됩니다 {#popover-mismatch}

**증상:** 팝오버와 검색 결과 페이지가 동일한 쿼리에 대해 다른 결과를 반환합니다.

**원인:** 팝오버와 결과 페이지에서 다른 구성 또는 캐시를 사용합니다. 하이브리드 또는 사용자 지정 배포에서는 다른 검색 기술을 사용할 수도 있습니다. [상점 첫 화면 위젯](storefront-widgets.md)을 참조하세요.

**해결 방법:** 두 호출 [!DNL Live Search]이(가) 같은 방식으로 호출되는지, 그리고 레거시 또는 대체 검색 구현이 여전히 부분적으로 활성화되지 않았는지 확인하십시오.

## 쿼리 시 오류 발생 {#errors}

이 오류는 상점 또는 API를 통해 직접 [!DNL Live Search]을(를) 쿼리할 때 반환됩니다.

### 오류 코드 1001: 색인을 찾을 수 없음 {#error-1001}

**원인:** 쿼리에 대한 제품 색인이 아직 만들어지지 않았거나 권한 부여 또는 동기화가 완료되지 않았습니다.

**해상도:**

1. 계정 권한 부여가 활성화되었는지 확인합니다.
1. 카탈로그 데이터 및 특성 메타데이터가 성공적으로 동기화되었는지 확인합니다.
1. 예상 동기화 시간 후에도 문제가 지속되면 환경 ID 및 정확한 쿼리를 사용하여 지원 센터에 문의하십시오. 동기화 시간은 [색인화](indexing.md)를 참조하십시오.

### 오류 코드 1002: 검색 실행 오류 {#error-1002}

**원인:** 특성 메타데이터가 해당 특성에 대한 패싯 구성과 일치하지 않습니다. 예를 들어 데이터 유형 또는 필터 유형이 다릅니다.

**해상도:**

1. 관리자에서 **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**(으)로 이동합니다.
1. Facet 구성을 관련 속성에 대한 속성 메타데이터와 비교합니다.
1. 숫자, 다중 선택, 프론트엔드 입력 또는 데이터 유형과 같은 불일치를 발견하는 경우 패싯에서 속성을 제거하고 다시 추가한 다음 게시합니다.
1. 다시 쿼리하기 전에 15분 이상 기다리십시오.
1. 문제가 특정 저장소 보기에 영향을 주는 경우 각 저장소 보기에 대해 이 단계를 반복합니다.

### &quot;클라이언트 ID가 잘못되었습니다.&quot; 또는 API 키 오류 {#api-key-errors}

**원인:** API 키(`x-api-key`)가 호출 중인 환경과 일치하지 않습니다.

**해상도:**

- 프로덕션 끝점(`catalog-service.adobe.io/graphql`)의 경우 Commerce 서비스 커넥터의 **[!UICONTROL Production Public Key]**&#x200B;을(를) 사용합니다.
- 샌드박스 끝점(`catalog-service-sandbox.adobe.io/graphql`)의 경우 **[!UICONTROL Sandbox Public Key]**&#x200B;을(를) 사용합니다.

키가 환경과 일치하는지 확인한 후 다시 테스트하십시오.

## 패싯 및 필터링 {#facets}

이러한 문제는 표시되는 패싯과 패싯이 반환하는 옵션 수에 영향을 줍니다.

### 속성이 면 목록에 표시되지 않습니다. {#attribute-missing-from-facets}

**원인:** 특성을 필터링할 수 없거나 해당 메타데이터가 동기화되지 않았습니다.

**해상도:**

- 속성에 다음과 같은 storefront 속성이 있는지 확인합니다. 지침은
[패싯 추가](facets-add.md)를 참조하세요.
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- 특성 메타데이터가 [!DNL Catalog Service]에 성공적으로 동기화되었는지 확인하십시오.

### 패싯 쿼리는 패싯을 반환하지 않습니다. {#no-facets}

**원인:** 패싯이 저장소 보기에 대해 구성되지 않았거나 특성 메타데이터가 동기화되지 않았습니다.

**해상도:**

- 저장소 보기에 대해 패싯이 구성되었는지 확인합니다.
- 속성 메타데이터가 인덱싱 서비스에 동기화되었는지 확인합니다.

### Facet 옵션이 100으로 제한됩니다. {#facet-cap}

**원인:** 기본적으로 패싯은 최대 100개의 옵션을 반환합니다.

**해결 방법:** 제한을 늘리려면 카탈로그 크기 및 사용 사례를 설명하는 지원 티켓을 여십시오. Adobe은 환경에 맞게 성능을 늘리기 전에 성능 영향을 평가합니다. [경계 및 제한](boundaries-limits.md#facets)을 참조하세요.

## 제품 유형 {#product-types}

일부 제품 유형에는 최소 버전의 데이터 내보내기 모듈이 필요합니다.

### 번들 및 그룹화된 제품이 올바르게 표시되지 않음 {#bundle-grouped}

**원인:** 번들 및 그룹화된 제품이 지원되지만 `commerce-data-export` 버전 101.3.1 이상이 필요합니다.

**해결 방법:** 모듈 버전을 확인하고 필요한 경우 업데이트한 후 문제를 해결하십시오.

## 구성 변경 및 동기화 시간 {#sync-timing}

관리자 또는 카탈로그의 변경 사항은 검색 결과에 도달하는 데 시간이 걸립니다. 변경 사항이 예상대로 표시되지 않을 때 이 섹션을 사용합니다.

### 변경 사항이 아직 검색 결과에 반영되지 않음 {#change-not-reflected}

**원인:**

- 검색 결과는 최대 15분 동안 캐시됩니다.
- 검색 가능, 정렬 가능 또는 필터링 가능한 설정과 같은 제품 속성 메타데이터의 변경 및 동의어의 변경에는 색인 재지정이 필요합니다.

각 변경 유형에 걸리는 시간은 [인덱싱](indexing.md)을 참조하십시오.

**해결 방법:** 테스트하는 동안 캐시를 무시하려면 다음 중 하나를 수행하십시오.

- [!DNL Live Search] 관리자의 경우 규칙을 추가할 때 **[!UICONTROL Test your rule]** 창을 사용하십시오.
- HTTP 헤더 `Magento-Is-Preview: true`을(를) 전달합니다.

## 머천다이징 및 동의어 제한 {#limits}

[!DNL Live Search]은(는) 구성할 수 있는 규칙, 동의어 및 특성의 수를 제한합니다.

### 머천다이징, 동의어 또는 속성 제한에 도달했습니다. {#limit-reached}

**원인:** [!DNL Live Search]은(는) 검색 머천다이징 규칙 50개, 스토어 보기당 동의어 200개 등 규모에 맞게 성능을 보호하기 위해 기본 제한을 적용합니다. 규칙당 수동 순위 이벤트, 정렬 가능, 필터링 가능 및 검색 가능한 속성, 패싯 값에 다른 제한이 적용됩니다.

**해결 방법:** 카탈로그 크기 또는 사용 사례에 더 높은 제한이 필요한 경우 카탈로그 및 구성을 설명하는 지원 티켓을 여십시오. Adobe은 대/소문자를 구분하여 평가합니다. [경계 및 제한](boundaries-limits.md)을 참조하세요.

## FAQ(자주 묻는 질문) {#faq}

+++가장 많이 구매한 항목과 같은 지능형 순위 전략을 수동 정렬 옵션과 결합할 수 있습니까?

아니. 지능형 순위 전략은 일반 정렬 옵션과 함께 사용할 수 없습니다.

+++

+++속성에 대해 수동 정렬 순서를 만들어 알파벳순이 아닌 상위 브랜드를 먼저 표시할 수 있습니까?

아니. 속성의 수동 정렬 순서는 현재 지원되지 않습니다.

+++

+++범주 페이지에서 [!DNL Live Search]을(를) 사용하지 않도록 설정하고 검색 페이지에만 사용할 수 있습니까?

아니. [!DNL Live Search]은(는) 사용할 수 있는 모든 위치에 기본적으로 카테고리 머천다이징을 적용합니다. [카테고리 머천다이징](category-merch.md)을 참조하세요.

+++

+++[!DNL Live Search]에서 다중 소스 인벤토리를 지원합니까?

예. [!DNL Live Search] 4.0.0 이상은 `commerce-data-export`이(가) 버전 102.2.0 이상일 때 Inventory management(이전의 Multi-Source Inventory 또는 MSI라고 함)를 지원합니다. [릴리스 정보](release-notes.md)를 참조하세요.

+++

+++PLP 위젯과 팝오버는 동일한 데이터 소스를 사용합니까?

아니. 팝오버는 검색 서비스를 직접 사용합니다. PLP 위젯은 카테고리 이름 및 변형 정보와 같은 더 많은 데이터를 제공하는 Catalog Storefront 서비스를 사용하여 지연 시간을 약간 늘립니다. [상점 첫 화면 위젯](storefront-widgets.md)을 참조하세요.

+++

+++새로운 쇼핑객 행동을 반영하는 데 지능적인 순위가 얼마나 걸립니까?

*가장 많이 구입함* 및 *가장 많이 본 항목*&#x200B;과 같은 지능형 순위 신호는 이벤트를 통해 수집되고 하루에 여러 번 처리되는 쇼핑객 활동에 따라 다릅니다. 영향을 평가하기 전에 며칠 내지 몇 주의 대표 트래픽을 허용합니다.

+++

## 추가 도움말 {#more-help}

문제 해결에 대한 자세한 내용은 다음 기술 자료 문서를 참조하십시오.

- [[!DNL Live Search] 카탈로그가 동기화되지 않음](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [[!DNL Live Search] 대시보드 및 검색 결과 순위가 올바르지 않음](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] 패싯이 알파벳순으로 정렬되지 않음](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

도움이 더 필요하면 [Adobe Commerce 지원](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)에 문의하십시오.
