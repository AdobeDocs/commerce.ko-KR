---
title: 구매자 MCP 서버 개요
description: Shopper MCP Server를 통해 AI 도우미가 [!DNL Adobe Commerce] 카탈로그를 검색하고 장바구니를 관리하며 쇼핑객을 체크아웃하는 방법과 각 배포가 지원하는 도구를 알아봅니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# 구매자 MCP 서버 개요

[!DNL Adobe Commerce] Shopper MCP Server를 사용하면 호환되는 AI 도우미가 카탈로그 검색, 장바구니 관리 및 체크아웃을 위해 MCP(Model Context Protocol) 도구를 사용할 수 있습니다. 기존 Commerce 기능을 [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md)을(를) 포함한 호환되는 에이전트나 클라이언트에 노출하므로 클라이언트가 기본 REST 또는 GraphQL API를 직접 호출할 필요가 없습니다.

구매자 MCP 서버는 클라우드 인프라 또는 온-프레미스, [!DNL Adobe Commerce as a Cloud Service] 및 [!DNL Adobe Commerce Optimizer]에서 [!DNL Adobe Commerce]을(를) 지원합니다.

## 작동 방식 {#how-it-works}

MCP 클라이언트는 HTTP를 통해 대상 환경에 대해 구성된 구매자 MCP 서버 엔드포인트로 JSON-RPC 2.0 요청을 보냅니다. 요청 헤더는 테넌트 및 환경을 식별하고 데이터 범위(클라우드 또는 온프레미스의 [!DNL Adobe Commerce]에 대한 웹 사이트, 스토어 및 스토어 보기 또는 [!DNL Adobe Commerce as a Cloud Service with CCDM] 및 [!DNL Adobe Commerce Optimizer]에 대한 카탈로그 보기)를 지정합니다. 구매자 MCP 서버는 이 컨텍스트를 사용하여 요청을 처리하고 다음을 수행합니다.

- 카탈로그, 검색 및 권장 사항 서비스와 같은 Commerce 서비스의 제품 검색 요청에 응답합니다.
- 장바구니 및 체크아웃 요청을 Commerce 백엔드로 라우팅합니다.
- 등록한 [!DNL Adobe App Builder] 서버에 [사용자 지정 도구](custom-tools/create-server.md)에 대한 요청을 전달합니다.

## 사용 사례 {#use-cases}

호환 에이전트는 사용 가능한 도구를 사용하여 다음과 같은 Storefront 시나리오를 지원할 수 있습니다.

- **제품 찾기** 쇼핑객의 요청을 해석하고, 카탈로그를 검색하며, 필터 또는 카테고리 컨텍스트로 결과를 구체화합니다.
- **제품 평가** 제품 세부 사항 및 구성 가능한 변형을 검색하고, 제품 간의 차이점을 요약하고, 권장 사항이 구성된 경우 관련 제품을 제안합니다.
- **장바구니를 관리합니다.** 제품을 장바구니에 추가하고, 콘텐츠와 합계를 표시하고, 수량을 변경하고, 항목을 제거합니다.
- **게스트로 체크 아웃**([조기 액세스](early-access.md)). 게스트 체크아웃 세부 정보를 수집하고, 배송 및 결제 옵션을 제공하며, 쇼핑객이 확인한 후 주문합니다. [게스트 체크아웃을 위한 통화 순서](tools-reference.md#guest-checkout)를 참조하세요. [!DNL Google Pay]을(를) 수락하려면 [설정 [!DNL Google Pay]](payments-integration.md)을 참조하세요.
- **로그인한 쇼핑객으로 체크 아웃**([조기 액세스](early-access.md)). 쇼핑객이 에이전트에서 로그인한 후 장바구니, 주소 및 계정을 사용하여 체크아웃하고 주문을 조회합니다. [쇼핑객 인증 설정](authentication.md)을 참조하세요.

각 시나리오의 도구 및 종속성에 대해서는 [도구 참조](tools-reference.md)를 참조하십시오.

다음 비디오는 Shopper MCP Server를 사용하여 한 번의 대화에서 제품 검색, 장바구니 관리 및 체크아웃을 함께 수행하는 데모 쇼핑 도우미를 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/3492319?captions=kor)

## 배포별 가용성 {#availability}

| 도구 그룹 | 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [제품 검색](tools-reference.md#product-discovery) | 일반적으로 사용 가능하 | 일반적으로 사용 가능하 | 일반적으로 사용 가능하 |
| [장바구니 관리](tools-reference.md#cart-management) | 일반적으로 사용 가능하 | 일반적으로 사용 가능하 | 사용할 수 없습니다([!DNL Adobe Commerce Optimizer]에 Commerce 트랜잭션 백 엔드가 없습니다). 타사 상거래 시스템의 API를 기반으로 구축된 [사용자 지정 도구](custom-tools/create-server.md)(예정)을 사용합니다. |
| [체크아웃](tools-reference.md#checkout) | [조기 액세스](early-access.md) | [조기 액세스](early-access.md) | 사용할 수 없습니다([!DNL Adobe Commerce Optimizer]에 Commerce 트랜잭션 백 엔드가 없습니다). 타사 상거래 시스템의 API를 기반으로 구축된 [사용자 지정 도구](custom-tools/create-server.md)(예정)을 사용합니다. |
| [사용자 지정 도구](custom-tools/create-server.md) | [조기 액세스](early-access.md) | [조기 액세스](early-access.md) | 계획됨 |

도구 사용 가능 여부는 기능 지원 및 테넌트 구성에 따라 다릅니다. 연결에 대한 실시간 `tools/list` 응답이 신뢰할 수 있습니다. 조기 액세스 기능 및 초대를 요청하는 방법은 [조기 액세스](early-access.md)를 참조하십시오.

## 지역 가용성 {#regions}

| 배포 | 지원되는 영역 | 기타 지역 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 북미(NA), 유럽 연합(EU), 호주(AU), 영국(UK), 싱가포르(SG), 인도(IN) 및 일본(JP) | 곧 출시 예정 |
| [!DNL Adobe Commerce Optimizer] | 북미(NA), 유럽 연합(EU), 호주(AU), 영국(UK), 싱가포르(SG), 인도(IN) 및 일본(JP) | 곧 출시 예정 |
| 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | 북미 (NA) | 모든 지역은 북아메리카로 향합니다 |

체크아웃 및 결제 도구는 북미(NA), 유럽 연합(EU), 영국(UK), 싱가포르(SG) 및 호주(AU)에서만 조기 액세스가 가능합니다. 인도(IN) 및 일본(JP)에서는 아직 사용할 수 없으며 조기 액세스에도 사용할 수 없습니다. [조기 액세스](early-access.md#regions)를 참조하세요.

## 시작하기 {#get-started}

배포 경로를 따릅니다. 각 단계에 대한 자세한 내용은 [필수 구성 요소](prerequisites.md)를 참조하십시오.

| 배포 | 경로 |
| --- | --- |
| 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | &#x200B;1. [필수 구성 요소](prerequisites.md).<br>2를 완료합니다. 선택 사항, 인증된 체크 아웃의 경우: [구매자 MCP 인증 지원 모듈을 설치](authentication/install-module.md)한 다음 [구매자 인증을 설정](authentication.md).<br>3. [구매자 MCP 서버에 연결](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. [필수 구성 요소](prerequisites.md).<br>2를 완료합니다. 옵션, 인증된 체크 아웃의 경우: [쇼핑객 인증을 설정](authentication.md).<br>3. [구매자 MCP 서버에 연결](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. [필수 구성 요소](prerequisites.md).<br>2를 완료합니다. [구매자 MCP 서버에 연결](connect.md).<br>3. 선택 사항, 체크아웃의 경우: 서드파티 상거래 시스템의 체크아웃 API를 호출하는 [사용자 지정 도구](custom-tools/create-server.md)를 빌드한 다음 [사용자 지정 도구에 대한 쇼핑객 인증을 설정](authentication/aco-merchant.md) 및 [AI 에이전트를 설정](authentication/aco-agent.md)합니다. [!DNL Adobe Commerce Optimizer]에 대한 사용자 지정 도구가 예정되어 있습니다. |

클라우드 인프라 또는 온-프레미스 및 [!DNL Adobe Commerce as a Cloud Service]의 [!DNL Adobe Commerce]에서 비즈니스별 기능을 위해 [사용자 지정 도구를 만들기](custom-tools/create-server.md)할 수도 있습니다.

## 관련 설명서 {#related}

- [Commerce과  [!DNL Adobe Brand Concierge] 통합](/help/comm-bc-integration/overview.md)
- [Commerce 서비스 설정](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [상점 전선](/help/information-center/storefronts/overview.md)
