---
title: 카탈로그 데이터 준비
description: '[!DNL Adobe Brand Visibility]에서 고품질 데이터 강화를 생성할 수 있도록 타사 제품 데이터를 [!DNL Adobe Commerce Optimizer] 카탈로그에 매핑하는 방법을 계획합니다.'
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# 카탈로그 데이터 준비

[!DNL Adobe Brand Visibility]은(는) 보내는 데이터만 사용할 수 있습니다. [!DNL Adobe Commerce Optimizer]의 전체 카탈로그는 더 나은 데이터 보강 기능을 제공하며 AI 에이전트가 제품을 구매자 요청에 일치시키는 데 도움이 됩니다. 필수 필드뿐만 아니라 보유한 만큼의 제품 데이터를 보냅니다.

## 세 가지 종류의 제품 정보 매핑 {#map-information}

AI 에이전트는 세 가지 종류의 제품 정보를 찾습니다. 다음을 포함하도록 매핑 계획:

| 종류 | 대상 | 예 | [!DNL Adobe Commerce Optimizer]개 필드 |
| --- | --- | --- | --- |
| 코어 | 기본 팩트 | 이름, 가격, 가용성, 설명, 브랜드, 범주 | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| 의미와 의도 | 제품 종류 및 대상 | 대상, 재질, 색상, 맞춤, 관리, 호환성, 사용 사례 | `attributes`(특성당 하나), `description` |
| 관계 | 제품 관계 설정 방법 | 변종, 이와 유사한 물품, 부속품, 다발 | `configurations`, `links`, `bundles` |

[!DNL Adobe Commerce Optimizer] 샌드박스에서 하나의 로케일과 제한된 제품 집합으로 시작한 다음 확장합니다.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## [!DNL Adobe Commerce Optimizer]에서 카탈로그 데이터를 구성하는 방법 {#how-aco-organizes-data}

- 모든 제품 및 가격 데이터는 하나의 기본 카탈로그에 저장됩니다.
- 각 제품은 카탈로그 소스당 한 번씩 전송되며, `source.locale`(예: `en-US`)로 식별됩니다. 여러 언어로 판매하는 경우 로케일당 각 제품의 한 버전을 보내십시오.
- 제품을 보내기 전에 코드, 레이블, 데이터 유형, 검색 및 나열 동작 등 각 로케일에 대한 특성을 정의합니다.
- 카테고리, 가격 장부, 가격은 제품과 별도로 발송됩니다.
- [!DNL Adobe Commerce Optimizer] 사용자 인터페이스에서 만든 카탈로그 보기 및 정책은 카탈로그를 읽을 때 반환되는 카탈로그 소스, 레이어 및 데이터 하위 집합을 제어합니다.
- 수집은 비동기적입니다. API가 사용자의 요청(`{"status": "ACCEPTED", "acceptedCount": n}`)을 수락하고 백그라운드에서 처리합니다. [!UICONTROL Data Sync] 페이지를 사용하여 데이터가 도착했는지 확인하십시오.

>[!IMPORTANT]
>
>특성 메타데이터, 카테고리, 제품, 가격 장부 및 가격 순으로 엔티티를 보냅니다. 제품 참조 속성 및 범주. 가격은 가격표를 참조합니다.

자세한 내용은 [[!DNL Adobe Commerce Optimizer] 데이터 수집 API 설명서](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api)를 참조하세요.

## 다음 단계 {#next-step}

[1단계: 카탈로그 수집](ingest-catalog.md)
