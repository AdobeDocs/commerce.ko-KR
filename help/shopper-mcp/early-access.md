---
title: 구매자 MCP 서버 조기 액세스 프로그램
description: 조기 액세스 중인 구매자 MCP 서버 기능, 사용 가능한 위치 및 체크아웃 초대 및 사용자 정의 도구를 요청하는 방법에 대해 알아봅니다.
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 3b5861fd4ff44655e8ecf53de50bbe61aaa146ec
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---

# 조기 액세스 프로그램

제품 검색 및 장바구니 관리는 일반적으로 사용할 수 있으며 등록이 필요하지 않습니다. 이 페이지의 기능은 조기 액세스 모드이므로 조기 액세스 프로그램을 사용하려면 먼저 조기 액세스 프로그램에 참여할 수 있는 초대장이 필요합니다.

## 조기 액세스 기능 {#capabilities}

| 기능 | 포함 사항 | 지원되는 배포 |
| --- | --- | --- |
| [체크아웃 및 결제](tools-reference.md#checkout) | 배송, 청구 및 결제 방법 선택, 주문 배치, 게스트 주문 조회를 포함한 게스트 체크아웃 도구. [!DNL Google Pay]에 대해 [설정 [!DNL Google Pay]](payments-integration.md)을(를) 참조하십시오. | 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce], [!DNL Adobe Commerce as a Cloud Service] |
| [사용자 지정 도구](custom-tools/create-server.md) | [!DNL Adobe App Builder]에 빌드되고 Shopper MCP 서버에 등록된 사용자의 도구입니다. 사용자 지정 도구를 사용하여 비즈니스별 기능을 추가하거나 서드파티 검색 서비스와 같은 다른 공급자의 API를 가져올 수 있습니다. | 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce], [!DNL Adobe Commerce as a Cloud Service]. [!DNL Adobe Commerce Optimizer]에 대한 사용자 지정 도구 지원이 예정되어 있습니다. |

## 지역 가용성 {#regions}

체크아웃 및 결제 도구는 북미(NA), 유럽 연합(EU), 영국(UK), 싱가포르(SG) 및 호주(AU)에서만 조기 액세스가 가능합니다. 인도(IN) 및 일본(JP)에서는 아직 사용할 수 없으며 조기 액세스에도 사용할 수 없습니다.

[지원되는 배포](#capabilities)에 대해 Shopper MCP 서버를 사용할 수 있는 모든 지역에서 조기 액세스할 수 있는 사용자 지정 도구를 사용할 수 있습니다. [지역 가용성](overview.md#regions)을 참조하세요.

## 조기 액세스 요청 {#request}

초대를 요청하려면 다음을 포함하는 전자 메일을 [commerceeap@adobe.com](mailto:commerceeap@adobe.com)에 보내십시오.

- 사용하려는 기능: 체크아웃, 사용자 정의 도구 또는 둘 다
- 배포 유형
- 타겟 환경 및 프로덕션 환경인지 비프로덕션 환경인지 여부
- 의도한 사용 사례

Adobe 팀이 다음 단계 및 자격 요구 사항에 응답합니다. 등록 후 프로덕션에서 사용하기 전에 비프로덕션 환경에서 조기 액세스 기능을 테스트하십시오.
