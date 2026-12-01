---
title: '[!DNL Adobe Brand Visibility] 통합을 위한 필수 구성 요소'
description: 상거래 카탈로그를 [!DNL Adobe Brand Visibility]에 연결하기 위한 액세스, 환경 및 상점 요구 사항을 검토하십시오.
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility] 통합을 위한 필수 구성 요소

카탈로그를 연결하기 전에 이러한 요구 사항을 확인하십시오. 상거래 카탈로그 통합에 액세스하려면 기술 계정 관리자에게 문의하십시오.

## 모든 카탈로그 소스 {#all-sources}

- **프로비저닝:** 조직이 [!DNL Adobe Brand Visibility]에 대해 프로비저닝되었으며 브랜드 연결을 관리할 권한이 있습니다.
- **범위:** 상점 URL, 로케일 또는 경로 접두사를 포함하여 연결할 브랜드 및 상점 보기를 알고 있습니다.
- **환경:** 샌드박스를 구성하는지 프로덕션 환경을 구성하는지 여부를 알 수 있습니다. 샌드박스 프로젝트를 프로덕션 Commerce 데이터에 연결하지 마십시오(고의가 있는 경우).
- [!DNL Adobe Experience Cloud] 및 Commerce의 **역할:** 사용자 역할은 배포를 승인하는 사용자에게 두 시스템에서 필요한 권한을 제공합니다.
- **크롤링 가능성:** LLM 기반 agentic 보트와 agentic 보트는 분석할 상점 URL을 크롤링 할 수 있습니다. 로봇 규칙, 인증, 지리 차단 및 과도한 개인화를 통해 적용 범위를 줄일 수 있습니다. [제한 및 경계](boundaries-limits.md#crawling)를 참조하십시오.

## Source 관련 요구 사항 {#source-specific}

| 카탈로그 소스 | 추가 요구 사항 |
| --- | --- |
| 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce] 또는 [!DNL Adobe Commerce as a Cloud Service] | 필수 Commerce 서비스 및 카탈로그 연결이 활성화되었으며 정상입니다. Commerce 관리자는 환경 ID, 웹 사이트, 스토어 및 스토어 보기 코드와 API 키를 제공할 수 있습니다. |
| [!DNL Adobe Commerce Optimizer] | 카탈로그를 [!DNL Adobe Commerce Optimizer]에서 사용할 수 있고 동기화되었습니다. 기술 계정 관리자가 테넌트 연결을 완료할 수 있습니다. |
| 서드파티 상거래 플랫폼 | [!DNL Adobe Commerce Optimizer] 테넌트, [!DNL Adobe Developer Console] 프로젝트 및 필수 API 서비스입니다. [타사 필수 구성 요소](connect-to-abv/third-party/overview.md#prerequisites)를 참조하십시오. |

## 다음 단계 {#next-step}

[연결 경로를 선택하십시오](connect-to-abv/overview.md).
