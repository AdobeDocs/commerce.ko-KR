---
title: '2단계: 보강된 데이터 다시 동기화'
description: '[!DNL Adobe Commerce Optimizer] 카탈로그 이벤트를 수신하고 보강된 제품 이름과 설명을 서드파티 플랫폼에 쓰는 동기화 백 응용 프로그램을 빌드합니다.'
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# 2단계: 보강된 데이터 다시 동기화

[!DNL Adobe Brand Visibility]에서 카탈로그 보강이 승인되면 [!DNL Adobe Brand Visibility]&#x200B;(이)라는 레이어의 [!DNL Adobe Commerce Optimizer]에 기록됩니다. 기본 카탈로그가 변경되지 않았습니다. [!DNL Adobe App Builder]에서 [!DNL Adobe I/O Runtime] 작업인 동기화 백 응용 프로그램을 사용하여 카탈로그 이벤트를 수신하고 보강된 제품을 읽고 변경된 필드를 플랫폼에 씁니다.

![카탈로그 다시 동기화 응용 프로그램 패턴](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## 보강된 데이터의 이동 위치 결정 {#decide-destination}

빌드하기 전에 다음 질문에 답변하십시오.

| 질문 | 중요한 이유 |
| --- | --- |
| 보강된 설명을 수신하는 필드는 무엇입니까? | 많은 플랫폼에 짧고 길며 메타 설명이 있습니다. 상점 첫 화면에서 제품 페이지에 표시할 필드를 선택합니다. |
| 로케일은 어떻게 저장되며, 업데이트는 로케일을 대체하거나 병합합니까? | 모든 쓰기 시 모든 로케일을 다시 보내야 하는지 여부를 결정합니다. |

## Sync-back 응용 프로그램 빌드 {#build-sync-back-app}

1. **카탈로그 이벤트에 가입합니다.** [!DNL Adobe Developer Console] 프로젝트에서 런타임 작업과 동일한 작업 영역에 이벤트 등록을 추가합니다.

   - 이벤트 공급자: `Commerce SaaS Catalog Events`
   - 이벤트: `Product Events ACO/CCDM`(`com.adobe.commerce.storefront.events.product.ccdm`)
   - 게재 방법: 동기화 백 작업을 가리키는 런타임 작업

   이벤트는 알림만 제공합니다. SKU, 카탈로그 소스 및 변경 유형을 식별하지만 제품 콘텐츠를 포함하지 않습니다.

1. **이벤트를 필터링합니다.** 피드는 데이터 보강뿐만 아니라 테넌트의 모든 제품 변경 사항을 다룹니다. `instanceId`이(가) 테넌트 ID와 일치하고 레이어가 [!DNL Adobe Brand Visibility]인 경우에만 이벤트를 처리합니다. 다른 사람은 무시해

1. **보강된 제품을 읽습니다.** 카탈로그 보기를 통해 [!DNL Adobe Commerce Optimizer] 머천다이징 GraphQL API를 쿼리합니다. `AC-View-ID` 헤더는 반환된 로케일과 레이어를 결정하는 보기를 선택합니다.

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **매핑, 비교 및 쓰기**

   - [!DNL Adobe Commerce Optimizer] 로케일 및 필드를 선택한 플랫폼 로케일 및 필드에 매핑합니다.
   - 플랫폼에서 현재 값을 읽습니다. 다른 필드만 작성하십시오. 아무것도 다르지 않다면, 아무것도 하지 마세요.
   - 영향을 받는 로케일만 씁니다. 업데이트 시 플랫폼 API가 현지화된 전체 필드를 대체하는 경우, 변경되지 않은 다른 로케일 값을 모두 다시 보내어 삭제되지 않도록 하십시오.
   - 설명 필드의 HTML과 같이, 플랫폼에서 예상하는 대로 텍스트를 이스케이프하거나 서식을 지정합니다.

## 롤백 처리 {#handle-rollback}

[!DNL Adobe Brand Visibility]에서 데이터 보강 기능을 롤백하면 [!DNL Adobe Commerce Optimizer]에서 레이어를 제거하고 삭제 이벤트를 보냅니다. 업데이트처럼 취급: 카탈로그 보기를 통해 제품을 다시 읽고 원래 기본 값을 반환한 다음 해당 값을 다시 씁니다.

## 다음 단계 {#next-step}

[3단계: 연결 [!DNL Adobe Commerce Optimizer] to [!DNL Adobe Brand Visibility]](../optimizer.md)
