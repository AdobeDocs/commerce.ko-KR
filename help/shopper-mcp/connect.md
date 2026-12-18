---
title: 구매자 MCP 서버에 연결
description: 사용자 환경을 식별하고 필요한 헤더를 설정하고 세션을 초기화하고 도구를 확인하여 MCP 클라이언트를 구매자 MCP 서버에 연결합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# 구매자 MCP 서버에 연결

MCP 클라이언트를 환경에 지정된 구매자 MCP 서버 엔드포인트에 연결하고 필요한 헤더를 보내고 예상 도구 및 카탈로그 데이터가 반환되는지 확인합니다.

## 시작하기 전에 {#before-you-begin}

- 배포가 [필수 구성 요소](prerequisites.md)를 충족하는지 확인하십시오.
- 장바구니, 주문 및 계정 도구의 경우 [쇼핑객 인증을 설정](authentication.md)하십시오. [!DNL Adobe Commerce Optimizer]에서 [사용자 지정 도구에 대한 쇼핑객 인증을 설정](authentication/aco-merchant.md)합니다.
- HTTP POST 및 JSON-RPC 2.0을 지원하는 MCP 클라이언트를 사용합니다.
- 비프로덕션 환경에서 시작합니다.

## 1단계: 환경 식별 {#identify-environment}

연결할 Commerce 인스턴스 및 환경의 식별자를 찾습니다. 데이터 공간과 테넌트는 격리되므로 여러 환경에서 식별자를 재사용하지 마십시오.

| 배포 | 식별자 | 찾을 수 있는 위치 |
| --- | --- | --- |
| 클라우드 인프라 또는 온프레미스의 [!DNL Adobe Commerce] | 환경 ID 또는 SaaS 데이터 공간 ID(UUID) | Commerce 관리에서 **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**(으)로 이동한 다음 프로덕션 또는 비프로덕션 데이터 공간을 선택합니다. |
| [!DNL Adobe Commerce as a Cloud Service] | 테넌트 ID 또는 인스턴스 ID(짧고 UUID가 아닌 값) 및 셀 ID | [!DNL Commerce Cloud Manager] 또는 상점 GraphQL 끝점 또는 `config.json`의 테넌트 세그먼트에서. 셀 ID가 지역입니다. 예를 들어, 북미에서는 `na1`이고 유럽은 `eu1`입니다. |
| [!DNL Adobe Commerce Optimizer] | 할당된 테넌트 또는 인스턴스 식별자 및 보기 식별자(`X-View-Id`) | [!DNL Adobe Commerce] 담당자에게 두 값을 모두 확인합니다. |

## 2단계: 엔드포인트 가져오기 {#get-endpoint}

테넌트 및 환경에 할당된 끝점을 사용합니다. 다음 패턴은 참조용입니다. 할당된 끝점은 신뢰할 수 있습니다.

| 배포 | 끝점 패턴 |
| --- | --- |
| 클라우드 인프라 또는 온-프레미스(프로덕션)의 [!DNL Adobe Commerce] | `https://commerce-storefront.adobe.io/mcp` |
| 클라우드 인프라 또는 온-프레미스(샌드박스)의 [!DNL Adobe Commerce] | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service]&#x200B;(`<cell-id>`은(는) 내 지역(예: `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer]&#x200B;(프로덕션) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer]&#x200B;(샌드박스) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### 지역 및 환경별 엔드포인트 {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] 및 [!DNL Adobe Commerce Optimizer]은(는) 구매자 인증을 위해 다음 MCP 레지스트리 및 MCP 인증 서버 끝점을 사용합니다. 구매자 MCP 서버 엔드포인트의 경우, 이 단계의 표를 참조하십시오.

| 서비스 | 프로덕션 | 샌드박스 |
| --- | --- | --- |
| MCP 레지스트리 GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`. 여기서 `<region>`은(는) 해당 지역의 두 문자 코드입니다. [지역별 MCP 레지스트리 끝점](#registry-endpoints)을 참조하세요. | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP 인증 서버 콜백 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

샌드박스 환경은 북미(NA)에서만 사용할 수 있으므로 모든 지역은 북미 샌드박스 엔드포인트를 사용합니다.

#### 지역별 MCP 레지스트리 끝점 {#registry-endpoints}

테넌트 지역에 대한 프로덕션 끝점 사용:

| 지역 | 프로덕션 MCP 레지스트리 GraphQL API |
| --- | --- |
| 북미 (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 유럽 연합 (EU) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 영국 (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 싱가포르 (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 오스트레일리아(AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 인도 (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 일본 (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## 3단계: 헤더 값 수집 {#headers}

**[!UICONTROL Stores]** > **[!UICONTROL All Stores]** 아래의 Commerce 관리에서 웹 사이트, 스토어 및 스토어 보기 코드를 찾습니다. 각 값을 구성된 그대로 복사합니다.

[!DNL Adobe Brand Concierge]과(와) 함께 Shopper MCP 서버를 사용하는 경우 웹 사이트, 스토어 및 스토어 보기 코드가 자동으로 검색됩니다.

| 머리글 | 설명 | 적용 대상 |
| --- | --- | --- |
| `X-Environment-Id` | [1단계](#identify-environment)의 식별자입니다. | 모든 배포에 필요 |
| `X-Website-Code` | 타깃팅할 웹 사이트입니다. 일반적인 기본값은 `base`입니다. | 모든 배포에 필요 |
| `X-Store-Code` | 타겟에 그룹을 저장합니다. | 모든 배포에 필요 |
| `X-Store-View-Code` | 반환된 로케일 및 관련 스토어 뷰 데이터를 결정하는 스토어 뷰. | 모든 배포에 필요 |
| `X-View-Id` | 테넌트 라우팅에 사용된 식별자를 봅니다. | [!DNL Adobe Commerce Optimizer]만 |
| `X-Api-Key` | 프로덕션 또는 샌드박스 환경에 대한 공개 Commerce 서비스 커넥터 API 키. | 클라우드 인프라 또는 온-프레미스에서만 [!DNL Adobe Commerce] |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL(일반적으로 스토어 기본 URL과 `/graphql` 포함). 장바구니 및 체크아웃 요청을 Commerce 백엔드로 라우팅합니다. | 클라우드 인프라 또는 온-프레미스에서만 [!DNL Adobe Commerce] |
| `X-Customer-Group` | 고객 그룹 ID. 생략하면 기본값은 `0`입니다. | 선택 사항 |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | 에이전트 자격 증명, 구매자 세션 및 레지스트리 조회. `X-Mcp-Registry: true`은(는) 판매자의 사용자 지정 도구를 로드하는 데 필요합니다. [쇼핑객 인증을 위한 AI 에이전트 설정](authentication/aco-agent.md#headers)을 참조하십시오. | [!DNL Adobe Commerce Optimizer] 구매자 인증만 |

>[!WARNING]
>
>`X-Api-Key`은(는) 공개 키이며 Commerce 서비스 커넥터 키 쌍의 개인 절반이 아닙니다. MCP 요청 헤더에 개인 키 또는 기타 암호를 입력하지 마십시오.

## 4단계: 연결 초기화 {#initialize}

필요한 헤더가 있는 `initialize` 요청을 보냅니다. 자리 표시자를 환경에 대한 값으로 바꾸고 배포에 필요한 경우 `X-Api-Key`, `X-Magento-Admin-Endpoint` 또는 `X-View-Id`을(를) 추가합니다.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

반환된 `Mcp-Session-Id`을(를) 저장하고 MCP 클라이언트의 요구 사항에 따라 이후 요청에 포함하십시오.

## 5단계: 연결 확인 {#verify}

1. `tools/list`을(를) 호출하고 필요한 도구가 표시되는지 확인하십시오.

   도구 세트는 배포, 기능 지원 및 테넌트 구성에 따라 다릅니다. [배포별 가용성](overview.md#availability)을 참조하세요.

1. 기본 `product_search` 요청을 보냅니다.
1. 응답에 [!DNL Adobe Commerce Optimizer]에 대한 예상 스토어 보기 또는 카탈로그 보기의 제품이 포함되어 있는지 확인합니다.

다음 내용도 확인하십시오.

- 환경 또는 테넌트 ID와 웹 사이트, 스토어 및 스토어 보기 코드가 의도한 스토어와 일치합니다.
- 카탈로그 동기화가 완료되었습니다.
- [!DNL Product Recommendations]이(가) 활성화되면 `product_recommendations`이(가) 결과를 반환합니다.
- 장바구니 및 체크아웃 도구는 비프로덕션 환경에서만 테스트됩니다.

검사에 실패하면 [문제 해결](troubleshooting.md)을 참조하세요.

## 선택 사항: 사용자 정의 도메인을 통해 라우팅 {#custom-domain}

CDN 역방향 프록시를 사용하여 사용자가 제어하는 도메인(예: `https://yourdomain.com/mcp`)에 MCP 끝점을 표시할 수 있습니다. Adobe에서 할당한 끝점으로 `/mcp` 경로를 라우팅하고 필요한 헤더를 전달하거나 설정하도록 프록시를 구성합니다.

CDN 공급자 및 [!DNL Adobe Commerce] 담당자와 설정을 조정한 다음 끝점, 헤더 및 TLS 구성을 확인합니다.

## 다음 단계 {#next-steps}

- [도구 참조](tools-reference.md)를 검토하십시오.
- 비즈니스별 기능을 위해 [사용자 지정 도구를 만듭니다](custom-tools/create-server.md).
