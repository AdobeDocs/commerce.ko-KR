---
title: 사용자 지정 도구 서버 만들기
description: '[!DNL Adobe App Builder] 템플릿을 사용하여 구매자 MCP 서버 사용자 지정 도구용 IMS 인증 MCP 서버를 생성, 구성, 테스트 및 배포합니다.'
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# 사용자 지정 도구 서버 만들기

사용자 지정 도구는 [기본 도구](../tools-reference.md)를 초과할 때 구매자 MCP 서버에 비즈니스별 기능을 추가합니다. [!DNL Adobe App Builder]의 자체 MCP 서버에서 빌드하여 [!DNL Adobe I/O Runtime]에 배포한 다음 [등록](register.md)하면 Shopper MCP 서버가 사용자의 도구를 해당 도구와 함께 나열합니다.

이 페이지에서는 [!DNL Adobe App Builder] 템플릿에서 서버를 생성하고, 인증을 구성하고, 예제 도구를 사용하여 배포하는 과정을 안내합니다. 나만의 도구를 추가하려면 [사용자 지정 도구 정의](define-tools.md)를 참조하세요.

사용자 지정 도구 지원은 클라우드 인프라 및 온-프레미스와 [!DNL Adobe Commerce as a Cloud Service]에서 [!DNL Adobe Commerce]에 대해 [조기 액세스](../early-access.md)에 있습니다. [!DNL Adobe Commerce Optimizer] 지원이 예정되어 있습니다.

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## 템플릿에서 제공하는 사항 {#template}

[!DNL Adobe App Builder] 템플릿 카탈로그에서 템플릿을 `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`(으)로 사용할 수 있습니다. 다음을 제공합니다.

- MCP용 상태 비저장 Streamable HTTP를 사용하는 런타임 작업 `mcp-tool`이(가) 하나인 [!DNL Adobe App Builder] 응용 프로그램입니다. JSON 응답을 반환하며 세션을 사용하지 않습니다.
- 모든 요청에 대해 [!DNL Adobe Identity Management Services]&#x200B;(IMS) 토큰 유효성 검사.
- Zod 입력 스키마와 핸들러를 사용하여 도구를 선언하는 `defineTool()` 도우미와 두 개의 예제 도구입니다.
- 배포된 끝점에 대한 단위 테스트, Lint 구성 및 종단 간 연기 테스트입니다.

## 사전 요구 사항 {#prerequisites}

- 조직은 구매자 MCP 서버에 연결되어 있으며 사용자 정의 도구에 일찍 액세스할 수 있습니다. 사용자 지정 도구는 기존 연결을 확장합니다. 구매자 MCP 서버에 대한 액세스를 제공하지 않습니다. [조기 액세스](../early-access.md#request)를 참조하세요.
- 카탈로그 데이터는 [!DNL Catalog Service] 또는 [구매자 MCP 카탈로그 지원 모듈](../install-enablement-module.md)을 통해 사용할 수 있습니다.
- [!DNL Node.js] 22 이상이 설치되어 있습니다.
- [!DNL Adobe I/O CLI]&#x200B;(`aio`), [!DNL Adobe App Builder] 액세스 권한이 있는 [!DNL Adobe Developer Console] 프로젝트 및 런타임 작업 영역(스테이지 또는 프로덕션)이 있습니다.
- 선택 사항: cURL, [!DNL MCP Inspector], [!DNL Cursor] 또는 [!DNL Claude Desktop]과(와) 같이 테스트를 위한 MCP 지원 클라이언트.

일반적인 정보는 [[!DNL Adobe App Builder] 개요](https://developer.adobe.com/app-builder/docs/intro_and_overview/) 및 [시작 안내서](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro)를 참조하십시오.

## 프로젝트 만들기 {#create-project}

1. 로그인 및 프로젝트 폴더 만들기:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. 템플릿에서 응용 프로그램을 초기화합니다.

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. 생성기 프롬프트에 응답합니다.

   프로젝트 이름(`--project-name`, 기본 `commerce-merchandising-mcp`)은 1~64개의 소문자, 숫자 또는 하이픈을 포함해야 하며 문자 또는 숫자로 시작해야 합니다.

1. 종속성을 설치하고 로컬 환경 파일을 만든 다음 프로젝트를 런타임 작업 영역에 연결합니다.

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### 독립 실행형 프로젝트 생성 {#standalone}

`aio app init` 없이 프로젝트를 생성하려면 패키지와 [Yeoman](https://yeoman.io/learning/){target="_blank"}을 설치한 다음 생성기를 실행하십시오.

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

`--skip-prompt` 옵션은 메시지를 보내는 대신 사용자가 제공한 값을 사용합니다.

### 기존 프로젝트에 템플릿 추가 {#existing-project}

기존 [!DNL Adobe App Builder] 프로젝트에 템플릿을 추가할 수도 있습니다. 템플릿은 MCP 요청을 처리하고 서버 끝점 역할을 하는 `mcp-tool`런타임 작업을 추가합니다. 필요한 종속성을 프로젝트에 병합하고 기존 작업 및 구성을 유지합니다. 이름이 `mcp-tool`인 작업이 이미 있으면 생성기가 대체하지 않고 중지됩니다. 생성기는 [!DNL Adobe App Builder] 작업 폴더, 구성 경로 및 전체 키-매니페스트 옵션을 지원합니다.


## 생성된 파일 검토 {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

`actions/mcp-tool/` 디렉터리에는 다음이 포함됩니다.

| 파일 | 책임 |
| --- | --- |
| `index.js` | HTTP 라우팅, I/O Runtime에서 Web Request/Response로의 변환 및 미들웨어 체인 |
| `server.js` | 도구를 등록하는 `createMcpServer()` |
| `tools.js` | 도구 정의(`defineTool()`) 및 `registerTools()` |

### 서버가 요청을 처리하는 방법 {#server-behavior}

서버에서 공식 MCP TypeScript SDK(`WebStandardStreamableHTTPServerTransport`이(가) 있는 `McpServer`)를 사용합니다. 상태를 저장하지 않습니다. 각 요청은 새 서버 및 전송을 생성하고, 응답은 항상 JSON이며, 서버는 SSE 스트림 또는 세션을 사용하지 않습니다. 작업이 `raw-http: true`과(와) 함께 배포되므로 요청 본문은 변경되지 않은 전송에 도달합니다.

| 방법 | 비헤이비어 | 인증 |
| --- | --- | --- |
| `POST` | SDK을 통해 MCP JSON-RPC 메시지 또는 배치를 처리합니다. | IMS 토큰 필요 |
| `GET` | `{ "status": "healthy", ... }`과(와) 같은 상태 검사를 반환합니다. `Accept: text/event-stream`이(가) 있는 요청이 `405`을(를) 반환합니다. | 없음 |
| `OPTIONS` | CORS Preflight 요청을 처리하고 `204`을(를) 반환합니다. | 없음 |
| `DELETE` | `200`을(를) 반환합니다 종료할 세션이 없습니다. | IMS 토큰 필요 |

서버는 상태를 저장하지 않으므로 호출 사이에 메모리 내 상태에 의존하지 마십시오.

## 인증 구성 {#authentication}

모든 MCP `POST` 요청에는 IMS 액세스 토큰이 포함된 `Authorization` 헤더가 포함되어야 합니다. `GET` 상태 검사 및 `OPTIONS` Preflight 요청만 공개 상태입니다.

`.env`에서 IMS 환경 설정:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

서버는 최대 5분 동안 토큰 유효성 검사 결과를 캐시합니다. 유효성 검사 결과가 캐시되는 동안에도 해지된 토큰을 수락할 수 있습니다. 서버는 항상 만료된 토큰을 거부합니다.

## 로컬에서 테스트 {#test}

단위 테스트 및 린터를 실행합니다.

```bash
npm test
npm run lint
```

`npm test`은(는) 작업 및 미들웨어 단위 테스트를 실행하고 `actions/`에 대한 범위를 텍스트 요약 및 LCOV 형식으로 `coverage/`에 기록합니다. `npm run lint`에서 ESLint를 실행합니다.

필요한 경우 작업을 로컬로 실행합니다.

```bash
aio app dev
```

`aio app dev`을(를) 사용하면 기본적으로 작업이 `localhost:9080`에서 로컬로 실행됩니다. `aio app run`을(를) 사용하면 UI가 로컬로 실행되는 동안 작업이 [!DNL Adobe I/O Runtime]에서 배포되고 제공됩니다. 자세한 내용은 [aio 앱 개발 대 aio 앱 실행](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) 및 [디버깅 in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging)을 참조하십시오.

## 배포 {#deploy}

응용 프로그램을 빌드하고 배포합니다.

```bash
aio app build
aio app deploy
```

`aio app deploy`은(는) 모든 작업을 [!DNL Adobe I/O Runtime]에 배포하고 모든 정적 파일을 CDN에 배포합니다. 출력에는 MCP 엔드포인트인 웹 작업 URL이 나열됩니다.

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

이 URL을 저장합니다. [서버를 등록](register.md)해야 합니다.

나중에 배포를 제거하려면 `aio app undeploy`을(를) 실행하십시오.

## 다음 단계 {#next-step}

[사용자 정의 도구 정의](define-tools.md)

## 참조 {#references}

- [템플릿 소스](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [모델 컨텍스트 프로토콜 유형Script SDK](https://github.com/modelcontextprotocol/typescript-sdk)
