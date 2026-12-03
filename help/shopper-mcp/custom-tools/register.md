---
title: 사용자 정의 도구 등록
description: 온보드 사용자 지정 도구 스크립트를 사용하여 배포된 사용자 지정 도구 서버를 Shopper MCP 서버에 등록한 다음 등록을 새로 고치거나 제거합니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# 사용자 정의 도구 등록

[사용자 지정 도구 서버를 배포](create-server.md#deploy)한 후 MCP 끝점을 Shopper MCP 서버에 등록합니다. 등록하면 [!DNL Adobe Commerce] 인스턴스에 대한 Commerce Shopper MCP 서버 레지스트리에 끝점이 추가됩니다. 그런 다음 Shopper MCP 서버는 기본 도구와 함께 도구를 나열하고 에이전트가 사용자 지정 도구를 사용할 때 엔드포인트를 호출합니다.

Commerce 인스턴스에서 실행하는 Adobe 제공 `bin/onboard-custom-tools` 스크립트로 끝점을 등록합니다.

## 시작하기 전에 {#before-you-begin}

- 사용자 지정 도구 서버를 배포하고 MCP 끝점 URL을 확인합니다. 끝점은 `<namespace>.adobeioruntime.net` 또는 `runtime.adobe.io`에서 HTTPS를 사용해야 합니다. 스크립트는 다른 호스트를 거부합니다.
- [!DNL Adobe Commerce] 루트 폴더의 `bin` 폴더에 `onboard-custom-tools` 스크립트를 업로드합니다.
- Commerce 서비스 커넥터가 [!DNL Adobe Commerce] JWT 자격 증명(`Magento_JWT` 모드)을 사용하는지 확인하십시오. 스크립트는 이러한 자격 증명으로 요청에 서명합니다. 커넥터가 IMS 기술 계정 자격 증명을 사용하는 경우 레지스트리가 요청을 거부할 수 있다는 경고가 스크립트에 표시됩니다.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## 엔드포인트 등록 {#register}

[!DNL Adobe Commerce] 루트 폴더에서 이러한 명령을 실행합니다. URL을 자체 배포의 끝점으로 바꿉니다. 레지스트리는 사용자가 제공한 정확한 URL을 사용하며 `/mcp`을(를) 추가하지 않습니다.

1. 다음을 보내지 않고 등록 요청을 미리 봅니다.

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. 끝점을 등록합니다.

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   샌드박스 레지스트리에 사용자 지정 도구 서버를 추가하려면 `--env=sandbox`을(를) 사용합니다.

1. 등록 및 검색된 도구를 확인합니다.

   ```bash
   php bin/onboard-custom-tools get
   ```

1. MCP 클라이언트에서 `tools/list`을(를) 호출하고 사용자 지정 도구가 표시되는지 확인합니다.

## 등록 관리 {#manage}

| 작업 | 명령 |
| --- | --- |
| 도구 변경 사항을 배포한 후 도구 정의를 새로 고칩니다. | `php bin/onboard-custom-tools refresh` |
| 현재 등록 및 저장된 도구 표시 | `php bin/onboard-custom-tools get` |
| 등록된 끝점 바꾸기 | 새 `--runtime-url`(으)로 `onboard` 다시 실행 |
| 등록 제거 | `php bin/onboard-custom-tools delete` |

## 명령 참조 {#reference}

### 명령 {#commands}

| 명령 | 설명 |
| --- | --- |
| `onboard` | 런타임 URL을 등록하거나 대체하고 해당 도구를 가져옵니다. `--runtime-url`이(가) 필요합니다. |
| `refresh` | 등록된 런타임에서 업데이트된 도구 정의를 가져옵니다. |
| `get` | 현재 등록 및 저장된 도구를 표시합니다. |
| `delete` | 등록을 제거합니다. |

### 옵션 {#options}

| 옵션 | 설명 |
| --- | --- |
| `--env=production\|sandbox` | 서비스 커넥터 키 및 레지스트리를 선택합니다. 기본값은 `magento_saas/environment`이고 `production`입니다. |
| `--runtime-url=<url>` | `onboard`에서 사용하는 전체 MCP 끝점 URL입니다. 스크립트가 `/mcp`을(를) 추가하지 않습니다. |
| `--created-by=<text>` | 등록과 함께 저장된 선택적 작성자 이름입니다. |
| `--tenant-id=<id>` | 테넌트 ID를 재정의합니다. 기본값은 Services Connector 환경 ID입니다. |
| `--registry-url=<url>` | 레지스트리 GraphQL 끝점을 무시합니다. |
| `--dry-run` | 요청을 전송하지 않고 엔드포인트, 페이로드 및 마스킹된 헤더를 표시합니다. |
| `-h`, `--help` | 사용량을 표시합니다. |

### 레지스트리 끝점 {#registry-endpoints}

| 환경 | GraphQL 엔드포인트 |
| --- | --- |
| 프로덕션 | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| 샌드박스 | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## 관련 항목 {#related}

- [문제 해결](../troubleshooting.md#custom-tools)
