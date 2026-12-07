---
title: 고급 보안으로 원하지 않는 트래픽 중지
description: 클라우드 인프라에서 Adobe Commerce을 위한 고급 보안, 보호 대상, 미지원, 효과적인 구성이 필요한 이유에 대해 알아봅니다.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="PaaS만" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud 프로젝트(Adobe 관리 PaaS 인프라)에만 적용됩니다."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# 고급 보안: 스토어에 도달하기 전에 원하지 않는 트래픽을 중지합니다.

Adobe Commerce 고급 보안은 자동화된 대량 트래픽으로부터 Adobe Commerce on Cloud Infrastructure 스토어를 보호하는 데 도움이 되는 선택적 추가 기능입니다. 이 트래픽은 판매를 방해하고 사이트를 느리게 하며 고객과 고객의 데이터를 위험에 빠뜨릴 수 있습니다. 고급 보안은 트래픽이 스토어에 도달하기 전에 네트워크 에지에서 보트 관리, 고급 속도 제한 및 레이어 7(애플리케이션 레이어) DDoS 보호의 세 가지 보호를 추가합니다. 고급 보안은 Cloud 상점 첫 화면에서 Commerce을 이미 제공하고 있는 CDN(콘텐츠 전달 네트워크)인 Fastly를 기반으로 합니다.

이 페이지에서는 비즈니스 수준에서 고급 보안이 수행하는 작업, 수행할 수 없는 작업 및 이를 최대한 활용하기 위해 수행해야 하는 작업에 대해 설명합니다. 자세한 내용은 [Adobe Commerce 고급 보안](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security) 안내서를 참조하십시오.

>[!BEGINSHADEBOX]

**시작하기 전에 알아야 할 사항 세 가지**

1. **고급 보안은 클라우드 인프라(PaaS)의 Adobe Commerce에서만 사용할 수 있습니다.** Cloud Infrastructure의 활성 Commerce 구독이 필요하며 추가 비용으로 사용할 수 있습니다.

1. **마지막 단계가 아니라 첫 단계입니다.** 고급 보안은 보호의 기준선으로 시작됩니다. 상점에 효과를 거두려면 트래픽 및 사용 사례에 맞게 보트 관리 및 속도 제한 규칙을 구성해야 합니다.

1. **보안의 한 계층입니다. 보안의 일부도 아닙니다.** 고급 보안은 트래픽 패턴에 따라 속도 제한, 동적 또는 브라우저 문제를 포함하여 구성된 경우 봇 트래픽으로부터 상점을 보호합니다. 다른 보안 보호 및 관행과 함께 작동하며 이를 대체하지는 않습니다.

>[!ENDSHADEBOX]

## 고급 보안의 기능

고급 보안은 상점 앞에 도착하는 트래픽과 상점에 도달하기 전에 상점으로 조치할 사항을 결정하는 데 중점을 둡니다.

- **보트 관리** - 검색 엔진 웹 크롤러와 같이 유용한 자동 방문자와 해로운 방문자를 구별하고 허용, 차단, 문제 해결 또는 제한과 같은 각각의 처리 방법을 결정합니다. 자동화된 로그인 시도, 계정 탈취 및 가짜 계정 생성, 카드 테스트, 콘텐츠 스크래핑, 인벤토리 사재기 및 원치 않는 AI 웹 크롤러에 도움이 됩니다.

- **고급 속도 제한** - 방문자가 특정 페이지, API 및 리소스에 대한 요청을 반복할 수 있는 빈도를 제한합니다. 원치 않는 트래픽이 여러 주소에 분산되고 개별 IP를 차단하여 중지할 수 없는 경우에 가장 유용합니다.

- **레이어 7 DDoS 보호** - 가장자리에서 자동으로 작동하면서 상점 전면을 압도하도록 설계된 수많은 요청을 흡수합니다. 이는 클라우드 인프라의 Commerce에 이미 포함된 레이어 3 및 4 DDoS 보호를 기반으로 합니다.

## 고급 보안 활성화가 첫 번째 단계입니다. {#enabling-advanced-security-is-the-first-step}

Adobe에서 프로젝트에서 고급 보안을 활성화하면 서비스가 활성화되고 기준 정책이 적용됩니다. 여기에는 New Relic에서 볼 수 있는 `sigsci_tags`에서 불량 보트로 의심되는 것으로 분류된 트래픽 차단이 포함됩니다. `sigsci_tags`을(를) 기반으로 다른 트래픽을 차단해야 하는 경우 추가 규칙을 추가해야 합니다.

보트 관리와 속도 제한은 다르며 사용자 정의해야 합니다. 모든 상점에는 고유한 트래픽, 페이지 및 위험이 있습니다. 원하는 보호를 받으려면 이러한 규칙을 사용자 환경에 맞게 조정해야 합니다. 예를 들면 다음과 같습니다.

- 로그인, 계정 만들기, 체크아웃, 검색 또는 제품 페이지와 같이 가장 원치 않는 트래픽을 유도하는 페이지 및 API는 무엇입니까?

- 반복되는 로그인 시도, 콘텐츠 스크래핑 또는 가짜 계정 등록과 같이 어떤 종류의 활동이 표시됩니까?

- 차단된 트래픽, 도전적인 트래픽, 제한된 트래픽 또는 허용된 트래픽 등 각 종류의 트래픽을 처리하는 방법입니다.

- 콘텐츠에 액세스하는 AI 웹 크롤러 및 피처를 처리하는 방법입니다.

이 구성이 완료될 때까지 스토어에는 기본 보호 기능만 있으며 원하지 않는 트래픽이 표시될 수 있습니다. 고급 보안은 사용자가 켜고 잊어버리는 스위치가 아닙니다. 시간이 지남에 따라 공격 패턴이 달라지기 때문에 정기적으로 검토하십시오.

Layer 7 DDoS 보호 기능은 자동으로 작동하며 구성이 필요하지 않습니다.

>[!NOTE]
>
>**현재 구성이 작동하는 방식과 계획된 항목입니다.** 현재 [Adobe Commerce 지원 티켓](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)을 통해 구성 변경을 요청하고 지원 팀에서 이를 구현합니다. 2027년 초에 Adobe은 Adobe Commerce용 Fastly 모듈에 셀프 서비스 인터페이스를 출시하여 보트 규칙을 직접 관리할 수 있습니다.

## 고급 보안 작업

1. **요구 사항 평가** New Relic의 [Adobe Commerce 트래픽 인사이트](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) 앱을 사용하여 트래픽 및 보트 패턴을 검토하고 고급 보안이 적합한지 Adobe 계정 팀에 문의하십시오.

1. **구매.** Adobe 계정 팀이나 Adobe 영업 담당자에게 문의하십시오.

1. **요청 사용.** Commerce on Cloud Infrastructure 프로젝트 ID와 활성화할 환경(예: 프로덕션 및 스테이징)이 포함된 지원 티켓을 제출합니다. 활성화는 일반적으로 영업일 기준으로 몇 일 이내에 완료되며, Adobe에서 보호 기능이 활성화되어 있는지 확인합니다.

1. **사용 사례에 대한 구성을 요청합니다.** 표시되는 항목과 보호하려는 항목(영향을 받는 페이지 또는 API, 활동 유형 및 처리 방법)을 설명하는 지원 티켓을 제출합니다. 지원에서 사용자와 함께 규칙을 구성합니다.

1. **모니터링 및 세분화** 보안 이벤트가 [New Relic 계정](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management)&#x200B;(으)로 전달된 CDN 로그에 표시됩니다. 규칙적으로 복습하고 규칙을 조정할 때마다 티켓을 제출합니다. 셀프서비스 인터페이스를 사용할 수 있게 되면 직접 이러한 변경 작업을 수행할 수 있습니다.

>[!TIP]
>
>구성을 요청할 때 New Relic 로그와 영향을 받는 날짜 및 페이지의 예제를 포함하십시오. 특정 세부 정보는 지원 팀이 귀하의 상점 첫 눈에 맞는 규칙을 설정하는 데 도움이 됩니다.

## 포함된 항목 및 포함되지 않은 항목

고급 보안은 광범위한 보안 접근 방식의 한 계층입니다. 다음 표는 고급 보안이 추가하는 기능, 클라우드 인프라의 Commerce에 이미 포함된 기능 및 서비스 외부에 남아 있는 기능으로 기능을 그룹화합니다. 요약이며 완전하지 않습니다.

### 고급 보안에 의해 추가(추가 비용, PaaS만 해당)

| 기능 | 스토어에 적합한 기능 | 필요한 조치 |
|---|---|---|
| **보트 관리** | 자동화된 트래픽을 식별하고, 유용한 봇과 해로운 봇을 구분하며, 각각을 허용, 차단, 도전 또는 제한할 수 있습니다. | **예.** 의심되는 잘못된 보트를 차단하는 기본 규칙은 기본적으로 켜져 있습니다. 상점용 Adobe 지원을 통해 추가 규칙이 구성됩니다.<br><br>기본 규칙은 `suspected-bad-bot`에 연결된 트래픽만 차단합니다. |
| **AI 보트 관리** | AI 웹 크롤러 및 페처를 감지하고 각 처리 방법에 대한 정책을 설정할 수 있도록 해줍니다. | New Relic 로그에서 AI 웹 크롤러 매핑 요청에 대한 `sigsci_tags`을(를) 확인하고 차단 또는 속도 제한에 대한 규칙으로 추가하십시오. |
| **고급 속도 제한** | 트래픽이 여러 주소에서 전송되는 경우를 포함하여 반복되는 요청을 특정 페이지, API 및 리소스로 제한합니다. | 예. 보호할 페이지 및 API에 대한 Adobe 지원 을 사용하여 구성됩니다.<br><br>속도를 제한해야 하는 URL 또는 경로를 제공해야 합니다. 총괄 비율 제한이 필요한 경우 사용자 에이전트, 도메인, 경로 정규 표현식, IP 등을 기반으로 할 수 있습니다. |
| **동적 문제** | 실제 쇼핑객에게는 거의 영향을 주지 않으면서 의심스러운 방문자에게 적합한 챌린지를 자동으로 선택합니다. | **예, 필요한 경우.** Adobe 지원을 사용하여 구성합니다.<br><br>브라우저 문제 또는 동적 문제를 선택하는 사용 사례는 `?query=1&size=5`과 같이 다양한 쿼리 매개 변수를 사용하는 URL에 분산 공격이 있는 경우입니다. |
| **레이어 7 DDoS 보호** | 저장소에 도달하기 전에 가장자리에서 발생하는 애플리케이션 레이어 홍수를 흡수합니다. | 아니. 활성화되면 자동으로 작동합니다. |

### 클라우드 인프라의 Adobe Commerce에 이미 포함됨

| 기능 | 스토어에 적합한 기능 | 필요한 조치 |
|---|---|---|
| **레이어 3 및 4 DDoS 보호** | 네트워크 수준의 공격으로부터 보호합니다. Fastly CDN을 사용하여 자동으로 활성화됩니다. | 아니. |
| **웹 응용 프로그램 방화벽(WAF)** | OWASP Top Ten을 비롯한 일반적인 웹 애플리케이션 공격에 대한 보호 관리 프로덕션 환경에서 사용할 수 있습니다. | 아니. Adobe에서 관리. |
| **기존 Fastly VCL 컨트롤** | IP, 지리적 및 사용자 에이전트 차단과 같은 사용자 지정 규칙입니다. 고급 보안은 이러한 변경 작업을 수행하지 않으며, 계속해서 고급 보안과 함께 작동합니다. | 선택 사항입니다. 자신만의 규칙을 관리하게 됩니다. |

### 고급 보안에 포함되지 않음

| 기능 | 스토어에 적합한 기능 | 필요한 조치 |
|---|---|---|
| **사기 방지** | 고급 보안 기능은 에지의 트래픽을 보호합니다. 부정행위에 대한 지급이나 거래를 평가하지 않는다. | 전용 사기 방지 솔루션을 사용하십시오. |
| **고객 ID 및 액세스 관리** | 고객과 관리자가 로그인하는 방법과 액세스할 수 있는 항목을 관리하는 것은 스토어 고유의 설정의 일부로 유지됩니다. | ID를 사용하고 관리 사례 및 도구에 액세스합니다. |
| **응용 프로그램 보안 정책 및 규정 준수** | 보안 개발, 취약성 테스트 및 규정 준수 프로그램은 고급 보안의 범위를 벗어납니다. | 전용 도구 및 프로세스를 사용합니다. |

>[!NOTE]
>
>단일 보안 제품이 모든 위협을 중단하지는 않습니다. 고급 보안은 자동 및 대량 트래픽이 상점 전선에 미치는 영향을 줄이도록 설계되었습니다. 완전한 보안 프로그램을 대체하는 것은 아닙니다. Adobe과 고객이 각각 담당하는 사항에 대한 전체 개요는 [공유 권한 모델](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility)을 참조하세요.

## 보트 트래픽 및 조정 옵션의 예

다음은 관찰되는 트래픽 패턴에 따라 조정 옵션을 사용하는 방법에 대한 몇 가지 예입니다.

| 트래픽 패턴 | 확인할 사항 | 사용 가능한 기능 | 참조 |
|---|---|---|---|
| 단일 IP 또는 다수의 요청을 전송하는 식별 가능한 IP 집합 | 단일 IP인 경우 스캔이 있는지 확인합니다. 만약 그것이 합법적이지 않다면, 국가 코드 블록 또는 정상적인 VCL과 함께 IP 블록을 사용하라. | VCL 업데이트<br>국가 코드 블록<br>특정 신호 블록 규칙 | [규칙 조건 정의](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[시스템 신호 사용](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| 적절한 인증 없이 REST API 엔드포인트에 대한 자동화된 공격 | API 끝점 및 특정 경로 끝점을 확인합니다. | 속도 제한 기준:<br>IP<br>사용자 에이전트<br>지역<br>경로 | [고급 속도 제한 규칙 작업](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| 조작된 쿼리 매개변수를 사용하는 캐시 무효화 공격 | 캐시 무효화가 필터링된 탐색 또는 쿼리 매개 변수 변경(예: `?size=9&color=red`) 때문인지 확인하십시오. | 브라우저 문제 또는 동적 문제 | [과제 유형](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| 원치 않는 AI 웹 크롤러 또는 fetcher가 콘텐츠에 액세스 | 트래픽이 AI 웹 크롤러, 확인된 보트 등으로 태그가 지정되었는지 확인합니다. | `sigsci_tags`(으)로 태그가 지정된 신호를 기준으로 차단 | [시스템 신호 사용](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**헤드리스 상점 앞면** Storefront가 별도의 Storefront 공급자에 의해 호스팅되거나 전달되는 경우 해당 공급자와 협력하여 Storefront 페이지에 사용할 수 있는 보트 관리 및 보안 기능을 평가하십시오. 고급 보안은 Commerce on Cloud Infrastructure 프로젝트를 통해 제공되는 트래픽에 적용됩니다.

## FAQ(자주 묻는 질문)

**고급 보안을 모든 Adobe Commerce 제품에 사용할 수 있습니까?**

아니. PaaS(Adobe Commerce on Cloud Infrastructure) 프로젝트에만 사용할 수 있습니다.

**고급 보안을 사용하는 즉시 내 저장소가 완전히 보호됩니까?**

기본 보호 기능과 자동 Layer 7 DDoS 보호 기능을 사용할 수 있습니다. 봇 관리 및 속도 제한이 사용 사례에 효과적이기 위해서는 상점에 맞게 구성되어야 합니다. [고급 보안을 활성화하는 것이 첫 번째 단계입니다](#enabling-advanced-security-is-the-first-step).

**직접 설정을 변경할 수 있습니까?**

아직. 현재 구성은 지원 티켓을 통해 Adobe Commerce 지원에 의해 변경되었습니다. Adobe은 2027년 초에 Adobe Commerce용 Fastly 모듈에서 셀프서비스 인터페이스를 출시할 계획입니다.

**고급 보안이 웹 응용 프로그램 방화벽을 대체합니까?**

아니. 이 기능은 WAF과 함께 작동하며 클라우드 인프라의 Commerce에 이미 포함된 L3 및 L4 DDoS 보호가 제공됩니다.

**고급 보안이 사기 행위를 방지합니까?**

아니. 고급 보안은 원치 않는 자동 트래픽으로부터 상점을 보호합니다. 결제나 거래 사기 예방은 포함되지 않으므로 이에 대한 전용 사기 예방 솔루션을 활용하도록 한다.

**고급 보안이 차단하는 항목을 볼 수 있습니까?**

보트 관리 및 속도 제한 규칙의 활동이 New Relic 계정에 전달되는 CDN 로그에 표시됩니다. 레이어 7 DDoS 보호로 차단된 트래픽에 대한 자세한 내용은 요청 시 Adobe Commerce 지원에서 확인할 수 있습니다.

## 추가 리소스

고급 보안 및 관련 보안 지침에 대한 자세한 내용은 다음 리소스를 참조하십시오.

### 고급 보안

- [Adobe Commerce 고급 보안](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [고급 보안 요청](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce 트래픽 인사이트](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### 관련 보안 지침

- [웹 응용 프로그램 방화벽(WAF) 서비스](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [레이어 3 및 4 DDoS 보호](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [공유 책임 모델](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility)

### 지원

- [Adobe Commerce 지원 티켓 제출](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
