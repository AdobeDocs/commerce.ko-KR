---
title: 구매자 MCP 서버 문제 해결
description: 일반적인 구매자 MCP 서버 연결, 도구 및 사용자 지정 도구 서버 문제를 해결하고 도움이 필요할 때 Adobe을 보내는 방법을 알아봅니다.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# 문제 해결

이러한 검사를 사용하여 구매자 MCP 서버 연결 및 사용자 지정 도구 서버와 관련된 일반적인 문제를 해결하십시오.

## 연결 및 도구 {#connection}

| 증상 | 확인 |
| --- | --- |
| 인증 또는 테넌트 유효성 검사 오류 | 끝점, 환경 또는 테넌트 ID 및 배포별 헤더를 확인합니다. 클라우드 인프라 또는 온-프레미스의 [!DNL Adobe Commerce]에 대해 API 키가 선택한 환경과 일치하는지 확인하십시오. |
| 연결 테스트 실패 | 네트워크 액세스, 방화벽 규칙, TLS 지원, 끝점 경로, 요청 형식 및 필수 헤더를 확인합니다. |
| 검색 도구가 누락되거나 실패함 | [!DNL Live Search]이(가) 활성화되어 있고 카탈로그 데이터를 사용할 수 있는지 확인하십시오. |
| 권장 사항 도구 누락 | 테넌트에 대해 [!DNL Product Recommendations]을(를) 사용하도록 설정했는지 확인하십시오. |
| 잘못된 제품 또는 스토어 데이터 | 환경 ID와 웹 사이트, 스토어 및 스토어 보기 코드를 확인합니다. |
| 장바구니 또는 체크아웃 호출 실패 | 배포에서 도구를 지원하고 필요한 장바구니 또는 주소 값이 있는지, 해당되는 경우 `X-Magento-Admin-Endpoint`이(가) 설정되어 있는지 확인하십시오. |
| 관리 메뉴에 **[!UICONTROL OAuth 2.0 Clients]** 또는 **[!UICONTROL Shopper MCP]**&#x200B;이(가) 없습니다. | 사용자의 역할에 **[!UICONTROL Agentic Commerce]** 리소스를 부여합니다. 사용자 정의 역할은 자동으로 수신되지 않습니다. [관리자 권한](authentication.md#admin-permissions)을 참조하세요. |
| `tools/list`에 사용자 지정 도구가 없습니다. | 등록을 확인하려면 `php bin/onboard-custom-tools get`을(를) 실행하고 도구 변경 내용을 배포한 후에는 `refresh`을(를) 실행하십시오. [사용자 지정 도구 등록](custom-tools/register.md)을 참조하세요. |

전체 머리글 목록은 [구매자 MCP 서버에 연결](connect.md#headers)을 참조하십시오.

## 사용자 지정 도구 서버 {#custom-tools}

| 상태 | 의미 | 확인할 사항 |
| --- | --- | --- |
| `401` | 전달자 토큰이 누락되었거나 형식이 잘못되었거나 토큰이 잘못되었거나 만료되었습니다. | 토큰 새로 고침 |
| `503` | IMS에 연결할 수 없음 | 다시 시도하고 네트워크 또는 IMS 상태를 확인하십시오. |
| `500` | 예기치 않은 서버 오류 | 작업 로그 |

작업 로그를 보려면 최근 활성화를 나열하고 원하는 항목을 엽니다. 서버가 `info` 수준에서 IMS 거부 이유를 기록합니다.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

`.env` 또는 도구 코드를 변경한 경우 `aio app deploy`을(를) 다시 실행하십시오.

## Adobe 문의 {#contact}

문제가 지속되면 다음 주소로 [!DNL Adobe Commerce] 담당자에게 문의하십시오.

- 환경 식별자
- 엔드포인트
- 오류 응답
- 정리된 요청 예

비밀 및 고객 데이터를 보내기 전에 수정합니다.
