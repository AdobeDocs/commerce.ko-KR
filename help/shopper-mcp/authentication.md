---
title: 쇼핑객 인증 설정
description: 쇼핑객이 AI 에이전트에서 [!DNL Adobe Commerce] 계정에 로그인할 수 있도록 허용하여 쇼핑객 MCP 서버가 고객을 대신하여 장바구니, 주문 및 프로필을 관리할 수 있도록 합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# 쇼핑객 인증 설정

쇼핑객 인증을 통해 쇼핑객이 AI 에이전트에서 [!DNL Adobe Commerce] 계정에 로그인할 수 있으므로 에이전트는 쇼핑객 MCP 서버에 로그인한 쇼핑객으로 요청을 보낼 수 있습니다.

[!DNL Adobe Commerce]은(는) OAuth 2.0 인증 서버 역할을 합니다. 쇼핑객은 항상 가게 앞에 로그인을 하므로 상담원은 쇼핑객의 비밀번호를 절대 보지 않습니다.

1. 에이전트가 구매자를 상점 첫 로그인 페이지로 보냅니다.
1. 쇼핑객이 로그인하거나 계정을 만듭니다.
1. [!DNL Adobe Commerce]이(가) 일회성 인증 코드를 에이전트에 반환합니다.
1. 에이전트는 액세스 토큰과 새로 고침 토큰에 대한 코드를 교환합니다.
1. 구매자 MCP 서버가 액세스 토큰을 사용하여 [!DNL Adobe Commerce] GraphQL API를 호출합니다. 토큰은 해당 범위에서 다루는 GraphQL 작업만 호출할 수 있습니다.

이 흐름에서는 PKCE(Proof Key for Code Exchange)와 함께 OAuth 2.0 인증 코드 부여를 사용합니다. 제품 검색에 구매자 인증이 필요하지 않습니다.

>[!NOTE]
>
>[!DNL Adobe Commerce Optimizer]에서 쇼핑객은 자신의 OAuth 2.0 인증 서버에 로그인하고 사용자 지정 도구만 쇼핑객의 토큰을 받습니다. [Adobe Commerce Optimizer에 대한 쇼핑객 인증 설정](authentication/aco-merchant.md) 및 에이전트 빌더의 경우 [쇼핑객 인증을 위한 AI 에이전트 설정](authentication/aco-agent.md)을 참조하십시오.

## 시작하기 전에 {#before-you-begin}

- 배포가 [필수 구성 요소](prerequisites.md)를 충족하는지 확인하십시오.
- 상점 및 [!DNL Adobe Commerce] 인스턴스가 HTTPS를 통해 제공되는지 확인하십시오.
- [!BADGE Paa만 해당]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."} [구매자 MCP 인증 지원 모듈 설치](authentication/install-module.md).
- 관리자 역할이 구매자 MCP 페이지에 액세스할 수 있는지 확인합니다. **[!UICONTROL Administrators]**&#x200B;과(와) 같은 모든 리소스에 대한 액세스 권한이 있는 역할에 이미 액세스 권한이 있습니다. 사용자 정의 역할은 새 리소스를 자동으로 수신하지 않습니다. [관리자 권한](#admin-permissions)을 참조하세요.

## 관리자 권한 {#admin-permissions}

구매자 MCP가 역할 리소스 트리의 최상위 수준에서 **[!UICONTROL Agentic Commerce]** 리소스를 추가합니다. 사용자 지정 역할에 부여하려면 **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**(으)로 이동하여 역할을 열고&#x200B;**[!UICONTROL Role Resources]**&#x200B;탭에서 리소스를 선택합니다. [사용자 역할](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/user-accounts/permissions-user-roles)을 참조하세요.

>[!NOTE]
>
>[!BADGE SaaS만]{type=Positive url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service 프로젝트에만 적용됩니다(Adobe 관리 SaaS 인프라)."} 각 인스턴스에는 기본 역할이 포함됩니다. **[!UICONTROL Administrators (Default)]** 및 **[!UICONTROL Integrations (Default)]**&#x200B;은(는) **[!UICONTROL Agentic Commerce]**&#x200B;을(를) 포함한 모든 리소스에 액세스할 수 있습니다. **[!UICONTROL Developers (Default)]** 및 **[!UICONTROL Users (Default)]**&#x200B;에 **[!UICONTROL Agentic Commerce]** 리소스가 포함되어 있지 않습니다. 기본 역할의 이름을 바꾸거나 삭제할 수는 없지만 동일한 방법으로 해당 리소스를 편집할 수는 있습니다. **[!UICONTROL Save Role]**&#x200B;을(를) 클릭하기 전에 **[!UICONTROL Role Info]** 탭을 열고 **[!UICONTROL Verify Identity with Adobe IMS]** 옆에 있는 **[!UICONTROL Confirm Identity]**&#x200B;을(를) 클릭합니다. Adobe ID가 확인될 때까지 역할이 저장되지 않습니다.

| 리소스 | 에 대한 액세스 권한 부여 | 리소스 ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL OAuth 2.0 Clients]** 페이지 | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | **[!UICONTROL Shopper MCP]** 페이지와 **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** 및 **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** 리소스는 Commerce 구성 페이지에 Shopper MCP 및 OAuth2 섹션을 표시하지만 페이지 자체에 대한 액세스 권한을 부여하지 않습니다. 구성 페이지(**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**)를 열려면 역할에도 같은 이름의 핵심 리소스가 필요합니다. 역할 리소스 트리에서 둘 다 선택하십시오.

역할 변경 사항은 다음에 사용자가 로그인할 때 적용됩니다. 역할을 변경한 후 해당 역할이 있는 사용자에게 로그아웃했다가 다시 로그인하도록 요청하십시오.

페이지는 관리 UI에 따라 다른 메뉴에 있습니다.

| 관리자 UI | OAuth 2.0 클라이언트 | 구매자 MCP |
| --- | --- | --- |
| 통합 셸 UI [!BADGE SaaS만 해당]{type=Positive tooltip="Adobe Commerce as a Cloud Service 및 Adobe Commerce Optimizer 프로젝트에만 적용됩니다(Adobe 관리 SaaS 인프라)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| 클래식 UI | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## 1단계: OAuth 2.0 클라이언트 등록 {#register-client}

OAuth 2.0 클라이언트는 구매자에 대한 액세스를 요청하는 애플리케이션을 식별합니다.

1. Commerce 관리자에서 **[!UICONTROL OAuth 2.0 Clients]** 페이지를 엽니다. 메뉴 경로는 [관리자 권한](#admin-permissions)을 참조하십시오.

1. **[!UICONTROL New Client]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Name]** 입력. 새 클라이언트가 활성 상태입니다.

1. **[!UICONTROL Redirect URIs]**&#x200B;에서 한 줄에 하나의 URI를 입력하십시오. 각 요청의 리디렉션 URI는 다음 값 중 하나와 정확히 일치해야 합니다.

   각 URI는 절대적이어야 하며 조각(`#`)이 없어야 합니다. 로컬 테스트에는 `localhost`, `127.0.0.1` 또는 `[::1]`의 `https`, `http`을(를) 사용하고 기본 앱에는 `com.example.app:`과(와) 같은 전용 스키마를 사용합니다.

1. **[!UICONTROL Allowed Scopes]**&#x200B;에서 클라이언트가 요청할 수 있는 범위를 선택하십시오. [범위](#scopes)를 참조하세요.

1. **[!UICONTROL Save Client]**&#x200B;을(를) 클릭합니다.

   ![OAuth 2.0 클라이언트 양식](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. 확인 메시지에서 **[!UICONTROL Client ID]** 및 클라이언트 암호를 복사합니다.

>[!WARNING]
>
>클라이언트 암호는 한 번만 표시됩니다. 비밀 관리자에 저장합니다. storefront 코드, MCP 요청 헤더 또는 소스 제어에 배치하지 마십시오.

>[!IMPORTANT]
>
>고객이 headless 상점 전면을 통해 로그인할 때 동의 화면에서 고객을 승인하라는 메시지가 표시되지 않습니다. 고객 등록은 로그인한 모든 쇼핑객에 대해 승인합니다. 신뢰할 수 있는 클라이언트만 등록하고 필요한 범위만 부여합니다.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### 범위 {#scopes}

| 범위 | 에이전트 허용 |
| --- | --- |
| `cart_read` | 쇼핑객 장바구니 읽기 |
| `cart_write` | 장바구니 항목 추가, 업데이트, 제거 및 체크아웃 |
| `customer_orders_read` | 쇼핑객의 주문 사항 읽기 |
| `customer_profile_read` | 쇼핑객 계정 정보 읽기 |
| `customer_profile_write` | 쇼핑객 계정 정보 업데이트 |
| `customer_addresses_read` | 쇼핑객 주소 읽기 |
| `customer_addresses_write` | 구매자 주소 추가, 업데이트 및 삭제 |
| `wishlist_read` | 쇼핑객의 위시리스트 읽기 |

액세스 토큰은 해당 범위에 바인딩된 GraphQL 작업만 호출할 수 있습니다. 다른 모든 작업은 `graphql-authorization` 오류와 함께 거부됩니다. 카탈로그, 스토어 및 CMS 쿼리는 범위가 필요하지 않습니다.

## 2단계: 상점 설정 구성 {#storefront-settings}

구매자 MCP 서버는 각 스토어 보기에 대한 상점 URL 및 정책 URL을 수신합니다. Commerce은 로그인 URL을 사용하여 구매자를 올바른 로그인 페이지로 보냅니다.

1. Commerce 관리에서 **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**(으)로 이동합니다.

1. **[!UICONTROL Scope]** 선택기에서 스토어 보기를 선택합니다.

1. **[!UICONTROL Storefront]** 섹션을 확장하고 값을 검토합니다. 빈 필드에 제안 값이 표시됩니다.

   | 필드 | 설명 |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | 쇼핑객이 장바구니를 계속하는 상점 홈페이지입니다. |
   | **[!UICONTROL Sign-in URL]** | 쇼핑객이 AI 에이전트와 계정을 연결하기 위해 로그인하는 상점 첫 페이지입니다. [3단계](#sign-in-page)를 참조하세요. [!BADGE PaaS 전용]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."} [!DNL Fastly] CDN 모듈이 서비스 ID 및 API 토큰으로 구성되어 있고 [!DNL Fastly] 서비스가 [!DNL Edge Delivery Services]&#x200B;(으)로 라우팅되는 경우 제안된 값은 기본 로그인 페이지(`customer/account/login`) 또는 `customer/login`입니다. |
   | **[!UICONTROL Privacy Policy URL]** | 상점 첫 화면의 개인정보 처리방침 페이지입니다. |
   | **[!UICONTROL Terms of Service URL]** | 상점 첫 화면의 서비스 약관 페이지입니다. |

   모든 값은 절대 `https` URL이어야 합니다.

   ![구매자 MCP 상점 설정](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. **[!UICONTROL Save Config]**&#x200B;을(를) 클릭합니다.

   저장하기 전까지 상점 URL 및 로그인 URL은 제안된 값을 사용합니다. 개인정보 처리방침 및 서비스 약관 URL은 저장한 후에만 게시됩니다.

## 3단계: 로그인 페이지 준비 {#sign-in-page}

로그인 페이지는 에이전트가 쇼핑객을 보내는 페이지입니다. 페이지가 쿼리 문자열에서 OAuth 2.0 요청 매개 변수(`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`)를 받습니다.

상점에 대한 안내서를 따르십시오.

| 상점 첫 화면 | 안내서 |
| --- | --- |
| [!DNL Edge Delivery Services]에서 제공하는 Commerce Storefront | [Commerce Storefront 로그인 페이지 준비](authentication/eds-storefront.md) |
| 기타 헤드리스 상점 | [Headless Storefront 로그인 페이지 준비](authentication/headless-storefront.md) |
| Luma 상점 첫 화면 [!BADGE PaaS 전용]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."} | [Luma Storefront 로그인 페이지 준비](authentication/luma-storefront.md) |

### [!DNL Fastly]에서 OAuth 2.0 경로 라우팅 {#fastly}

[!BADGE PaaS만]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."}

**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**&#x200B;에서 인증 서버의 발급자를 설정할 수 있습니다. 필드를 비워 두면 서버는 저장소 보기의 보안 기본 URL을 사용합니다.

[!DNL Fastly]이(가) 동일한 도메인에서 [!DNL Edge Delivery Services] 상점 및 [!DNL Adobe Commerce]을(를) 모두 제공하는 경우 Fastly를 구성하여 다음 경로에 대한 요청을 [!DNL Adobe Commerce]&#x200B;(으)로 라우팅합니다.

- `/oauth2ac/*`: 인증 끝점
- `/rest/V1/oauth2ac/*`: 토큰, 해지 및 자체 검사 끝점
- `/.well-known/oauth-authorization-server`: 인증 서버 메타데이터
- `/.well-known/oauth2ac/jwks`: 서명 키

[!DNL Adobe Commerce]이(가) Storefront가 아닌 다른 도메인에서 실행되는 경우 **[!UICONTROL Issuer]**&#x200B;을(를) Storefront 도메인으로 설정하고 Storefront CDN에서 [!DNL Adobe Commerce]&#x200B;(으)로 동일한 경로를 라우팅합니다. 메타데이터는 발급자에서 모든 끝점을 빌드합니다.

[!DNL Adobe Commerce]이(가) 보내는 캐시 헤더를 유지합니다. 토큰 응답은 캐시할 수 없으며 메타데이터 및 서명 키는 잠시 동안 캐시할 수 있습니다.

## 4단계: 구매자 MCP 활성화 {#activate}

활성화는 AI 에이전트가 스토어를 찾아 쇼핑객에게 로그인할 수 있도록 쇼핑객 MCP 서버에 스토어를 등록합니다.

1. Commerce 관리자에서 **[!UICONTROL Shopper MCP]** 페이지를 엽니다. 메뉴 경로는 [관리자 권한](#admin-permissions)을 참조하십시오.

1. **[!UICONTROL Activate]**&#x200B;을(를) 클릭합니다.

   **[!UICONTROL Status]**&#x200B;이(가) **[!UICONTROL Active]**(으)로 변경되고 **[!UICONTROL Last published]**&#x200B;은(는) 활성화 날짜 및 시간을 표시합니다. **[!UICONTROL Registry entry]**&#x200B;은(는) 게시된 끝점 및 저장소 보기를 나열합니다.

   ![구매자 MCP 페이지](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

스토어 보기를 추가 또는 변경하거나 상점 설정을 변경한 후 업데이트를 적용하려면 **[!UICONTROL Republish]**&#x200B;을(를) 클릭합니다.

구매자 MCP를 비활성화하려면 **[!UICONTROL Deactivate]**&#x200B;을(를) 클릭합니다.  비활성화해도 레지스트리에서 스토어가 제거되지 않습니다.

Commerce Services Connector 환경은 프로덕션 키는 프로덕션에, 샌드박스 키는 샌드박스에 게시하는 레지스트리를 결정합니다. 레지스트리 끝점에 대해서는 [지역 및 환경별 끝점](connect.md#endpoints)을 참조하십시오.

## 5단계: 설정 확인 {#verify}

1. 인증 서버 메타데이터를 열고 발급자, 끝점 및 범위와 함께 `200`을(를) 반환하는지 확인합니다.

   | 배포 | 메타데이터 URL |
   | --- | --- |
   | 클라우드 인프라 또는 온프레미스 [!BADGE PaaS의 [!DNL Adobe Commerce]]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE SaaS만 해당]{type=Positive url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service 프로젝트에만 적용됩니다(Adobe 관리 SaaS 인프라)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. 구매자 MCP 페이지에 **[!UICONTROL Active]**&#x200B;이(가) 표시되는지 확인합니다.

1. 비프로덕션 환경에서 AI 에이전트를 연결하고 장바구니 표시를 요청한 다음 저장소로 사용자를 보낼 때 로그인합니다. 그런 다음 에이전트가 장바구니를 반환하는지 확인합니다.

메타데이터에는 토큰, 해지 및 자체 검사 끝점, 서명 키(JWKS) 및 지원되는 클라이언트 인증 방법(`client_secret_basic`, `client_secret_post`)이 나열됩니다.

## 다음 단계 {#next-step}

[구매자 MCP 서버에 연결](connect.md)
