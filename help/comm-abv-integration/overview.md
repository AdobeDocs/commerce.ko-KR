---
title: '[!DNL Adobe Brand Visibility]과(와) Commerce 카탈로그 통합'
description: Adobe Commerce, Adobe Commerce Optimizer 또는 서드파티 상거래 카탈로그를 [!DNL Adobe Brand Visibility]에 연결하면 AI 도우미가 제품을 찾고, 이해하고, 추천하는 데 어떻게 도움이 되는지에 대해 알아봅니다.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# 상거래 카탈로그를 [!DNL Adobe Brand Visibility]과(와) 통합

[!DNL Adobe Brand Visibility]은(는) 브랜드가 대형 언어 모델(LLM) 및 AI 어시스턴트의 응답에 콘텐츠가 표시되는 방식을 모니터링, 분석 및 최적화할 수 있도록 지원하는 엔터프라이즈 솔루션입니다. 쇼핑객들이 제품을 조사하고 검색하기 위해 AI 도구를 점점 더 많이 사용함에 따라 [!DNL Adobe Brand Visibility]을(를) 통해 브랜드와 카탈로그를 정확히 인용하고 상황에 맞게 표시할 수 있습니다.

상거래 카탈로그를 연결하면 [!DNL Adobe Brand Visibility]이(가) 광범위한 콘텐츠 인사이트에서 **카탈로그 인식** 권장 사항으로 이동할 수 있습니다. 다음을 수행할 수 있습니다.

- LLM에서 제품을 해석하는 방식에 영향을 주는 제목, 설명 및 구조적 특성과 같은 카탈로그 데이터의 불일치 및 **확인**&#x200B;합니다.
- **검토**&#x200B;에서는 유효성 검사 및 전후 비교를 포함하여 지원 컨텍스트와 관련된 개선 사항을 제안했습니다.
- **배포**&#x200B;에서 카탈로그 및 상점 첫 화면의 최적화를 승인했으며 필요할 때 다시 롤백합니다.

카탈로그는 신뢰할 수 있는 소스로 유지됩니다. 모든 제안이 실행되기 전에 검토하고 승인합니다.

>[!NOTE]
>
>이 안내서에서는 통합의 Commerce 측면을 다룹니다. [!DNL Adobe Brand Visibility]에 대한 일반적인 정보는 [[!DNL Adobe Brand Visibility] 설명서](https://experienceleague.adobe.com/ko/docs/brand-visibility/using/home)를 참조하세요.

## 이 가이드의 대상 {#who-this-is-for}

- AI가 생성한 답변에서 제품 데이터가 정확하고 일관되기를 원하며 대규모로 카탈로그 사본을 개선할 수 있는 통제된 방법이 필요한 **디지털 마케터 및 머천다이저**.
- 카탈로그 무결성, 관리 프로세스 및 제품 특성을 제공하는 통합(API, CSV, PIM)을 소유한 **Commerce 관리자**.
- 서드파티 상거래 플랫폼에 필요한 수집 및 다시 동기화 통합을 구축하는 **개발자**.

## 데이터 보강 유형 {#enrichment-types}

통합은 두 가지 유형의 최적화를 제공합니다. 자세한 내용은 [데이터 보강 개요](enrich-products/overview.md)를 참조하세요.

| | 제품 카탈로그 강화 | PDP(제품 세부 사항 페이지) 보강 |
| --- | --- | --- |
| 변경 사항 | 제품 이름 및 설명 | 구조화된 제품 데이터가 있는 AI 기반 제품 페이지 버전 |
| 보는 사람 | 모든 사용자, 카탈로그를 사용하는 모든 채널에서 | AI 에이전트만 쇼핑객은 페이지 변경 사항을 볼 수 없습니다. |
| 게재 방법 | 카탈로그에 작성되었습니다(아래 표 참조). | CDN(Content Delivery Network) 에지의 [Edge에서 최적화](https://experienceleague.adobe.com/ko/docs/brand-visibility/using/resources/optimize-at-edge/overview) |

## 지원되는 카탈로그 소스 {#supported-sources}

승인된 **카탈로그** 보강이 카탈로그에 도달하는 방식은 카탈로그가 관리되는 위치에 따라 다릅니다. PDP 보강은 모든 소스에 대해 동일한 방식으로 작동합니다.

| 카탈로그 소스 | 승인된 카탈로그 보강이 수행되는 위치 | 연결 안내서 |
| --- | --- | --- |
| 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce] 또는 [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce] 카탈로그의 제품 필드에 적용됩니다. 관리자 사용자는 보강된 값을 재정의할 수 있습니다. | [카탈로그 연결 [!DNL Adobe Commerce] 2&rbrace;](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer]&#x200B;(Headless 포함) | [!DNL Adobe Commerce Optimizer]에 [!DNL Adobe Brand Visibility]&#x200B;(이)라는 카탈로그 레이어로 저장되었습니다. 기본 카탈로그가 변경되지 않았습니다. | [카탈로그 연결 [!DNL Adobe Commerce Optimizer] 2&rbrace;](connect-to-abv/optimizer.md) |
| [!DNL Salesforce B2C Commerce] 또는 [!DNL SAP Commerce]과(와) 같은 서드파티 상거래 플랫폼 | [!DNL Adobe Commerce Optimizer]에 레이어로 저장됩니다. 싱크백 통합은 값을 검색하고 플랫폼에 기록합니다. | [타사 통합 작동 방식](connect-to-abv/third-party/overview.md) |

## 데이터 흐름 방식 {#data-flow}

![통합 개요](./assets/abv-integration-overview.png)

| 방향 | 움직이는 항목 |
| --- | --- |
| [!DNL Adobe Brand Visibility]&#x200B;**에 대한**&#x200B;외부 카탈로그 | 연결된 카탈로그에서 [!DNL Adobe Brand Visibility]이(가) 기회와 제안을 생성하는 데 사용하는 제품 및 URL 데이터를 제공합니다. |
| 카탈로그 및 상점 **[!DNL Adobe Brand Visibility]** | 승인된 카탈로그 보강은 [지원되는 카탈로그 원본](#supported-sources)에 설명된 대로 작성되었습니다. 승인된 PDP 보강은 Edge에서 최적화를 통해 상점의 AI 에이전트에게 제공됩니다. |

## 시작하기 {#get-started}

1. [필수 구성 요소](prerequisites.md)를 검토하십시오.
1. [연결 경로를 선택하고](connect-to-abv/overview.md) 카탈로그를 연결하세요.
1. [데이터 보강 기회를 검토하고 배포합니다](enrich-products/overview.md).

## 관련 항목 {#related-topics}

- [제한 및 경계](boundaries-limits.md)
- [릴리스 정보](release-notes.md)
