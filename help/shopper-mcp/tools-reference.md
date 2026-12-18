---
title: 구매자 MCP 서버 도구 참조
description: Shopper MCP Server가 제공하는 제품 검색, 장바구니 관리 및 체크아웃 도구를 검토하고 각 기능에 대한 종속성 및 호출 순서를 검토하십시오.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# 도구 참조

Shopper MCP Server는 제품 검색, 장바구니 관리, 체크아웃 및 결제를 위한 도구를 제공합니다. 사용 가능한 도구는 배포에 따라 다릅니다. [배포별 가용성](overview.md#availability)을 참조하세요. 연결에 대한 실시간 `tools/list` 응답이 신뢰할 수 있습니다.

## 제품 검색 {#product-discovery}

| 도구 | 목적 | 종속성 또는 메모 |
| --- | --- | --- |
| `product_search` | 구문, 필터, 정렬 및 페이지 매김을 사용하여 제품을 검색합니다. | 클라우드 인프라 또는 온-프레미스에서 [!DNL Adobe Commerce]에 [!DNL Live Search]이(가) 필요합니다. |
| `searchable_attributes` | 필터링 및 정렬에 사용할 수 있는 속성 코드를 나열합니다. | 클라우드 인프라 또는 온-프레미스에서 [!DNL Adobe Commerce]에 [!DNL Live Search]이(가) 필요합니다. 검색 필터에서 이러한 속성 코드를 사용합니다. |
| `product_facets` | 검색 컨텍스트에 대해 사용 가능한 필터 값 및 수를 반환합니다. | 클라우드 인프라 또는 온-프레미스에서 [!DNL Adobe Commerce]에 [!DNL Live Search]이(가) 필요합니다. |
| `search_categories` | 구문에 대한 후보 카테고리를 찾습니다. | 클라우드 인프라 또는 온-프레미스에서 [!DNL Adobe Commerce]에 [!DNL Live Search]이(가) 필요합니다. |
| `product_data` | 정확한 SKU로 제품 세부 정보를 검색합니다. | 카탈로그 데이터를 사용할 수 있어야 합니다. SKU를 찾으려면 먼저 검색하십시오. |
| `product_variants` | 구성 가능한 제품에 대한 변형 및 옵션 조합을 검색합니다. | 카탈로그 데이터를 사용할 수 있어야 합니다. |
| `categories_data` | 범주 및 범주 ID별로 최대 3단계의 하위 항목을 검색합니다. | Commerce 범주 데이터를 사용합니다. |
| `product_recommendations` | 제품 및 페이지 컨텍스트에 대한 추천 단위를 검색합니다. | 클라우드 인프라 또는 온-프레미스에서 [!DNL Adobe Commerce]에 [!DNL Product Recommendations]이(가) 필요합니다. |

## 장바구니 관리 {#cart-management}

로그인한 장바구니에 적용되는 장바구니 도구에는 장바구니 인증이 필요합니다. 게스트 장바구니 흐름에는 인증이 필요하지 않습니다.

MCP 레지스트리에 OAuth 2.0 클라이언트가 있는 테넌트의 경우 대신 `X-Agent-ID`, `X-Agent-Key` 및 `X-Session-Id`을(를) 보내면 MCP가 토큰을 가져옵니다. 필수 헤더의 [전체 목록](./authentication/aco-agent.md#headers)을 참조하세요. MCP는 다음을 반환할 수 있습니다.

- `auth_required`: `authorizationUrl`을(를) 열고 웹후크에서 로그인을 확인한 후 다시 시도하십시오.
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| 도구 | 목적 | 종속성 또는 메모 |
| --- | --- | --- |
| `add_to_cart` | 필요한 경우 게스트 카트를 만들고 제품을 추가합니다. | 반환된 장바구니 ID를 저장하여 나중에 작업할 수 있습니다. |
| `get_cart` | 장바구니 컨텐츠, 항목 세부 정보 및 합계를 검색합니다. | 장바구니 ID가 필요합니다. |
| `remove_from_cart` | UID 항목별로 장바구니 항목을 제거합니다. | 장바구니 ID 및 항목 UID이 필요합니다. |
| `update_cart_items` | 기존 장바구니 항목의 수량을 변경합니다. `0` 수량이 항목을 제거합니다. | 쇼핑객 토큰이 필요합니다. |
| `merge_guest_cart` | 쇼핑객이 로그인한 후 장바구니를 쇼핑객의 장바구니로 이동합니다. 장바구니의 활성 장바구니가 비어 있는 경우, 장바구니는 장바구니에 할당되고 체크아웃 상태를 유지합니다(merge_strategy: &quot;할당됨). 그렇지 않으면 게스트 항목이 장바구니에 병합되고 장바구니가 비활성화됩니다(merge_strategy: &quot;병합됨&quot;). | 쇼핑객 토큰이 필요합니다. |

## 체크아웃 및 결제 {#checkout}

체크아웃 및 결제 도구는 북미(NA), 유럽 연합(EU), 영국(UK), 싱가포르(SG) 및 호주(AU)에서만 [조기 액세스](early-access.md)할 수 있습니다. 인도(IN) 및 일본(JP)에서는 아직 사용할 수 없습니다. [지역 가용성](early-access.md#regions)을 참조하세요.

| 도구 | 목적 | 종속성 또는 메모 |
| --- | --- | --- |
| `set_guest_email` | 게스트 장바구니에 이메일 주소를 설정합니다. | 게스트 체크아웃에 사용됩니다. |
| `set_shipping_address` | 장바구니에 대한 배송 주소를 설정합니다. | 배송 방법을 검색하기 전에 필수입니다. |
| `get_available_shipping_methods` | 장바구니에 대한 배송 방법을 검색합니다. | 먼저 배송 주소를 설정하십시오. |
| `set_shipping_method` | 배송 방법을 선택합니다. | `get_available_shipping_methods`에서 반환된 메서드를 사용합니다. |
| `set_billing_address` | 청구 주소를 설정하거나 배송 주소와 일치함을 나타냅니다. | 결제 방법을 검색하고 주문하기 전에 필수입니다. |
| `get_available_payment_methods` | 장바구니에 사용할 수 있는 결제 방법을 검색합니다. | 먼저 청구 주소를 설정하십시오. |
| `get_payment_configuration` | 체크아웃 또는 장바구니와 같은 상점 위치에 대해 활성화된 [[!DNL Payment Services]](/help/payment-services/guide-overview.md) 결제 방법을 나열합니다. 읽기 전용. 장바구니가 필요하지 않습니다. | [!DNL Payment Services]이(가) 필요합니다. 전자 지갑 메서드가 활성화되어 있는지 확인하려면 `create_payment_order` 전에 이 메서드를 호출하십시오. 응답에 `capability` 값이 포함된 경우 해당 위치에 대해 메서드가 활성화되지 않습니다. |
| `create_payment_order` | 장바구니에 대한 [!DNL Payment Services]&#x200B;([!DNL PayPal]) 주문을 만듭니다. | [!DNL Payment Services]이(가) 필요합니다. 전자 지갑 메서드([!DNL Google Pay], [!DNL Apple Pay] 또는 [!DNL PayPal] 스마트 단추)에 대해 `set_payment_method` 전에 호출하십시오. Not idmpotent: 각 호출은 새 [!DNL PayPal] 순서를 만들기 때문에 시간 초과 또는 오류 발생 후 이전 호출이 실패했음을 확인할 때까지 다시 시도하지 마십시오. |
| `set_payment_method` | 결제 방법을 선택합니다. | Commerce 스토어에 대해 구성된 메서드를 사용합니다. [!DNL Payment Services] 전자 지갑 메서드의 경우 `create_payment_order`에서 반환된 `mp_order_id` 및 `id`을(를) 전달합니다. |
| `get_payment_order` | [!DNL Payment Services]&#x200B;([!DNL PayPal]) 주문 상태를 검색합니다. 읽기 전용. | [!DNL Payment Services]이(가) 필요합니다. `place_order`을(를) 호출하기 전에 상태가 `APPROVED`인지 확인하십시오. 상태가 여전히 `CREATED`인 경우 구매자가 결제를 확인하지 않았으며 `place_order`이(가) 실패합니다. |
| `place_order` | 장바구니를 주문으로 제출합니다. | 되돌릴 수 없습니다. 장바구니 항목, 청구 주소 및 결제 방법이 필요합니다. 장바구니가 가상이 아닌 경우 에는 배송 주소와 배송 방법도 필요합니다. |
| `guest_order` | 주문 번호, 이메일 및 청구 성별로 게스트 주문 세부 정보를 검색합니다. | 세부 사항은 순서와 일치해야 합니다. |
| `guest_order_by_token` | `place_order`이(가) 반환하는 주문 토큰으로 게스트 주문 세부 정보를 검색합니다. | 토큰이 있는 경우 `guest_order` 대신 사용하세요. `guest_order`에 필요한 조회 필드가 릴리스 간에 다르지만 모든 Commerce 버전에서 작동합니다. |
| `customer_orders` | 로그인한 고객의 주문, 최신 주문 먼저 또는 주문 번호별로 한 주문에 대한 전체 세부 정보를 검색합니다. | 쇼핑객 토큰이 필요합니다. 게스트 주문 조회는 주문을 반환하지 않으므로 등록된 고객의 경우 `guest_order` 대신 사용합니다. 연결된 스토어 보기에서만 주문을 반환합니다. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

결제 도구는 Commerce 스토어에 대해 이미 구성된 결제 방법을 선택합니다. [!DNL Payment Services] 전자 지갑 메서드는 추가 도구를 사용합니다. [결제 서비스 전자 지갑 결제 설정 [!DNL Google Pay]](payments-integration.md) 및 [통화 순서 설정](#wallet-payments)을 참조하십시오. 기타 지불 프로세서 통합에 대해서는 [!DNL Adobe Commerce] 담당자에게 문의하십시오.

### 게스트 체크아웃을 위한 콜 주문 {#guest-checkout}

1. 게스트 이메일을 `set_guest_email`(으)로 설정합니다.
1. 배송 주소를 `set_shipping_address`(으)로 설정합니다.
1. `get_available_shipping_methods`을(를) 사용하여 배송 방법을 검색한 다음 `set_shipping_method`을(를) 사용하여 하나를 선택하십시오.
1. 청구 주소를 `set_billing_address`(으)로 설정합니다.
1. `get_available_payment_methods`(으)로 결제 방법을 검색한 다음 `set_payment_method`(으)로 결제 방법을 선택하십시오.
1. 장바구니를 쇼핑객과 검토하고 확인을 받습니다.
1. `place_order`(으)로 주문을 제출합니다.

>[!CAUTION]
>
>`place_order`은(는) 되돌릴 수 없습니다. 전화하기 전에 항상 쇼핑객의 확인을 받아라.

### [!DNL Payment Services] 전자 지갑 결제 통화 순서 {#wallet-payments}

[!DNL Google Pay], [!DNL Apple Pay] 및 [!DNL PayPal] 스마트 단추의 경우 [게스트 체크아웃 호출 순서](#guest-checkout)의 5단계를 다음 단계로 바꾸십시오.

1. 전자 지갑 메서드가 `get_payment_configuration`을(를) 사용하여 활성화되었는지 확인합니다.
1. `create_payment_order`(으)로 [!DNL Payment Services] 주문을 만들고 반환된 `id` 및 `mp_order_id`을(를) 저장합니다.
1. 쇼핑객에게 지갑에 있는 결제를 확인하라고 하세요.
1. `set_payment_method`(으)로 결제 방법을 설정합니다. `mp_order_id`을(를) `payments_order_id`(으)로, `id`을(를) `paypal_order_id`(으)로 전달합니다.
1. 주문 상태가 `get_payment_order`(으)로 `APPROVED`인지 확인하십시오.

그런 다음 장바구니를 쇼핑객과 검토하고 주문을 `place_order`에 제출합니다.

응용 프로그램에서 수행하는 [!DNL PayPal] 호출과 예제 코드를 포함한 전체 [!DNL Google Pay] 흐름에 대해서는 [설정 [!DNL Google Pay]](payments-integration.md)을 참조하십시오.

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## 사용자 정의 도구 {#custom-tools}

등록한 사용자 지정 도구는 기본 도구와 함께 `tools/list`에 나타납니다. [사용자 지정 도구 서버 만들기](custom-tools/create-server.md)를 참조하십시오.
