---
title: '[!DNL Adobe Commerce Optimizer Connector] 릴리스 정보'
description: 새로운 기능, 버그 수정, 카탈로그 동기화 및 내보내기에 대한 알려진 문제 등 [!DNL Adobe Commerce Optimizer Connector] 릴리스 정보에 대해 알아봅니다.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Adobe Commerce Optimizer Connector 릴리스 노트

이 릴리스 노트는 [!DNL Adobe Commerce Optimizer Connector]에 대한 모든 릴리스를 설명하며 다음을 포함합니다.

새 기능 ![개](../assets/new.svg)개
![해결된 문제](../assets/fix.svg) 수정 사항 및 개선 사항
![알려진 문제](../assets/bug.svg)알려진 문제

## 2026 릴리스

### 1.2.2 릴리스

_2026년 12월 4일_

![수정](../assets/fix.svg) **API 요청에 대한 URL 유효성 검사를 개선했습니다.** 이 수정 사항은 자격 증명이 의도하지 않은 대상에 노출될 위험을 줄입니다. <!--MDEE-1495-->

### 1.2.1 릴리스

_2026년 10월 19일_

![수정](../assets/fix.svg) **보존된 범주 동기화 동작**-Adobe Commerce Optimizer 커넥터는 URL 경로를 유지하고 보기 코드를 범주 피드 식별자로 저장하여 올바른 동기화를 유지합니다. 범주가 범주 트리 내에서 이동하면 새 경로가 동기화되고 이전 경로가 제거됩니다.<!--MDEE-1473-->

### 1.2.0 릴리스

_2026년 10월 13일_

![수정](../assets/fix.svg) 결제 서비스에 대해 스토어 피드를 사용하도록 설정합니다. <!--MDEE-1459-->
![수정](../assets/fix.svg) 제품 비디오가 [!DNL Adobe Commerce Optimizer]과(와) 동기화되어 구성된 정렬 순서를 유지합니다. <!--DATA-7320-->

### 1.1.1 릴리스

_2026년 9월 30일_

![수정](../assets/fix.svg) 상거래 경험에서 제품 이미지 순서가 유지됩니다. 이제 [!DNL Adobe Commerce Optimizer Connector]이(가) 각 제품 이미지의 정렬 순서를 Adobe Commerce Optimizer에 동기화하므로 제품 이미지가 의도한 순서로 표시됩니다.<!--MDEE-1468-->

### 1.1.0 릴리스

_2026년 9월 2일_

![새로 만들기](../assets/new.svg) **카탈로그 동기화에 범주 특성이 포함됨** - [!DNL Adobe Commerce Optimizer Connector]은(는) 이제 범주 특성과 해당 메타데이터를 [!DNL Adobe Commerce Optimizer]에 동기화하므로 머천다이징에 사용자 지정 범주 특성을 사용할 수 있습니다. <!--MDEE-1373-->

### 1.0.17 릴리스

_2026년 9월 1일_

![수정](../assets/fix.svg) **저장소 보기가 여러 개인 저장소에 대한 빠른 카탈로그 동기화** - 이제 [!DNL Adobe Commerce Optimizer Connector]은(는) 모든 저장소 보기를 추출하고 이후에 관련이 없는 결과를 삭제하는 대신 피드 데이터를 추출하기 전에 저장소 보기별로 제품과 범주를 필터링합니다. 이 업데이트는 많은 스토어 보기가 있는 카탈로그의 동기화 및 재동기화 시간을 크게 줄입니다. <!--MDEE-1441-->

### 1.0.16 릴리스

_2026년 8월 7일_

![수정](../assets/fix.svg) **잘못된 구성에서 카탈로그 동기화가 더 이상 중지되지 않습니다**-[!DNL Adobe Commerce Optimizer Connector] 구성이 없거나 잘못된 경우 카탈로그 동기화가 무기한 실행될 수 있는 문제를 해결했습니다. 이제 동기화를 계속 실행하지 않고 완료하고 경고를 기록합니다. <!--MDEE-1413-->

![수정](../assets/fix.svg) **더 안정적인 [!DNL Adobe Commerce Optimizer] 관리 요청** - [!DNL Adobe Commerce Optimizer Connector]에서 [!DNL Adobe Commerce Optimizer] 관리 요청에 잘못된 URL을 사용할 수 있는 문제를 해결했습니다. 이로 인해 해당 요청이 실패할 수 있습니다. <!--COMOPT-2288-->

![수정](../assets/fix.svg) **보다 안정적인 새로 고침 및 패치 작업**-새로 고침 및 패치 작업이 잘못된 환경을 대상으로 하여 요청이 실패할 수 있는 문제를 해결했습니다. <!--COMOPT-2288-->

### 1.0.15 릴리스

_2026년 7월 10일_

![수정](../assets/fix.svg) 범주 피드에 정렬 지원을 추가했습니다. <!--MDEE-1409-->

### 1.0.14 릴리스

_2026년 6월 11일_

![수정](../assets/fix.svg) **PHP 8.5 호환성** - 이제 [!DNL Adobe Commerce Optimizer Connector]이(가) PHP 8.5를 지원하므로 커넥터 기능이나 카탈로그 동기화를 중단하지 않고 [!DNL Adobe Commerce] 환경을 업그레이드할 수 있습니다. <!--MDEE-1388-->

![수정](../assets/fix.svg) **통화 변경 후 가격 장부가 업데이트됨** - 업데이트된 가격은 통화 변경 후 Adobe Commerce Optimizer에 자동으로 반영됩니다. <!--MDEE-1384-->

![수정](../assets/fix.svg) **탐색에서 사용하지 않거나 숨겨진 상위 범주를 따릅니다** - 사용하지 않거나 숨겨진 범주 계층의 제품이 더 이상 탐색 경험에 예기치 않게 표시되지 않습니다.<!--MDEE-1385-->

![수정](../assets/fix.svg) **스테이징 업데이트 후 일관된 범주 URL** - 스테이징 업데이트가 적용된 후에도 범주 링크 및 탐색이 정확하게 유지됩니다. <!--MDEE-1395-->

### 1.0.13 릴리스

_2026년 5월 6일_

![수정](../assets/fix.svg) **향상된 [!DNL Adobe Commerce Optimizer Connector] 구성 지침** - _[!DNL Adobe Commerce Optimizer Connector]통합 가이드에 연결하도록 Commerce 관리자의 [!DNL Adobe Commerce Optimizer] 구성 페이지를 업데이트했습니다_.
<!--COMOPT-1922-->

![수정](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]메타데이터 개선** - 이제 [!DNL Adobe Commerce Optimizer Connector]에 설치된 버전이 메타데이터 헤더에 포함됩니다. 이 개선 사항을 통해 팀은 문제 해결 또는 지원 참여 중에 사용 중인 커넥터 버전을 빠르게 식별할 수 있습니다.<!--MDEE-1323-->

### 1.0.12 릴리스

_2026년 4월 2일_

![새로 만들기](../assets/new.svg) **`saas:resync` 명령에 범주 피드에 대한 지원이 추가되었습니다**-이제 `saas:resync` CLI 명령을 사용하여 최신 범주 데이터를 쉽게 새로 고치고 볼 수 있습니다.

```shell
bin/magento saas:resync --feed=categories
```

### 1.0.11 릴리스

_2026년 3월 10일_

![문제 해결](../assets/fix.svg) [!DNL Adobe Commerce Optimizer Connector]이(가) [!DNL Adobe Commerce] 인스턴스에 설치된 경우 Commerce 관리 **[!UICONTROL System]** 및 **[!UICONTROL Configuration]** 메뉴에서 [!DNL Commerce Services Connector] 구성 페이지에 대한 액세스를 차단하는 호환성 문제를 해결했습니다.  이제 두 확장이 모두 설치되면 [!DNL Commerce Services Connector] 구성 페이지에 액세스할 수 있습니다. <!--MDEE-1322-->


### 1.0.10 릴리스

_2026년 3월 9일_

![수정](../assets/fix.svg) 커넥터 구성을 완료하기 전에 **[!UICONTROL Data Feed Sync Status]** 페이지에 액세스하면 이제 자동으로 커넥터 구성 페이지로 리디렉션됩니다. 이 안내식 흐름을 사용하면 커넥터 설정이 완료되고 구성 설정 누락으로 인해 상태 항목이 실패하거나 불완전할 수 있는 오류를 방지할 수 있습니다.<!--MDEE-1296-->

### v1.0.9 릴리스

_2026년 3월 1일_

[!DNL Adobe Commerce Optimizer Connector]의 일반 가용성 릴리스입니다.

>[!NOTE]
>
>[!DNL Adobe Commerce Optimizer Connector]에 대한 Beta 프로그램에 참여했으며 이전 버전의 확장이 설치되어 있는 경우 일반 가용성 버전으로 업그레이드하여 최신 업데이트를 받으십시오.
