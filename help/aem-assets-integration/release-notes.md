---
title: AEM Assets 통합 릴리스 노트
description: 모든 AEM Assets 통합 릴리스에 대한 자세한 내용은 릴리스 정보 를 참조하십시오.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# AEM Assets 통합 릴리스 노트

이러한 릴리스 노트는 AEM Assets 통합에 대한 모든 릴리스를 설명하며 다음을 포함합니다.

새 기능 ![개](../assets/new.svg)개
![해결된 문제](../assets/fix.svg) 수정 사항 및 개선 사항
![알려진 문제](../assets/bug.svg)알려진 문제

일반 기능 릴리스 버전 외부에서 릴리스된 기능 변경 및 수정 사항에 대해서는 _호스팅된 서비스 업데이트_ 섹션을 검토하십시오.

예정된 릴리스, 제품 지원 및 AEM Assets 통합 확장을 지원하는 Adobe Commerce 버전에 대한 자세한 내용은 Adobe Commerce [릴리스 일정](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule) 및 [제품 가용성](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability) 항목을 참조하십시오.

## 호스팅된 서비스 업데이트

이러한 릴리스 노트는 호스팅 서비스에 대한 일반 기능 릴리스 외부에서 발생하거나 릴리스된 기능 변경 사항 및 수정 사항에 대해 설명합니다.

+++호스팅된 서비스 업데이트

_2025년 9월 11일_

![새 문제](../assets/new.svg) [사용자 지정 자동 일치](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} 끝점을 새 `asset_matches` 특성으로 업데이트했습니다.

_2025년 2월 11일_

![새 문제](../assets/new.svg) 이제 판매자는 제품 및 범주에 대한 이미지를 동기화할 수 있습니다.

+++

## v1.4.13

_2026년 12월 14일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.6 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1368 --> 이미지에 할당된 이미지 역할이 없는 경우 [!DNL AEM Assets]에서 이미지를 삭제해도 [!DNL Catalog Service]에서 제거되지 않는 문제가 해결되었습니다. 이러한 삭제 작업은 이제 [!DNL Catalog Service]에 동기화되므로 이미지가 더 이상 상점 앞에 나타나지 않습니다.

## v1.4.12

_2026년 10월 28일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.6 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1335 --> Adobe Commerce과 AEM Assets 간에 시각화 소유권을 전환할 때 범주 이미지 처리가 수정되었습니다. 이제 AEM 에셋 선택 항목이 전용 `asset_role_image` 특성에 저장되므로 소유권이 변경될 때 보존됩니다. 카테고리 이미지 읽기 및 내보내기는 AEM이 내보내기 중 스토어 보기 관련 값을 포함하여 시각화를 소유할 때 AEM Assets 에셋 역할 값을 사용합니다. 범주 `image` 특성에 있는 기존 HTTP/HTTPS AEM 자산 배달 URL은 기존 자산 역할 값을 덮어쓰지 않고 새 특성으로 마이그레이션됩니다.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-2180 --> Adobe Commerce에서 시각화를 소유하는 경우 `null`을(를) 반환하도록 범주 GraphQL `asset_role_image` 필드를 수정하고 AEM Assets에서 시각화를 소유하는 경우 범주 에셋-역할 값을 수정했습니다.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-2180 --> 제품 피드에서 AEM 에셋 역할을 올바르게 내보내지 못하는 문제를 해결했습니다. 이제 AEM 에셋 역할이 올바르게 내보내집니다.

![문제가 해결되었습니다](../assets/fix.svg)<!-- Issue ACAP-1338 --> Adobe IMS, Commerce 이벤트 및 서비스 ID 패키지에 대한 명시적 요구 사항 복원과 명시적 `magento/framework` 요구 사항 제거를 포함하여 패키지 종속성을 업데이트했습니다.

## v1.4.9

_2026년 10월 7일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> `null`이(가) 배열 오프셋으로 사용되었기 때문에 관리자에서 범주를 만들 때 `Deprecated Functionality` 오류가 표시되는 간헐적인 문제가 해결되었습니다. 이제 **새 범주** 양식이 사용 중단 알림 없이 로드되며 범주를 만들 수 있습니다.

## v1.4.8

_2026년 10월 5일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1339 --> AEM Assets이 시각화 소유자일 때 AEM Assets의 범주 이미지를 카탈로그로 내보내지 않았거나 GraphQL 응답으로 반환되지 않는 문제를 해결했습니다. 이미지를 내보내려면 수정 사항을 적용한 후 AEM 에셋을 카테고리에 재할당합니다.

## v1.4.7

_2026년 9월 18일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1317 --> `Commerce Async Config Save`(Adobe Commerce 2.4.7에 도입됨)이(가) 활성화된 상태에서 `workspace.json` 업로드를 포함하여 **[!UICONTROL AEM Assets Integration]** 구성을 저장하고 ARES로 테넌트를 등록하거나 업데이트하지 못하는 문제를 해결했습니다. 구성이 성공적으로 저장된 것처럼 보였지만 App Builder OAuth 값은 변경되지 않았습니다. 이제 업로드된 자격 증명이 비동기 소비자에 의해 올바르게 처리됩니다.

>[!IMPORTANT]
>
>비동기 구성 저장이 활성화된 사용자 지정 선택기를 사용하는 경우 업그레이드 후 `workspace.json` 파일을 다시 업로드하십시오. 지침은 [비동기 구성 저장](synchronize/custom-match.md#async-config-save)을 참조하십시오.

## v1.4.6

_2026년 9월 8일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1272 --> 사용자 지정 AEM 이미지 역할은 이제 동기화하는 동안 유지됩니다. AEM `commerce:roles` 메타데이터 필드의 사용자 지정 값은 4개의 표준 역할(`image`, `small_image`, `thumbnail` 및 `swatch_image`) 외에도 Commerce 제품 미디어 갤러리 데이터에 수집되고 매핑됩니다. 자세한 내용은 [사용자 지정 자동 일치](synchronize/custom-match.md)를 참조하십시오.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1272 --> 이제 Adobe Commerce에서 AEM Assets 통합 확장 업데이트를 비동기적으로 확인하고 새 버전을 사용할 수 있을 때 관리자의 관리자에게 알릴 수 있습니다. 관리자는 `bin/magento aem:assets:check-update`을(를) 사용하여 수동 검사를 실행할 수도 있습니다. 자세한 내용은 [확장 업데이트 확인](get-started/check-for-updates.md)을 참조하세요.

## v1.4.5

_2026년 8월 3일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제가 해결되었습니다](../assets/fix.svg)<!-- Issue ACAP-1321 --> 저장소-보기 자산 가시성에 대한 이전 버전과의 호환성 문제가 해결되었습니다. 숨겨진 저장소 보기를 지정하지 않는 기존 자산 동기화 요청은 변경 없이 계속 작동합니다.

## v1.4.4

_2026년 7월 30일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg) 이제 판매자는 AEM 자산에 대한 특정 스토어 보기를 숨길 수 있습니다. AEM Assets이 하나 이상의 스토어 보기에 대해 이미지를 숨김으로 표시하면 Commerce은 해당 스토어 보기의 스토어에서 해당 이미지를 제외합니다. 이제 관리 제품 미디어 갤러리에 이미지를 숨기는 저장소 보기를 표시하는 **[!UICONTROL Store View Visibility]** 필드가 포함됩니다. <!-- Issue ACAP-1308 -->

![문제 해결](../assets/fix.svg) Page Builder 통합 패키지에 `magento/module-page-builder` 패키지가 잘못 요구되어 패키지가 독립적으로 설치되지 않는 문제를 해결했습니다.

## v1.4.2

_2026년 7월 10일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg) 자산 역할 특성(이미지, 작은 이미지, 썸네일 및 견본 이미지)이 빈 저장소-보기-수준 값을 누적하여 기본 저장소 보기가 아닌 보기에서 이미지가 누락되는 문제를 해결했습니다. 이제 이러한 속성은 범위에서 전역이며 이미지가 기본 저장소 보기에서 올바로 상속되도록 기존의 빈 저장소 보기 행이 제거됩니다. <!-- Issue ACCS-1401 -->

## v1.4.1

_2026년 6월 15일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg) AEM Assets 통합을 사용하도록 설정할 때 **[!UICONTROL OBSERVABILITY]** 섹션 헤더가 관리 **[!UICONTROL System]** 메뉴에서 누락되어 제목 없이 **[!UICONTROL Subscription List]** 링크가 표시되는 문제를 해결했습니다. <!-- Issue ACAP-1302 -->

![문제 해결](../assets/fix.svg) AEM Assets 통합 구성을 저장하면 Dynamic Media Open API가 활성화되지 않은 인스턴스에서 명확한 메시지가 아닌 원시 PHP 경고가 표시되는 문제가 해결되었습니다. 이제 명확하고 일반적인 오류 메시지가 나타납니다. <!-- ACAP-1298 -->

## v1.4.0

_2026년 6월 12일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1101 --> 일괄 처리된 자산 업데이트 호출을 통해 전반적인 안정성 및 이벤트 처리 성능이 개선되었습니다.

## v1.3.7

_2026년 6월 2일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1246 --> Commerce 관리에는 제품 연결 대신 자산 특성별로 동기화된 AEM Assets을 검색, 필터링, 정렬 및 검토할 수 있는 자산 중심의 [!UICONTROL Sync Status] 목록이 포함되어 있습니다. [AEM Assets 동기화 상태 보기](get-started/sync-status.md){target=_blank}를 참조하십시오.

## v1.3.6

_2026년 5월 14일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1268 --> AEM에서 Commerce 제품 미디어 갤러리로 이미지 또는 에셋을 가져올 때 이제 대체 텍스트가 동기화의 일부로 전달됩니다. AEM Assets의 스토어 보기별로 대체 텍스트를 설정할 수 있습니다. [AEM Assets 메타데이터의 지역화된 대체 텍스트](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}를 참조하십시오.

## v1.3.5

_2026년 4월 1일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1223 --> 구성 가능한 제품에 대한 관리자에서 중복된 제품 이미지 역할 집합이 표시되는 문제를 해결했습니다.

![문제 해결](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> 업그레이드 또는 데이터 패치 중 무결성 제약 조건 위반을 초래하는 `UpdateAssetImageRolesDataPatch`의 문제를 해결했습니다.

## v1.3.4

_2026년 3월 11일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue PAY-1041 --> Adobe Commerce 2.4.9-beta1 및 PHP 8.5에 대한 지원을 추가했습니다.

![새 문제](../assets/new.svg)<!-- Issue ACCS-169 --> **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** 및 [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} 필드가 이제 [사용자의 IMS 세션](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}을 기준으로 드롭다운으로 자동 채워집니다.

## v1.2.14

_2026년 2월 13일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACCS-171 --> 페이지를 다시 로드한 후 런타임 작업 드롭다운에 저장되지 않은 작업 영역 데이터가 표시되는 [사용자 지정 선택기](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match) 문제를 해결했습니다.

## v1.2.13

_2026년 2월 10일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACCS-171 --> [사용자 지정 일치](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} 설정을 간소화하는 **[!UICONTROL Adobe I/O Workspace Configuration]** 필드를 추가했습니다. 이제 판매자는 App Builder `workspace.json` 파일을 업로드하여 OAuth 자격 증명 및 런타임 작업 끝점을 자동으로 채울 수 있습니다.

## v1.2.12

_2026년 1월 29일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1206 --> 자산 동기화 중에 자산 역할에 대한 사용자 지정 특성의 오래된 `no_selection` 값이 제거되지 않아 일부 이미지가 Edge Delivery Services에 올바르게 표시되지 않는 문제가 해결되었습니다.

## v1.2.11

_2026년 1월 15일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1180 --> AEM 자산이 CDN에 의해 동적으로 최적화되었으므로 해당 자산의 파일 크기와 차원을 숨김으로써 제품 편집 페이지를 개선했습니다. 이제 AEM Assets 통합이 활성화되면 페이지가 올바르게 사전 렌더링됩니다.

## v1.2.10

_2026년 1월 12일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1178 --> 제품에 이미지가 있고 AEM Assets 통합이 활성화되어 있을 때 REST API를 통해 제품 사용자 지정 특성을 업데이트할 수 없는 문제를 해결했습니다. 이제, 제품 사용자 지정 속성은 REST API를 통해 올바르게 업데이트됩니다.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1172 --> 제품 편집 페이지의 관리 UI에서 숨겨진 제품 이미지가 숨겨지지 않은 문제를 해결했습니다. 이제 이미지 가시성 상태가 올바르게 표시됩니다.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1170 --> 역직렬화 오류로 인해 AEM Assets의 제품 이미지가 Adobe Commerce으로 동기화되지 않는 문제를 해결했습니다. 이제 모든 이미지 특성(`image`, `small_image` 및 `swatch_image`)이 올바르게 동기화됩니다.

## v1.2.7

_2025년 11월 6일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1169 --> **미니 장바구니**, **장바구니**, **체크아웃** 페이지에서 AEM Assets 통합을 활성화한 후 제품 썸네일 이미지가 일관되지 않게 표시되는 문제를 해결했습니다. 이제 페이지를 새로 고친 후에도 제품 이미지가 모든 페이지에서 일관되게 렌더링됩니다.

## v1.2.6

_2025년 10월 24일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1163 --> 연속 일괄 제품 업데이트 요청으로 인해 후속 업데이트가 제대로 처리되지 않는 상태 추적 플래그가 남아 있는 문제가 해결되었습니다. 이제 오류가 발생해도 상태가 재설정됩니다.

## v1.2.5

_2025년 10월 22일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1161 --> Adobe Commerce 관리에서 기존 이미지 매핑의 위치를 업데이트하면 PHP 유형 오류가 발생하는 문제가 해결되었습니다.

## v1.2.4

_2025년 10월 17일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![문제가 해결되었습니다](../assets/fix.svg)<!-- Issue ACAP-1155 --> 사용자 지정 특성의 전반적인 안정성이 개선되었습니다. 이제 비동기 API를 사용할 때 사용자 지정 특성이 올바르게 업데이트됩니다.

![문제 해결](../assets/fix.svg)<!-- Issue ACAP-1074 --> 이제 기본 링크 URL이 정의된 경우 [제품-자산 동기화](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank}가 실패하지 않습니다.

## v1.2.3

_2025년 10월 2일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1135 --> 제품 특성을 업데이트하는 문제가 해결되었습니다. 이제 제품 속성이 예상대로 업데이트되며, 업데이트에 실패했을 때 200 응답 대신 적절한 오류가 반환됩니다.

## v1.2.2

_2025년 9월 18일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![해결된 문제](../assets/fix.svg)<!-- Issue ACAP-1110 --> 미니 장바구니, 장바구니 및 체크아웃 페이지의 전반적인 이미지 안정성이 향상되었습니다. 이제 이러한 페이지의 이미지가 제대로 로드됩니다.

## v1.2.0

_2025년 8월 7일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1018 --> 이제 상인은 관리자로부터 Assets 통합을 구성할 때 [시각화 소유자](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank}를 선택하여 이미지 및 미디어 에셋의 소스를 선택할 수 있습니다.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1078 --> [사용자 지정 자동 일치](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} 끝점을 새 `asset_matches` 특성으로 업데이트했습니다. 이 변경 사항으로 고유한 일치 논리를 구현하여 특정 `productSku`과(와) 연결된 모든 자산을 반환할 수 있습니다.

## v1.1.2

_2025년 6월 11일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-1041 --> Adobe Commerce 2.4.8 및 PHP 8.4에 대한 지원을 추가했습니다.

## v1.1.0

_2025년 4월 23일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새 문제](../assets/new.svg)<!-- Issue ACAP-955 --> 이제 AEM 배달 URL 대신 [사용자 지정 도메인 URL](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url)을 사용할 수 있습니다. 판매자가 AEM 대시보드에서 **사용자 지정 도메인 이름**&#x200B;을(를) 설정하는 경우 Commerce에서 이 **사용자 지정 도메인 URL**&#x200B;을(를) 추가해야 합니다.

![문제를 해결했습니다](../assets/fix.svg)<!-- Issue ACAP-987 --> AEM Assets 동기화 프로세스에 대한 전체 로그를 개선했습니다.

## v1.0.22

_2025년 3월 12일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새로운 문제](../assets/new.svg)<!-- Issue ACAP-xx --> 이제 Assets 선택기에서 제품 범주 및 페이지 빌더에서 생성한 콘텐츠와 AEM Assets 이미지를 매핑할 수 있도록 하려면 [Assets 선택기 IMS 클라이언트 ID](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization)가 필요합니다.

## v1.0.20

_2025년 2월 11일_

[!BADGE 지원됨]{type=Informative tooltip="지원됨"} Adobe Commerce 버전 2.4.5 이상 릴리스.

![새로운](../assets/new.svg)<!-- Issue ACAP-xx --> 일반 가용성 릴리스.
