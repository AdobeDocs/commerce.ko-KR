---
title: '1단계: 카탈로그 수집'
description: 타사 상거래 카탈로그를 [!DNL Adobe Commerce Optimizer]에 보내는 수집 응용 프로그램을 빌드하거나 배포한 다음 카탈로그 보기를 만듭니다.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 1단계: 카탈로그 수집

플랫폼에서 제품 데이터를 읽고 [!DNL Adobe Commerce Optimizer]&#x200B;(으)로 전송하는 수집 응용 프로그램을 [!DNL Adobe App Builder]에서 빌드하거나 배포합니다. 그런 다음 [!DNL Adobe Brand Visibility] 및 동기화 응용 프로그램에서 카탈로그를 읽는 데 사용하는 카탈로그 보기를 만드십시오.

시작하기 전에 [카탈로그 데이터를 준비하세요](prepare-catalog-data.md).

![카탈로그 수집 응용 프로그램 패턴](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## 접근 방식 선택 {#choose-approach}

| 내 플랫폼 | 접근 방식 |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | GitHub에서 사용 가능한 [!DNL Adobe Commerce Optimizer] SFCC 시작 키트([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit))와 [!DNL Adobe Commerce Optimizer] SFCC 카트리지([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges))를 사용하십시오. |
| [!DNL SAP Commerce] | 미리 빌드된 커넥터는 2026년 12월 초에 계획됩니다. |
| 다른 플랫폼 | [!DNL Adobe Commerce Optimizer] SDK을 사용하여 App Builder에서 나만의 수집 애플리케이션을 빌드합니다. SFCC Starter Kit를 참조로 사용하십시오. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## 수집 애플리케이션 구축 {#build-ingestion-app}

1. **SDK을 구성합니다.** TypeScript SDK(`@adobe-commerce/aco-ts-sdk`) 또는 Java SDK을 사용합니다. 자격 증명, 테넌트 ID, 지역 및 환경을 사용하여 클라이언트를 구성합니다. SDK은 제품, 제품 메타데이터, 카테고리, 가격 장부 및 가격에 대한 만들기, 업데이트 및 삭제 메서드를 제공합니다.
1. **데이터를 매핑합니다.** 필드, 사용자 지정 특성, 이미지 역할, 변형 및 `variantReferenceId`, 범주 경로 및 로케일을 포함하여 플랫폼 데이터를 [!DNL Adobe Commerce Optimizer] 스키마에 매핑합니다. 업데이트하기 쉽도록 매핑을 코드에서 한 위치에 유지합니다.
1. **개체 순서대로 보내기:** 특성 메타데이터, 카테고리, 제품, 가격 장부 및 가격.
1. **동기화 모드 구현** 대부분의 수집 애플리케이션은 다음 세 가지를 제공합니다.

   | 모드 | 사용 대상 |
   | --- | --- |
   | 전체 동기화 | 전체 카탈로그를 처음 로드하거나 다시 빌드합니다. |
   | 델타 동기화 | 마지막 실행 이후 변경된 사항만 전송합니다. 카탈로그가 변경되는 빈도에 맞게 App Builder 알람 트리거로 예약합니다. Salesforce 참조는 한 시간 15분에 한 시간 간격으로 실행됩니다. |
   | 온디맨드 동기화 | 테스트 및 수정을 위해 특정 SKU 목록을 보냅니다. |

1. **델타 동기화에 대한 변경 내용을 감지합니다.** 마지막으로 수정된 타임스탬프, 변경 내용 추적 작업, 내보내기 파일 또는 웹후크 사용. Salesforce 참조는 변경된 개체를 추적하고 사용자 지정 API를 통해 노출하는 카트리지를 사용합니다.

## 수집 확인 {#verify-ingestion}

1. [!DNL Adobe Commerce Optimizer]에서 **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**(으)로 이동합니다.
1. 보낸 카탈로그 소스(로케일)를 선택합니다.
1. 전체 상품 수량과 최근 받은 상품을 확인해보세요.
1. SKU를 검색하고 JSON 데이터를 열어 필드 및 속성이 예상대로 도착했는지 확인합니다.

## 카탈로그 보기 만들기 {#create-catalog-view}

[!DNL Adobe Commerce Optimizer] 사용자 인터페이스에서 보낸 카탈로그 원본의 카탈로그 보기를 만듭니다. 보기를 통해 제품을 읽으면 보강된 이름과 설명이 반환되도록 [!DNL Adobe Brand Visibility] 계층을 포함하십시오.

카탈로그 보기 ID를 확인합니다. 2단계와 3단계에서 필요합니다.

## 다음 단계 {#next-step}

[2단계: 보강된 데이터 다시 동기화](sync-back.md)
