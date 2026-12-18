---
title: '[!DNL Adobe Commerce as a Cloud Service] 릴리스 정보'
description: '[!DNL Adobe Commerce as a Cloud Service]의 모든 최신 기능 및 개선 사항에 대해 알아봅니다.'
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="SaaS만" type="Positive" url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service 및 Adobe Commerce Optimizer 프로젝트에만 적용됩니다(Adobe 관리 SaaS 인프라)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# 릴리스 정보

다음 릴리스 노트에는 [!DNL Adobe Commerce as a Cloud Service]에 대한 업데이트가 포함되어 있습니다.

>[!NOTE]
>
>Adobe Commerce 온-프레미스 또는 Adobe Commerce 온-클라우드 인프라를 사용하는 경우 [Adobe Commerce 릴리스 노트](https://experienceleague.adobe.com/ko/docs/commerce-operations/release/notes/overview)를 참조하십시오.

## 관리자 UI 변경 사항

이제 [!DNL Adobe Commerce as a Cloud Service] 관리자는 동일한 위쪽 탐색, 제품 전환기 및 조직 전환기를 사용하여 이미 사용 중인 다른 Adobe 제품과 동일하게 작동합니다. Commerce Cloud Manager 및 각 인스턴스에 대한 별도의 로그인 없이 제품과 Commerce 인스턴스 간에 원활하게 이동하려면 한 번 로그인하십시오. 인스턴스 전환기와 검색 가능한 Commerce 탐색을 통해 더 빨리 이동해야 하는 위치를 찾을 수 있습니다.

각 관리자 경험에는 자체 URL이 있습니다. Commerce Cloud Manager의 인스턴스 링크는 기본적으로 **[!UICONTROL Admin URL (Unified Shell UI)]**&#x200B;을(를) 사용하여 새 Commerce 관리 환경을 엽니다. 클래식 UI는 계속 지원되므로 새로운 환경에 적응하는 동안 익숙한 워크플로를 계속 사용할 수 있습니다. 클래식 UI를 사용하려면 인스턴스 세부 정보 패널을 열고 **[!UICONTROL Admin URL (Classic UI)]**&#x200B;을(를) 선택합니다. 기존 관리자 URL 및 책갈피는 클래식 UI를 계속 엽니다.

자세한 내용은 Adobe 통합 환경의 [Commerce 관리자](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/admin/admin-unified-experience)를 참조하세요.

## 2027년 1월 - 릴리스 #1 {#latest}

[!BADGE 샌드박스]{type=Caution tooltip="나열된 항목은 현재 샌드박스 환경에서만 사용할 수 있습니다. Adobe은 프로덕션 환경에서 릴리스를 사용하기 전에 예정된 변경 사항을 테스트할 시간을 제공하기 위해 먼저 샌드박스 환경에서 새 릴리스를 사용할 수 있도록 합니다."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

다음 항목은 2027년 1월 5일에 샌드박스 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]


### 비공개 카탈로그 보기에 대한 자신의 공개 키 추가

새 **[!UICONTROL Public Access Keys]** 페이지를 사용하면 자신의 공개 키를 추가하고 카탈로그 보기에 할당할 수 있으므로 Commerce 외부에서 생성하고 관리하는 RSA 키 쌍을 사용하여 [비공개 카탈로그 보기](https://experienceleague.adobe.com/ko/docs/commerce/optimizer/setup/restricted-access-keys)에 액세스할 수 있습니다. <!-- COMOPT-2946 -->

### 위시리스트에서 품절 제품 허용

새로운 **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** 설정을 사용하면 구매자가 상점 앞의 다른 곳에서 품절 제품을 표시하지 않고 품절 제품을 희망 목록에 저장할 수 있습니다. <!-- ACCS-2409 -->

이 설정을 사용하려면 [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options]&#x200B;(으)로 이동하고 **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;을(를) **예**(으)로 설정합니다.

### 상점에서 선택한 주문 항목 취소

새로운 `cancelOrderItems` GraphQL 돌연변이로 인해 로그인한 고객이 자신의 주문에 따라 선택한 항목을 취소할 수 있습니다. <!-- ACCS-2447 -->

이 돌연변이를 사용하려면 스토어에 대해 [주문 취소](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow)를 사용하도록 설정해야 합니다.

### 미지급 송장 생성 및 외부 지급 기록

이제 결제를 캡처하지 않고 **보류 중** 상태의 송장을 만든 다음 Commerce 외부에서 수집한 후 결제를 기록할 수 있습니다. <!-- ACCS-2227 -->

* 미지급 송장을 만들려면 `POST /V1/order/:orderId/invoice` 요청에서 `deferred_payment`을(를) `true`(으)로 설정하십시오. 이 설정은 `capture: true`을(를) 재정의합니다.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* 결제를 수집한 후 `POST /V1/invoices/:invoiceId/capture` 요청을 금액 없이 보냅니다. Commerce은 전체 송장 금액에 대한 지급을 기록하고 지급 공급업체에 연락하지 않고 송장, 주문 및 지급 합계를 업데이트합니다.

### 이벤트 순서로 관리자 사용자 식별

이제 이벤트 구독에는 변경한 관리자의 사용자 이름과 이메일이 포함될 수 있습니다. `context_admin_user.get_username` 및 `context_admin_user.get_email`을(를) [컨텍스트 필드](https://developer.adobe.com/commerce/extensibility/events/context-fields) 원본으로 사용합니다(예: `observer.sales_order_save_after` 및 `observer.sales_order_status_history_save_after` 구독). <!-- ACCS-1889 -->

### GraphQL을 통해 주문 편집 체인 검색

`customer.order_chains` GraphQL 쿼리가 고객의 주문 편집 체인을 반환합니다. 체인은 원래 주문이며 모든 주문은 여기에서 편집됩니다. <!-- ACCS-2226 -->

`OrderChain`에 포함된 항목:

* `anchor_number`, `order_count` 및 `order_numbers`은(는) 원래 주문을 식별하고 체인에 주문을 나열합니다.
* `items`은(는) 주문, 송장 발행, 배송 및 환불된 수량과 함께 체인의 모든 주문에 걸쳐 라인 품목을 통합합니다. <!-- ACCS-2248 -->
* `current_order_number`과(와) `current_order`은(는) 체인에서 가장 최신 순서를 반환하고 `original_order`은(는) 원래 순서를 반환하며 `orders`은(는) 가장 오래된 순서부터 체인의 모든 순서를 반환합니다. <!-- ACCS-2318 -->
* `totals`은(는) 체인의 모든 주문에서 집계된 판매 합계를 반환합니다. <!-- ACCS-2226 -->

B2B 회사 사용자의 경우 `order_chains` 및 `chain_totals`은(는) `customer.orders` 쿼리와 동일한 회사 주문 표시 규칙을 따릅니다. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### REST를 통해 기타 반환 사유 저장

이제 `POST /V1/returns` 및 `PUT /V1/returns/:id` REST 끝점이 반환 항목에 대해 `reason_other`을(를) 수락하고 반환합니다. 이 필드에는 항목의 이유가 **기타**&#x200B;인 경우 반환을 설명하는 텍스트가 저장됩니다. <!-- ACCS-2348 -->

### AI 상담원의 올바른 로그인 페이지로 쇼핑객 보내기

이제 [!DNL Commerce Shopper MCP Server]이(가) 각 스토어 보기의 로그인 URL을 수신하므로 AI 에이전트는 쇼핑객을 자신의 계정이 있는 웹 사이트의 로그인 페이지로 보냅니다. [상점 설정 구성](/help/shopper-mcp/authentication.md#storefront-settings)을 참조하세요. <!-- AGENTCOM-2780 -->

### 체크박스에 대한 사용자 정의 수량 설정 및 다중 선택 번들 옵션

이제 [!DNL Commerce Admin]에서 **[!UICONTROL Checkbox]** 및 **[!UICONTROL Multiple Select]** 번들 옵션에서 선택할 **[!UICONTROL User Defined]**&#x200B;을(를) 선택할 수 있습니다. 그런 다음 쇼핑객이 `addProductsToCart` GraphQL 돌연변이가 있는 장바구니에 번들을 추가할 때 선택한 각 제품의 수량을 설정할 수 있습니다. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### 관리 그리드에 메모 사용자 지정 특성 표시

이제 [!DNL Admin UI SDK] 앱에서 [메모 사용자 지정 특성 눈금 열](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns)을 사용하여 메모 눈금에 메모 사용자 지정 특성을 표시할 수 있습니다. <!-- ACCS-2157 -->

이러한 열을 필터링하려면 기본적으로 비활성화되어 있는 대변 메모 사용자 정의 속성 필터링이 필요합니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### 뉴스레터 구독 이벤트 구독

이제 `observer.newsletter_subscriber_save_after` 이벤트를 구독하여 뉴스레터 구독자 변경 내용을 받을 수 있습니다. 이벤트 페이로드에 `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` 및 `change_status_at`이(가) 포함됩니다. <!-- ACCS-2186 -->

암호 및 토큰과 같은 이벤트 페이로드의 중요한 값은 클라우드 인프라 및 온프레미스의 [!DNL Adobe Commerce]과(와) 같은 방식으로 [마스크](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads)됩니다.

### 관리자 주문에 대한 장바구니 통화 전환

새 `PUT /V1/carts/:cartId/currency` 관리자 REST 끝점은 장바구니를 관리자 **[!UICONTROL Create New Order]** 페이지의 통화 선택기와 같은 해당 저장소에 허용되는 다른 통화로 전환합니다. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### 주문 항목 사용자 지정 속성 업데이트

새 `POST /V1/orders/items/:itemId/customAttributes` REST 끝점은 기존 주문 항목에서 사용자 지정 특성을 추가, 업데이트 또는 제거합니다. <!-- ACCS-2304 -->

* 특성을 `customAttributes` 배열로 보냅니다. 속성은 `attribute_code`에 의해 일치하며 요청에 없는 속성은 유지됩니다.
* 속성을 제거하려면 빈 값을 전송하십시오.

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 이제 `ProductReview` GraphQL 형식에 `product_sku`, `product_name` 및 `product_url_key`이(가) 포함됩니다. <!-- ACCS-2291 -->

* 스토어에 대해 재고 보충 또는 가격 알림을 사용하지 않도록 설정한 경우 `subscribeProductAlertStock` 및 `subscribeProductAlertPrice` GraphQL 돌연변이가 오류를 반환합니다. <!-- ACCS-2450 -->

* `customer.orders` 및 `guestOrder`과(와) 같이 많은 주문 또는 항목을 반환하는 GraphQL 주문 쿼리의 성능이 개선되었습니다. <!-- ACCS-2531 -->

* 특수 문자가 포함된 웹 사이트, 스토어 및 스토어 보기 이름을 저장하는 데 발생하는 문제가 해결되었습니다. <!-- ACCS-2558 -->

* 이제 제품이 웹 사이트에 할당되지 않은 경우 REST API를 통해 제품을 장바구니에 추가할 수 없습니다.

* 스토어의 루트 카테고리를 변경하면 오류가 반환되는 문제가 해결되었습니다. <!-- PR #2196 (no ticket) -->

* 많은 옵션과 선택 사항이 포함된 번들 제품을 저장하지 못하는 문제가 해결되었습니다. <!-- ACCS-2553 -->

* 구성 가능한 제품을 삭제하면 숨겨진 항목, 잘못된 수량 및 합계가 있는 카트가 남아서 체크아웃이 차단되는 문제를 해결했습니다. <!-- ACCS-2585, AC-20513 -->

* 협상 가능한 견적에 포함된 제품 삭제를 개선했습니다. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 12월 - 릴리스 #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 12월 8일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 사용자 정의 이메일에 PDF 파일 첨부

이제 [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) REST 끝점이 선택적 `attachments` 배열을 수락하여 반환 레이블과 같은 파일을 이메일로 보낼 수 있습니다. <!-- ACCS-2224 -->

1. [미리 지정된 업로드 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads)이(가) 있는 파일을 업로드합니다. `mediaResourceType`을(를) `CUSTOM_EMAIL_ATTACHMENT`(으)로 설정합니다.
1. `attachments` 배열의 업로드에 의해 반환된 `key`을(를) 수신자에게 표시할 선택적 `filename`과(와) 함께 보냅니다.

### 선택한 주문 항목 취소

새 [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) REST 끝점이 나머지 주문에 영향을 주지 않고 선택한 주문 항목을 취소합니다. <!-- ACCS-2379, ACCS-2380 -->

선택한 항목을 취소하면 결제가 무효화되거나 전체 주문 취소 웹후크가 트리거되지 않습니다.

### 웹후크에서 저장되지 않은 장바구니 항목 식별

이제 처리 중단된 [합계 수집기](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) 및 [세금 컬렉션](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) 웹후크에서 [Adobe Commerce 웹후크 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes)에 추가된 장바구니 라인 키를 사용하므로 앱이 저장되기 전에 장바구니 항목에서 작업할 수 있습니다.

* 합계 수집기 웹후크 페이로드(할인, 사용자 지정 수수료 및 항목 가격)에는 각 장바구니 항목의 `line_key` 및 `parent_line_key`이(가) 포함됩니다.
* 세금 징수 웹후크 페이로드의 `oopQuote.items`에 있는 제품 줄에 일치하는 장바구니 항목의 `line_key`이(가) 포함되어 있습니다. <!-- CEXT-7102, ACCS-2275 -->
* 항목 가격 및 할인 응답에서 해당 `line_key`(으)로 저장하지 않은 항목을 참조합니다. `price_updates` 항목에서 `item_id` 대신 `line_key`을(를) 사용하거나 `discount_item_id_array`에 줄 키를 나열하세요.
* 이제 처리 전 합계 수집기 웹후크 페이로드의 장바구니 항목에 저장되지 않은 항목이 포함된 `is_virtual`이(가) 포함됩니다. <!-- ACCS-2383 -->

### 배송 요금을 사용할 수 없음으로 표시

이제 `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` 웹후크 응답에 `error_message`이(가) 비율에 대해 포함될 수 있습니다. 상점 앞에는 통신사가 메시지와 `available: false`을(를) 포함하고 있습니다. 그 항공사의 다른 요금제는 계속 이용할 수 있다. 메시지 없이 비율을 숨기려면 `remove: true`을(를) 계속 사용합니다. <!-- ACCS-2359 -->

### 온라인으로 처리 후 결제 환불

이제 송장에서 대변 메모를 만들 때 처리 중지 결제 방법에 **[!UICONTROL Refund Online]** 단추가 표시됩니다. 결제 방법에 대해 표시하려면 결제 방법의 `custom_config`에 `{"key": "allow_online_refunds", "value": "true"}`을(를) 추가하십시오. <!-- ACCS-2200 -->

새로운 동기 `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` 웹후크는 Commerce에서 환불이 온라인인지 오프라인인지를 포함하여 대변 메모를 저장하기 전에 결제 앱으로 환불 세부 정보를 보냅니다. 앱에서 환불을 거부하거나 Commerce에서 내부 메모로 추가한 `comment`을(를) 반환할 수 있습니다. [처리되지 않은 결제 환불](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds)을 참조하세요.

### 관리자 주문 생성을 위해 비교된 제품 검색

새 [관리자 REST 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists)은 고객의 비교 제품을 반환하므로 [!DNL Admin UI SDK]&#x200B;(으)로 빌드된 사용자 지정 주문 만들기 페이지에서 해당 제품을 장바구니에 추가할 수 있습니다.

* `GET /V1/customers/:customerId/compare-list/items`이(가) 고객의 비교 목록에 있는 제품을 반환합니다. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items`은(는) 최근에 비교한 고객의 제품을 반환합니다. <!-- ACCS-2332 -->

`createCompareList`, `addProductsToCompareList` 및 `assignCompareListToCustomer` GraphQL 돌연변이는 이제 로그인한 고객에 대해 최근에 비교한 제품을 기록하므로 이러한 제품은 관리자 만들기 순서에도 표시됩니다. <!-- ACCS-2333 -->

이 기능을 사용하려면 [보고서를 사용](https://experienceleague.adobe.com/ko/docs/commerce-admin/config/general/reports)해야 합니다. [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options]&#x200B;(으)로 이동하여 다음 설정을 확인하십시오.

* **[!UICONTROL Enable Reports]**&#x200B;을(를) **[!UICONTROL Yes]**(으)로 설정
* **[!UICONTROL Enable "Add Product To Compare List" Report]**&#x200B;을(를) **[!UICONTROL Yes]**(으)로 설정

### 개별 쿠폰에 대한 만료 날짜 설정

특정 쿠폰을 사용하는 장바구니 가격 규칙은 이제 [각 쿠폰 코드에 대한 만료 날짜](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates)를 설정할 수 있습니다. <!-- CCSAAS-5883 -->

쿠폰 만료 날짜를 사용하려면 장바구니 가격 규칙에서 **[!UICONTROL Use individual coupon expiration dates]**&#x200B;을(를) 켜세요. 이 옵션은 쿠폰 코드를 자동 생성하지 않는 [!UICONTROL Specific Coupon] 규칙에 사용할 수 있습니다.

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 이제 회사 주소 REST API가 `GET`개의 응답에서 `is_default`을(를) 반환하고 주소를 만들거나 업데이트할 때 이를 수락합니다. <!-- USF-4552 -->

* 이제 `addProductsToRequisitionList` GraphQL 돌연변이로 인해 제품을 추가하기 전에 요청 목록이 고객에 속해 있는지 확인합니다. <!-- CCSAAS-5854 -->

* B2B 회사 REST API가 성공적인 응답을 반환하는 동안 회사 이름과 거리 주소를 잘랐던 문제를 해결했습니다. 이제 회사 이름은 최대 255자를 지원합니다. <!-- CCSAAS-5581 -->

* REST API를 통해 범주를 이동하면 성공했지만 범주를 올바른 위치에 배치하지 못하는 문제가 해결되었습니다. <!-- ACCS-2203 -->

* 주소 유효성 검사 웹후크에서 반환된 오류를 포함한 주소 유효성 검사 오류가 일반 &quot;주소 저장 실패&quot; 메시지로 대체되는 문제를 해결했습니다. <!-- CEXT-7068 -->

* `company.addresses.items.custom_attributes`이(가) GraphQL 응답에서 빈 배열을 반환하는 문제를 해결했습니다. <!-- USF-4541 -->

* 새로 생성된 회사의 기본 사용자 역할에 회사 주소를 볼 수 있는 권한이 포함되지 않던 문제를 수정했습니다. <!-- USF-4556 -->

* 관리자 사용자가 판매자의 지원 구매 세션을 종료한 후 고객이 로그인할 수 없는 문제를 해결했습니다. <!-- USF-4160 -->

* 재고 및 가격 경고 이메일의 제품 링크가 잘못된 URL을 사용할 수 있는 문제를 해결했습니다. <!-- ACCS-2347 -->

* [!DNL Commerce Admin]에서 웹후크를 편집하거나 삭제하지 못하는 문제가 해결되었습니다. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 12월 - 릴리스 #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 12월 2일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 사용자 정의 이메일 사본 보내기

이제 [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) REST 끝점이 선택적 `ccEmails` 및 `bccEmails` 배열을 수락하여 추가 수신자에게 전자 메일의 복사본을 보냅니다. <!-- ACCS-2225 -->

### REST를 통해 재고 출처 지정

다음 새 관리 REST 끝점은 [소스 지정](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) 및 가용성 기능을 제공합니다. <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` 및 `PUT /V1/carts/:cartId/nominated-sources`이(가) 각 장바구니 항목에 대해 지정된 인벤토리 원본을 읽고 설정합니다.
* `GET /V1/inventory/source-availability`이(가) 저장소에 대한 소스당 가용성을 반환합니다.
* `GET /V1/inventory/stock-availability`이(가) 스토어에 대한 재고 수준의 판매 가능 수량을 반환합니다.

### 사용자 지정 장바구니 항목 가격 재설정

이제 항목을 삭제하고 다시 추가하지 않고 장바구니 항목에서 [사용자 지정 가격](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)을 제거할 수 있습니다. `PUT /V1/carts/:cartId/items/:itemId` 요청에서 `reset_custom_price` 확장 특성을 `true`(으)로 설정합니다. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### 할인에서 장바구니 항목 제외

이제 `POST /V1/carts/:quoteId/items` 및 `PUT /V1/carts/:cartId/items/:itemId` 요청에서 `apply_discounts` 확장 특성을 `false`(으)로 설정하여 장바구니 가격 규칙 할인에서 개별 장바구니 항목을 제외할 수 있습니다. <!-- ACCS-2190 -->

### 고객 위시리스트 가져오기

다음 새 REST 끝점을 사용하면 [고객 희망 목록](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists)을 검색할 수 있습니다. <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists`이(가) 고객의 위시리스트를 반환합니다.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items`이(가) 저장된 제품 옵션과 함께 위시리스트에 있는 항목을 반환합니다.

### 세금 사용자 정의 수수료

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` 웹후크에서 반환된 사용자 지정 수수료는 이제 과세 목적으로 `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` 웹후크에 코드가 `oope_custom_fee_<fee code>`인 항목으로 전송됩니다. <!-- ACCS-2274 -->

### 관리자에서 이벤트 및 웹후크 검색

[!DNL Commerce Admin]의 **[!UICONTROL Events List]**([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) 및 **[!UICONTROL Webhooks List]**([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) 페이지에 다시 디자인되고 검색 가능한 레이아웃이 있습니다. 모듈, 이벤트 또는 웹후크 이름으로 검색하고 목록 옆에 있는 창에서 페이로드 스키마(필드 이름 및 유형)를 볼 항목을 선택하고 해당 스키마를 JSON으로 복사할 수 있습니다. <!-- CEXT-6999 -->

### 상점 등록 중 회사 주소록 설정 적용

[`createCompany` GraphQL 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings)이(가) 이제 회사를 만들 때 회사 주소록 설정(`address_book_enabled` 및 `custom_shipping_address_enabled`)을 적용하는 선택적 `config` 입력을 허용합니다. <!-- USF-4527 -->

이 옵션은 기본적으로 비활성화되어 있습니다. 활성화하려면 [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General]&#x200B;(으)로 이동하고 **[!UICONTROL Allow Company Configuration on Storefront Registration]**&#x200B;을(를) **예**(으)로 설정합니다. 이 필드는 **[!UICONTROL Allow Company Registration from the Storefront]**&#x200B;이(가) **예**(으)로 설정된 경우에만 나타납니다.

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 선택적 설정을 사용하여 `collect_taxes` 웹후크에 대한 반복된 호출을 줄일 수 있습니다. Adobe Commerce 고객 성공 관리자에게 문의하여 활성화하십시오.

* 이제 `collect_taxes` Webhook 페이로드에는 각 항목에 대한 `is_virtual`과(와) 동적 가격 번들의 하위 항목에 대한 `parent_code`이(가) 포함됩니다. <!-- CEXT-7035, CEXT-7049 -->

* `addProductsToCart` GraphQL 돌연변이가 웹후크에서 반환된 항목 가격 대신 새 항목의 원래 가격을 반환할 수 있는 문제를 해결했습니다. <!-- CEXT-7019 -->

* `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` 웹후크에서 처리 중이 아닌 배송 운송업체에서 제공한 요금을 제거하지 않는 문제가 해결되었습니다. <!-- ACCS-2251 -->

* 사용자 지정 특성을 사용할 때 `observer.rma_save_before` 웹후크의 변경 내용이 REST를 통해 저장되지 않는 문제를 해결했습니다. <!-- CCSAAS-5728 -->

* 관리자가 협상 가능한 견적을 만든 후 404 오류를 반환하는 문제가 해결되었습니다. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 11월 - 릴리스 #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 11월 18일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 제품 리뷰

이제 [!DNL Adobe Commerce as a Cloud Service]에 대해 [제품 리뷰](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews)을 사용할 수 있습니다. <!-- ACCS-2277, ACCS-432 -->

제품 리뷰는 기본적으로 비활성화되어 있습니다. 검토를 사용하려면 [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews]&#x200B;(으)로 이동하고 [!UICONTROL Use System Value] 확인란의 선택을 취소한 다음 [!UICONTROL Enabled]을(를) **예**(으)로 설정하십시오.

[`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) GraphQL 쿼리를 사용하여 리뷰를 검색하고 [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review) 돌연변이를 사용하여 리뷰를 만드십시오.

### 사용자 지정 속성

이 릴리스에서는 사용자 지정 특성을 처리하기 위한 몇 가지 새로운 REST 및 GraphQL 기능이 도입되었습니다.

* **신용 메모**
  * 이제 `GET /V1/creditmemos` REST 끝점이 사용자 지정 특성 값으로 크레딧 메모를 필터링할 수 있습니다. 검색 조건에 `custom_attributes.<code>` 필드 이름을 사용하십시오(예: `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`). <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

* **주문**
  * 새 `POST /V1/orders/:orderId/customAttributes` REST 끝점은 기존 주문에서 사용자 지정 특성을 추가하거나 업데이트합니다. <!-- ACCS-2137 -->
* **반환**
  * 반품 상품 승인(RMA)은 이제 반품 품목 외에 반품 자체에 대한 사용자 정의 속성을 지원합니다. <!-- CEXT-6925 -->
    * `/V1/returns` REST 끝점은 저장하고 반환 시 `custom_attributes`을(를) 반환합니다.
    * GraphQL `Return` 형식에 `custom_attributes` 필드가 포함되어 있습니다.
  * 반환에 `return_address` 사용자 지정 특성이 있는 경우 Commerce은 구성된 반환 주소 대신 해당 주소를 사용합니다. `/V1/returns` REST 끝점 또는 `observer.rma_save_before` 웹후크를 통해 이 특성을 설정할 수 있습니다. <!-- ACCS-2184 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* `PUT /V1/system/config` REST 끝점을 통해 [!DNL AEM Assets] 통합 설정을 저장해도 제품 이미지가 동기화되지 않는 문제를 해결했습니다. <!-- ACCS-2282 -->

* 여러 인벤토리 소스가 활성화된 경우 무료 선물 카트 가격 규칙의 선물 SKU 선택기가 열리지 않는 문제를 해결했습니다. <!-- ACCS-2208 -->

* B2B 구매자가 회사의 공유 카탈로그에서 제품을 제거할 때 상점에서 배송된 제품을 반품할 수 없는 문제를 해결했습니다. <!-- ACCS-2283, AC-19727 -->

* 고객이 추가 &quot;회사에 연결되었습니다&quot; 이메일을 수신하는 문제가 수정되었습니다. <!-- ACCS-2292, ACCS-856 -->

* 이제 협상 가능한 견적 및 견적 템플릿에 판매자 이름과 구매자 이름이 포함된 `created_by` GraphQL 필드가 포함됩니다. <!-- USF-4511 -->

* `POST /V1/customers` REST 끝점이 400 오류를 반환하는 문제를 해결했습니다. <!-- CCSAAS-5786 -->

* 고객을 저장하면 변경되지 않은 주소가 더 이상 다시 저장되지 않습니다. <!-- CCSAAS-5599 -->

* [!UICONTROL Manage Stock]이(가) 꺼진 동일한 제품에 대한 동시 주문이 실패할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5778, ACP2E-5457 -->

* 인보이스 발행 수량 전체를 환불했을 때 `POST /V1/invoice/:invoiceId/refund` REST 끝점에서 오류가 반환되던 문제를 수정했습니다. <!-- CCSAAS-5794, AC-16056 -->

* `GET /V1/products` REST 끝점의 성능이 향상되었습니다. <!-- CCSAAS-4664 -->

* 제품 CSV 가져오기는 이제 파일 이름 확장명으로 끝나지 않는 이미지 URL을 지원합니다. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 11월 - 릴리스 #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 11월 10일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 장바구니에 제품을 추가할 때 사용자 지정 특성 적용

이제 `CartItemInput.custom_attributes` 필드에 키/값 쌍의 배열을 지정하여 [`addProductsToCart` 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products)이(가) 있는 장바구니 항목에 사용자 지정 특성을 적용할 수 있습니다. <!-- ACCS-1980 -->

### 반환 항목 속성 변경

새 `observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)을(를) 사용하면 반환이 저장되기 전에 반환 및 해당 항목을 읽은 다음 특성 값을 수정할 수 있습니다. <!-- ACCS-2062 -->

* 페이로드에는 [!DNL Commerce Admin], REST 또는 `requestReturn` GraphQL 돌연변이를 통해 반환이 만들어지는 경우와 같이 저장에서 항목을 만들거나 편집할 때 반환 항목이 포함됩니다.
* 웹후크는 반환 저장의 일부로 실행됩니다. 필요한 웹후크가 실패하면 반환이 저장되지 않습니다.

### 발송에서 품목 제외

새 `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)을(를) 사용하면 타사에서 이행하는 항목과 같은 주문 항목을 새 배송에서 제외할 수 있습니다. <!-- ACCS-2088 -->

### 배송 주소 포함

`POST /V1/orders` 및 `PUT /V1/orders/create` REST 끝점을 통해 만들어진 새 비가상 주문에는 이제 [배송 주소](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders)가 필요합니다. 배송 주소가 없는 요청은 HTTP 400 오류를 반환합니다. 이 변경 사항은 배송 정보가 없는 주문이 주문 이메일 실패를 유발하는 것을 방지합니다. <!-- CCSAAS-5351 -->

운송 주소 없이 주문을 생성하려면

* 주문에 디지털 제품만 포함된 경우 `is_virtual`을(를) `1`(으)로 설정합니다.
* `PUT /V1/carts/:cartId/order` 끝점을 사용하여 장바구니에서 주문을 합니다.

### [!DNL AEM Assets]개 범주 이미지 검색

이제 `CategoryInterface` 및 `CategoryTree` GraphQL 형식에 [!DNL AEM Assets]에서 할당된 범주 이미지를 반환하는 [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) 필드가 포함됩니다. <!-- ACCS-2180 -->

### 고객 스토어 신용 잔액 검색

새 [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) REST 끝점이 고객의 스토어 크레딧 잔액을 반환합니다. 이 끝점에는 [!UICONTROL Manage Store Credit Balances] 권한이 필요합니다. <!-- CCSAAS-5274 -->

### 송장 항목 행 합계 검색

이제 [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) GraphQL 형식에 송장 항목에 대해 저장된 행 소계를 반환하는 `row_total` 필드가 포함됩니다. <!-- USF-4460 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* GraphQL 제품 쿼리에서 이미지 역할 없이 [!DNL AEM Assets] 제품 이미지가 반환되던 문제를 해결했습니다. 이 수정 전에 내보낸 제품에 대한 이미지 역할을 복원하려면 [제품 데이터 피드를 다시 동기화](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)하십시오. <!-- ACCS-2180 -->

* 주문 항목에 사용자 지정 옵션이 있을 때 GraphQL 주문 응답의 `selected_options`에서 색상 또는 크기와 같이 구성 가능한 제품 옵션이 누락되는 문제를 해결했습니다. <!-- CCSAAS-5722 -->

* 회사가 비활성화된 웹 사이트에서 회사 사용자에게 회사 주소록 규칙이 적용되는 문제를 해결했습니다. <!-- ACCS-2138 -->

* 배송 주소가 수정된 주문을 편집했을 때 `POST /V1/orders/:orderId/edit/start` REST 끝점에서 404 오류가 반환되던 문제를 해결했습니다. <!-- ACCS-2220 -->

* 선택적 반환 항목 사용자 지정 특성을 빈 값으로 보냈을 때 `requestReturn` GraphQL 돌연변이가 실패하는 문제를 해결했습니다. <!-- CCSAAS-5628 -->

* [!UICONTROL Update attributes] 대량 작업 후 제품이 삭제되면 재고 처리를 중지할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5713 -->

* 포기한 장바구니 미리 알림 이메일이 추가 미리 알림 이메일을 보낼 수 있는 문제를 해결했습니다. <!-- CCSAAS-5707 -->

* 가격 및 재입고 경고 이메일이 전송되지 않은 문제가 해결되었습니다. <!-- ACCS-2268 -->

* `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` 웹후크에서 `custom_attributes`을(를) 생략할 수 있는 문제가 해결되었습니다. <!-- CEXT-6870, CEXT-6959 -->

* 프로세스 외부 합계 수집기를 사용할 때 `addProductsToCart` GraphQL 돌연변이가 오류를 반환할 수 있는 문제를 해결했습니다. <!-- ACCS-2263, CEXT-6986 -->

* 구성 가능한 제품이 장바구니에서 삭제된 후 GraphQL 장바구니 쿼리 및 돌연변이가 오류를 반환할 수 있는 문제를 해결했습니다.<!-- CCSAAS-5721 -->

* 저장된 주소가 많은 고객을 저장하거나 검색하는 데 시간이 걸릴 수 있는 문제를 해결했습니다. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 10월 - 릴리스 #3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 10월 28일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 주석 이메일 순서를 지정하는 사용자 정의 변수 추가

이제 `observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)을(를) 사용할 수 있습니다. 이메일이 렌더링되기 전에 주문 주석 이메일에 템플릿 변수를 추가하거나 변경할 수 있습니다. <!-- ACCS-2087 -->

### 저장소 신용 환불

[`POST /V1/creditmemo/refund` REST 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit)은(는) 이제 고객의 스토어 크레딧으로 대변 메모의 전부 또는 일부를 환불하는 선택적 `extension_attributes.refund_to_store_credit_amount` 필드를 수락합니다.<!-- ACCS-2068 -->

두 개의 [새 관리자 역할 권한](https://experienceleague.adobe.com/ko/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) 저장소 크레딧에 대한 액세스 제어: <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### 트랜잭션 이메일 보내기

이제 [!DNL Adobe I/O Events]에서 다음 이벤트를 구독하고 [!DNL App Builder]을(를) 사용하여 서드파티 이메일 플랫폼에서 트랜잭션 이메일을 보낼 수 있습니다. <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` - 고객에게 회사 할당 전자 메일이 전송됩니다. 페이로드에는 회사 및 고객 세부 사항이 포함됩니다.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` - 주문이 매장 내 픽업에 대한 준비됨으로 표시됩니다.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - 구매 주문이 거부되었습니다.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 새 주문, 송장 및 배송이 [!DNL Commerce Admin] 판매 그리드에 표시되는 데 더 오래 걸릴 수 있는 문제가 수정되었습니다. <!-- ACCS-2122 -->

* 제품을 저장하면 관련 제품의 판매 가능 수량이 0으로 설정될 수 있는 문제를 해결했습니다. <!-- ACCS-2139 -->

* 범주 할당이 없는 제품을 적절한 범주 권한 없이 GraphQL을 통해 장바구니에 추가할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5560 -->

* 범주를 이동하면 중복 범주가 생성될 수 있는 문제를 해결했습니다. <!-- MDEE-1473 -->

* `/V1/products/external-media` REST 끝점이 실패하는 문제가 해결되었습니다. <!-- ACCS-1776 -->

* `credit_comment` 필드가 비어 있지 않을 때 `PUT /V1/companyCredits/:id` REST 끝점이 400 오류를 반환하는 문제를 해결했습니다. 이제 주석이 저장됩니다. <!-- ACCS-2141 -->

* PHP 사용 중단, 알림 및 경고로 인해 더 이상 요청이 실패하지 않습니다. 이러한 메시지가 기록되고 요청이 완료됩니다. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 10월 - 릴리스 #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 10월 20일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### 사용자 정의 국가 지역 관리

새 [REST API 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions)을 사용하면 통합에서 기본 지역 데이터가 포함되지 않은 국가의 주 또는 도와 같은 사용자 지정 지역을 관리할 수 있습니다.

기본(시스템) 영역은 변경하거나 제거할 수 없습니다. 이러한 끝점에는 [!UICONTROL Manage Country Regions] 권한이 필요합니다. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` - 국가 지역을 나열하고 검색합니다.
* `POST /V1/directory/countries/:countryId/regions` - 단일 요청에서 최대 500개의 사용자 지정 영역을 만듭니다. 한 지역이라도 검증에 실패하면 영역이 생성되지 않습니다.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - 사용자 지정 영역을 업데이트합니다.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - 사용자 지정 영역을 삭제합니다.

### 고객 주소 이벤트 구독

이제 통합은 [!DNL Adobe I/O Events]을(를) 통해 다음 이벤트를 구독하여 등록된 고객 주소록에 대한 변경 내용을 동기화할 수 있습니다. 게스트 체크아웃 주소는 이러한 이벤트를 트리거하지 않습니다. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - 고객 주소가 삭제되었습니다.
* `observer.customer_address_save_commit_after` - 고객 주소를 만들거나 업데이트합니다.

### 업로드되고 가져온 파일의 유효성 검사

이제 사전 서명된 업로드 URL을 요청할 때 선택적 SHA-256 체크섬을 제공할 수 있습니다. 파일을 업로드할 때 `x-amz-checksum-sha256` 헤더에 동일한 값을 보냅니다. <!-- ACCS-1464 -->

* GraphQL - `checksum_sha256` 필드를 [`initiateUpload` 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation)에 대한 입력으로 지정합니다.
* REST - `checksumSha256` 필드에 새 [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) 끝점을 사용합니다.

### 주문 편집 체인에서 주문 합계 보기

이제 `Customer` GraphQL 형식에는 주문 편집 체인의 모든 순서에서 집계된 합계를 반환하는 `chain_totals(filter: CustomerChainTotalsFilterInput)` 필드가 포함됩니다. `original_number`을(를) 사용하는 체인의 모든 주문 번호로 필터링합니다. `eq` 조건만 지원됩니다. 이 필드에서는 기본적으로 사용하지 않도록 설정된 `original_number` 순서 필터와 동일한 기능 플래그를 사용합니다. <!-- ACCS-1443 -->

[!DNL Commerce Admin]은(는) [!UICONTROL Order Chains] 표([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains])와 [!UICONTROL Order Chain Totals] 요약의 주문 편집 체인 전체에 통합된 합계를 표시할 수도 있습니다.

이러한 필드를 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### 재고 수준 가용성 확인

새 [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) GraphQL 쿼리는 최대 100개의 SKU에 대한 스톡 수준 가용성을 반환합니다. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>이 릴리스에는 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability) GraphQL 쿼리에 대한 변경 내용이 포함됩니다.
>
>* `is_saleable` 및 `backorder_message` 필드가 `sourceAvailability`에서 제거됩니다. 대신 `stockAvailability` 쿼리에서 요청하십시오.

### 제품 피드 재고 및 수량

이제 제품 피드는 `ac_inventory` 사용자 지정 제품 특성을 통해 재고 및 장바구니 수량 설정을 내보내고 `ac_tax_class` 및 `ac_attribute_set` 사용자 지정 제품 특성을 통해 설정된 세금 클래스 및 특성을 내보냅니다. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

이러한 외부 끝점이 변경되었으므로 [데이터 피드를 수동으로 다시 동기화](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)해야 합니다.


### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* [!DNL AEM Assets]이(가) 시각화 소유자일 때 GraphQL에서 카테고리 이미지가 반환되지 않던 문제를 해결했습니다. <!-- ACCS-1943 -->

* 범주를 만들 때 [!DNL AEM Assets]을(를) 사용할 때 오류가 반환되는 문제를 해결했습니다. <!-- CCSAAS-5562 -->

* 선물 레지스트리 공유 전자 메일이 전송되지 않는 문제를 해결했습니다. <!-- CCSAAS-5312 -->

* 배송세 제목을 요청할 때 `placeOrder` GraphQL 돌연변이가 오류를 반환할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5569 -->

* 속성 옵션에 삭제된 저장소에 대한 레이블이 있거나 레이블이 없는 경우 제품 피드 동기화가 중단될 수 있는 문제를 해결했습니다. <!-- ACCS-2097 -->

* 결제 승인 후 `PUT /V1/carts/:cartId/order`을(를) 통해 만든 장바구니에서 주문을 하지 못하는 문제를 해결했습니다. <!-- ACCS-2091, PAY-6857 -->

* [!DNL Commerce Admin]에서 고객의 장바구니에서 주문을 만들면 결제 승인 합계가 변경되고 고객의 상점 장바구니에서 주소가 제거될 수 있는 문제가 해결되었습니다. <!-- ACCS-2100 -->

* 동일한 장바구니에서 주문이 실행되는 동안 REST API를 통해 배송 할인을 적용하거나 제거하면 다시 시도 가능한 오류가 반환됩니다. <!-- ACCS-2077 -->

* 제품 저장 이벤트(`observer.catalog_product_save_commit_after` 및 `observer.catalog_product_save_after`)에는 이제 제품 링크가 추가, 업데이트 또는 제거될 때 현재 관련, 상향 판매 및 교차 판매 제품이 포함됩니다. <!-- ACCS-2049 -->

* 이제 `/V1/returns` REST 끝점이 사용자 지정 특성을 저장하고 반환합니다. <!-- CCSAAS-5588 -->

* `CartAddressInput` GraphQL 입력에 `telephone` 필드가 필요하여 체크아웃 시 배송 방법이 표시되지 않는 문제를 해결했습니다. <!-- ACCS-1944 -->

* 웹 사이트 시간대 대신 기본 시간대를 사용하여 날짜 범위가 있는 특별 가격을 내보내는 문제가 해결되었습니다. <!-- ACCS-2101 -->

* GraphQL을 통해 주문한 주문에 대해 배송 비용과 세금이 올바르게 상호 작용하지 않는 문제를 해결했습니다. <!-- ACCS-1995 -->

* 웹 사이트 범위에서 [!UICONTROL Company] 및 [!UICONTROL Shared Catalog]을(를) 활성화하지 못하는 문제가 해결되었습니다. <!-- ACCS-1999 -->

* 하위 제품에 구성 가능한 속성에 대한 빈 값이 있을 때 구성 가능한 일부 제품의 카탈로그 동기화가 중지되는 문제를 해결했습니다. <!-- ACCS-2107 -->

* 항목의 조건, 해결 방법 또는 이유가 설정되지 않은 경우 반환된 항목이 나열되지 않고 [!UICONTROL New Return] 전자 메일을 보낼 수 있는 문제가 해결되었습니다. <!-- CCSAAS-5585 -->

* 입력 유형이 없는 범주 특성이 있는 저장소에 대해 [!DNL Commerce Admin]의 [!UICONTROL Catalog] > [!UICONTROL Categories] 페이지를 로드하지 못하던 문제를 해결했습니다. <!-- CCSAAS-5582 -->

* [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]에서 [!UICONTROL Global] 범위를 열 수 없는 문제를 해결했습니다. <!-- CCSAAS-5583 -->

* 제품 가격 또는 상태를 편집할 권한이 없는 관리자 사용자가 [!UICONTROL Add Product] 페이지를 열 수 없는 문제를 해결했습니다. <!-- CCSAAS-5584 -->

* 다중 스토어 모드에서 세율 양식을 열지 못하는 문제가 해결되었습니다. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 10월 - 릴리스 #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 10월 7일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 배송 요금 웹후크에서 회사 세부 정보에 액세스

이제 `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` Webhook 페이로드에 장바구니의 `company_id` 및 회사 사용자 지정 특성이 포함되어 있으므로 [!DNL App Builder] 배송 통합에서 [!DNL Commerce]을(를) 호출하지 않고도 무료 배송과 같은 자격 조건을 결정할 수 있습니다. Webhook의 [!UICONTROL Hook Fields] 구성에서 `rateRequest.company` 필드를 매핑합니다. <!-- CCSAAS-5485 -->

### REST에서 카탈로그 가격 규칙 관리

새로운 [REST API 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules)을 통해 통합에서 프로그래밍 방식으로 [카탈로그 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)을 관리하고 검색할 수 있습니다. <!-- ACCS-1621 -->

다음 끝점은 관리 카탈로그 가격 규칙 화면도 보호하는 `Magento_CatalogRule::promo_catalog` 권한으로 보호됩니다. 이 끝점을 사용하려면 관리자 또는 통합 수준 액세스 권한이 필요합니다.

* `GET /V1/catalogPriceRules/metadata` - 연산자 및 값 원본과 함께 허용되는 할인 작업 및 조건 특성을 검색합니다.
* `GET /V1/catalogPriceRules/search` - 표준 searchCriteria(필터, 정렬, 페이징)를 사용하는 목록 및 검색 규칙입니다.
* `GET /V1/catalogPriceRules/:ruleId` - 전체 조건 트리를 포함하여 하나의 규칙을 가져옵니다.
* `POST /V1/catalogPriceRules` - 규칙을 만듭니다.
* `PUT /V1/catalogPriceRules/:ruleId` - 규칙을 업데이트합니다. 변경할 필드만 보냅니다.
* `DELETE /V1/catalogPriceRules/:ruleId` - 규칙을 삭제합니다.

### reCAPTCHA를 사용하여 사전 서명된 업로드 보호

이제 사전 서명된 파일 업로드를 보호하기 위해 [`initiateUpload` GraphQL 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload)에 대한 [!DNL Google reCAPTCHA] 유효성 검사가 필요할 수 있습니다. [!DNL Admin]에서 이 설정을 사용하려면 [!UICONTROL **스토어**] > [!UICONTROL **구성**] > [!UICONTROL **보안**] > [!UICONTROL **Google reCAPTCHA Storefront**]&#x200B;에서 [!UICONTROL **사전 서명된 업로드에 대해 활성화**]&#x200B;로 이동합니다. <!-- CCSAAS-5490 -->

### REST를 사용한 반환에 대한 사용자 지정 특성 만들기

`/V1/returns` REST API 끝점은 RMA(Return on Return) 항목을 수락하므로 Order Management 시스템과 같은 백엔드 통합은 상점 첫 번째 GraphQL API를 사용하지 않고 반환 필드를 동기화할 수 있습니다.

`/V1/media/initiate-upload` 및 `finish-upload` 흐름의 키로 파일 및 이미지 특성 값을 설정합니다. <!-- CCSAAS-5502 -->

### 게스트 회사 등록 제한

새 구성 옵션을 사용하면 인증되지 않은 게스트 고객이 `createCompany` GraphQL 돌연변이를 통해 상점에서 회사를 등록하지 못하도록 할 수 있습니다.

이 옵션은 [!DNL Commerce Admin]에서 사용할 수 없습니다. 활성화하려면 [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API 끝점을 사용하여 `btob/company/restrict_guest_company_registration` 구성 플래그를 `1`(으)로 설정하십시오.

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

활성화하면 [!DNL Commerce]이(가) `createCompany` 돌연변이와 `isCompanyEmailAvailable` 쿼리 모두에서 게스트 호출자를 차단합니다. <!-- ACCS-1823 -->

### GraphQL을 통해 주문 감사

이제 `CustomerOrdersFilterInput` GraphQL 입력 개체에서 주문 편집 체인의 모든 주문 번호를 필터링할 수 있는 `original_number` 필드를 지원합니다. 응답은 REST의 `order_original_id` 필터와 일치하는 원본 순서와 이후 편집에서 만든 모든 주문을 단일 체인으로 반환합니다. <!-- ACCS-1442 -->

이 기능을 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### 일자 및 시간별 카탈로그 가격 규칙 예약

이제 [카탈로그 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)의 하루 중 시간을 [!DNL Commerce Admin]에 시작하거나 종료하도록 설정할 수 있습니다. <!-- ACCS-1762 -->

### 관리 REST API를 통해 사용자 지정 배송 할인 적용

이제 장바구니 가격 규칙에 맞지 않는 경우 관리자 REST API를 통해 장바구니에 임의 [배송 할인](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts)을 적용할 수 있습니다.

`POST /V1/carts/:cartId/shipping-discount`을(를) 사용하여 할인을 설정합니다. 이 끝점을 사용하려면 관리자 또는 통합 수준 액세스 권한이 필요합니다. <!-- ACCS-1156 -->

### 사용자 지정 가격으로 장바구니 항목 추가

이제 표준 추가 또는 업데이트 장바구니 항목 REST 끝점(`POST /V1/carts/:cartId/items` 및 `PUT /V1/carts/:cartId/items/:itemId`)에 `custom_price` 확장 특성을 추가하여 장바구니 항목[&#128279;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)에 대한 사용자 지정 가격을 설정할 수 있습니다. 사용자 지정 가격을 설정하려면 관리자 또는 통합 토큰을 제공해야 합니다. 동적 가격이 적용된 번들 제품과 같이 음수 가격 또는 지원되지 않는 제품 유형의 요청은 거부됩니다. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

`GET /V1/carts/:cartId` 및 `GET /V1/carts/:cartId/items` 끝점도 `custom_price` 값을 반환합니다.

### 관리자가 제작한 카트를 상점 앞 카트와 분리

기본적으로 비활성화되어 있는 옵트인 기능은 관리자 및 통합이 REST API를 통해 만들 수 있는 카트를 고객의 활성 상점 카트와 분리합니다. 활성화되면 `POST /V1/customers/:customerId/carts`은(는) 항상 관리자 및 통합 호출자가 장바구니의 상점 장바구니를 변경하지 않고 장바구니 REST 끝점을 통해 관리할 수 있는 새 비활성 장바구니를 만듭니다. <!-- ACCS-1153 -->

활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

### 서드파티 플랫폼을 통해 트랜잭션 이메일 보내기

새 이벤트를 사용하면 [!DNL Salesforce Marketing Cloud]과(와) 같은 서드파티 이메일 플랫폼에서 [!DNL App Builder]을(를) 통해 트랜잭션 이메일을 보낼 수 있습니다. [!DNL Adobe I/O Events]을(를) 통해 다음 이벤트 구독: <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` - 스토어 크레딧 잔액이 저장되었습니다. `notify_by_email`이(가) `1`인 구독 규칙을 추가하여 스토어 크레딧 알림 이메일당 하나의 이벤트를 수신합니다.
* `observer.giftcard_item_email_send_after` - 주문 항목에 대한 기프트 카드 전자 메일이 전송됩니다. 페이로드에는 해당 항목에 대한 모든 기프트 카드 코드가 포함됩니다.
* `plugin.customer.api.account_management.activate` - 고객이 계정을 확인합니다.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - 협상 가능한 견적이 거부되었습니다.

### 벌크 API 제한

이제 [Bulk API](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints)에서 요청당 최대 엔터티 수를 적용합니다. 제한을 초과하는 요청은 오류를 반환합니다. [구성 참조](https://experienceleague.adobe.com/ko/docs/commerce-admin/config/general/bulk-api)의 구성할 수 없는 [!UICONTROL Maximum Entities Per Bulk Request] 필드에 제한이 표시됩니다. 자세한 내용은 [API 보안](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints)을 참조하십시오. <!-- ACCS-703 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 이제 `on`(으)로 설정된 Adobe I/O Runtime `X-OW-EXTRA-LOGGING` 헤더가 포함된 웹후크를 만들거나 편집할 때 [!DNL Commerce Admin]에 경고가 표시됩니다. 이 헤더는 디버깅을 위한 것이며 프로덕션에서 권장되지 않습니다. <!-- CCSAAS-5486 -->

* 사전 서명된 S3 업로드 URL을 통해 업로드된 파일에는 이제 맬웨어에 대한 추가 검사가 있습니다. <!-- ACCS-1463 -->

* 제품에 대해 판매 가능 수량이 과소 보고되어 장바구니 추가, REST 및 GraphQL 스톡 확인을 잘못 차단할 수 있는 문제를 해결했습니다. <!-- ACCS-1908 -->

* [!DNL Commerce Admin] 고객 그리드에 회사에 속한 B2B 고객에 대해 중복 행이 표시되는 문제가 해결되었습니다. <!-- ACCS-1143 -->

* [!DNL AEM Assets] 통합 구성을 저장해도 테넌트가 등록되지 않는 문제를 해결했습니다. <!-- ACAP-1317 -->

* 특별 가격이 만료 날짜를 초과할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5499 -->

* 보류 중인 반환에 대해 [!UICONTROL Return Items] 그리드를 로드하지 못하는 문제가 해결되었습니다. <!-- CCSAAS-5514 -->

* 장바구니에 품절 항목이 포함되어 있을 때 장바구니 가격 또는 합계를 요청하면 오류가 반환될 수 있는 문제를 해결했습니다. <!-- CEXT-6776 -->

* 누락된 SKU를 찾으려고 할 때 인벤토리 소비자가 메시지 큐를 압도하는 문제를 해결했습니다. <!-- ACCS-1976 -->

* 이제 `customerDownloadableProducts` GraphQL 쿼리가 외부 URL로 구성된 다운로드 가능한 제품에 대한 파일 메타데이터를 반환하므로 상점 측에서 파일 형식과 에셋을 열거나 다운로드할지 여부를 결정할 수 있습니다. <!-- ACCS-1735 -->

* 이제 `sourceAvailability` GraphQL 쿼리가 B2B 공유 카탈로그 및 범주 권한을 적용하므로 구매자는 볼 수 있는 제품에 대해서만 소스당 재고를 받습니다. <!-- ACCS-1888 -->

* 고객이 환영 이메일 링크에서 암호를 설정할 수 없고 새로 만든 고객이 [!DNL Commerce Admin] 고객 그리드에 나타나지 않는 문제를 해결했습니다. <!-- ACCS-1979 -->

* 주문 편집 REST API를 통해 편집된 주문이 잘못된 가격으로 품목을 저장할 수 있는 문제를 해결했습니다. <!-- ACCS-1982 -->

* 회사 공유 카탈로그에서 제거된 제품이 상점 앞에 계속 표시되며 장바구니에서 자동으로 삭제되는 문제를 해결했습니다. <!-- CCSAAS-5544 -->

* 고객 그룹에 거부된 범주의 공유 카탈로그 제품이 상점 첫 화면에 표시되었지만 장바구니에 추가할 수 없는 문제를 해결했습니다. 이제 범주 거부 권한이 공유 카탈로그 멤버십보다 우선합니다. <!-- CCSAAS-5549 -->

* GraphQL을 통해 주문하면 배송세 항목에 제목이 없을 때 오류가 반환되는 문제를 해결했습니다. <!-- CCSAAS-5552 -->

* `GET /V1/customers/:customerId/companyRoles` REST 끝점이 회사 관리자에 대한 빈 권한을 반환한 문제를 해결했습니다. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 9월 - 릴리스 #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목이 2026년 9월 22일에 프로덕션 환경에 추가되었습니다.

>[!BEGINSHADEBOX]

### 파일 및 이미지를 첨부하여 요청 반환

이제 고객은 상점 [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) GraphQL 돌연변이를 통해 반환 요청을 제출할 때 파일과 이미지를 업로드할 수 있습니다. [`initiateUpload` 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation)을(를) 사용하여 파일을 업로드한 다음 반환된 키를 반환 항목 사용자 지정 특성에 할당합니다. <!-- CCSAAS-5410 -->

### 인벤토리 소스 모양 제어

이제 각 인벤토리 소스에는 [!DNL Commerce Admin]의 [소스 편집 페이지](https://experienceleague.adobe.com/ko/docs/commerce-admin/inventory/sources/sources-add)에서 [!UICONTROL **Storefront에 표시**] 토글이 포함됩니다([!UICONTROL **Stores**] > [!UICONTROL **인벤토리**] > [!UICONTROL **소스**]). [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL 쿼리는 표시되는 것으로 플래그가 지정된 소스에 대해서만 재고 정보를 반환합니다. 소스는 기본적으로 숨겨집니다. <!-- ACCS-1645 -->

### 복수 출처 출하 안내

이제 주문에 다른 인벤토리 소스로 지정된 항목이 포함되어 있으면 [!DNL Commerce Admin] [!UICONTROL **Source 선택**] 페이지에서 각 항목에 대한 적절한 원본을 선택하는 방법을 자동으로 안내합니다. <!-- ACCS-1832 -->

### 상점 이름에 대한 쿼리 소스 가용성 세부 정보

이제 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL 쿼리가 상점 앞에 대한 추가 정보를 반환합니다.

* 각 소스에는 `name` 및 `is_pickup_location_active` 플래그가 포함되어 있으므로 상점 전면이 소스 이름을 표시하고 매장 내 활성 픽업 위치를 식별할 수 있습니다. <!-- ACCS-1614 -->

* 이제 `SourceAvailability` 형식에 `is_saleable` 및 `backorder_message` 필드가 포함되어 있으므로 상점 전면이 실제 재고 대신 실제 판매 가능성에 대해 [!UICONTROL Add to Cart]을(를) 표시할 수 있습니다. <!-- ACCS-1858 -->

### 고객 권한 검색

새 [!DNL Commerce] REST 끝점(`GET /V1/customers/:customerId/companyRoles`)이 고객에게 할당된 모든 회사 역할 및 권한을 반환합니다. 이제 GraphQL `CompanyBasicInfo` 형식에 `role_id`, `role_name` 및 권한 데이터도 포함되어 있으므로 통합은 단일 요청으로 연결된 모든 계정에서 사용자의 회사 역할 할당을 검색할 수 있습니다. <!-- ACCS-1617 -->

### 인보이스 저장 웹후크 구독

`observer.sales_order_invoice_save_after` 웹후크를 사용하면 송장을 저장한 후 논리를 실행할 수 있습니다. <!-- CEXT-6706 -->

### 지정된 소스 정보 보기

주문에 지정된 인벤토리 원본이 있는 항목이 포함되어 있으면 [!DNL Commerce Admin]은(는) 이제 주문 보기 페이지와 배송 원본 선택 화면에서 해당 항목에 레이블을 지정하므로 판매자는 올바른 원본에서 주문을 이행할 수 있습니다. <!-- ACCS-941 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 장바구니 및 체크아웃 계층 가격 로드를 최적화하여 많은 수의 공유 카탈로그와 관련된 문제를 방지했습니다. <!-- ACCS-1150 -->

* 파일 속성 변경 사항이 적용되지 않던 문제를 수정했습니다. <!-- CCSAAS-5395 -->

* 제품 재정의 데이터가 일관되지 않을 수 있는 문제를 해결했습니다. <!-- ACCS-1844 -->

* 동시 REST API 요청으로 인해 간헐적으로 401 오류가 발생하는 문제가 해결되었습니다. <!-- CCSAAS-5417 -->

* 명시적인 시간이 설정되지 않은 경우 장바구니 가격 규칙의 시작 또는 종료 날짜가 예기치 않게 작동하는 문제가 해결되었습니다. <!-- ACCS-1856 -->

* 장바구니 가격 규칙이 존재하지 않는 시작 또는 종료 날짜를 수락하는 문제가 해결되었습니다. <!-- ACCS-1902 -->

* [!UICONTROL Catalog] 구성을 저장할 수 없는 문제를 해결했습니다. <!-- CCSAAS-5436 -->

* 가져오기 API(`POST /V1/import/json`)에 대한 동시 요청을 수행할 때 발생할 수 있는 문제를 해결했습니다. <!-- ACCS-1053 -->

* 판매 가능한 수량이 지정된 재고 출처가 있는 제품의 가용성을 초과 보고할 수 있는 문제를 해결했습니다. <!-- ACCS-1103 -->

* 주문 설명 API(`POST /V1/orders/{id}/comments`)가 대소문자 구분을 준수하지 않던 문제를 수정했습니다. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026년 9월 - 릴리스 #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 9월 8일에 프로덕션에 게시되었습니다.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service이 2.4.9로 업데이트됨

이제 [!DNL Adobe Commerce as a Cloud Service]에 [!DNL Adobe Commerce] 버전 2.4.9의 모든 변경 내용이 포함되어 있습니다.

자세한 내용은 [Adobe Commerce 2.4.9 릴리스 노트](https://experienceleague.adobe.com/ko/docs/commerce-operations/release/notes/adobe-commerce/2-4-9)를 참조하세요.

### REST API를 통해 샌드박스 및 프로덕션 구성 동기화

새 [`GET` 및 `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API 끝점을 사용하여 통합에서 다음을 포함한 Commerce 시스템 구성 값을 읽고 업데이트할 수 있습니다.

* 정보 저장
* 배송 및 세금 설정
* 결제 방법 설정
* B2B 및 회사 설정

이러한 끝점을 사용하면 관리자가 [!DNL Commerce Admin]을(를) 수동으로 다시 구성하는 대신 프로그래밍 방식으로 환경 간의 구성을 동기화할 수 있습니다. 샌드박스 환경에서 `GET /V1/system/config`을(를) 실행한 다음 이전에 검색된 샌드박스 구성을 사용하여 `PUT /V1/system/config`을(를) 실행하면 구성 변경 내용을 샌드박스에서 프로덕션으로 동기화할 수 있습니다. <!-- ACCS-607, CCSAAS-5346 -->

### GraphQL을 통해 인벤토리 가용성 쿼리

새 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL 쿼리는 하나 이상의 SKU에 대해 소스당 재고 가용성을 반환하므로 제품 및 범주 페이지와 같은 스토프라인은 각 재고 소스에 대한 정확한 재고 정보를 표시할 수 있습니다.

[Source당 **가용성 사용**](https://experienceleague.adobe.com/ko/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### GraphQL을 통해 영구 위시리스트 및 계정 공유 설정 읽기

이제 [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) GraphQL 쿼리가 `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` 및 `share_customer_accounts_scope` 구성 값을 반환하므로 상점이 지원 팀에 문의하지 않고도 판매자 영구 장바구니 및 위시리스트 설정에 액세스할 수 있습니다. <!-- USF-4051 -->

### 제품, SKU 또는 주문 ID로 고객 주문 검색

이제 [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) GraphQL 입력에서 제공하는 다른 필터와 함께 주문 번호, 항목 SKU 또는 항목 이름과 일치하는 선택적 `search` 필드를 지원합니다. <!-- USF-4290 -->

### API를 통해 사용자 정의 이메일 템플릿 업데이트 및 삭제

새 `PUT` 및 `DELETE` [사용자 지정 전자 메일](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) 템플릿 끝점을 사용하여 통합에서 사용자 지정 전자 메일 템플릿을 업데이트하고 삭제할 수 있습니다. <!-- CCSAAS-5091 -->

### REST API를 통해 제품 옵션 그룹 및 식별자 보기

이제 `GET /V1/products/:sku/options` REST 호출은 각 옵션에 대해 `group` 및 `option_uids` 필드를 반환하며 GraphQL을 통해 이미 사용 가능한 식별자와 일치합니다. <!-- ACCS-1370 -->

### 새 공유 카탈로그 이벤트

다음 공유 카탈로그 이벤트를 이제 [!DNL Adobe I/O Events]을(를) 사용하여 구독할 수 있습니다.<!-- ACCS-1532 -->

* 범주 할당(`observer.shared_catalog_assign_categories`)
* 범주 할당 해제(`observer.shared_catalog_unassign_categories`)
* 회사 할당(`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* 회사 할당 해제(`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* 회사 할당 취소 모두(`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* 공유된 카탈로그 저장(`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* 공유된 카탈로그 삭제(`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### 구매 주문, 견적 및 반품에 회사 주소 사용

이제 회사 주소록이 추가 B2B 워크플로우와 통합됩니다. 공유 주소록을 사용하는 회사에는 다음 위치에서 일관된 회사 범위 주소가 표시됩니다.

* 구매 주문
* 즉시 구매
* 선물 등록
* 순서 바꾸기
* 반품 및 RMA
* 인보이스
* 배송
* 대변 메모
* 협상 가능한 견적
* 견적 템플릿

GraphQL 돌연변이 및 REST 끝점을 포함한 자세한 정보는 [Storefront 호환성 B2B 패키지 변경 로그](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20)를 참조하십시오.

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### [!DNL AEM Assets]의 저장소 보기에서 이미지 숨기기

[!DNL AEM Assets] 통합은 이제 `hiddenStoreViews` 매개 변수를 지원하므로 가져온 이미지의 범위를 특정 저장소 보기에서 숨길 수 있습니다. 이를 통해 서로 다른 지역 또는 인구 통계학적 저장소에 서로 다른 제품 이미지를 표시할 수 있습니다. <!-- ACAP-1308 -->

### 웹 사이트 범위에서 PayPal 계정 온보드

판매자는 이제 [!DNL Commerce Admin]에서 직접 웹 사이트 범위에서 다른 PayPal 계정의 온보딩을 셀프서비스할 수 있습니다. 이제 결제 서비스 홈에 **웹 사이트의 다른 PayPal 계정 연결** 단추가 포함되어 있습니다. 이 단추는 결제 방법에 대한 관리자 구성 페이지로 리디렉션됩니다. 자세한 내용은 [웹 사이트의 다른 PayPal 계정 연결](https://experienceleague.adobe.com/ko/docs/commerce/payment-services/configure/connect-website-account)을 참조하십시오. <!-- PAY-6961 -->

### 무료 선물 카트 가격 규칙

[**무료 선물** 장바구니 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift)은(는) 이제 [!DNL Commerce Admin]에서 상점 앞에 사용할 수 있습니다.
<!-- AC-17678 -->

이 규칙을 사용하면 규칙 조건이 충족될 때 무료 선물 제품을 장바구니에 추가할 수 있습니다. 규칙에 선택이 필요한 경우, 쇼핑객은 구성 및 번들 선물 제품을 지원하는 새로운 [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift) GraphQL 돌연변이를 사용하여 선물 SKU를 선택할 수 있습니다.

### 일자 및 시간별 장바구니 가격 규칙 예약

이제 [장바구니 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information)을(를) [!DNL Commerce Admin]에 시작하거나 종료할 시간을 설정할 수 있습니다. 장바구니 가격 규칙 그리드는 예약된 시간을 표시하며 REST API는 규칙을 자정으로 설정하는 대신 `from_date` 및 `to_date`에 제출된 시간을 적용합니다. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### 주문 내역에 주문 편집 기록

>[!IMPORTANT]
>
>이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

이제 Commerce은 순서가 편집되면 사람이 읽을 수 있는 주석을 새 순서의 내역에 추가하여 대체된 순서와 관련하여 변경된 내용을 요약할 수 있습니다. <!-- ACCS-1157 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 등록된 고객의 이메일을 사용하여 게스트 주문을 할 때 발생할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5313 -->

* 반복된 데이터 내보내기 실행으로 인해 리소스 문제가 발생할 수 있는 문제를 해결했습니다. <!-- CCSAAS-5275 -->

* [!DNL AEM Assets] 통합에서 GraphQL 미디어 갤러리 레이블의 대체 문제를 해결했습니다. <!-- ACAP-1308 -->

* 체크아웃 렌더링에 영향을 줄 수 있는 [!DNL PayPal] SDK 매개 변수 문제를 해결했습니다. <!-- PAY-6961 -->

* 체크아웃 시 지원되지 않는 [!DNL Payment Services] 결제 방법이 나타날 수 있는 문제를 해결했습니다. <!-- PAY-6976 -->

* 공유 카탈로그 범주 및 회사 할당 이벤트와 같이 배열 값 필드가 있는 이벤트 페이로드에 예상 데이터 대신 빈 오브젝트가 포함될 수 있는 문제가 해결되었습니다. <!-- CEXT-6554 -->

* 검색 가능한 여러 고객 또는 고객 주소 속성을 구성하면 표시 오류가 발생할 수 있는 문제를 해결했습니다. 이제 고객 그리드에서 한도에 도달하면 알림을 보냅니다. <!-- CCSAAS-5303 -->

* 카테고리 데이터 내보내기 피드에서 카테고리 이미지 URL이 끊어진 문제를 해결했습니다. <!-- ACCS-1571 -->

* 서로 다른 공유 카탈로그에서 제품을 동시에 할당하거나 할당을 취소하면 간헐적으로 실패하는 문제를 해결했습니다. <!-- CCSAAS-5287 -->

* **검색 옵션에서 사용**&#x200B;을(를) 아니요로 설정하면 특성이 눈금 열로 표시되지만 16열 제한에 포함되지 않습니다. <!-- CCSAAS-5370 -->

* 관리자 탐색에 영향을 줄 수 있는 문제를 해결했습니다. <!-- CCSAAS-5232 -->

* 빈 장바구니에서 0이 아닌 합계를 보고할 수 있는 문제를 해결했습니다. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## 2026년 8월 - 릴리스 #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 8월 12일에 프로덕션에 게시되었습니다.

>[!BEGINSHADEBOX]

### 송장 지급에 대한 이벤트 구독

송장 지불이 기록되면 새 `observer.sales_order_invoice_pay` 이벤트가 표시되므로 통합에서 송장 상태 변경에 대해 폴링하는 대신 이벤트를 구독할 수 있습니다. <!-- CEXT-5983 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* GraphQL을 통해 고객의 지정된 회사를 가져오는 것이 느려질 수 있는 문제를 해결했습니다. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## 2026년 7월

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

다음 항목은 2026년 7월 28일부터 프로덕션 환경에서 사용할 수 있습니다.

>[!BEGINSHADEBOX]

### REST를 사용하여 주문 편집

>[!IMPORTANT]
>
>이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

새 [REST API 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)에서 [!DNL Commerce Admin] [!UICONTROL **순서 편집**] 기능을 복제하여 통합에서 프로그래밍 방식으로 순서를 편집할 수 있습니다.

| 방법 | 엔드포인트 | 설명 |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | 편집 가능한 새 장바구니에 주문을 복사하고 장바구니 ID를 반환합니다. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | 수정된 장바구니를 새 주문으로 제출하고 원래 주문을 취소합니다. |

`edit/start`을(를) 호출한 후 표준 장바구니 REST 끝점을 사용하여 반환된 장바구니를 수정한 다음 `edit/submit`을(를) 호출합니다. 신규 주문은 장바구니를 통해 대체하지 않는 한 최초 주문의 결제 방법을 상속하며, 취소된 최초 주문에 대한 연결된 대체품으로 생성됩니다. 두 끝점 모두 `Magento_Sales::actions_edit` ACL 리소스가 필요합니다. <!-- ACCS-1284 -->

### 회사별 주문 및 송장 필터링

이제 `GET /V1/orders` 및 `GET /V1/invoices` REST API 끝점이 `company_id` 및 `company_name`의 필터링을 지원하므로, B2B 통합을 통해 단일 요청으로 특정 회사에 대한 주문 또는 송장을 검색할 수 있습니다. <!-- ACCS-1111, CCSAAS-5076 -->

### 파일당 더 많은 쿠폰 코드 가져오기

파일별 벌크 쿠폰 가져오기 상한은 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만들어 조정할 수 있습니다. <!-- CCSAAS-5176 -->

### API를 통해 사용자 정의 이메일 템플릿 관리

다음의 새로운 REST API 끝점을 통해 통합에서 [사용자 지정 전자 메일 템플릿](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)을(를) 나열, 검색 및 만들 수 있습니다.

| 방법 | 엔드포인트 | 설명 |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | 각 템플릿의 ID, 코드, 제목 및 유형을 반환하여 사용자 정의 이메일 템플릿을 나열합니다. |
| `GET` | `/V1/custom-email/templates/{id}` | 본문 및 스타일을 포함한 단일 템플릿을 검색합니다. |
| `POST` | `/V1/custom-email/templates` | 사용자 정의 이메일 템플릿을 만들고 서버에서 할당한 ID를 반환합니다. |

ID를 수동으로 조회하는 대신 `POST /V1/custom-email/send` 끝점에 반환된 템플릿 ID를 사용하십시오.

모든 `custom-email` 끝점은 `Marketing > Communications > Email template` [역할 리소스](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources)에 액세스해야 합니다. <!-- CCSAAS-5089, CCSAAS-5090 -->

### REST API를 통해 전체 주문 시퀀스 관리

>[!IMPORTANT]
>
>이 기능은 실험적인 기능이며 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만들어 활성화해야 합니다.

새 [`orderChain` REST API 끝점](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)을 사용하면 통합에서 해당 ID를 사용하여 주문을 수정하고 편집된 주문의 전체 체인을 자동으로 해결할 수 있습니다.

| 방법 | 엔드포인트 | 설명 |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | 주문의 송장을 생성하여 주문 체인에서 송장할 품목을 해결합니다. |
| `POST` | `/V1/orderChain/{id}/cancel` | 체인의 현재 주문을 취소합니다. |
| `POST` | `/V1/orderChain/{id}/hold` | 주문을 보류하십시오. |
| `POST` | `/V1/orderChain/{id}/unhold` | 주문에서 보류를 제거합니다. |
| `POST` | `/V1/orderChain/{id}/emails` | 주문 이메일 알림을 보냅니다. |
| `POST` | `/V1/orderChain/{id}/comments` | 주문에 주석을 추가합니다. |
| `GET` | `/V1/orderChain/{id}/comments` | 주문 주석을 검색합니다. |
| `GET` | `/V1/orderChain/{id}/statuses` | 현재 주문 상태를 검색합니다. |

송장, 배송, 대변 메모 및 반품에 대한 필터링을 지원하는 `GET` 끝점은 이제 `order_original_id`별 필터링을 지원합니다. `order_original_id`(으)로 필터링하면 단일 주문뿐만 아니라 전체 주문 체인에 대한 세부 정보도 반환됩니다. 이 기능을 지원하는 예제 끝점은 `GET /V1/invoices`입니다. <!-- ACCS-1004, ACCS-1005 -->

### 사용자 지정 속성 값으로 순서 그리드 검색

>[!IMPORTANT]
>
>이 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만드십시오.

판매자는 이제 주문 사용자 지정 특성에 저장된 값으로 [!DNL Commerce Admin] 주문 그리드를 필터링할 수 있습니다. [!UICONTROL **사용자 지정 특성**] 필터는 순서 표 필터 행에서 사용할 수 있습니다.<!-- ACCS-923 -->

### 장바구니 항목에 지정된 인벤토리 소스 설정

새로운 `setNominatedSourceOnCartItems` GraphQL 돌연변이는 장바구니 항목에 특정 인벤토리 소스를 할당하여 매장 픽업(BOPI) 및 출고처 스토어와 같은 시나리오를 지원합니다. 돌연변이는 각각 `cart_item_uid`과(와) `source_code`을(를) 포함하는 `cart_id`과(와) 항목 목록을 수락하고 구조화된 오류 코드: `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` 또는 `SKU_SOURCE_CONFLICT`이(가) 있는 `rejected_items`을(를) 반환합니다. 장바구니의 각 SKU는 단일 지정 소스로 확인되며, null 또는 빈 `source_code`을(를) 전달하면 지정이 지워집니다. <!-- ACCS-932 -->

### 미리 알림 규칙과 일치하는 장바구니에 대한 이벤트 구독

전자 메일 미리 알림 규칙이 일치하는 논리를 실행하여 일치하는 장바구니에 대한 정보를 전달하면 새 `observer.reminder_matched_carts` 이벤트가 발생합니다. 통합은 기본 미리 알림 이메일에 의존하지 않고 이 이벤트를 구독하고 마케팅 플랫폼과 같은 외부 시스템에 데이터를 전달할 수 있습니다. <!-- CCSAAS-5173 -->

### 영역 또는 템플릿별로 트랜잭션 이메일 제외

새로운 [이메일 비표시](https://experienceleague.adobe.com/ko/docs/commerce-admin/config/services/email-suppression) 구성([!UICONTROL **스토어**] > [!UICONTROL **구성**] > [!UICONTROL **Adobe 서비스**] > [!UICONTROL **이메일 비표시**])을 사용하면 관리자가 [!DNL Commerce]에서 트랜잭션 이메일을 보내는 것을 선택적으로 중지할 수 있습니다. 기능 영역(고객 계정, Order Management, 반환, 체크아웃, 마케팅 또는 B2B)이나 정확한 템플릿 식별자 목록으로 이메일을 표시하지 않을 수 있습니다.<!-- ACCS-1025 -->

### 관리자에서 주문 수정 내역 보기

이제 [!DNL Commerce Admin] 주문 세부 사항 페이지에 원래 주문과 이후 편집을 통해 만든 모든 하위 주문을 포함하는 주문에 대한 전체 수정 시퀀스가 표시됩니다. 판매자는 주문 사이를 이동하고, 취소된 주문의 가시성을 전환하고, 시퀀스 보기 내에서 모든 관련 송장, 선적, 대변 메모 및 주문 설명을 액세스할 수 있습니다.<!-- ACCS-968 -->

>[!NOTE]
>
>이 기능을 활성화하려면 Adobe Commerce 고객 성공 관리자에게 문의하십시오.

### [!DNL AEM Assets]에서 동기화된 자산 보기

이제 [!DNL AEM Assets] 통합에는 필터링, 마지막 동기화 날짜와 같은 정렬 가능한 열 및 실패한 동기화에 대한 오류 세부 정보를 포함하여 동기화된 모든 자산의 자산 중심 목록 보기가 있는 [!UICONTROL **동기화 상태**] 페이지([!UICONTROL **스토어**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **동기화 상태**])가 포함됩니다.<!-- ACAP-1246 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 이제 로드 시간이 향상되고 시간 초과가 줄어들 가능성이 줄어들면서 큰 공유 카탈로그를 관리하기가 더 쉬워졌습니다. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* 구성 가능한 제품이 포함된 주문에 대해 납품을 생성할 때 발생하는 납품 생성 오류를 해결했습니다. <!-- ACCS-1095 -->

* 왼쪽 탐색 메뉴가 사라질 수 있는 [!DNL Commerce Admin]의 문제를 해결했습니다. <!-- ACCS-1035 -->

* 공유 카탈로그에서 할당 및 할당 해제 성능이 개선되었습니다. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* [!DNL AEM Assets] 통합 성능이 향상되었습니다. <!-- ACAP-1242 -->

* 간단한 제품 SKU를 [!DNL Commerce Admin]의 구성 가능한 제품에 추가할 때 발생할 수 있는 오류를 해결했습니다. <!-- ACCS-1132 -->

* 오래된 레코드가 너무 많이 누적되면 메시지 큐에서 새 메시지 처리를 중지할 수 있는 문제를 해결했습니다. <!-- ACCS-1292 -->

* &quot;공유 카탈로그에서 SKU를 사용할 수 없음&quot; 오류로 관리자 주문 생성이 실패하는 문제를 해결했습니다. <!-- ACCS-1318 -->

* 번들 제품을 만들거나 편집할 때 발생하는 충돌을 해결했습니다. <!-- CCSAAS-5211 -->

* 매장 내 픽업 또는 출고처 스토어를 사용하여 주문 배치가 품목에 대해 지정된 출처에서 재고를 예약하지 않던 문제를 수정했습니다. <!-- ACCS-1374 -->

* 이제 장바구니 쿼리 응답에서 오래된 사용자 지정 요금이 지워졌습니다. <!-- ACCS-1400 -->

* 카탈로그 내보내기 중에 제품 자산 역할 특성이 로케일 데이터를 손실하는 [!DNL AEM Assets] 통합의 문제를 해결했습니다. <!-- ACCS-1401 -->

* [!DNL Dynamic Media]이(가) 활성화되지 않았음을 나타내는 통합을 저장할 때 받은 경고를 개선했습니다. <!-- ACAP-1298 -->

* 이제 이벤트를 구독할 때 이벤트 이름 및 별칭 필드가 소문자로 확인됩니다. <!-- CEXT-6164 -->

* 이제 조건부 웹후크를 저장할 때 웹후크 정규 표현식 규칙 패턴의 유효성이 검사됩니다. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## 2026년 6월 - 릴리스 #1

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

다음 항목은 2026년 6월 4일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 관리자에서 사용자 정의 쿠폰 코드 추가 및 편집

판매자는 이제 수동 장바구니 가격 규칙의 [!DNL Commerce Admin]에서 직접 [사용자 지정 쿠폰 코드를 만들고 편집](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes)할 수 있습니다. 장바구니 가격 규칙을 편집할 때 [!UICONTROL **쿠폰 코드 관리**] 섹션에서 새 [!UICONTROL **사용자 지정 쿠폰 추가**] 단추를 사용할 수 있습니다. <!-- CCSAAS-4508 -->

### 기본 및 사용자 지정 운송업체를 사용하여 배송 추적

이제 주문 추적은 [!DNL Commerce Admin]의 기본 및 사용자 지정 운송 회사에 대해 신뢰할 수 있으므로 판매자가 일관된 구매 후 추적 경험을 제공할 수 있습니다. 이전에는 UPS 또는 FedEx와 같은 통신사를 선택하고 추적 ID를 적용하면 추적 링크가 표시되지 않을 수 있었습니다. 이 동작을 복원하기 위해 판매자 조치가 필요하지 않습니다. [!DNL App Builder Integration Starter Kit]&#x200B;(으)로 만든 [사용자 지정 통신사](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference)에 대해서도 추적 링크 지원을 사용할 수 있습니다. <!-- ACCS-891 -->

### 제품 속성 표에서 속성 입력 유형 보기

이제 새 [!UICONTROL **특성 유형**] 열이 ([!UICONTROL **스토어**] > _[!UICONTROL Attributes]_>[!UICONTROL **제품**])의 제품 특성 그리드에 표시됩니다. 이 그리드에는 확장에서 기여한 유형을 포함하여 각 제품 특성에 대한 입력 유형(예: 텍스트 필드, 드롭다운 또는 예/아니요)이 표시됩니다. 이렇게 하면 큰 속성 세트로 작업할 때 속성을 보다 쉽게 식별하고 관리할 수 있습니다. <!-- ACCS-925 -->

### 사용자 정의 이메일에 대한 회신 주소 헤더 사용자 정의

이제 판매자는 [POST /rest/V1/사용자 지정 이메일/보내기](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) 끝점에서 사용하는 [!UICONTROL **회신 대상**] 헤더를 구성할 수 있으므로 고객의 회신을 보낸 사람이 아닌 다른 주소로 라우팅할 수 있습니다. <!-- ACCS-1037 -->

### 대규모 공유 카탈로그 환경의 제품 편집 페이지에서 계층 가격 보기

공유 카탈로그가 많은 판매자는 이제 [!DNL Commerce Admin]의 제품 편집 페이지에서 읽기 전용 [!UICONTROL **계층 가격**] 탭에 액세스할 수 있습니다. <!-- CCSAAS-4922 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* POST `V1/async/custom-email/send` REST 끝점이 `UnstructuredArray` 유효성 검사 오류를 반환하는 문제를 해결했습니다. 이제 비동기 끝점이 동기 POST `V1/custom-email/send` 끝점과 일관되게 작동합니다. <!-- ACCS-921 -->

* 페이로드에 사용자 지정 속성을 포함하지 않고 REST를 통해 엔티티를 업데이트할 때 Company와 같은 엔티티의 사용자 지정 직렬화 가능 속성이 의도하지 않게 지워지는 문제가 해결되었습니다. 사용자 지정 속성은 이제 제공되지 않을 경우 유지됩니다. <!-- ACCS-946 -->

* 요청에 `X-Adobe-Company` 헤더가 있을 때 guest GraphQL 로그인을 방해하는 &quot;소비자가 승인되지 않음&quot; 오류를 해결했습니다. <!-- ACCS-949 -->

* PUT `V1/customers/companies` REST 끝점을 통해 고객을 회사에 할당한 후 [!DNL Commerce Admin]에서 회사를 편집하거나 삭제할 때 &quot;해당 엔티티 없음&quot; 오류가 발생할 수 있는 문제를 해결했습니다. <!-- ACCS-856 -->

* 부실 판매 주문 그리드 상태의 문제를 해결했습니다. <!-- CCSAAS-4915 -->

* 다운로드 가능한 제품의 샘플로 첨부된 파일과 링크가 제품 편집 페이지에서 액세스할 때 `404` 오류를 반환하는 [!DNL Commerce Admin]의 문제를 해결했습니다. <!-- CCSAAS-4394 -->

* 구성 가능한 제품이 포함된 주문에 대해 배송을 만들 때 발생할 수 있는 &quot;정의되지 않은 배열 키 &#39;simple_sku&#39;&quot; 오류를 수정했습니다. <!-- CCSAAS-4877 -->

* 이제 `guestOrderByToken` GraphQL 쿼리가 내부 서버 오류 대신 잘못된 형식의 토큰으로 호출될 때 더 자세한 오류 메시지를 반환합니다. <!-- CCSAAS-4921 -->

* 이제 `customer` GraphQL 쿼리가 고객 주문을 로드할 수 없을 때 보다 자세한 오류 메시지를 반환합니다. <!-- ACCS-867 -->

* 이제 GET `V1/customers/{customerId}` REST 끝점이 `assistance_allowed` 구성 필드를 반환합니다. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## 2026년 5월 릴리스 #1

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 5월 7일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 프로그래밍 방식의 OTP 인증을 위해 reCAPTCHA 건너뛰기

새 구성 옵션을 사용하면 [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) GraphQL 돌연변이에 대한 reCAPTCHA 유효성 검사를 건너뛸 수 있습니다. 이를 통해 B2B 펀칭 워크플로우를 사용할 수 있습니다. OTP(일회성 암호) 교환은 양식 항목 없이 프로그래밍 방식으로 시작되므로 reCAPTCHA 유효성 검사가 필요하지 않습니다. 이 기능은 2026년 3월 릴리스에 도입된 [1회 코드 로그인](https://experienceleague.adobe.com/ko/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} 기능을 기반으로 합니다. 고객 로그인에 대해 reCAPTCHA를 사용하는 경우 `exchangeOtpForCustomerToken` 돌연변이에 기본적으로 reCAPTCHA가 계속 필요합니다. 이 옵션을 활성화하려면 Adobe Commerce Customer Success Manager에게 문의하십시오. <!-- ACCS-850 -->

### 부분 송장 발부 주문 편집

이제 [!UICONTROL **주문 보기**] 화면에서 부분적으로 송장이 발행된 주문에 대해 [!UICONTROL **편집**] 단추를 사용할 수 있으므로 상인은 아직 진행 중인 주문을 수정할 수 있습니다. 이전에는 미송장 항목이 남아 있는 경우에도 송장이 있는 주문을 편집할 수 없었습니다. 주문에 있는 모든 항목에 대해 송장을 발행할 수 있는 한 해당 주문은 편집할 수 있습니다. 이전 편집 제한에 의존하는 사용자 지정 통합 기능을 사용하는 판매자는 해당 워크플로를 검토해야 합니다. <!-- ACCS-849 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* `GET /V1/products` REST API 목록 끝점에서 `stock_item` 확장 특성이 반환되지 않는 문제를 해결했습니다. 이제 응답이 문서화된 API 계약과 일치합니다. <!-- ACCS-819 -->

* 이메일의 암호 재설정 링크가 404 오류를 반환하던 문제를 수정했습니다. <!-- ACCS-797 -->

* 날짜 범위 필터를 사용하는 회사의 주문 내역 쿼리 성능이 개선되었습니다. <!-- ACCS-859 -->

* B2B 회사 사용자가 회사에 입사하기 전부터의 피어 주문을 볼 수 있는 문제를 수정했습니다. <!-- ACCS-859 -->

* `trigger_recollect`이(가) 활성화된 상태에서 견적을 로드할 때 REST API 성능에 영향을 줄 수 있는 체크아웃 시간 초과 문제가 해결되었습니다. <!-- CCSAAS-4904 -->

* [!DNL Commerce Admin]에서 주문을 제출한 후 발생할 수 있는 페이지 로드 문제를 해결했습니다. <!-- CCSAAS-4413 -->

* 타임스탬프가 동일한 주문이 판매 주문 그리드에 오래된 주문 상태 정보를 표시할 수 있는 문제를 해결했습니다. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## 2026년 4월 - 릴리스 #3

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 4월 27일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 상태가 할당된 구성된 모든 주문 상태를 검색하기 위해 `GET /V1/order-statuses` REST API 끝점을 추가했습니다. <!-- CEXT-6100 -->

* 주문, 장바구니, 송장, 메모 및 회사와 같은 엔터티에 대한 `custom_attributes`이(가) REST 스키마에 표시되지 않는 문제를 해결했습니다. <!-- CCSAAS-4818 -->

* 비동기 대량 API 소비자의 중복 메시지 처리 오류(`MessageLockException`)를 해결했습니다. <!-- CCSAAS-4805 -->

* 이제 필터 옵션에 대해 제품 특성을 사용하도록 설정한 경우 [!DNL Commerce Admin] 제품 표에서 부터/까지 범위 필터로 제품 특성 번호를 렌더링합니다. <!-- ACCS-761 -->

* [!DNL AEM Assets]을(를) 사용할 때 장바구니 포기 알림 이메일에 제품 이미지가 표시되지 않는 문제를 해결했습니다. <!-- ACCS-798 -->

* 다운로드 가능한 제품에 파일, 샘플 또는 링크를 추가할 때 잘못된 &quot;최대 업로드 크기&quot; 오류가 표시되는 문제를 해결했습니다. <!-- ACCS-813 -->

* 여러 공유 카탈로그에 할당된 제품을 저장하면 오류가 발생하는 문제를 해결했습니다. <!-- ACCS-788 -->

* 주문 내역 쿼리가 느려지고 주문이 많은 회사에서 데이터베이스 메모리 부족 오류가 발생할 수 있는 문제를 해결했습니다. <!-- ACCS-808 -->

* 가져오기 파일 유효성 검사가 실패할 수 있는 문제를 해결했습니다. <!-- CCSAAS-4364 -->

* [!DNL Adobe Commerce as a Cloud Service] 관리에서 지원되지 않으므로 **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;의&#x200B;**[!UICONTROL Catalog]**&#x200B;섹션에서&#x200B;**[!UICONTROL Recently Viewed/Compared Products]**&#x200B;구성을 제거했습니다. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## 2026년 4월 - 릴리스 #2

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

다음 항목은 2026년 4월 16일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 웹후크를 사용하여 사용자 정의 견적 합계 구현

이제 [!DNL Adobe Commerce as a Cloud Service]에서 `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)을(를) 사용할 수 있습니다. 프로세스 외부 확장성을 통해 사용자 정의 견적 합계 수정 사항을 구현하는 데 사용합니다. <!-- CEXT-5896 -->

### 재사용 가능한 이메일 미리 알림 규칙(실험적)

>[!IMPORTANT]
>
>이 기능은 실험적인 기능이며 Adobe Commerce 고객 성공 관리자에게 문의하거나 지원 티켓을 만들어 활성화해야 합니다.

[전자 메일 미리 알림 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability)은(는) 이제 원래 트리거 조건이 더 이상 적용되지 않은 후에 동일한 규칙을 고객에게 다시 적용할 수 있도록 하는 선택적 규칙 재사용 가능성 설정을 지원합니다.

예를 들어 고객이 장바구니를 포기하고, 구매를 완료하고, 나중에 새 장바구니를 포기하는 경우 규칙이 다시 트리거될 수 있습니다. 이 설정이 없으면 원래 트리거를 지우는 고객은 동일한 규칙의 향후 일치에서 영구적으로 제외됩니다.

### 결제 서비스 거래 보고서 보기

[[!DNL Payment Services]](https://experienceleague.adobe.com/ko/docs/commerce/payment-services/get-started/production)을(를) 활성화한 경우 이제 [!DNL Commerce Admin]에서 [대시보드 UI](../payment-services/payments-home.md)을(를) 사용할 수 있으며, 결제 거래를 보고 관리하기 위해 [거래 보고서](../payment-services/reporting.md#transactions-report-view)에 액세스할 수 있습니다. <!-- PAY-6510 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 공유 카탈로그 회사 할당 페이지에서 관리 UI SDK에 큰 공유 카탈로그를 사용할 때 발생할 수 있는 500 오류를 수정했습니다. <!-- CCSAAS-4783 -->

* 고객이 회사에 할당되기 전에 해당 주문이 이루어진 경우 회사 고객이 자신의 주문을 볼 수 없었던 문제를 수정했습니다. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## 2026년 4월

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 4월 1일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 제품에 파일 추가

[!DNL Adobe Commerce as a Cloud Service]은(는) 이제 파일 형식 제품 특성을 사용하여 [제품에 파일 추가](./product-files.md)를 지원합니다. REST API를 통해 프로그래밍 방식으로 제품 편집 페이지에서 수동으로 파일을 업로드하거나, 외부 URL을 CSV로 제공하여 대량으로 파일을 업로드할 수 있습니다. <!-- ACCS-535, ACCS-565 -->

### GraphQL을 통해 가격 및 스톡 경고 구독 상태 확인

새 GraphQL 쿼리 [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} 및 [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}을(를) 통해 상점 첫 화면에서 쇼핑객이 이미 제품에 대한 주식 또는 가격 알림을 구독했는지 여부를 확인할 수 있습니다. <!-- ACCS-334 -->

### 음수 값을 지원하는 숫자 제품 속성 만들기

새 `numeric` [제품 특성 입력 형식](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/product-attributes/attributes-input-types)을(를) 사용하면 판매자는 음수 값을 지원하는 10진수 특성을 만들 수 있습니다. <!-- ACCS-600 -->

### 하나의 GraphQL 요청에서 여러 양식에 대한 쿼리 reCAPTCHA 구성

[`recaptchaFormConfigs` 쿼리](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs)은(는) 단일 요청에서 여러 양식 유형에 대한 구성 세부 정보를 반환할 수 있습니다. <!-- ACCS-628 -->

### 새 B2B 권한으로 모든 회사 주문 보기

새 `view_all_company_orders` [회사 역할](https://developer.adobe.com/commerce/webapi/rest/b2b/roles)을(를) 사용하면 B2B 회사 고객은 관리자 사용자가 만든 이전 주문을 포함하여 회사 내의 모든 주문을 볼 수 있습니다. <!-- ACCS-675 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 이제 적용 가능한 사용자 지정 특성을 사용하여 주문 및 회사 REST API 결과를 필터링할 수 있으며, 회사 범위 주문 검색과 같은 시나리오를 지원합니다. <!-- ACCS-633 -->

* 브라우저 개발자 콘솔에 나타날 수 있는 오류를 해결했습니다. <!-- CCSAAS-4650 -->

* 주문 댓글이 있는 손님 주문을 취소할 때 발생할 수 있는 오류를 수정했습니다. <!-- ACCS-674 -->

* 연관된 품목이 많은 그룹화된 제품을 구매요청 목록에 추가할 때 발생할 수 있는 오류를 수정했습니다. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## 2026년 3월 - 릴리스 #2

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 3월 24일에 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 일회용 코드를 사용하여 고객으로 로그인

이제 관리자는 [!DNL Commerce Admin] 및 REST API를 통해 고객 가장에 대해 [일회성 코드](https://experienceleague.adobe.com/ko/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer)을(를) 생성할 수 있습니다. `generateCustomerToken` 또는 `exchangeOtpForCustomerToken` GraphQL 돌연변이를 통해 일회성 코드를 고객 액세스 토큰으로 교환할 수 있으므로 판매자 지원 쇼핑 시나리오에 대해 암호 없는 &quot;고객으로 로그인&quot; 흐름이 가능합니다. <!-- ACCS-404 -->

API를 사용하여 이 기능을 구현하는 방법에 대한 지침은 [REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) 및 [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token) 설명서를 참조하십시오.

### REST API를 통해 기프트 카드 계정 관리

이제 REST API를 통해 [기프트 카드 계정](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/)을 만들고, 업데이트하고, 삭제하고, 쿼리할 수 있습니다. 또한 `/V1/import/json` 끝점을 통해 JSON 대량 가져오기 지원을 사용할 수 있으므로 서드파티 통합에서 기프트 카드를 프로그래밍 방식으로 동기화할 수 있습니다. <!-- ACCS-476 -->

### REST API를 통해 트랜잭션 이메일 트리거

새 REST API 끝점(`POST /V1/custom-email/send`)을 사용하면 전자 메일 템플릿 ID, 받는 사람 전자 메일 및 템플릿 변수를 지정하여 요청 시 [트랜잭션 전자 메일을 트리거](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)할 수 있습니다. API는 복잡한 이메일 콘텐츠에 대한 템플릿 변수로 중첩된 배열을 지원합니다. <!-- ACCS-325, ACCS-481 -->

### Out-of-process 배송 요금 웹후크 구독

이제 [!DNL Adobe Commerce as a Cloud Service]의 관리 웹후크 목록에서 `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` 웹후크를 사용할 수 있습니다. [사용자 지정 배송 방법](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods)을 구현하는 데 사용합니다. <!-- ACCS-478 -->

### 제품 속성을 통해 PDF 및 기타 파일 업로드

새 &quot;file&quot; [특성 입력 형식](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/product-attributes/attributes-input-types)을(를) 사용하면 PDF와 같은 파일을 개별 제품에 업로드할 수 있는 특성 집합을 만들 수 있습니다. [!UICONTROL **스토어**] > [!UICONTROL **구성**] > [!UICONTROL _카탈로그_] > [!UICONTROL **제품 파일 특성**]&#x200B;으로 이동하여 허용되는 파일 확장명과 최대 파일 크기를 구성할 수 있습니다. <!-- ACCS-535, ACCS-565 -->

### 회사 사용자 지정 속성 구성

이제 관리자는 [!DNL Commerce Admin]의 회사 편집 페이지에서 회사 사용자 지정 특성을 관리할 수 있습니다. [!DNL Adobe Commerce as a Cloud Service]의 관리 UI에서 사용자 지정 특성을 구성, 저장 및 확인할 수 있습니다.

회사 사용자 지정 특성을 구성하려면 [!UICONTROL **고객**] > [!UICONTROL **회사**]&#x200B;(으)로 이동하고 회사를 선택하여 편집 페이지를 엽니다. 그런 다음 [!UICONTROL **사용자 지정 특성**] 탭을 선택하여 새 특성을 추가합니다.
<!-- ACCS-294 -->

### GraphQL을 통해 가격 및 주식 알림 구독

이제 EDS 상점 전면이 [가격 및 재고 알림](https://experienceleague.adobe.com/ko/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup)과(와) 함께 작동합니다. <!-- ACCS-334 -->

또한 가격 및 재고 경고를 구독하거나 구독 취소하는 몇 가지 새로운 GraphQL 돌연변이가 있습니다.

+++새로운 GraphQL 돌연변이

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* [!UICONTROL Sales] > [!UICONTROL View Orders] 회사 역할이 이제 예상대로 작동합니다. <!-- ACCS-604 -->

* 이제 REST API를 통해 `last_login_at` 고객 확장 특성을 사용할 수 있으므로 통합에서 각 고객의 최신 로그인 날짜를 검색할 수 있습니다. <!-- ACCS-555 -->

* [!DNL AEM Assets] 통합 양식 제안 문제를 해결했습니다. <!-- ACCS-209 -->

* 공유 카탈로그 그리드에 대한 대량 회사 할당 및 할당 해제 작업으로 인해 오류가 발생하는 문제를 해결했습니다. <!-- CCSAAS-4614 -->

* 동일한 제품을 다른 수량 또는 사용자 지정 가격으로 장바구니에 다시 추가할 때 사용자 지정 장바구니 가격이 덮어쓰기되는 문제가 해결되었습니다. <!-- ACCS-529 -->

* 이제 구매요청 목록 품목 UID가 장바구니 및 위시리스트 품목 UID와 일치합니다. <!-- ACCS-349 -->

* 대형 공유 카탈로그에서 발생할 수 있는 제품 편집 페이지 시간 제한을 수정했습니다. <!-- CCSAAS-4657 -->

* 관리자 통합을 위해 GET `/V1/directory/countries` 및 GET `/V1/directory/countries/:countryId` REST API 끝점을 다시 사용하도록 설정하여 클라이언트가 유효한 국가 및 지역 데이터를 조회할 수 있도록 합니다. <!-- ACCS-518 -->

* 사용자에게 큰 공유 카탈로그가 있을 때 REST API에서 발생할 수 있는 시간 초과 문제를 해결했습니다. <!-- ACCS-4657 -->

* 차단된 B2B 회사가 여전히 장바구니에 제품을 추가할 수 있는 문제를 해결했습니다. <!-- ACCS-552 -->

* 고객 또는 회사 그리드에 대량의 데이터가 있는 경우 오류를 방지하기 위해 내보내기 단추를 더 이상 사용할 수 없습니다. <!-- ACCS-320 -->

* 첨부 파일 크기가 올바르게 표시되지 않던 문제를 수정했습니다. <!-- ACCS-566 -->

* [!DNL Commerce Admin]에서 &quot;File&quot; 특성 유형을 만들고 삭제하는 문제를 해결했습니다. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## 2026년 3월 - 릴리스 #1

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 3월 9일에 [!DNL Adobe Commerce as a Cloud Service]의 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### App Builder AI 코딩 도구 및 자습서

이제 [AI 코딩 개발자 도구](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"}를 사용하여 새 [!DNL App Builder] 응용 프로그램을 만들고 기존 [!DNL Adobe Commerce] PHP 확장을 [!DNL App Builder] 응용 프로그램으로 변환할 수 있습니다. 다음 튜토리얼을 통해 도구 사용 방법을 확인할 수 있습니다.

* [자습서 사전 요구 사항](./tutorials/tutorial-prerequisites.md)
* [등급 확장 튜토리얼](./tutorials/ratings-extension.md)
* [배송 방법 확장 튜토리얼](./tutorials/shipping-method-extension.md)

### 관리를 통해 App Builder 앱 관리에 액세스

이제 [!DNL Commerce Admin]에 Commerce 인스턴스와 연결된 [!DNL App Builder]개의 앱을 관리하기 위한 통합 셸인 [앱 관리](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}에 연결되는 메뉴 항목이 포함되어 있습니다. 이 추가는 최신 관리 UI SDK 업데이트를 통해 제공됩니다. <!-- CEXT-5755 -->

### 요청 엔티티 생성 제한 변경

기존에는 홈페이지, 스토어, 스토어 조회수 제한이 50개로 제한됐다. 필요한 경우 [지원 요청](https://experienceleague.adobe.com/home?lang=ko&support-tab=home#support)을 제출하여 이러한 제한을 수정할 수 있습니다. <!-- ACCS-398 -->

### 구조화된 오류 코드로 상점 인증 메시지 사용자 지정

이제 [`generateCustomerToken` GraphQL 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"}이(가) 오류 메시지와 함께 형식화된 오류 코드를 반환하여 상점 앞에 실패 이유별 특정 UI 메시지를 표시할 수 있습니다. 사용 가능한 오류 코드에는 `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` 및 `CUSTOMER_GENERIC_ERROR`이(가) 포함됩니다. <!-- ACCS-301 -->

### 장바구니 및 위시리스트 비활동에 대한 자동 이메일 미리 알림 보내기

[전자 메일 미리 알림 모듈](https://experienceleague.adobe.com/ko/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules)&#x200B;(`Magento_Reminder`)이 현재 [!DNL Adobe Commerce as a Cloud Service]에서 활성 상태입니다. 이를 통해 판매자는 장바구니 및 위시리스트 비활성에 따라 고객에게 이메일을 트리거하는 자동화된 미리 알림 규칙을 만들 수 있습니다. <!-- CCSAAS-4597 -->

### 범주 삭제 이벤트 웹후크 구독

이제 [!DNL Adobe Commerce as a Cloud Service]에서 `observer.catalog_category_delete_before` 웹후크를 사용할 수 있습니다. 범주를 삭제하기 전에 논리를 실행하는 데 사용합니다. <!-- CEXT-5862 -->

### 등록된 이메일과 함께 수행한 게스트 주문 추적

새로운 선택적 저장소 수준 구성을 사용하면 고객이 수행한 게스트 주문을 [추적](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails)할 수 있습니다. 이는 등록된 고객 계정과 일치하는 이메일 주소를 사용하여 주문이 이루어진 경우에 적용됩니다. <!-- ACCS-289 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 일부 조직 관리자가 테넌트당 권한 없이 테넌트 인스턴스에 잘못 액세스할 수 있는 문제가 수정되었습니다. <!-- ACCS-335 -->

* 공유 카탈로그를 변경할 때 [!DNL Commerce Admin]에서 사용자를 로그아웃할 수 있는 문제를 해결했습니다. <!-- ACCS-318 -->

* 일부 웹후크 필드가 [!DNL Commerce Admin] UI에 잘못 표시되는 문제를 해결했습니다. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## 2026년 2월 - 릴리스 #2

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 2월 24일에 [!DNL Adobe Commerce as a Cloud Service]의 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 상거래 이벤트를 사용하여 컨텍스트 필드 보내기

이제 [!DNL Adobe Commerce as a Cloud Service]이(가) 이벤트 페이로드에서 [컨텍스트 필드](https://developer.adobe.com/commerce/extensibility/events/context-fields)를 지원하므로 기본적으로 이벤트에 포함되지 않은 데이터를 포함할 수 있습니다. <!-- CEXT-5713 -->

### 새 웹후크를 사용하여 견적 항목 저장 이벤트에 가입

이제 [!DNL Adobe Commerce as a Cloud Service]에서 `observer.sales_quote_item_save_before` 웹후크를 사용할 수 있습니다. 견적 항목이 저장되기 전에 논리를 실행하는 데 사용합니다. <!-- ACCS-346 -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* [!DNL Commerce Admin] 제품 목록에서 표시 문제를 일으킬 수 있는 오류를 해결했습니다. 이제 제품 목록에서 성능을 개선하기 위해 표시되는 공유 카탈로그 수를 제한합니다. <!-- CCSAAS-1242 -->

* 사용자 지정 가능한 기프트 카드를 장바구니에 추가하지 못하는 GraphQL 오류를 수정했습니다. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## 2026년 2월 - 릴리스 #1

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 2월 10일에 [!DNL Adobe Commerce as a Cloud Service]의 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### 배송 방법 사용자 지정 및 관리 보고서 보기

[!DNL Commerce Admin]에 다음과 같은 기능이 개선되었습니다.

* 배송 주소 사용자 지정 특성을 포함하도록 [배송 웹후크 페이로드](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload)를 프로세스 외부에서 개선했습니다. 이 변경으로 판매자는 사용자 정의 배송 방법을 구현할 수 있습니다. <!-- ACCS-235 -->

* [고객](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/reporting/customer-reports), [마케팅](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/reporting/marketing-reports), [제품](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/reporting/product-reports) 및 [판매](https://experienceleague.adobe.com/ko/docs/commerce-admin/start/reporting/sales-reports)에 대한 보고서를 포함하는 관리 보고서에 대한 액세스 권한을 추가했습니다. <!-- CCSAAS-3085 -->

>[!NOTE]
>
>[!DNL Adobe Commerce as a Cloud Service]에서 사용할 수 없는 보고서는 PaaS로만 레이블 지정([!BADGE PaaS만]{type=Informative url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."})됩니다.

### REST API를 통해 사용자 지정 송장 금액 캡처

이제 Invoice API가 확장 특성을 사용하여 [사용자 지정 캡처 양](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts)을 지원합니다. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>법적 제한으로 인해 사용자 정의 캡처 금액은 북미(NA) 지역 및 결제 오버캡처가 허용된 기타 지역에서만 사용할 수 있습니다.

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* API 또는 가져오기를 통해 만든 모든 사용자 지정 쿠폰을 표시하도록 쿠폰 그리드 필터를 수정했습니다. <!-- CCSAAS-4509 -->

* `save_in_address_book`이(가) `true`(으)로 설정되어 있어도 `setNegotiableQuoteShippingAddress` 돌연변이가 수동으로 입력한 주소를 고객 주소록에 저장하지 않는 [!DNL Storefront Compatibility B2B Package]의 문제를 해결했습니다. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* 자산 역할과 관련된 사용자 지정 특성에서 `no_selection` 값이 손상되어 [!DNL Edge Delivery Services]에서 제품 이미지가 제대로 표시되지 않는 문제를 해결했습니다. <!-- ACAP-1206 -->

* 이름 또는 성 값이 null인 페더레이션 사용자 계정이 Commerce 관리자에 액세스할 수 없는 문제를 해결했습니다. <!-- ACCS-200 -->

* 지역별 IMS 클라이언트 ID를 자동으로 제공하여 자산 선택기 구성을 간소화했습니다. 판매자는 더 이상 제품 범주 이미지를 자산과 매핑하기 위해 자산 선택기를 구성하기 위해 지원 티켓을 제출할 필요가 없습니다. 이제 시스템에서 Commerce 지역을 기반으로 전용 IMS 클라이언트 ID를 자동으로 사용합니다. <!-- ACCS-175 -->

* 다양한 성능 및 최적화 개선 사항. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## 2026년 1월

[!BADGE 프로덕션]{type=Neutral tooltip="나열된 항목은 현재 프로덕션 환경에서 사용할 수 있습니다."}

다음 항목은 2026년 1월 20일에 [!DNL Adobe Commerce as a Cloud Service]의 프로덕션 환경에 릴리스되었습니다.

>[!BEGINSHADEBOX]

### B2B 드롭다운

B2B 드롭인 구성 요소는 다음과 같이 변경되었습니다.

* 이제 [!DNL Commerce Storefront on Edge Delivery Services]에 [B2B 끌어 놓기 구성 요소](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/)가 포함됩니다. 이제 다음 B2B 드롭인을 사용할 수 있습니다.

  * **[회사 관리](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Adobe Commerce 상점에 대한 회사 프로필 관리 및 역할 기반 권한을 사용하도록 설정합니다.
  * **[회사 전환기](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - 사용자가 연결된 여러 회사 간에 전환할 수 있는 UI 구성 요소를 제공합니다.
  * **[구매 주문](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - B2B 트랜잭션에 대한 구매 주문 워크플로, 승인 규칙 및 구매 주문 내역을 관리합니다.
  * **[견적 관리](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** - 견적 요청, 협상 및 승인 워크플로를 통해 B2B 고객을 위해 협상할 수 있는 견적을 사용하도록 설정합니다.
  * **[구매요청 목록](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - 반복 구매 및 대량 주문을 위한 구매요청 목록을 만들고 관리하는 도구를 제공합니다.

* B2B Storefront 호환성 패키지를 출시했습니다. 이 패키지는 B2B 시스템의 개발을 개선하는 데 도움이 되도록 [!DNL Adobe Commerce] B2B GraphQL 스키마를 향상시킵니다.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### 외부 배송 추적기에 대한 클릭 가능한 링크

[사용자 지정 추적 URL을 사용](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls)하여 쇼핑객 전자 메일에 포함된 배송 추적 번호를 일반 텍스트에서 클릭 가능한 링크로 변환합니다. 이 기능은 USPS, UPS, FedEx 및 DHL에서 지원됩니다. <!-- See PR #716 in commerce-admin -->

### Google reCAPTCHA Enterprise 지원

[!DNL Adobe Commerce as a Cloud Service] 상점이 이제 [reCAPTCHA Enterprise](https://experienceleague.adobe.com/ko/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise)을(를) 지원합니다. 이 기능은 적응형 위험 분석 및 머신 러닝을 사용하여 인간 사용자를 자동화된 봇과 정확하게 구별하여 고급 봇 보호를 제공합니다. 사이트 보안을 강화하고 사기 행위를 방지하며 스팸 및 남용을 줄여 신뢰할 수 있는 쇼핑 경험을 유지합니다. <!-- CCSAAS-4242 -->

### 인스턴스별 관리자 액세스

이제 Admin Console에서 [사용자에게 개별 [!DNL Adobe Commerce as a Cloud Service] 인스턴스에 액세스 권한을 할당](./user-management.md#add-users)할 수 있습니다. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### 가시성

[!DNL App Builder]을(를) 사용하면 이제 자동으로 사용할 수 있는 [OpenTelemetry observability](https://developer.adobe.com/commerce/extensibility/observability/)을(를) 사용하여 [!DNL Adobe Commerce as a Cloud Service] 인스턴스에 대한 더 깊은 가시성을 얻을 수 있습니다. OpenTelemetry는 성능 모니터링, 문제 해결 속도 향상 및 상점 최적화에 도움이 되는 지표, 로그 및 추적을 제공합니다. 이 기능을 통해 시스템 상태에 대한 사전 예방적 통찰력을 확보하고 고객의 안정성을 향상시킬 수 있습니다.

>[!NOTE]
>
>OpenTelemetry 가시성을 사용하려면 [!DNL App Builder] 또는 기타 OOPE(Out-of-Process Extensibility) 서비스를 사용해야 합니다.

### 카탈로그 가격 규칙에 대한 계층 가격 책정

이제 [카탈로그 가격 규칙](https://experienceleague.adobe.com/ko/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules)을 사용하여 계층화된 가격 할인과 카탈로그 규칙 할인을 결합할 수 있습니다. 이 향상된 기능을 통해 보다 역동적이고 경쟁력 있는 가격 전략을 수립하고 일괄 구매에 대한 보상을 제공하는 동시에 판촉 할인을 적용할 수 있습니다. 따라서 고객을 유치하고 주문 가치를 높이며 전환을 유도하는 유연성이 향상됩니다.<!-- See PR #708 in commerce-admin -->

### 개선 사항 및 버그 수정

이 릴리스에는 다음과 같은 개선 사항, 최적화 및 버그 수정이 포함되어 있습니다.

* 파일을 S3에 업로드할 때 발생할 수 있는 오류를 해결했습니다. <!-- CCSAAS-4189 -->

* Commerce 관리자에 로그인하거나 REST API에 액세스할 때 발생할 수 있는 `User is not entitled to access this instance` 오류를 해결했습니다. <!-- CCSAAS-4324 -->

* 뉴스레터 템플릿 그리드에서 뉴스레터를 미리 보거나 큐에 추가할 때 발생하는 오류를 수정했습니다. <!-- CCSAAS-4398 -->

* 관리 대시보드에서 [!UICONTROL **데이터 다시 로드**] 단추를 클릭할 때 발생하는 `404` 오류를 수정했습니다. <!-- CCSAAS-4468 -->

* [!DNL AEM Assets integration]이(가) 사용되고 제품에 이미지가 있을 때 REST API를 통해 제품 사용자 지정 특성이 업데이트되지 않는 문제를 해결했습니다. <!-- ACAP-1178 -->

* 다양한 성능 및 최적화 개선 사항.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## 2025년 11월

>[!BEGINSHADEBOX]

### 향상된 기능

* [사용자 관리](./user-management.md) — Commerce 관리자에 대한 사용자 액세스를 자동으로 업데이트하기 위해 Admin Console에서 **제품 관리자** 역할을 변경했습니다. <!-- CCSAAS-3012 -->

* [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) 및 [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/)에서 사전 서명된 URL을 사용하여 협상 가능한 견적 첨부 파일뿐만 아니라 고객 및 고객 주소와 연결된 파일 및 이미지를 Amazon S3에 업로드하고 검색하는 기능이 추가되었습니다. REST를 사용하면 카테고리 이미지를 업로드할 수도 있습니다. <!-- CCSAAS-3250 -->

* 고객을 만들고 업데이트하기 위해 [REST API](https://developer.adobe.com/commerce/webapi/rest/reference/)에 `POST /V1/customers` 및 `PUT /V1/customers/{customerId}` 끝점을 추가했습니다. 이러한 엔드포인트는 IMS 인증을 필요로 합니다. <!-- CCSAAS-3112 -->

* 쇼핑객 전자 메일 주소와 OTP(일회용 암호)가 필요한 [`exchangeOtpForCustomerToken` 돌연변이](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token)을(를) 추가하고 고객 토큰을 교환으로 받았습니다. 이 돌연변이는 일반적으로 고객이 이메일 또는 전화로 전송된 OTP를 사용하여 인증해야 하는 시나리오에서 사용됩니다.

* 관리자의 [!UICONTROL **전자 메일 주소 저장**] 구성 화면에 정의된 주소에 `example.com`(으)로 끝나는 값이 포함된 경우, Commerce에서는 이 주소로 전자 메일을 보내지 않습니다. 대신 시스템이 이메일이 전송되지 않았다고 기록합니다.  <!-- CCSAAS-3533 -->

#### 사용자 지정 순서 속성

* 이제 관리자 사용자는 관리 패널의 [순서 보기], [편집] 및 [만들기] 화면에서 직접 [사용자 지정 순서 특성](https://experienceleague.adobe.com/ko/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes)을 보고 편집할 수 있습니다. 이 향상된 기능은 GraphQL을 통해 만들어진 사용자 지정 주문 데이터의 관리를 개선합니다. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]
