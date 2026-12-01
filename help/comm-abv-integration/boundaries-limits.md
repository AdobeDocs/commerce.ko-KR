---
title: 제한 및 경계
description: '[!DNL Adobe Brand Visibility] 통합이 각 카탈로그 소스에 대해 자동화하는 내용, 팀의 책임 소재, 적용 범위를 제한하는 내용에 대해 알아봅니다.'
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# 제한 및 경계

이 페이지를 사용하여 [!DNL Adobe Brand Visibility] 통합이 자동화하는 사항과 팀에서 담당하는 위치를 파악합니다.

## Adobe의 기능 및 변경 사항 {#responsibilities}

| 카탈로그 소스 | Adobe 핸들 | 내 팀이 다음을 처리합니다. |
| --- | --- | --- |
| 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce] 또는 [!DNL Adobe Commerce as a Cloud Service] | 승인된 카탈로그 보강이 제품 필드에 적용됩니다. | 다른 수집 프로세스와의 충돌 해결. [카탈로그 재정의 및 수집](enrich-products/enrich-product-catalog.md#overrides-ingestion)을 참조하세요. |
| [!DNL Adobe Commerce Optimizer] | 승인된 카탈로그 보강물을 레이어로 저장합니다. 기본 카탈로그가 변경되지 않았습니다. | [!DNL Adobe Brand Visibility] 레이어를 포함하는 카탈로그 보기를 구성하는 중입니다. |
| 서드파티 상거래 플랫폼 | 승인된 카탈로그 보강이 [!DNL Adobe Commerce Optimizer]에 저장되고 업데이트 이벤트를 내보냅니다. Adobe은 플랫폼에 직접 쓰지 않습니다. | 카탈로그를 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 수집하고 작성된 항목, 작성된 시간 및 지정된 필드를 결정하는 동기화 백 통합을 빌드합니다. |

모든 소스에 대해 PDP 보강은 CDN 에지의 AI 에이전트에게만 제공되며 카탈로그, 상점 코드 또는 상거래 백엔드는 변경되지 않습니다.

## 크롤링 및 봇 가독성 {#crawling}

Catalog 및 PDP Insights에서는 LLM 관련 봇이 관심 있는 URL에 액세스할 수 있으며, 페이지가 자동화된 분석을 신뢰할 수 있도록 구성되어 있다고 가정합니다. 이러한 요인으로 인해 적용 범위가 줄어들 수 있습니다.

- AI 웹 크롤러를 차단하는 로봇 규칙
- 인증 또는 로그인 월
- 지역 차단
- 헤비 개인화

## 크기 조절 {#scale-limits}

큰 카탈로그와 높은 URL 수는 크롤링의 스트레스, 분석 및 에지 배포를 초래할 수 있습니다.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## 관련 항목 {#related-topics}

- [통합 개요](overview.md)
- [사전 요구 사항](prerequisites.md)
- [데이터 보강 개요](enrich-products/overview.md)
