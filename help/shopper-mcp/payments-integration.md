---
title: '[!DNL Google Pay] 설정'
description: 결제 흐름, 구현한 구성 요소 및 예제 코드를 포함하여 [!DNL Payment Services]이(가) 있는 구매자 MCP 서버를 통해 [!DNL Google Pay]을(를) 수락합니다.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# [!DNL Google Pay] 설정

쇼핑객은 웹 또는 채팅 인터페이스 또는 대리인을 통해 [!DNL Google Pay]&#x200B;(으)로 결제할 수 있습니다. 구매자 MCP 서버는 결제의 Commerce 측면을 처리합니다. 응용 프로그램에서 [!DNL Google Pay] 토큰을 수집하고 [!DNL PayPal]&#x200B;(으)로 승인하며 주문을 합니다.

>[!NOTE]
>
>체크아웃 및 결제 도구는 [조기 액세스](early-access.md)에 있습니다. [!DNL Adobe Commerce]은(는) 클라우드 인프라 또는 온프레미스에서 [!DNL Google Pay]을(를), [!DNL Adobe Commerce as a Cloud Service]은(는) 북미(NA), 유럽 연합(EU), 영국(UK), 싱가포르(SG) 및 호주(AU)에서만 사용할 수 있습니다. 아직 인도(IN) 및 일본(JP)에서는 사용할 수 없습니다.

## 사전 요구 사항 {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md)이(가) 온보딩되었으며 [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button)이(가) 활성화되었습니다.
- [!DNL Google Pay] 결제 작업이 **[!UICONTROL Authorize]** 또는 **[!UICONTROL Authorize and Capture]**(으)로 설정되어 있습니다(**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_). [구성 [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay)을 참조하세요.
- [!DNL Google Pay] API 서비스 약관, 사용 제한 정책 및 브랜드 지침을 준수해야 합니다.
- 체크아웃 페이지는 HTTPS를 통해 제공됩니다.

## Shopper MCP Server 제공 {#provided}

| 도구 | 사용 |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] 클라이언트 ID, 판매자 ID 및 환경 |
| `get_cart` | 장바구니 합계; 주소 및 배송이 설정되었는지 확인 |
| `create_payment_order` | 지급 주문을 생성합니다. [!DNL PayPal] 주문 ID 및 결제 주문 ID를 반환합니다. |
| `set_payment_method` | [!DNL Google Pay]을(를) 장바구니의 결제 방법으로 설정합니다. |
| `place_order` | 주문합니다. Commerce에서 결제 승인 또는 캡처 |

각 도구에 대한 자세한 내용은 [도구 참조](tools-reference.md#checkout)를 참조하세요.

## 구현 내용 {#implement}

| 구성 요소 | 목적 |
| --- | --- |
| [!DNL Google Pay] 구성 | [!DNL Google Pay] 요청에 대한 게이트웨이 설정을 가져오려면 [!DNL PayPal] `GetGooglePayConfig`을(를) 호출하십시오. |
| 토큰 컬렉션 | 웹: [!DNL Google Pay] 단추 및 결제 시트. 에이전트: 에이전트 플랫폼에서 `paymentMethodData`을(를) 반환합니다. |
| 결제 승인 | 토큰을 [!DNL PayPal] 주문에 첨부하려면 [!DNL PayPal] `ApproveGooglePayPayment`을(를) 호출하십시오. |
| 결산 | 애플리케이션 코드에서 지급 단계를 순서대로 실행합니다. |

## 결제 플로우 {#payment-flow}

1. 장바구니에서 배송 주소, 청구 주소 및 배송 방법을 설정합니다. [게스트 체크아웃을 위한 통화 순서](tools-reference.md#guest-checkout)를 참조하세요.
1. [!DNL Google Pay] 요청을 빌드합니다. `get_payment_configuration`을(를) 호출한 다음 [!DNL PayPal] `GetGooglePayConfig`을(를) 호출합니다. `get_cart`의 장바구니 합계를 최종 가격(`totalPriceStatus: FINAL`)으로 사용합니다.
1. 구매자의 [!DNL Google Pay] 토큰(`paymentMethodData`)을 수집합니다. `isReadyToPay`이(가) 성공하는 경우에만 웹에서 [!DNL Google Pay] 단추를 표시합니다.
1. `create_payment_order`(으)로 전화합니다.
1. 토큰과 [!DNL PayPal] 주문 ID를 사용하여 [!DNL PayPal] `ApproveGooglePayPayment`을(를) 호출합니다.
1. 두 주문 ID를 모두 사용하여 `set_payment_method`을(를) 호출합니다.
1. `place_order`(으)로 전화를 걸어 주문 번호를 반환합니다.

>[!IMPORTANT]
>
>첫 번째 오류에서 중지합니다. 4-7단계를 자동으로 다시 시도하지 마십시오. 각 단계는 지급을 생성하거나 변경하기 때문입니다.

## 보안 및 결제 처리 {#security}

- [!DNL Google Pay] 토큰만 [!DNL PayPal]&#x200B;(으)로 보냅니다. 기록하거나 언어 모델에 전달하지 마십시오.
- 언어 모델에서 선택한 도구 호출이 아닌 애플리케이션 코드에서 결제를 실행합니다.
- [!DNL PayPal]이(가) `PAYER_ACTION_REQUIRED`을(를) 반환하는 경우 3차원 보안을 처리합니다. 이 예는 이를 다루지 않습니다.

## 테스트 {#testing}

- [!DNL PayPal] 샌드박스를 사용합니다. [!DNL Google Pay]이(가) `TEST` 모드에서 실행됩니다. [샌드박스 테스트](/help/payment-services/sandbox.md)를 참조하세요.
- [!DNL PayPal]의 [!DNL Google Pay] 테스트 카드를 사용하십시오(예: Visa `4566 2015 6284 9481`).
- 브라우저에서 로컬 테스트를 위해 `http://localhost`을(를) 허용합니다.

## 예제 코드 {#example-code}

`call_tool(name, args)`은(는) MCP 클라이언트 호출이며 구문 분석된 JSON 결과를 반환합니다. 에이전트는 브라우저 예제를 건너뛰고 에이전트 플랫폼에서 `settle_google_pay`(으)로 `paymentMethodData`을(를) 전달합니다.

### 서버(Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### 브라우저 {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
