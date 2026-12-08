---
title: '[!DNL Live Search] 설치 또는 업데이트'
description: Adobe Commerce에서 [!DNL Live Search]을(를) 설치하거나 업데이트하는 시스템 요구 사항과 단계를 알아봅니다.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="PaaS만" type="Informative" url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-09-16
source-git-commit: 70a28237d3c5b35e70f47002b7c1f3066f9c125d
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# [!DNL Live Search] 설치 또는 업데이트

Adobe Commerce [!DNL Live Search] 및 [[!DNL Catalog Service]](../catalog-service/guide-overview.md)이(가) 함께 작동하여 성능이 뛰어나고 관련성이 있으며 직관적인 검색 솔루션을 제공합니다. 이 솔루션을 사용하면 고객이 필요한 것을 신속하게 찾을 수 있습니다. 특히 [!DNL Catalog Service]은(는) 사용할 [!DNL Live Search]과(와) 같은 SaaS 서비스를 위한 카탈로그 데이터를 표시합니다.

이 문서에서는 [!DNL Catalog Service]을(를) 사용하여 [!DNL Live Search]을(를) 구현하기 위한 단계별 지침을 제공합니다. 기존 설치를 업데이트하려면 [실시간 검색 업데이트](#updating-live-search)를 참조하십시오.

## 대상자

이 문서는 Adobe Commerce 인스턴스 설치 및 구성을 담당하는 개발자나 시스템 통합자를 대상으로 합니다.

## 요구 사항

- [Adobe Commerce](https://business.adobe.com/kr/products/magento/magento-commerce.html) 2.4.4+. 자세한 내용은 [시스템 요구 사항](https://experienceleague.adobe.com/ko/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}을 참조하세요.
- Cron 작업 및 색인 실행

>[!IMPORTANT]
>
>[!DNL Live Search]을(를) 구현하기 전에 [경계 및 제한](boundaries-limits.md) 섹션을 참조하여 [!DNL Live Search]이(가) 비즈니스 요구 사항에 맞는지 확인하십시오.

## 중요 업데이트

- [!DNL Live Search] 3.0.2부터 [!DNL Catalog Service] 확장이 설치와 함께 번들로 제공됩니다.

- [!DNL Live Search] 4.0.0부터 검색 어댑터가 [사용되지 않음](release-notes.md#live-search-400)되었습니다.

## 지원되는 플랫폼

- ECE(Adobe Commerce on Cloud) : 2.4.4+
- Adobe Commerce 온-프레미스 (EE) : 2.4.4+

>[!IMPORTANT]
>
> **HIPAA 준비**
>
>HIPAA 지원 확장 및 의료 서비스 추가 기능과 함께 Adobe Commerce을 사용하는 경우 라이브 검색을 통해 PHI(보호 상태 정보)를 처리하지 마십시오. 라이브 검색은 HIPAA를 사용할 수 있는 서비스가 아닙니다.
>
>자세한 내용은 Adobe Commerce의 [HIPAA 준비](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/compliance/hipaa-ready-service/overview) 및 비 HIPAA 준비 Commerce 서비스 중 Live Search가 나열된 [작업](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/compliance/hipaa-ready-service/operations) 지침을 참조하십시오.

## 워크플로우 개요

[!DNL Live Search]을(를) 온보딩하려면 다음을 수행해야 합니다.

1. [!DNL Live Search] 확장을 [설치](#install)
1. API 키 [구성](#configure)
1. 카탈로그 데이터 [동기화](#sync)
1. 카탈로그 데이터를 내보냈는지 [확인](#verify)
1. 데이터를 [구성](#configuredata)
1. 연결을 [테스트](#test)
1. 이벤트가 데이터를 캡처하고 있는지 [확인](#capture)
1. 상점 [사용자 지정](#customize)

## &#x200B;1. [!DNL Live Search] 확장 설치 {#install}

[!DNL Live Search]이(가) [Adobe 마켓플레이스](https://commercemarketplace.adobe.com/magento-live-search.html)부터 [작성기](https://getcomposer.org/)까지 확장으로 설치되었습니다. [!DNL Live Search]을(를) 설치하고 구성한 후 Adobe [!DNL Commerce]에서 SaaS 서비스와 검색 및 카탈로그 데이터를 공유하기 시작합니다. 이 시점에서 *관리자* 사용자는 검색 패싯, 동의어 및 머천다이징 규칙을 설정하고, 사용자 지정하고, 관리할 수 있습니다.

>[!BEGINTABS]

>[!TAB 새 Commerce 인스턴스]

새 Commerce 인스턴스에 [!DNL Live Search]을(를) 설치하는 경우 다음 지침을 따르십시오.

1. [cron jobs](https://experienceleague.adobe.com/ko/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) 및 [인덱서](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/tools/index-management)가 실행 중인지 확인하십시오.

1. 작성기를 사용하여 라이브 검색 모듈을 프로젝트에 추가합니다.

   ```bash
   composer require magento/live-search --no-update
   ```

1. 종속성을 업데이트하고 확장을 설치합니다.

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. [!DNL OpenSearch] 및 관련 모듈을 사용하지 않도록 설정하고 [!DNL Live Search]을(를) 설치하십시오. [!DNL OpenSearch]과(와) [!DNL Live Search]을(를) 동일한 Commerce 인스턴스에서 모두 사용할 수 없습니다.

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   [!DNL Live Search] 서비스가 백그라운드에서 카탈로그 데이터를 동기화하고 제품을 인덱싱하는 동안 [!DNL Elasticsearch]은(는) 상점 첫 화면의 검색 요청을 계속 관리합니다.

1. 업데이트를 설치합니다.

   ```bash
   bin/magento setup:upgrade
   ```

1. 다음 [인덱서](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/tools/index-management)가 &quot;일정별 업데이트&quot;로 설정되어 있는지 확인하십시오.

   - 제품 피드
   - 제품 변형 피드
   - 카탈로그 속성 피드
   - 제품 가격 피드
   - 범위 웹 사이트 데이터 피드
   - Scopes 고객 그룹 데이터 피드
   - 카테고리 피드
   - 범주 권한 피드

인덱서를 확인한 후 [API 키를 구성](#configure)합니다.

>[!TAB 기존 Commerce 인스턴스]

기존 Commerce 인스턴스에 [!DNL Live Search]을(를) 설치하는 경우 다음 지침을 따르십시오.

>[!NOTE]
>
>*관리자* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]** 설정은 제품 목록 위젯만 제어합니다. 전체 [!DNL Live Search] 상점 환경(예: 검색 팝오버)을 비활성화하는 *관리자* 설정이 없습니다. [!DNL Live Search]을(를) 구성하는 동안 기존 Storefront 검색을 활성 상태로 유지하려면 이 절차에서 CLI 모듈 명령을 사용하십시오.

1. [cron jobs](https://experienceleague.adobe.com/ko/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) 및 [인덱서](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/tools/index-management)가 실행 중인지 확인하십시오.

1. 작성기를 사용하여 라이브 검색 모듈을 프로젝트에 추가합니다.

   ```bash
   composer require magento/live-search --no-update
   ```

1. 종속성을 업데이트하고 확장을 설치합니다.

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. `Magento_LiveSearchAdapter`을(를) 활성화한 상태로 유지하면서 [!DNL Live Search] Storefront 모듈을 비활성화하십시오.

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   [!DNL Live Search] 서비스가 백그라운드에서 카탈로그 데이터를 동기화하고 제품을 인덱싱하는 동안 [!DNL Elasticsearch]은(는) 상점 첫 화면의 검색 요청을 계속 관리합니다. `Magento_LiveSearchAdapter`을(를) 사용하도록 설정하면 상점 검색이 [!DNL Live Search]&#x200B;(으)로 전환되지 않습니다. Commerce의 검색 엔진 종속성이 계속 올바르게 확인되도록 모듈이 사용 가능으로만 유지되어야 합니다.

   >[!IMPORTANT]
   >
   >[!DNL Live Search] 4.0.0부터 [사용되지 않음](release-notes.md#live-search-400)이더라도 이 단계 동안 `Magento_LiveSearchAdapter`을(를) 활성화한 상태로 유지합니다. `Magento\Search\Model\EngineResolver`은(는) 사용 가능한 이 모듈에 따라 다르므로 사용하지 않도록 설정하면 `500` 오류로 인해 기존 상점 검색이 중단됩니다. `Magento_LiveSearchMetrics` 모듈의 `composer.json`이(가) `Magento_LiveSearchAdapter`에 대한 종속성을 선언하므로 `Magento_LiveSearchMetrics`을(를) 사용하는 동안에는 `Magento_LiveSearchAdapter`도 비활성화할 수 없습니다. 이 워크플로에 대해 `Magento_LiveSearchMetrics`을(를) 사용하지 않도록 설정할 필요가 없습니다.

1. 업데이트를 설치합니다.

   ```bash
   bin/magento setup:upgrade
   ```

1. 다음 [인덱서](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/tools/index-management)가 &quot;일정별 업데이트&quot;로 설정되어 있는지 확인하십시오.

   - 제품 피드
   - 제품 변형 피드
   - 카탈로그 속성 피드
   - 제품 가격 피드
   - 범위 웹 사이트 데이터 피드
   - Scopes 고객 그룹 데이터 피드
   - 카테고리 피드
   - 범주 권한 피드

1. [!DNL Live Search] 확장을 사용하도록 설정하고 [!DNL OpenSearch]&#x200B;(Magento Elasticsearch 및 OpenSearch 모듈)을 사용하지 않도록 설정합니다.

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >[!DNL OpenSearch]과(와) [!DNL Live Search]을(를) 동일한 Commerce 인스턴스에서 모두 사용할 수 없습니다. disable 명령에는 OpenSearch를 지원하는 Commerce 모듈 목록이 포함되어 있습니다. Commerce 인스턴스에 모듈이 설치되어 있지 않으면 `module does not exist` 오류가 표시됩니다.

1. 업데이트를 설치합니다.

   ```bash
   bin/magento setup:upgrade
   ```

인덱서를 확인한 후 [API 키를 구성](#configure)합니다.

>[!ENDTABS]

## &#x200B;2. API 키 구성 {#configure}

Adobe Commerce API 키와 연결된 개인 키가 있어야 Adobe Commerce 설치에 [!DNL Live Search]을(를) 연결할 수 있습니다. API 키는 개발자 또는 시스템 통합자와 공유할 수 있는 [!DNL Commerce] 라이선스 소유자의 계정에서 생성 및 관리됩니다. 그런 다음 개발자는 라이선스 소유자를 대신하여 SaaS Data Spaces를 만들고 관리할 수 있습니다. 이미 API 키 세트가 있는 경우 재생성할 필요가 없습니다.

[Commerce 서비스 커넥터](../landing/saas.md) 문서에서 API 키를 구성하는 방법을 알아봅니다.

## &#x200B;3. 카탈로그 데이터 동기화 {#sync}

[!DNL Live Search]이(가) 카탈로그 데이터를 Adobe의 SaaS 인프라로 이동합니다. 데이터가 색인화되고 검색 결과가 이 색인에서 상점 앞으로 직접 전달됩니다. 크기와 복잡성에 따라 색인화는 30분에서 몇 시간 정도 소요될 수 있습니다.

카탈로그 데이터를 SaaS 서비스에 초기 동기화하려면 다음 명령을 순서대로 실행합니다.

```bash
bin/magento saas:resync --feed productattributes
bin/magento saas:resync --feed products
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed productoverrides
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed categoryPermissions
```

이 명령을 실행하면 카탈로그 데이터가 SaaS 서비스에 처음 동기화됩니다.

>[!WARNING]
>
>동기화 중에는 검색 및 범주 찾아보기 작업을 사용할 수 없습니다. 이 프로세스는 카탈로그 크기에 따라 1시간 이상 걸릴 수 있습니다.

### 동기화 진행 상황 모니터링

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### 향후 제품 업데이트

초기 동기화 후 점포 검색에서 증분 제품 업데이트를 사용할 수 있는 데 최대 15분이 걸릴 수 있습니다. 자세한 내용은 색인화 설명서에서 [제품 업데이트 스트리밍](indexing.md)을 참조하세요.

## &#x200B;4. 데이터를 내보냈는지 확인 {#verify}

데이터베이스에서 Adobe Commerce에서 내보낸 카탈로그 데이터를 확인하고 [!DNL Live Search] GraphQL 작업 영역을 사용하여 데이터가 [!DNL Live Search]에 성공적으로 동기화되었는지 확인할 수 있습니다.

- 데이터베이스에서 SQL 쿼리를 사용하여 다음 테이블의 항목을 찾습니다.

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >`table does not exist` 오류가 발생하면 `catalog_data_exporter_products` 및 `catalog_data_exporter_product_attributes` 테이블에서 항목을 찾습니다. 이 테이블 이름은 [!DNL Live Search] 버전 4.2.1 이전 버전에서 사용됩니다.

- 기본 쿼리와 함께 [GraphQL 플레이그라운드](https://experienceleague.adobe.com/ko/docs/commerce/live-search/live-search-admin/graphql)를 사용하여(자세한 내용은 [GraphQL 참조](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) 참조) 다음을 확인하십시오.

  - 반환된 제품 수는 스토어 보기에 예상되는 값과 비슷합니다.
  - Facet이 반환됩니다.

추가 도움말은 지원 기술 자료에서 [[!DNL Live Search] 동기화되지 않은 카탈로그](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)를 참조하십시오.

## &#x200B;5. 데이터 구성 {#configuredata}

제품 데이터를 올바르게 구성하면 고객에게 좋은 검색 결과를 얻을 수 있습니다. 이 섹션에서는 제품 목록 위젯을 활성화하고 카테고리를 할당합니다.

### 제품 목록 위젯 활성화

[!DNL Live Search] 4.0.0+를 설치하면 기본적으로 제품 목록 위젯이 활성화됩니다. 위젯이 활성화되면 검색 결과와 카테고리 검색 제품 목록 페이지에 대해 다른 UI 구성 요소가 사용됩니다. 이 UI 구성 요소는 [카탈로그 서비스 API](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search)를 직접 호출하여 응답 시간이 빨라집니다.

[!DNL Live Search] 버전이 4.0.0+보다 오래된 경우 제품 목록 위젯을 수동으로 활성화해야 합니다.

1. *관리자*&#x200B;에서 **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**(으)로 이동합니다.
1. **[!UICONTROL Live Search]**&#x200B;에서 **[!UICONTROL Storefront Features]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Enable Product Listing Widgets]**&#x200B;을(를) `Yes`(으)로 설정합니다.

   ![제품 목록 위젯 사용](assets/ls-admin-enable-widget.png)

이 구성을 변경하면 `Page cache is invalidated` 메시지가 나타납니다. 변경 사항을 저장하려면 Magento 캐시를 플러시해야 합니다.

1. 다음 중 하나를 수행하여 [캐시 관리](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/tools/cache-management) 페이지에 액세스합니다.

   - 작업 영역 위의 메시지에서 **[!UICONTROL Cache Management]** 링크를 클릭합니다.
   - _관리자_ 사이드바에서 **[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**(으)로 이동합니다.

1. **구성** [!UICONTROL Cache Type]을(를) 선택하고 **[!UICONTROL Flush Magento Cache]**&#x200B;을(를) 클릭합니다.

   Storefront에 대한 변경 사항은 캐시를 플러시한 직후 입니다.

### 범주 할당

[!DNL Live Search]에서 반환된 제품은 [category](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/categories/categories)에 할당되어야 합니다. 예를 들어 Luma에서 제품은 &quot;남성&quot;, &quot;여성&quot; 및 &quot;톱니바퀴&quot;와 같은 범주에 배치됩니다. 또한 &quot;Tops&quot;, &quot;Bottom&quot; 및 &quot;Watches&quot;에 대한 하위 카테고리가 설정됩니다. 이러한 범주 할당은 필터링 시 세부기간을 개선합니다.

## &#x200B;6. 연결 테스트 {#test}

이제 SaaS에서 카탈로그 데이터를 사용하여 다음 시나리오에서 제품 데이터가 반환되는지 테스트하십시오.

- [!UICONTROL Search] 상자는 결과를 올바르게 반환합니다.
- 범주 찾아보기가 결과를 올바르게 반환합니다.
- 패싯은 검색 결과 페이지에서 필터로 사용할 수 있습니다

모든 기능이 올바르게 작동하면 [!DNL Live Search]이(가) 설치 및 연결되어 사용할 준비가 되었습니다.

상점 앞에서 문제가 발생하면 `var/log/system.log` 파일에서 서비스 측에서 API 통신 오류 또는 오류를 확인하십시오.

방화벽을 통해 [!DNL Live Search]을(를) 허용하려면 `commerce.adobe.io`을(를) 허용 목록에 추가하십시오.

## &#x200B;7. 이벤트가 데이터를 캡처하고 있는지 확인 {#capture}

사이트에 배포된 Storefront 이벤트가 작동하는지 확인합니다. 이 검사는 Headless 구현에 특히 중요합니다.

- [!DNL Live Search]에 필요한 [이벤트](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)을(를) 검토하십시오.
- [라이브 검색 대시보드](performance.md)에 비프로덕션 환경의 데이터가 표시되는지 확인하십시오.
- [이벤트 컬렉션 확인](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify).

## &#x200B;8. 상점용 맞춤화 {#customize}

[!DNL Live Search] 확장을 설치하고, 동기화하고, 검증하고, 데이터를 구성했습니다. 다음 단계는 [!DNL Live Search] 위젯이 스토어의 모양과 느낌을 준수하도록 하는 것입니다.

필요에 따라 사용자 정의 CSS 규칙을 정의하여 팝오버 및 PLP 위젯의 스타일을 지정할 수 있습니다. [스타일 팝오버 요소](storefront-popover.md#styling-popover-example) 및 [제품 목록 페이지 위젯](plp-styling.md#styling-example)을 참조하세요.

위젯의 기능을 확장하려는 경우 각각의 소스 코드를 공용 리포지토리에서 사용할 수 있습니다.
이 시나리오에서는 사용자 자신의 요구 사항에 맞게 JavaScript을 사용자 지정한 다음 CDN에서 사용자 지정 코드를 호스팅할 수 있습니다. 이 사용자 지정 스크립트는 [!DNL Live Search] 서비스와 통신하며 일반적인 결과를 반환하므로 사용자가 위젯의 기능을 제어할 수 있습니다.

- [PLP 위젯 저장소](https://github.com/adobe/storefront-product-listing-page)
- [검색창 저장소](https://github.com/adobe/storefront-search-as-you-type)

## [!DNL Live Search] 업데이트 중 {#updating-live-search}

[!DNL Live Search]을(를) 업데이트하기 전에 작성기를 사용하여 설치된 [!DNL Live Search]의 버전을 확인하세요.

```bash
composer show magento/module-live-search | grep version
```

[!DNL Live Search]을(를) 업데이트하려면 명령줄에서 다음을 실행하십시오.

```bash
composer update magento/live-search --with-dependencies
```

3.1.1에서 4.0.0으로 등 주요 버전으로 업데이트하려면 다음과 같이 프로젝트의 루트 [!DNL Composer] `.json` 파일을 편집하십시오.

1. 현재 설치된 `magento/live-search` 버전이 `3.1.1` 이하이고 `4.0.0` 버전 이상으로 업그레이드하는 경우 업그레이드하기 전에 다음 명령을 실행하십시오.

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   현재 설치된 `magento/live-search` 버전에 대한 자세한 내용을 보려면 다음 명령을 실행하십시오.

   ```bash
   composer show magento/live-search
   ```

1. 루트 `composer.json` 파일을 열고 `magento/live-search`을(를) 검색합니다.

1. `require` 섹션에서 버전 번호를 다음과 같이 업데이트합니다.

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. `composer.json`을(를) 저장합니다. 그런 다음 명령줄에서 다음을 실행합니다.

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## [!DNL Live Search]을(를) 제거하는 중

[!DNL Live Search]을(를) 제거하려면 [모듈 제거](https://experienceleague.adobe.com/ko/docs/commerce-operations/installation-guide/tutorials/uninstall-modules)를 참조하세요.

## 패키지 [!DNL Live Search]개

[!DNL Live Search] 확장은 다음 패키지로 구성됩니다.

| 패키지 | 설명 |
| --- | --- |
| `module-live-search` | 상인이 페이스팅, 동의어, 쿼리 규칙 등에 대한 검색 설정을 구성할 수 있도록 하고 읽기 전용 GraphQL 플레이그라운드에 액세스하여 *관리자*&#x200B;의 쿼리를 테스트할 수 있도록 합니다. |
| `module-live-search-storefront-popover` | &quot;입력할 때 검색&quot; 팝오버는 표준 빠른 검색을 대체하며 상위 검색 결과의 데이터 및 썸네일을 반환합니다. |
| `module-live-search-product-listing` | 검색 및 찾아보기(PLP) 결과에 대한 범위를 제공하고, 페이지의 페이스팅, 정렬 및 제품 카드 영역을 포함합니다. |
| `module-live-search-adapter` | **([!DNL Live Search] 4.0.0부터 검색 어댑터는 [사용되지 않음](release-notes.md#live-search-400).)** Storefront에서 [!DNL Live Search] 서비스로 검색 요청을 라우팅하고 Storefront에서 결과를 렌더링합니다. <br />- 범주 찾아보기 - 상점 [위쪽 탐색](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/catalog/navigation/navigation-top)에서 검색 서비스로 요청을 라우팅합니다.<br />- 전역 검색 - [빠른 검색](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/catalog/search/search) 필드에서 [!DNL Live Search] 서비스로 요청을 라우팅합니다. 빠른 검색 필드는 상점 첫 페이지의 오른쪽 상단에 있습니다. |

## [!DNL Live Search]개의 종속성

[!DNL Live Search] 확장을 설치하기 위한 [!DNL Composer] 메타패키지에 다음 모듈 종속성이 포함되어 있습니다.

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## 고급 개념

다음 단원에서는 [!DNL Live Search] 및 [!DNL Catalog Service]을(를) 사용할 때 더 많은 고급 항목을 제공합니다.

### 엔드포인트

[!DNL Live Search]은(는) `https://catalog-service.adobe.io/graphql`의 끝점을 통해 통신합니다.

[!DNL Live Search]이(가) 전체 제품 데이터베이스에 액세스할 수 없으므로 [!DNL Live Search] GraphQL 및 Commerce 코어 GraphQL API에 전체 패리티가 없습니다.

Adobe에서는 SaaS API(특히 카탈로그 서비스 엔드포인트)를 직접 호출하는 것이 좋습니다.

- Commerce 데이터베이스/Graphql 프로세스를 건너뛰어 성능 향상 및 프로세서 로드 감소
- 성능을 높이고 프로세서 로드를 줄이려면 [!DNL Catalog Service] 페더레이션을 사용하여 단일 끝점에서 [!DNL Live Search], [!DNL Catalog Service] 및 [!DNL Product Recommendations]을(를) 호출하십시오.

일부 사용 사례의 경우 제품 세부 정보 및 유사한 시나리오가 필요하면 [!DNL Catalog Service]을(를) 호출하는 것이 좋습니다. 자세한 내용은 [refineProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product) GraphQL 쿼리를 참조하십시오.

사용자 지정 Headless 구현이 있는 경우 [!DNL Live Search] 참조 구현을 확인하십시오.

- [PLP 위젯](https://github.com/adobe/storefront-product-listing-page)
- [[!DNL Live Search] 필드](https://github.com/adobe/storefront-search-as-you-type)

검색 어댑터, Luma 위젯 또는 AEM CIF 위젯과 같은 표준 구성 요소를 사용하지 않는 경우 사용자 상호 작용 데이터의 자동 수집이 기본적으로 작동하지 않습니다. Adobe AI은 수집된 이 데이터를 지능형 머천다이징 및 성능 추적에 사용합니다. 이 문제를 해결하려면 headless 방식으로 이 데이터 수집을 구현할 수 있는 맞춤형 솔루션을 개발해야 합니다.

[!DNL Live Search]의 최신 버전은 이미 [!DNL Catalog Service]을(를) 사용하고 있습니다.

### 언어 지원

[!DNL Live Search] 위젯은 다음 언어를 지원합니다.

|  |  |  |  |
|---|---|---|---|
| 언어 | 지역 | 언어 코드 | Magento 로케일 |
| 불가리아어 | 불가리아 | bg_BG | bg_BG |
| 카탈로니아어 | 스페인 | ca_ES | ca_ES |
| 체코어 | 체코 | cs_CZ | cs_CZ |
| 덴마크어 | 덴마크 | da_DK | da_DK |
| 독일어 | 독일 | de_DE | de_DE |
| 그리스어 | 그리스 | el_GR | el_GR |
| 영어 | 영국 | en_GB | en_GB |
| 영어 | 미국 | en_US | en_US |
| 스페인어 | 스페인 | es_ES | es_ES |
| 에스토니아어 | 에스토니아 | et_EE | et_EE |
| 바스크어 | 스페인 | eu_ES | eu_ES |
| 페르시아어 | 이란 | fa_IR | fa_IR |
| 핀란드어 | 핀란드 | fi_FI | fi_FI |
| 프랑스어 | 프랑스 | fr_FR | fr_FR |
| 갈리시아어 | 스페인 | gl_ES | gl_ES |
| 힌디어 | 인도 | hi_IN | hi_IN |
| 헝가리어 | 헝가리 | hu_HU | hu_HU |
| 인도네시아어 | 인도네시아 | id_ID | id_ID |
| 이탈리아어 | 이탈리아 | it_IT | it_IT |
| 일본어 | 일본 | ja_JP | ja_JP |
| 한국어 | 대한민국 | ko_KR | ko_KR |
| 리투아니아어 | 리투아니아 | lt_LT | lt_LT |
| 라트비아어 | 라트비아 | lv_LV | lv_LV |
| 노르웨이어 | 노르웨이 복말 | nb_NO | nb_NO |
| 네덜란드어 | 네덜란드 | nl_NL | nl_NL |
| 폴란드어 | 폴란드 | pl_PL | pl_PL |
| 포르투갈어 | 브라질 | pt_BR | pt_BR |
| 포르투갈어 | 포르투갈 | pt_PT | pt_PT |
| 루마니아어 | 루마니아 | ro_RO | ro_RO |
| 러시아어 | 러시아 | ru_RU | ru_RU |
| 스웨덴어 | 스웨덴 | sv_SE | sv_SE |
| 태국인 | 태국 | th_TH | th_TH |
| 터키어 | 터키 | tr_TR | tr_TR |
| 중국어 | 중국 | zh_CN | zh_Hans_CN |
| 중국어 | 대만 | zh_TW | zh_Hant_TW |

위젯이 Commerce 관리 언어 설정이 지원되는 언어와 일치함을 감지하면 기본적으로 해당 언어로 설정됩니다. 그렇지 않으면 위젯 기본값이 영어로 설정됩니다. 관리자의 경우 _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options]&#x200B;(으)로 이동하여 언어 설정을 구성합니다.

관리자는 [검색 인덱스](settings.md#language)의 언어를 설정하여 더 나은 검색 결과를 얻을 수 있습니다.

### 위젯 코드 저장소

제품 목록 페이지 위젯 및 [!DNL Live Search] 필드 위젯에 대한 코드는 GitHub에서 다운로드할 수 있습니다.

코드에 액세스할 수 있는 개발자는 코드의 작동 방식과 모양을 사용자 지정할 수 있습니다. 자체 서버에서 코드를 호스팅하지만 여전히 [!DNL Live Search] 서비스를 사용합니다.

- [PLP 위젯](https://github.com/adobe/storefront-product-listing-page)
- [검색 창](https://github.com/adobe/storefront-search-as-you-type)

### 데이터 내보내기 확장

[!DNL Live Search]이(가) 활성화되면 데이터 내보내기 확장은 Commerce 응용 프로그램과 [!DNL Live Search] 간에 Commerce 데이터를 동기화합니다. 이 프로세스를 통해 상점에서 최신 Commerce 데이터를 사용할 수 있습니다. 관리에서 데이터 관리 대시보드를 사용하여 동기화 상태를 확인할 수 있습니다. Commerce CLI 및 로그를 사용하여 데이터 내보내기 프로세스를 관리하고 문제를 해결할 수 있습니다. 자세한 내용은 [데이터 내보내기 안내서](../data-export/overview.md)를 참조하세요.

### Inventory management

[!DNL Live Search]은(는) Commerce에서 [Inventory management](https://experienceleague.adobe.com/ko/docs/commerce-admin/inventory/introduction) 기능을 지원합니다. 전체 지원을 활성화하려면 종속성 모듈 `commerce-data-export`을(를) 버전 102.2.0+로 [업데이트](install.md#updating-live-search)해야 합니다.

[!DNL Live Search]은(는) Inventory management 내에서 제품을 사용할 수 있는지 여부를 나타내는 부울을 반환하지만, 재고가 있는 소스에 대한 정보는 포함하지 않습니다.

### 가격 인덱서

[!DNL Live Search] 고객은 더 빠른 가격 변경 업데이트 및 동기화 시간을 제공하는 [SaaS 가격 인덱서](../price-index/price-indexing.md)를 사용할 수 있습니다.

### 가격 지원

[!DNL Live Search] 위젯은 대부분의 위젯을 지원하지만 Adobe Commerce에서 지원하는 모든 가격 유형은 지원하지 않습니다.

현재 기본 가격이 지원됩니다. 지원되지 않는 고급 가격은 다음과 같습니다.

- 비용
- 최소 광고 가격

보다 복잡한 가격 계산은 [API Mesh](../catalog-service/mesh.md)를 참조하세요.

가격 형식은 Commerce 인스턴스 내의 로케일 구성 설정을 지원합니다. *스토어* > 설정 > *구성* > 일반 > *일반* > 로컬 옵션 > 로케일.

### 헤드리스 상점 첫 화면 지원

선택적으로, 상점 동작 데이터 수집에 필요한 필드를 포함하도록 응용 프로그램의 기존 GraphQL 범위를 확장하는 `module-data-services-graphql` 모듈을 설치하십시오.

```bash
composer require magento/module-data-services-graphql
```

이 모듈은 GraphQL 쿼리에 추가 컨텍스트를 추가합니다.

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### B2B 지원

[!DNL Live Search]은(는) 추가 [제한](boundaries-limits.md#b2b-and-category-permissions)과 함께 [B2B 기능](https://experienceleague.adobe.com/ko/docs/commerce-admin/b2b/guide-overview)을 지원합니다.

### PWA 지원

[!DNL Live Search]은(는) PWA Studio과 함께 작동하지만 상점 개발자들은 다른 Commerce 구현과 비교하여, 특히 특정 GraphQL 기반 시나리오 및 응답 특성에서 차이점을 발견합니다.

- [!DNL Live Search]의 현재 PWA 구현에서는 기본 Commerce 상점 이름을 사용하는 [!DNL Live Search]보다 검색 결과를 반환하는 데 더 많은 처리 시간이 필요합니다.
- PWA의 [!DNL Live Search]은(는) [이벤트 처리](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/)를 지원하지 않습니다. 따라서 검색 보고 및 지능형 머천다이징은 PWA 상점 첫 화면에서 작동하지 않습니다.
- [PWA Studio](https://developer.adobe.com/commerce/pwa-studio/)을(를) 사용하는 경우 GraphQL에서는 `description`, `name`, `short_description`에서 직접 필터링을 지원하지 않지만, 더 일반적인 필터를 사용하여 이러한 필드를 반환할 수 있습니다.

PWA Studio에서 [!DNL Live Search]을(를) 사용하려면 통합자도 다음을 수행해야 합니다.

1. [livesearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils)을(를) 설치합니다.
1. `storeDetails` 개체에서 `environmentId`을(를) 설정합니다.

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### 쿠키

검색 기능을 개선하기 위해 [!DNL Live Search]은(는) 사용자 상호 작용 데이터를 수집하고 이 정보를 브라우저 쿠키에 저장합니다. 쿠키 제한이 활성화된 경우 이 데이터 수집을 사용하려면 사용자의 동의가 필요합니다. [!DNL Live Search]과(와) [!DNL Product Recommendations]은(는) 동일한 데이터 수집 메커니즘과 쿠키 처리를 공유합니다. 쿠키 제한 및 개인 정보 보호 규정에 대한 자세한 내용은 [쿠키 제한 처리](../product-recommendations/setting-cookie.md)를 참조하십시오.
