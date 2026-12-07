---
title: 서드파티 Commerce 통합 작동 방식
description: 서드파티 상거래 카탈로그가 수집에서 다시 동기화까지 [!DNL Adobe Commerce Optimizer]을(를) 통해 [!DNL Adobe Brand Visibility]에 연결하는 방법을 알아봅니다.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# 서드파티 상거래 통합 작동 방식

[!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] 또는 자체 제작 플랫폼과 같은 플랫폼의 가맹점은 다시 작성하지 않고 [!DNL Adobe Brand Visibility]을(를) 사용할 수 있습니다. 상거래 플랫폼, 상점 및 카탈로그 시스템을 유지하고 제품 카탈로그를 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 보냅니다. [!DNL Adobe Brand Visibility]이(가) 해당 카탈로그를 사용하여 검토 및 승인할 [PDP 및 카탈로그 보강](../../enrich-products/overview.md)을(를) 생성합니다.

>[!NOTE]
>
>이 기능은 [!DNL Adobe Commerce Optimizer] 및 Headless [!DNL Adobe Commerce Optimizer] 모두에서 사용할 수 있습니다. 이 안내서에서는 [!DNL Adobe Commerce Optimizer]을(를) 사용하여 두 항목을 모두 참조합니다.

## 데이터 흐름 방식 {#data-flow}

다음 이미지는 서드파티 상거래 카탈로그를 [!DNL Adobe Commerce Optimizer]을(를) 통해 [!DNL Adobe Brand Visibility]&#x200B;(으)로 보내는 방법을 보여 줍니다.

![타사 통합 개요](../../assets/abv-integration-overview.png)

| 방향 | 움직이는 항목 |
| --- | --- |
| [!DNL Adobe Brand Visibility]&#x200B;**에 대한**&#x200B;외부 카탈로그 | 연결된 카탈로그에서 [!DNL Adobe Brand Visibility]이(가) 기회와 제안을 생성하는 데 사용하는 제품 및 URL 데이터를 제공합니다. |
| 카탈로그 및 상점 **[!DNL Adobe Brand Visibility]** | 승인된 카탈로그 보강은 [지원되는 카탈로그 원본](../../overview.md#supported-catalog-sources)에 설명된 대로 작성되었습니다. 승인된 PDP 보강은 Edge에서 최적화를 통해 상점의 AI 에이전트에게 제공됩니다. |

다음 비디오에서는 Salesforce Commerce Cloud 상점 첫 페이지를 사용하여 Adobe Brand Visibility과 Adobe Commerce Optimizer을 통합하는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/3509188?captions=kor)

## 이점 {#benefits}

- **재생 없음.** [!DNL Adobe Commerce Optimizer]은(는) 기존 플랫폼, 상점 및 카탈로그 시스템과 함께 작동합니다.
- **두 최적화에 대해 하나의 피드를 사용합니다.** [!DNL Adobe Commerce Optimizer]에 대한 단일 카탈로그 피드를 통해 PDP 보강 및 카탈로그 보강이 가능합니다.
- **한 번 강화, 모든 곳에서 사용** 카탈로그 강화를 다시 동기화하면 상점, 마켓플레이스, 광고 피드 및 카탈로그를 사용하는 기타 채널에 도달합니다.
- **PDP 보강에 대한 Storefront 변경 내용이 없습니다.** CDN 에지에서 AI 에이전트에게만 제공되므로 상점 코드나 템플릿을 변경하지 않습니다.
- **제어권을 유지합니다.** 모든 제안을 검토 및 승인하고 언제든지 롤백합니다. Adobe은 상거래 플랫폼에 직접 쓰지 않습니다.

## 아키텍처 {#architecture}

![타사 상거래 아키텍처](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **카탈로그를 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 보냅니다.** [!DNL Adobe App Builder]에서 실행되는 통합은 플랫폼에서 제품 데이터를 읽고 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 보냅니다.
1. **[!DNL Adobe Brand Visibility]에서 제안을 검토하십시오.** [!DNL Adobe Brand Visibility]이(가) 카탈로그 및 제품 페이지를 분석하고 PDP 및 카탈로그 데이터 보강 제안을 생성합니다. 이를 검토, 편집 및 승인합니다.
1. **승인된 최적화를 배포합니다.**
   - **PDP 보강(3a):** [!DNL Adobe Brand Visibility]은(는) Edge에서 최적화를 통해 승인된 PDP 최적화를 CDN 에지에 배포합니다. AI 에이전트에게 보강된 페이지가 전송됩니다. 구매자는 원본 페이지를 받습니다.
   - **카탈로그 보강(3b):** [!DNL Adobe Brand Visibility]이(가) [!DNL Adobe Commerce Optimizer]에 승인된 카탈로그 최적화를 레이어로 씁니다. [!DNL Adobe Commerce Optimizer]의 기본 카탈로그가 변경되지 않았습니다.
1. **최적화된 카탈로그를 다시 가져옵니다.** 제품이 최적화되면 [!DNL Adobe Commerce Optimizer]에서 이벤트를 내보냅니다. 두 번째 App Builder 통합은 이벤트를 수신하고, 최적화된 제품을 읽은 다음, 이를 신뢰할 수 있는 카탈로그 소스에 기록합니다.

### 변경 사항 및 위치 {#what-changes}

| | PDP 보강 | 카탈로그 강화 |
| --- | --- | --- |
| 변경 사항 | 구조화된 제품 데이터가 있는 AI 기반 제품 페이지 버전 | 제품 이름 및 설명 |
| 변화가 존재하는 곳 | CDN 에지에서 | [!DNL Adobe Commerce Optimizer]에서 [!DNL Adobe Brand Visibility] 계층으로 이동한 다음 다시 동기화한 후 카탈로그에서 |
| 보는 사람 | AI 에이전트만 | 모든 사용자, 카탈로그를 사용하는 모든 채널에서 |
| 카탈로그 또는 상거래 백엔드에 대한 변경 사항 | 없음 | 동기화 백 통합이 작성하는 것만 |
| 개발자 작업 | 카탈로그 수집 | 카탈로그 수집 및 싱크로백 통합 |
| 롤백 | [!DNL Adobe Brand Visibility]에서 롤백합니다. 에지가 최적화 제공을 중지합니다. | [!DNL Adobe Brand Visibility]에서 롤백합니다. [!DNL Adobe Commerce Optimizer]이(가) 레이어를 제거하고 동기화 백 통합이 원래 값을 복원합니다. |

## 주요 개념 {#key-concepts}

| 용어 | 정의 |
| --- | --- |
| 진실의 카탈로그 소스 | 상거래 플랫폼 또는 제품 정보 관리(PIM) 시스템과 같이 현재 제품 데이터를 관리하는 시스템입니다. |
| 기본 카탈로그 | [!DNL Adobe Commerce Optimizer]에게 보내는 변경되지 않은 제품 데이터입니다. |
| 카탈로그 소스 | [!DNL Adobe Commerce Optimizer]의 로케일별 제품 데이터 집합(예: `en-US`). 카탈로그 소스당 각 제품을 한 번씩 보냅니다. |
| 카탈로그 계층 | 기본 카탈로그의 맨 위에 변경 없이 저장된 재정의 집합입니다. [!DNL Adobe Brand Visibility]이(가) 이름이 [!DNL Adobe Brand Visibility]인 레이어에 카탈로그 데이터 보강 기능을 씁니다. |
| 카탈로그 보기 | 반환된 카탈로그 원본 및 계층을 정의하는 [!DNL Adobe Commerce Optimizer] 카탈로그의 구성된 보기입니다. 카탈로그 보기를 통해 제품을 읽으면 병합된 레이어가 있는 기본 카탈로그가 반환됩니다. |

## Adobe 테크놀로지 {#adobe-technologies}

| 기술 | 이 솔루션에서의 역할 |
| --- | --- |
| [!DNL Adobe Brand Visibility] | AI 가시성 인사이트를 제공합니다. PDP 및 카탈로그 최적화를 생성, 배포 및 롤백합니다. |
| [!DNL Adobe Commerce Optimizer] | SaaS(Software as a Service) 카탈로그 및 머천다이징 서비스. 기본 카탈로그 및 [!DNL Adobe Brand Visibility] 계층을 저장하고 [!UICONTROL Data Sync] 페이지, 카탈로그 보기 및 카탈로그 이벤트를 제공합니다. |
| [!DNL Commerce Cloud Manager] | [!DNL Adobe Commerce Optimizer] 테넌트 ID, 지역 및 환경 유형을 제공합니다. |
| [!DNL Adobe Commerce Optimizer] 데이터 수집 API 및 SDK | 제품, 속성 메타데이터, 카테고리, 가격 장부 및 가격 전송을 위한 REST API 및 TypeScript/JavaScript과 Java SDK입니다. |
| [!DNL Adobe Commerce Optimizer] 머천다이징 GraphQL API | 카탈로그 보기를 통해 최적화된 제품을 읽습니다. |
| [!DNL Adobe Developer Console] | 통합을 위한 프로젝트, 자격 증명, API 서비스 및 이벤트 등록을 만듭니다. |
| [!DNL Adobe App Builder] 및 [!DNL Adobe I/O Runtime] | 예약 및 애플리케이션 상태 저장소를 사용하여 수집 및 동기화 백 통합을 런타임 작업으로 호스팅합니다. |
| [!DNL Adobe I/O Events] | [!DNL Adobe Commerce Optimizer] 카탈로그 이벤트를 동기화 백 런타임 작업에 전달합니다. |

## 사전 요구 사항 {#prerequisites}

[일반 사전 요구 사항](../../prerequisites.md) 외에 다음이 필요합니다.

| 필요한 사항 | 이유 | 어디에서 구입할 수 있습니까 |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] 테넌트(샌드박스로 시작) | 카탈로그 및 최적화된 카탈로그를 저장합니다. | [!DNL Commerce Cloud Manager]. 테넌트 ID, 지역(예: `na1`) 및 환경 유형을 확인합니다. |
| 동일한 Adobe 조직의 [!DNL Adobe Developer Console] 프로젝트가 [!DNL Adobe App Builder] 템플릿에서 만들어졌습니다. | 수집 및 역동기화 응용 프로그램을 호스팅합니다. | [!DNL Adobe Developer Console] |
| API 서비스: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] 및 [!DNL I/O Management API] | 응용 프로그램에서 데이터를 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 보내고 해당 이벤트를 구독하도록 허용합니다. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## 구현 라이프사이클 {#implementation-lifecycle}

![구현 주기](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| 단계 | 설정한 항목 | 소유자 | 완료 시기 |
| --- | --- | --- | --- |
| 시작하기 전에: [카탈로그 데이터 준비](prepare-catalog-data.md) | 플랫폼과 [!DNL Adobe Commerce Optimizer] 간의 필드 매핑 | 개발자 및 머천다이저 | 매핑은 코어, 의도 및 관계 데이터를 다룹니다. |
| [1단계: 카탈로그 수집](ingest-catalog.md) | 수집 애플리케이션 및 카탈로그 보기 | 개발자 | 제품은 [!UICONTROL Data Sync] 페이지에 나타나며 카탈로그 보기를 통해 읽을 수 있습니다. |
| [2단계: 보강된 데이터를 다시 동기화](sync-back.md) | 플랫폼에 보강된 이름과 설명을 작성하는 동기화 백 애플리케이션 | 개발자 | 응용 프로그램이 배포되고 [!DNL Adobe Commerce Optimizer] 카탈로그 이벤트를 구독합니다. |
| [3단계: 연결 [!DNL Adobe Commerce Optimizer]](../optimizer.md) | [!DNL Adobe Brand Visibility]과(와) 테넌트 간의 연결 | [!DNL Adobe Brand Visibility] 관리자 | [!DNL Adobe Brand Visibility]이(가) 연결을 활성으로 표시합니다. |

이 단계를 완료하면 [!DNL Adobe Brand Visibility]이(가) [!DNL Adobe Commerce Optimizer]에서 카탈로그를 읽고 승인된 카탈로그 보강이 실제 카탈로그 소스로 자동으로 다시 흐릅니다.
