---
title: '[!DNL SaaS Data Export Extension] 릴리스 정보'
description: Adobe Commerce용 [!DNL Data Export Extension]의 최신 릴리스 정보입니다.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 94ad94a945c85540c28fd01034699d407322d6c3
workflow-type: tm+mt
source-wordcount: '3851'
ht-degree: 0%
---
# [!DNL SaaS Data Export Extension] 릴리스 정보

이 릴리스 노트는 [!DNL SaaS data export] 확장의 최신 버전에 대해 설명합니다. 현재 주요 릴리스 버전에 대한 지원이 제공됩니다. 이전 버전에 대한 릴리스 노트는 참조를 위해 제공됩니다.

업데이트에는 다음이 포함됩니다.

새 기능 ![개](../assets/new.svg)개
![수정](../assets/fix.svg) 수정 사항 및 개선 사항
![버그](../assets/bug.svg) 알려진 문제

>[!NOTE]
>
>[!DNL SaaS data export] 확장은 [!DNL Live Search], [!DNL Product Recommendations] 및 [!DNL Catalog Service]과(와) 함께 자동으로 설치된 모듈의 컬렉션입니다. [!DNL Composer]을(를) 사용하여 시스템에 설치된 버전을 확인할 수 있습니다. 경우에 따라 Commerce 서비스 버전을 업데이트하지 않고 시스템에서 데이터 내보내기 확장 기능을 업그레이드하여 수정 사항이나 새 기능을 선택할 수 있습니다.

## 2026 릴리스 {#release-notes-2026}

### 103.6.3 릴리스

_2026년 12월 9일_

![수정](../assets/fix.svg) 관리자에서 사용자 지정 범주 특성을 정의하고 관리하는 기능을 추가했습니다. <!--MDEE-1463-->
![수정](../assets/fix.svg) 다른 할인 유형이 적용되면 계층 가격 처리가 수정됩니다. <!--MDEE-1494-->
주식을 전환할 때 ![수정](../assets/fix.svg) 제품 가용성 업데이트가 수정되었습니다. <!--MDEE-729-->

### 103.6.2 릴리스

_2026년 12월 4일_

![수정](../assets/fix.svg) **API 요청에 대한 URL 유효성 검사를 개선했습니다.** 이 수정 사항은 자격 증명이 의도하지 않은 대상에 노출될 위험을 줄입니다. <!--MDEE-1495-->

### 103.6.1 릴리스

_2026년 11월 16일_

![수정](../assets/fix.svg)에서 `InventoryDataExporter` 및 `SaaSInventory` 모듈을 제거했습니다. 따라서 일부 재고 관련 데이터는 더 이상 내보내지지 않습니다. <!--MDEE-1482-->
![수정](../assets/fix.svg) 오래된 메타패키지를 제거합니다. <!--MDEE-1197-->

### 103.6.0 릴리스

_2026년 10월 21일_

![새로 만들기](../assets/new.svg) **제품 리뷰 요약 특성** 추가된 시스템 관리 제품 특성으로 승인된 리뷰 수(`ac_review_count`) 및 평균 등급(`ac_rating_summary`)이 추가되었습니다. 검토 요약 동기화가 활성화되면 이러한 값이 카탈로그 서비스로 내보내지므로 상점 앞에 검토 수 및 별점 등급을 표시할 수 있습니다. <!--MDEE-1414-->

### 103.5.2 릴리스

_2026년 10월 19일_

![수정](../assets/fix.svg) **일관된 범주 식별**—Adobe Commerce as a Cloud Service, Adobe Commerce on Cloud 및 온프레미스에서 지원되는 [Storefront Services용 카탈로그 서비스 GraphQL API](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"}에서 범주 ID 및 스토어 보기 코드를 사용하여 범주 피드 식별을 복원했습니다. 이 업데이트로 인해 범주 이동이 범주를 삭제된 것으로 잘못 표시하지 않도록 합니다. <!--MDEE-1473-->

![수정](../assets/fix.svg) **PHP 8.5**&#x200B;에서 신뢰할 수 있는 특성 옵션 처리—옵션 레이블이 누락된 저장소를 참조할 때 제품 피드 내보내기 오류를 방지하기 위해 특성 옵션 값 처리를 수정했습니다. <!--MDEE-1472-->

![수정](../assets/fix.svg) **PHP 8.5**&#x200B;에서 신뢰할 수 있는 구성 가능한 제품 동기화—null 자식 특성 값으로 인해 구성 가능한 제품이 올바르게 동기화되지 않는 문제가 해결되었습니다. <!--MDEE-1474-->

### 103.5.1 릴리스

_2026년 10월 14일_

![수정](../assets/fix.svg) **이제 관리자 UI에서 제품 특성을 만들 때 숫자 특성 유형을 사용할 수 있습니다**. 이 속성을 사용하면 라이브 검색에서 숫자 정렬 및 범위 필터링을 사용할 수 있습니다. <!--MDEE-1416 -->

### 103.5.0 릴리스

_2026년 10월 13일_

![수정](../assets/fix.svg) **내보낸 메타데이터의 정확한 특성 가시성**-특성 가시성 필드에서 storefront 가시성 설정 대신 관리자 가시성 설정을 내보낸 문제를 수정했습니다. 이제 연결된 Commerce 서비스가 각 속성에 대해 올바른 가시성을 제공합니다. <!--MDEE-932-->

![새로 만들기](../assets/new.svg) **숫자 제품 특성에 대한 범위 필터**-**숫자** 입력 형식을 지원하도록 제품 특성을 업데이트했습니다. 이 입력 유형은 통화 기호를 표시하지 않고 음수를 포함한 십진수 값을 저장하는 속성에 적용됩니다. [!DNL Live Search]에서 범위 패싯을 생성할 수 있는 메타데이터와 함께 내보내므로 쇼핑객이 운영 온도와 같은 측정값으로 필터링할 수 있습니다. <!--MDEE-1416-->

![수정](../assets/fix.svg) **일관된 사용자 지정 가격 특성 값**-사용자 지정 가격 특성 값을 이제 상점의 기본 통화로 소수 둘째 자리로 내보냈으므로 상점의 가격 형식이 가격 데이터 형식과 일치합니다.<!--MDEE-1459-->

### 103.4.35 릴리스

_2026년 9월 17일_

Adobe Commerce과의 Adobe Commerce Optimizer 통합을 지원하기 위한 ![수정](../assets/fix.svg) 업데이트.<!--MDEE-1464-->

### 103.4.34 릴리스

_2026년 9월 2일_

Adobe Commerce과의 Adobe Commerce Optimizer 통합을 지원하기 위한 ![수정](../assets/fix.svg) 업데이트.<!--MDEE-1417-->

### 103.4.33 릴리스

_2026년 9월 1일_

![수정](../assets/fix.svg) **다중 저장소 보기 카탈로그의 빠른 재동기화**-제품 및 카테고리 피드는 이제 모든 저장소 보기를 추출하고 이후에 관련이 없는 결과를 삭제하는 대신 데이터를 추출하기 전에 저장소 보기별로 필터링합니다. 이 업데이트는 특히 Adobe Commerce Optimizer을 사용할 때 스토어 보기가 많은 카탈로그의 재동기화 성능을 크게 향상시킵니다. <!--MDEE-1441-->

### 103.4.32 릴리스

_2026년 8월 25일_

![새로 만들기](../assets/new.svg) **제품 피드에 포함된 사용자 지정 가능 옵션**-제품 사용자 지정 가능 옵션(예: 색상 견본, 크기 선택 또는 개인화 필드)을 이제 `customizable_options` 제품 특성으로 내보냅니다. 속성에는 각 옵션의 제목, 필요 여부 및 사용 가능한 값이 포함되어 있으므로 연결된 Commerce 서비스는 상점 첫 화면에 사용자 정의 가능한 정확한 옵션 데이터를 표시할 수 있습니다. <!--MDEE-1029-->

![수정](../assets/fix.svg) **신뢰할 수 있는 범주 권한 동기화**-웹 사이트 ID가 없는 구성에 대해 범주 권한 피드를 완전히 다시 동기화하지 못해 동기화 오류가 발생하는 문제를 해결했습니다. <!--MDEE-1411-->

### 103.4.31 릴리스

_2026년 8월 7일_

![수정](../assets/fix.svg) **불필요한 처리 줄이기**-Commerce 서비스 커넥터가 구성되지 않은 경우 SaaS 데이터 내보내기 확장은 이제 인덱싱을 건너뛰어 불필요한 처리를 줄입니다. <!--MDEE-1413-->
![수정](../assets/fix.svg) row_id를 사용하지 않습니다. <!--MDEE-830-->

### 103.4.30 릴리스

_2026년 7월 10일_

![수정](../assets/fix.svg) 피드 ID별로 필터링할 때 일치하는 피드 레코드가 올바르게 표시되도록 Commerce 관리자의 데이터 피드 동기화 상태 페이지에서 ID별 피드 상태 격자 필터를 수정했습니다. <!--MDEE-1396-->
![새로 만들기](../assets/new.svg) 선택한 데이터 피드가 이미 동기화된 것으로 표시되는 경우에도 모든 데이터 피드를 다시 동기화하도록 `bin/magento saas:resync` 명령에 `--force` 옵션을 추가하여 전체 다시 동기화 및 복구 시나리오를 더 쉽게 만들었습니다. <!--MDEE-1334-->

### 103.4.29 릴리스

_2026년 7월 6일_

![수정](../assets/fix.svg) 제품 피드의 관련, 상향 판매 및 교차 판매 제품 링크의 순서가 실행 간에 다를 수 있는 문제를 해결했습니다. 이로 인해 `bin/magento saas:resync --feed products` 실행 시마다 변경되지 않은 제품이 다시 제출됩니다. 이러한 링크는 이제 일관된 순서로 내보내지므로 실제로 변경될 때만 제품이 재동기화됩니다. <!--MDEE-1391-->
![수정](../assets/fix.svg) UTC의 이른 아침 시간 동안 UTC 이면의 시간대에 있는 웹 사이트(예: 미국 및 캐나다)에 대한 카탈로그 규칙 가격 대신 가격 피드가 기본 가격 전액을 보내는 문제를 해결했습니다. 이제 웹 사이트의 시간대에 관계없이 카탈로그 규칙 가격이 올바르게 제공됩니다. <!--MDEE-1401-->

### 103.4.28 릴리스

_2026년 6월 11일_

![수정](../assets/fix.svg) **예약된 업데이트 후 정확한 범주 URL**-예약된 범주 URL 변경 사항으로 인해 연결된 Commerce 서비스에 중복되거나 오래된 슬러그가 발생할 수 있는 문제를 해결했습니다. 이제 변경 사항이 적용된 후 카테고리 탐색 및 제품 카테고리 링크에 업데이트된 URL이 표시됩니다.

### 103.4.27 릴리스

_2026년 6월 4일_

![수정](../assets/fix.svg) **동시 카탈로그 업데이트 후에도 번들 제품이 계속 표시됩니다**- 구성 가능한 제품과 번들 제품이 동시에 업데이트되었을 때 번들 제품이 상점 앞에 표시되지 않는 문제를 해결했습니다. `magento/module-data-exporter`을(를) 버전 103.4.27로 업그레이드하면 [!DNL Catalog Service], [!DNL Live Search] 및 기타 연결된 Commerce 서비스에서 기존 번들 데이터 불일치를 수정하기 위해 제품 피드가 자동으로 다시 동기화되도록 예약됩니다.
<!--MDEE-1379-->

### 103.4.26 릴리스

_2026년 6월 2일_

![수정](../assets/fix.svg) **통화 변경 후 제품 피드 업데이트**-저장소 통화 설정을 변경하면 영향을 받는 제품이 다시 내보내기 대기 상태가 되므로 실시간 검색, 카탈로그 서비스, 제품 추천 및 기타 연결된 Commerce 서비스에 업데이트된 가격이 표시됩니다. <!--MDEE-1376-->

![수정](../assets/fix.svg) **하위 범주가 비활성화된 상위 상태를 반영합니다**-최상위 범주를 비활성화하면 하위 범주가 비활성 상태로 내보내지므로 연결된 Commerce 서비스는 해당 범주의 제품을 검색 가능으로 처리하지 않습니다. <!--MDEE-1369-->

### 103.4.25 릴리스

_2026년 5월 19일_

![수정](../assets/fix.svg) **오래된 피드 데이터의 최적화된 정리**-삭제된 엔터티에 의해 남겨진 피드 레코드가 이제 더 효율적으로 제거되어 데이터베이스 저장소 사용이 줄어듭니다.<!--MDEE-1355-->

### 103.4.24 릴리스

_2026년 5월 5일_

![수정](../assets/fix.svg) **내보내기 로그에서 더 쉬운 문제 해결**-많은 내보내기 관련 오류 및 경고에 일관된 로그 코드가 포함되어 있습니다. 이러한 코드를 사용하면 지원 또는 설명서 작업 시 문제를 더 빨리 추적하는 데 도움이 됩니다. 자세한 내용은 [로그 코드 참조](troubleshooting/log-codes-reference.md)를 참조하십시오.
<!--MDEE-1276-->

![수정](../assets/fix.svg) **특성 옵션 레이블이 변경될 때 자동 재동기화** 스토어 보기에 대한 제품 특성 옵션 레이블 변경(다중 선택 특성 포함)은 이제 Live Search, 제품 권장 사항, 카탈로그 서비스 및 기타 연결된 Commerce 서비스가 쇼핑객 보기에 업데이트된 패싯 및 필터 레이블을 표시하도록 영향을 받는 제품을 다시 내보냅니다. 이전에는 레이블 전용 편집으로 광범위한 제품 변경으로 동기화가 트리거될 때까지 SaaS 카탈로그에서 오래된 단어가 표시될 수 있었습니다.
<!--MDEE-1337-->

![수정](../assets/fix.svg) **기본 범위 데이터가 누락된 경우의 신뢰할 수 있는 상태 및 가시성**-연결된 서비스가 올바르게 활성화, 비활성화 및 가시성 동작을 얻을 수 있도록 제품 내보내기가 기본 관리 범위의 간격을 처리합니다. 설정한 저장소별 값이 여전히 우선합니다.

<!--MDEE-1341-->

![수정](../assets/fix.svg) **여러 저장소 그룹 간에 존중되는 카탈로그 권한** - 복잡한 저장소 설정에서 권한 규칙이 충돌할 때 숨겨진 대신 올바른 고객 그룹의 라이브 검색 및 관련 경험에서 제품을 검색할 수 있도록 설정했습니다.

<!--MDEE-1334-->

![수정](../assets/fix.svg) **전체 피드를 다시 설정하기 전에 더 명확한 경고** - `saas:resync`을(를) `--cleanup-feed` 옵션과 함께 사용하면 로컬 내보내기 상태가 다시 설정되고 SaaS가 카탈로그와 동기화되지 않을 수 있습니다. 이 옵션은 일상적인 문제 해결이 아닌 전체 환경 리빌드에만 사용합니다.


### 103.4.23 릴리스

_2026년 4월 20일_

![수정](../assets/fix.svg) **정적 EAV 특성을 삭제할 때 SQL 오류가 해결되었습니다**-ProductAttributeDelete 플러그인은 정적 EAV 특성을 삭제할 때 더 이상 SQL 오류를 생성하지 않으므로 보다 원활한 특성 관리와 향상된 시스템 안정성을 보장합니다. <!--MDEE-1336-->
![수정](../assets/fix.svg) **범주 이동 후 범주 경로 내보내기가 수정됨**- 범주가 다른 상위로 이동될 때 범주 피드가 `url_path`을(를) 올바르게 업데이트하여 연결된 Commerce 서비스에서 누락되거나 오래된 범주 경로를 방지합니다.<!--MDEE-1331-->
![수정](../assets/fix.svg) **관련 제품에 대한 개선된 예약된 범주 업데이트** 범주 URL에 대한 예약된 업데이트는 이제 의도한 범주에만 영향을 주어 데이터 무결성을 유지하고 관련 제품에 대한 의도하지 않은 변경을 방지합니다. 이제 예약된 범주 URL 변경 사항이 내보낸 데이터에 올바르게 반영되어 상점 탐색 및 연결된 서비스가 현재 카탈로그와 일치하도록 유지됩니다.
<!--MDEE-1321-->

### 103.4.22 릴리스

_2026년 4월 13일_

![수정](../assets/fix.svg) **데이터 동기화 개선**

- 삭제하는 동안 내보내기 서비스를 사용할 수 없었던 경우 연결된 Commerce 서비스에서 삭제된 제품이 제대로 제거되지 않았던 문제를 수정했습니다. 이제 작업을 다시 시도하고 재동기화하여 삭제된 제품이 SaaS에 올바르게 반영되는지 확인합니다. <!--MDEE-1319-->
- 이제 관리 스토어 보기에 대한 속성 값이 누락된 경우에도 카탈로그 엔티티(제품 및 카테고리)를 연결된 Commerce 서비스로 내보낼 수 있습니다. 이렇게 하면 타사 확장과의 호환성이 향상되고 기본값이 누락되어 발생하는 내보내기 오류가 줄어듭니다. <!--MDEE-1333-->

![수정](../assets/fix.svg) 피드 레코드에 예기치 않거나 누락된 데이터가 포함되어 있을 때 발생할 수 있는 데이터 피드 동기화 상태 페이지의 오류를 해결했습니다. 이제 시스템에서 이러한 경우를 정상적으로 처리하여 안정성을 향상시키고 충돌을 방지합니다. Adobe Commerce Optimizer Connector를 사용하여 Adobe Commerce에서 Adobe Commerce Optimizer으로 데이터를 동기화하는 경우 [Adobe Commerce Optimizer Connector 버전 1.0.11](https://experienceleague.adobe.com/ko/docs/commerce/aco-optimizer-connector/release-notes) 이상으로 업데이트하여 문제를 해결하십시오.<!--MDEE-1327-->

### 103.4.21 릴리스

_2026년 4월 2일_

![수정](../assets/fix.svg) **범주 권한 인덱서의 수동 재동기화 안정성 향상**-특정 순서로 인덱서를 실행하면 일부 제품이 일시적으로 표시되지 않는 문제가 해결되었습니다. 이제 시스템에서 올바른 주문을 적용하고 필요한 경우 전체 재동기화를 자동으로 트리거하여 수동 색인 재지정 작업 후에도 모든 제품이 계속 표시되도록 합니다. <!--MDEE-1332-->

### 103.4.20 릴리스

_2026년 3월 5일_

![수정](../assets/fix.svg) 배열 오프셋으로 더 이상 사용되지 않는 null 사용을 방지하기 위해 제품 피드 인덱스 프로세스를 업데이트하여 향후 PHP 버전과의 호환성을 보장했습니다. 이로 인해 인덱싱하는 동안 안정성이 향상됩니다.<!--MDEE-1306-->

![수정](../assets/fix.svg) 범주 데이터에 대한 제품 피드 동기화 개선—이제 Commerce 관리 UI에서 범주 URL을 업데이트하면 새 범주 경로를 반영하도록 제품 피드가 자동으로 새로 고쳐집니다. 수동 작업이 필요하지 않으며, 범주 URL이 변경된 후에는 제품 검색 결과가 항상 최신입니다.<!--MDEE-1294-->

### 103.4.19 릴리스

_2026년 2월 6일_

![수정](../assets/fix.svg) PHP 8.5에서 `di:compile` 명령이 실패하는 문제를 해결했습니다. 이제 컴파일 프로세스가 성공적으로 완료되어 최신 PHP 버전과의 호환성을 보장합니다.<!--MDEE-1299-->

### 103.4.18 릴리스

_2026년 2월 2일_

![수정](../assets/fix.svg) 업데이트 중에 항목 배치가 허용된 한도를 초과하여 데이터를 [Commerce 서비스](https://experienceleague.adobe.com/ko/docs/commerce/user-guides/home) 또는 [Adobe Commerce Optimizer](https://experienceleague.adobe.com/ko/docs/commerce/optimizer/setup/data-sync)과(와) 동기화할 때 `items_limit_exceeded` 오류가 발생하는 문제를 해결했습니다. <!--MDEE-1264-->

![수정](../assets/fix.svg) 번들 제품 옵션 수집 중에 실패한 항목을 등록하는 논리를 추가하여 제품 데이터 내보내기의 안정성을 개선했습니다. <!--CCSAAS-4458-->

### 103.4.17 릴리스

_2026년 1월 5일_

![수정](../assets/fix.svg) 더 이상 필요하지 않은 `magento/module-analytics` 종속성을 제거하기 위해 데이터 내보내기 확장(`magento/module-data-exporter`)을 업데이트했습니다.<!--MDEE-1260-->

![수정](../assets/fix.svg) 제품의 계층 가격을 업데이트해도 이전 값이 제거되지 않아 계층 가격 항목이 중복되거나 오래된 문제가 해결되었습니다. 이제 업데이트 후 현재 계층 가격만 표시됩니다. <!--MDEE-1157-->

![수정](../assets/fix.svg) $0 가격 또는 100% 할인된 제품이 상점 앞에 무료로 표시되지 않는 문제를 해결했습니다. Storefront 및 장바구니 가격은 이제 일관적입니다. <!--MDEE-1159-->

![수정](../assets/fix.svg) Symfony 7.4 LTS 호환성이 향후 업그레이드 및 통합을 지원하기 위해 데이터 내보내기 확장에 추가되었습니다. <!--MDEE-1272-->

## 이전 릴리스

### 103.4.16 릴리스

_2025년 11월 24일_

![수정](../assets/fix.svg) 여러 인덱서에서 ActionInterface 구현이 누락되어 설치 또는 업그레이드 중에 특정 인덱서가 `Update On Schedule` 모드로 전환되지 않는 문제를 해결했습니다. 이 수정 사항을 통해 인덱서 관련 오류가 발생하지 않고 확장 프로그램을 성공적으로 설치 및 업그레이드할 수 있습니다. <!--MDEE-1235-->

### 103.4.15 릴리스

_2025년 10월 22일_

![새로 만들기](../assets/new.svg) 연결된 서비스([!DNL Catalog Service], [!DNL Live Search] 및 [!DNL Product Recommendations])로의 데이터 전송을 모니터링하고 문제를 해결하기 위해 데이터 피드 동기화 상태 확장에 대한 지원을 추가했습니다. [!DNL Adobe Commerce]이 확장 기능 설치 및 사용에 대한 자세한 내용은 *Commerce 관리 안내서*&#x200B;의 [데이터 피드 동기화 상태 모니터링](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status)을 참조하십시오. <!--MDEE-954-->

### 103.4.14 릴리스

_2025년 10월 10일_

![수정](../assets/fix.svg) `cde_product_overrides_feed_cl` 테이블이 없으면 [mview 인덱서](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) 작업이 실패할 수 있는 문제를 해결했습니다. 이 수정 사항은 안정적인 리인덱싱을 보장하며 다중 테넌트 환경에서 이 테이블과 관련된 작업 오류를 방지합니다. <!--MDEE-1175-->

### 103.4.13 릴리스

_2025년 9월 24일_

![수정](../assets/fix.svg) 웹 구성 설정을 편집하여 제품 피드 색인이 재설정되는 문제가 해결되었습니다. <!--MDEE-1154-->

![수정](../assets/fix.svg) 특히 여러 스토어 또는 웹 사이트에 할당된 제품에 대해 번들 제품 옵션 및 변형이 카탈로그 서비스 응답에 여러 번 나타날 수 있는 문제를 해결했습니다. 이 수정 사항으로 각 번들 옵션/변형은 이제 제품당 한 번만 반환되어 판매자와 고객 모두에게 정확하고 일관된 상점 전면이 표시됩니다. <!--MDEE-1167-->

### 103.4.12 릴리스

_2025년 9월 18일_

![수정](../assets/fix.svg) 고객 그룹 가격 책정 시 PDP(제품 세부 정보 페이지)에 카탈로그 가격 규칙 할인이 표시되지 않는 문제를 해결했습니다. 이제 PDP가 최저가를 올바르게 표시합니다.<!--MDEE-1158-->

### 103.4.11 릴리스

_2025년 8월 29일_

![새로 만들기](../assets/new.svg) [!BADGE PaaS 전용]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."}
제품 피드에 Commerce 제품 구성의 세금 클래스, 속성 세트 및 재고 데이터를 포함하도록 추가 제품 속성에 대한 지원을 추가했습니다. 제품 내보내기 피드에 이러한 속성을 포함하려는 고객은 추가 제품 속성 모듈을 Adobe Commerce 프로젝트에 추가해야 합니다. [세금 클래스, 특성 집합 및 재고 특성 추가](add-tax-attribute-set-inventory-attributes.md)를 참조하십시오.<!--MDEE-1135-->

![수정](../assets/fix.svg) 전체 제품 색인 중에 오류가 발생한 경우 삭제된 제품 업데이트에 대해 잘못 동기화되는 문제를 해결했습니다. 이제 인덱싱 프로세스 중에 오류가 발생하더라도 모든 제품 삭제가 올바르게 동기화됩니다. <!--MDEE-1144-->

### 103.4.10 릴리스

_2025년 8월 18일_

![수정](../assets/fix.svg) 동적으로 만든 일부 특성에 대해 잘못된 유형(`OBJECT` 대신 `text`)이 반환되는 문제를 해결했습니다. 이제 올바른 형식 정보가 일관되게 반환되므로 수동으로 다시 동기화하거나 해결할 필요가 없습니다.<!--MDEE-1131-->

![수정](../assets/fix.svg) LowStock 인벤토리 공급자의 오류로 인해 부분 동기화 중 제품 데이터 수집이 실패할 수 있는 문제를 해결했습니다. 이 수정 사항을 통해 제품 데이터를 안정적으로 내보내고 LowStock 관련 오류로 인해 제품 ID를 건너뛸 수 없습니다.<!--MDEE-1132-->

### 103.4.9 릴리스

_2025년 8월 13일_

![수정](../assets/fix.svg) 제품이 삭제되거나 제품 SKU가 변경된 경우 제품 가격 피드가 다시 생성되지 않는 문제가 해결되었습니다.<!--MDEE-1125-->

![수정](../assets/fix.svg) 이전에 삭제된 제품과 동일한 SKU로 새로 만든 제품을 업데이트할 때 변경 내용이 정확하게 반영되도록 제품 업데이트 처리가 개선되었습니다. 이제 제품 동기화는 업데이트된 제품 ID를 올바르게 사용하여 정확하고 안정적인 데이터 내보내기를 보장합니다.<!--MDEE-1126-->

![수정](../assets/fix.svg) 특성 삭제 후 제품 업데이트 이벤트가 게시되도록 하여 카탈로그 서비스가 구성 가능한 제품에 대한 오래된 변형 데이터를 반환할 수 있는 문제를 해결했습니다.<!--MDEE-1127-->

### 103.4.8 릴리스

_2025년 8월 6일_

![새로 만들기](../assets/new.svg) 가격 피드에 계층 가격 정보가 추가되었습니다. <!--MDEE-1070-->

![수정](../assets/fix.svg) 이제 데이터 내보내기 확장은 웹 사이트 범위 번들 선택 가격을 올바르게 내보내 &quot;카탈로그 가격 범위&quot; 구성에 따라 상점 가격이 정확한 값을 반영하도록 합니다.<!--MDEE-1115-->

![수정](../assets/fix.svg) 이전에는 임계값 구성으로 Inventory management(다중 소스 Inventory management)를 사용할 때 제품이 잘못된 `lowStock=true` 상태로 동기화되었습니다. 이 문제는 정확한 낮은 재고 보고를 위해 해결되었습니다.<!--MDEE-1113-->

### 103.4.7 릴리스

_2025년 7월 22일_

![수정](../assets/fix.svg) 제품에 대한 범주 권한을 저장한 오래된 테이블을 제거했습니다. <!--MDEE-1065-->

### 103.4.6 릴리스

_2025년 6월 20일_

![수정](../assets/fix.svg) Adobe Commerce Optimizer에서 사용할 `ac_downloadable` 특성을 사용하여 Adobe Commerce 다운로드 가능한 제품 데이터를 내보냅니다. <!--MDEE-1043-->

![수정](../assets/fix.svg) Adobe Commerce 버전 2.4.4에 대한 중요한 설치 오류 수정. <!--MDEE-1074-->

### 103.4.5 릴리스

_2025년 5월 27일_

![새로 만들기](../assets/new.svg) SaaS 데이터 내보내기가 이제 Adobe Commerce `giftcard` 제품 형식을 지원합니다. 데이터 피드에서 기프트 카드 제품을 제품 특성 유형이 `ac_giftcard`인 간단한 제품으로 내보냅니다. <!--MDEE-1042-->

![수정](../assets/fix.svg) 데이터 내보내기 오류 보고를 개선했습니다. 이제 로그에는 오류를 더 쉽게 디버깅하고 추적할 수 있도록 원본 기술 세부 정보를 포함하여 더 자세한 오류 메시지가 포함됩니다. <!--MDEE-1064-->

### 103.4.4 릴리스

_2025년 5월 15일_

![새로 만들기](../assets/new.svg) `cleanup-feed` 인수를 `saas:resync` CLI 명령에 추가할 때 표시되는 경고 메시지가 추가되었습니다. `--cleanup-feed` 옵션은 환경 정리 후나 `--dry-run` 옵션과 같은 특정 시나리오에서만 주의해서 사용해야 합니다. 다른 경우에 사용하면 데이터가 손실되고 동기화 문제가 발생할 수 있습니다. <!--MDEE-1047-->

![수정](../assets/fix.svg) 추적 가능성을 개선하기 위해 서버 응답에서 `x-request-id`을(를) 추가했습니다. <!--MDEE-1041-->

![수정](../assets/fix.svg) 전체 피드 일괄 처리에 대해 동기화 상태가 저장되지 않아 다시 동기화되지 않는 문제를 해결했습니다. <!--MDEE-1049-->

![수정](../assets/fix.svg) 한 피드에 오류가 있는 경우 동기화 중에 피드 일괄 처리의 모든 피드를 건너뛰는 문제를 해결했습니다. <!--MDEE-976-->

![수정](../assets/fix.svg) 범주 권한 인덱서에서 차원에 대한 지원이 추가되었습니다. <!--MDEE-654-->

### 103.4.3 릴리스

_2025년 4월 22일_

![수정](../assets/fix.svg) EAV 특성이 누락되어 데이터 내보내기 프로세스 중에 제품을 건너뛰던 문제를 해결했습니다. <!--MDEE-970-->

### 103.4.2 릴리스

_2025년 4월 16일_

![수정](../assets/fix.svg) `EXPORTER_EXTENDED_LOG=1` 환경 변수와 함께 `saas:resync --dry-run` 명령을 사용하여 테스트 다시 동기화를 실행할 때 `saas-export.log`에서 엔터티 페이로드를 수집하는 기능이 추가되었습니다. <!--MDEE-1023-->

### 103.4.1 릴리스

_2025년 4월 10일_

![수정](../assets/fix.svg) 다른 모듈과의 이름 지정 충돌을 방지하기 위해 QueryXml 캐시 키에 접두사를 추가했습니다. <!--MDEE-1019-->

### 103.4.0 릴리스

_2025년 3월 31일_

![수정](../assets/fix.svg) 제품이 범주에 할당되지 않은 경우 제품 재정의 피드가 더 이상 권한을 보내지 않습니다.<!--MDEE-449-->

### 103.3.21 릴리스

_2025년 3월 11일_

![새로 만들기](../assets/new.svg) 지정된 제품 SKU 목록을 기반으로 `products`, `productOverrides` 및 `productAttributes` 피드를 부분적으로 동기화하는 기능이 추가되었습니다. CLI 다시 동기화 명령에 `--by-ids` 옵션을 추가하여 새 기능을 사용합니다. <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![수정](../assets/fix.svg) 더 이상 사용되지 않는 기능을 해결하여 PHP 8.4의 잠재적인 호환성 문제를 줄였습니다. <!--MDEE-1002-->

### 103.3.20 릴리스

_2025년 2월 28일_

!&lbrack;카탈로그 데이터 내보내기 cron 작업 실패와 관련된 오류에 대한 메시지를 개선하여 `cron.log`에서 추적 불가능한 `BulkException` 오류를 해결했습니다.<!--MDEE-966-->&rbrack;(../assets/fix.svg)

![수정](../assets/fix.svg) 스토어 보기 수가 많은 인스턴스에서 제품 재동기화 프로세스의 성능을 개선했습니다. <!--MDEE-974-->

### 103.3.19 릴리스

_2025년 2월 13일_

![수정](../assets/fix.svg) 피드 확장성을 개선하기 위해 데이터 내보내기 확장을 업데이트했습니다. <!--MDEE-936-->

![수정](../assets/fix.svg) 이제 데이터 내보내기 프로세서에서 전체 재동기화 전에 인덱서 상태를 확인하여 피드 테이블에서 실수로 데이터가 손실되지 않도록 합니다.

### 103.3.18 릴리스

_2025년 1월 28일_

![수정](../assets/fix.svg) 제품 및 범주 엔터티에 대한 스테이징 업데이트가 데이터 내보내기 데이터 업데이트 시 올바르게 트리거됩니다.<!--MDEE-963-->

### 103.3.17 릴리스

_2025년 1월 20일_

![수정](../assets/fix.svg) PHP 8.4에 대한 호환성을 추가했습니다. <!--MDEE-941-->

### 103.3.16 릴리스

_2025년 1월 6일_

![수정](../assets/fix.svg) 옵션 값은 여러 스토어 보기에 대해 구성 가능한 제품의 경우 비워 둘 수 있습니다. <!--MDEE-926-->

### 103.3.15 릴리스

_2024년 12월 12일_

![수정](../assets/fix.svg) 이전 구성에 대한 통합 테스트의 안정적인 작동을 확인했습니다. <!--MDEE-869-->

![수정](../assets/fix.svg) 불필요한 특성 옵션 전달을 중지합니다. <!--MDEE-882-->

![수정](../assets/fix.svg) 데이터 직렬화가 실패할 때 데이터 내보내기 로그로 전송되는 오류 메시지를 수정했습니다. <!--MDEE-913-->

![수정](../assets/fix.svg) 추가 테스트 범위를 통해 간단한 제품 업데이트의 안정성을 개선했습니다. <!--MDEE-886-->

### 103.3.14 릴리스

_2024년 10월 8일_

![수정](../assets/fix.svg) 내보내기 인덱서가 이제 종속 인덱서에 대한 올바른 상태를 유지합니다. 이전에는 이러한 색인이 잘못 무효화되었으며 색인화 성능을 느리게 하는 추가 확인 및 유효성 검사가 필요했습니다. <!--MDEE-866-->

### 103.3.13 릴리스

_2024년 10월 1일_

![수정](../assets/fix.svg) 특성 옵션 데이터에 대한 로컬 캐시를 추가하여 데이터 동기화 프로세스의 성능을 개선했습니다.<!--MDEE-864-->

### 103.3.12 릴리스

_2024년 9월 25일_

![수정](../assets/fix.svg) 단순 및 가상 제품에 대한 동기화 시간이 증가하는 문제를 해결했습니다. <!--MDEE-861-->

### 103.3.11 릴리스

_2024년 9월 9일_

![수정](../assets/fix.svg) 이제 데이터 내보내기 서비스에서 번들 제품에 대한 특별 가격 데이터를 백분율로 보내어, 최종 가격으로 전송된 이전 문제를 해결합니다. <!--MDEE-854-->

![수정](../assets/fix.svg) 모노로그 3과의 호환성을 위해 모노로그 구현을 업데이트했습니다. <!--MDEE-858-->

### 103.3.10 릴리스

_2024년 8월 26일_

![수정](../assets/fix.svg) 제품 사용자 지정 옵션 피드에 대한 여러 저장소 보기 필터링을 수정했습니다. <!--MDEE-842-->

![수정](../assets/fix.svg) 피드의 해시 값이 변경될 때까지 잘못된 피드가 다시 제출되지 않습니다.<!--MDEE-848-->

### 103.3.9 릴리스

_2024년 7월 22일_

![수정](../assets/fix.svg) 엔터티가 삭제되면 이제 `deleted` 플래그가 웹 사이트(`scopesWebsite`) 및 고객 그룹(`scopesCustomerGroup`)의 범위 서비스 피드에 대해 전파됩니다.<!--MDEE-839-->

### 103.3.8 릴리스

_2024년 7월 17일_

![수정](../assets/fix.svg) 비활성화된 구성 옵션은 더 이상 활성 옵션으로 내보내지 않습니다.<!--MDEE-812-->

![수정](../assets/fix.svg) 하위 제품에 변경 사항이 적용되면 구성 가능한 제품에 대한 옵션 및 값이 업데이트됩니다. <!--MDEE-835-->

![새로 만들기](../assets/new.svg) 제품 특성 피드에 추가 시스템 특성 데이터를 포함하는 기능이 추가되었습니다.

### 103.3.7 릴리스

_2024년 6월 25일_

![수정](../assets/fix.svg)이(가) InventoryDataExporter 모듈에서 불필요한 종속성을 제거했습니다.

![수정](../assets/fix.svg) Adobe Commerce 버전 2.4.4를 지원하도록 CatalogInventoryDataExporter 모듈에 포함된 인벤토리 모듈에 대한 필수 버전을 변경했습니다.

### 103.3.6 릴리스

_2024년 6월 20일_

![수정](../assets/fix.svg) 다중 스레드 모드에서 피드를 다시 인덱싱하는 동안 발생한 교착 상태를 해결했습니다. 이제 쿼리가 삽입 및 업데이트 작업으로 구분됩니다.

![수정](../assets/fix.svg) 많은 웹 사이트가 있는 큰 카탈로그의 가격 쿼리를 최적화했습니다.

![새로 만들기](../assets/new.svg) 교착 상태가 발생할 때 실패한 트랜잭션을 다시 실행하기 위한 다시 시도 논리를 추가했습니다.

### 103.3.5 릴리스

_2024년 6월 5일_

![수정](../assets/fix.svg) SaaS 공통 모듈에 대해 호환되는 최신 데이터 내보내기 버전에 대한 종속성을 설정합니다.

![수정](../assets/fix.svg)이(가) 다른 서비스 구성을 지원하기 위해 `ScopeConfig` 인스턴스를 `ServiceConfigInterface`(으)로 대체했습니다.

### 103.3.4 릴리스

_2024년 5월 31일_

![수정](../assets/fix.svg) Commerce 인스턴스에서 Commerce 서비스로 데이터를 전송할 때마다 `data_sent_outside` 이벤트를 발송하는 메커니즘을 추가하여 데이터 전송 감사 로깅에 대한 지원을 추가했습니다. <!--MDEE-785-->

### 103.3.3 릴리스

_2024년 5월 21일_

![새로 만들기](../assets/new.svg) SaaS 데이터 내보내기가 이제 특성 메타데이터 쿼리에 대해 EAV(Entity-Attribute-Value) 특성을 캐시합니다.

![수정](../assets/fix.svg) 제품을 삭제한 경우 다시 시도할 때 `InventoryStockStatus` 피드가 저장되지 않는 문제를 해결했습니다.

### 103.3.2 릴리스

_2024년 5월 14일_

![수정](../assets/fix.svg) 제거된 엔터티 피드에서 `modifiedAt` 필드가 누락되는 문제를 해결했습니다.

### 103.3.1 릴리스

_2024년 5월 8일_

![수정](../assets/fix.svg) 페이지 빌더를 설치할 때 제품 피드를 다시 인덱싱하는 동안 `Invalid Template File` 메시지가 표시되는 문제를 해결했습니다.

### 103.3.0 릴리스

_2024년 4월 30일_

![새로 만들기](../assets/new.svg) 바로 내보내기 피드 테이블을 통합 구조로 마이그레이션했습니다.
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![새로 만들기](../assets/new.svg) 카탈로그 및 인벤토리 피드를 즉시 내보내기 솔루션으로 마이그레이션했습니다.

![새로 만들기](../assets/new.svg) 피드를 즉시 내보내는 크론 작업이 `*_feed_resend_failed_items`(으)로 이름이 변경되었습니다.

![새로 만들기](../assets/new.svg) 즉각적인 내보내기 피드, 인덱서 보기 ID 및 변경 로그 테이블의 이름이 변경되었습니다.

- 피드 테이블(및 인덱서 보기 ID):

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- 로그 테이블 이름 변경 - 피드 테이블과 동일한 이름 지정 패턴을 따르지만 로그 테이블 이름 변경에는 `_cl` 접미사가 추가됩니다. 예: `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

이러한 엔티티를 참조하는 사용자 지정 코드가 있는 경우 코드가 계속 제대로 작동하도록 참조를 새 이름으로 업데이트하십시오.

![수정](../assets/fix.svg) 필요한 피드에 대해서만 피드 데이터의 `modified_at` 필드를 설정합니다.

![수정](../assets/fix.svg) 제품 특성만 검색하려면 `productAttributes` 쿼리를 수정하십시오.

### 103.2.6 릴리스

_2024년 4월 23일_

![수정](../assets/fix.svg) 테이블에 접두사가 있을 때 피드가 다시 인덱싱되지 않는 문제를 해결했습니다.

### 103.2.5 릴리스

_2024년 4월 19일_

![수정](../assets/fix.svg) 가격 쿼리를 최적화했습니다.

### 103.2.4 릴리스

_2024년 4월 12일_

![수정](../assets/fix.svg) Commerce Inventory management이 활성화된 경우 제품에 대해 표시되는 잘못된 재고 상태를 수정했습니다.

### 103.2.3 릴리스

_2024년 4월 3일_

![수정](../assets/fix.svg) 웹 사이트 수준의 특별 가격을 수정했습니다.

![수정](../assets/fix.svg) 처리되는 모든 피드에 대해 뮤텍스를 추가했습니다.

### 103.2.2 릴리스

_2024년 3월 14일_

![수정](../assets/fix.svg) 큰 카탈로그에 대한 피드 일괄 처리 전략을 개선했습니다. 이제 배치 테이블이 메모리 사용을 줄이기 위해 제한된 수의 ID로 채워집니다.

![수정](../assets/fix.svg)으로 인해 MSI 모듈에 대한 CommerceInventoryDataExporter의 엄격한 종속성이 제거되었습니다.

![수정](../assets/fix.svg) 더 많은 정보를 수집하고 여러 내보내기 단계로 구성할 수 있도록 `commerce-data-exporter` 로그를 개선했습니다.

### 103.2.1 릴리스

_2024년 3월 5일_

- 업데이트된 버전이 릴리스되었습니다.

### 103.2.0 릴리스

_2024년 2월 21일_

- 제품 및 가격에 대한 다중 스레드 데이터 동기화를 추가했습니다.



