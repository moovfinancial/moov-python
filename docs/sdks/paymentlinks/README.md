# PaymentLinks

## Overview

### Available Operations

* [create](#create) - Create a payment link that allows an end user to make a payment on Moov's hosted payment link page.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [list](#list) - List all the payment links created under a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [get](#get) - Retrieve a payment link by code.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [update](#update) - Update a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [disable](#disable) - Disable a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [get_qr_code](#get_qr_code) - Retrieve the payment link encoded in a QR code. 

Use the `Accept` header to specify the format of the response. Supported formats are `application/json` and `image/png`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

## create

Create a payment link that allows an end user to make a payment on Moov's hosted payment link page.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPaymentLink" method="post" path="/accounts/{accountID}/payment-links" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.create(account_id="cc1d04a8-03b1-4600-b675-e6180d574074", partner_account_id="d290f1ee-6c54-4b01-90e6-d701748f0851", merchant_payment_method_id="4c4e7f8e-81f4-4f3d-8f6f-6f6e7f8e4c4e", amount={
        "currency": "USD",
        "value": 2500,
    }, display={
        "title": "Claim your payout",
        "description": "Q3 rebate payout.",
        "call_to_action": components.CallToAction.CONFIRM,
    }, sales_tax_amount={
        "currency": "USD",
        "value": 1204,
    }, payment={
        "allowed_methods": [
            components.CollectionPaymentMethodType.GOOGLE_PAY,
        ],
        "card_details": {
            "dynamic_descriptor": "WhlBdy *Yoga 11-12",
        },
        "ach_details": {
            "company_entry_description": "Gym dues",
            "originating_company_name": "Whole Body Fit",
        },
    }, payout={
        "allowed_methods": [
            components.DisbursementPaymentMethodType.PUSH_TO_CARD,
            components.DisbursementPaymentMethodType.PUSH_TO_APPLE_PAY,
            components.DisbursementPaymentMethodType.RTP_CREDIT,
            components.DisbursementPaymentMethodType.ACH_CREDIT_STANDARD,
        ],
        "recipient": {
            "email": "jordan@example.com",
        },
        "push_options": {
            "allowed_speeds": [
                components.PushDeliverySpeed.INSTANT,
                components.PushDeliverySpeed.DEFERRED,
            ],
            "deferred_by": "24h",
        },
    }, line_items={
        "items": [],
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                                                                                             | Required                                                                                                                                                                                                                                                                                         | Description                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `account_id`                                                                                                                                                                                                                                                                                     | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | The merchant account ID.                                                                                                                                                                                                                                                                         |
| `partner_account_id`                                                                                                                                                                                                                                                                             | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | The partner's Moov account ID.                                                                                                                                                                                                                                                                   |
| `merchant_payment_method_id`                                                                                                                                                                                                                                                                     | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | The merchant's preferred payment method ID. Must be a wallet payment method.                                                                                                                                                                                                                     |
| `amount`                                                                                                                                                                                                                                                                                         | [components.Amount](../../models/components/amount.md)                                                                                                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                                                                                                                                               | The fixed amount of the payment link.<br/><br/>In API versions before `2026.07.00`, this was a required field.<br/><br/>In API version `2026.07.00` and beyond, this field is required for `payment` and `payout` links and must be<br/>omitted for `customAmountPayment` links, where the payor chooses the amount. |
| `display`                                                                                                                                                                                                                                                                                        | [components.PaymentLinkDisplayOptions](../../models/components/paymentlinkdisplayoptions.md)                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                                                                                               | Customizable display options for a payment link.                                                                                                                                                                                                                                                 |
| `sales_tax_amount`                                                                                                                                                                                                                                                                               | [Optional[components.Amount]](../../models/components/amount.md)                                                                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Optional sales tax amount.                                                                                                                                                                                                                                                                       |
| `max_uses`                                                                                                                                                                                                                                                                                       | *Optional[int]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | An optional limit on the number of times this payment link can be used.<br/><br/>**For payouts, `maxUses` is always 1.**                                                                                                                                                                         |
| `expires_on`                                                                                                                                                                                                                                                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | An optional expiration date for this payment link.                                                                                                                                                                                                                                               |
| `customer`                                                                                                                                                                                                                                                                                       | [Optional[components.PaymentLinkCustomerOptions]](../../models/components/paymentlinkcustomeroptions.md)                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `payment`                                                                                                                                                                                                                                                                                        | [Optional[components.PaymentLinkPaymentDetails]](../../models/components/paymentlinkpaymentdetails.md)                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Options for payment links used to collect payment.                                                                                                                                                                                                                                               |
| `payout`                                                                                                                                                                                                                                                                                         | [Optional[components.PaymentLinkPayoutDetails]](../../models/components/paymentlinkpayoutdetails.md)                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Options for payout links used to send a payout.                                                                                                                                                                                                                                                  |
| `line_items`                                                                                                                                                                                                                                                                                     | [Optional[components.CreatePaymentLinkLineItems]](../../models/components/createpaymentlinklineitems.md)                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | An optional collection of line items for a payment link.<br/>When line items are provided, their total plus tax must equal the payment link amount.                                                                                                                                              |
| `retries`                                                                                                                                                                                                                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                              |

### Response

**[operations.CreatePaymentLinkResponse](../../models/operations/createpaymentlinkresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| errors.GenericError           | 400, 409                      | application/json              |
| errors.CreatePaymentLinkError | 422                           | application/json              |
| errors.APIError               | 4XX, 5XX                      | \*/\*                         |

## list

List all the payment links created under a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPaymentLinks" method="get" path="/accounts/{accountID}/payment-links" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.list(account_id="d1039e6d-21ee-4a29-8adf-1dd2a6625a0d", skip=60, count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                | *str*                                                                                                       | :heavy_check_mark:                                                                                          | The merchant account ID.                                                                                    |                                                                                                             |
| `skip`                                                                                                      | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `types`                                                                                                     | List[[components.PaymentLinkType](../../models/components/paymentlinktype.md)]                              | :heavy_minus_sign:                                                                                          | A comma-separated list of payment link types to filter results.                                             |                                                                                                             |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[operations.ListPaymentLinksResponse](../../models/operations/listpaymentlinksresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## get

Retrieve a payment link by code.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPaymentLink" method="get" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.get(account_id="323f95b1-3798-4203-8a73-5c8668a9226e", payment_link_code="uc7ZYKrMhi")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `account_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | The merchant account ID.                                            |                                                                     |
| `payment_link_code`                                                 | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 | uc7ZYKrMhi                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[operations.GetPaymentLinkResponse](../../models/operations/getpaymentlinkresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## update

Update a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePaymentLink" method="patch" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.update(account_id="ddad6613-2350-446a-883b-f76abb2cd4ea", payment_link_code="uc7ZYKrMhi", amount={
        "currency": "USD",
        "value": 12099,
    }, sales_tax_amount={
        "currency": "USD",
        "value": 1204,
    }, payment={
        "card_details": {
            "dynamic_descriptor": "WhlBdy *Yoga 11-12",
        },
        "ach_details": {
            "company_entry_description": "Gym dues",
            "originating_company_name": "Whole Body Fit",
        },
    }, payout={
        "allowed_methods": [
            components.DisbursementPaymentMethodType.PUSH_TO_CARD,
            components.DisbursementPaymentMethodType.RTP_CREDIT,
        ],
        "recipient": {
            "email": "jordan@example.com",
        },
    }, line_items={
        "items": [
            {
                "name": "<value>",
                "base_price": {
                    "currency": "USD",
                    "value_decimal": "12.987654321",
                },
                "quantity": 833079,
                "options": [
                    {
                        "name": "<value>",
                        "quantity": 819603,
                        "price_modifier": {
                            "currency": "USD",
                            "value_decimal": "12.987654321",
                        },
                    },
                ],
            },
        ],
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                       | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     | Example                                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                                                    | *str*                                                                                                                                           | :heavy_check_mark:                                                                                                                              | The merchant account ID.                                                                                                                        |                                                                                                                                                 |
| `payment_link_code`                                                                                                                             | *str*                                                                                                                                           | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             | uc7ZYKrMhi                                                                                                                                      |
| `amount`                                                                                                                                        | [Optional[components.AmountUpdate]](../../models/components/amountupdate.md)                                                                    | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |                                                                                                                                                 |
| `sales_tax_amount`                                                                                                                              | [Optional[components.AmountUpdate]](../../models/components/amountupdate.md)                                                                    | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |                                                                                                                                                 |
| `expires_on`                                                                                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                            | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |                                                                                                                                                 |
| `display`                                                                                                                                       | [Optional[components.PaymentLinkDisplayOptionsUpdate]](../../models/components/paymentlinkdisplayoptionsupdate.md)                              | :heavy_minus_sign:                                                                                                                              | Customizable display options for a payment link.                                                                                                |                                                                                                                                                 |
| `customer`                                                                                                                                      | [Optional[components.PaymentLinkCustomerOptions]](../../models/components/paymentlinkcustomeroptions.md)                                        | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |                                                                                                                                                 |
| `payment`                                                                                                                                       | [Optional[components.PaymentLinkPaymentDetailsUpdate]](../../models/components/paymentlinkpaymentdetailsupdate.md)                              | :heavy_minus_sign:                                                                                                                              | Options for payment links used to collect payment.                                                                                              |                                                                                                                                                 |
| `payout`                                                                                                                                        | [Optional[components.PaymentLinkPayoutDetailsUpdate]](../../models/components/paymentlinkpayoutdetailsupdate.md)                                | :heavy_minus_sign:                                                                                                                              | Options for payout links used to send a payout.                                                                                                 |                                                                                                                                                 |
| `line_items`                                                                                                                                    | [Optional[components.CreatePaymentLinkLineItemsUpdate]](../../models/components/createpaymentlinklineitemsupdate.md)                            | :heavy_minus_sign:                                                                                                                              | An optional collection of line items for a payment link.<br/>When line items are provided, their total plus tax must equal the payment link amount. |                                                                                                                                                 |
| `retries`                                                                                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                | :heavy_minus_sign:                                                                                                                              | Configuration to override the default retry behavior of the client.                                                                             |                                                                                                                                                 |

### Response

**[operations.UpdatePaymentLinkResponse](../../models/operations/updatepaymentlinkresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| errors.GenericError           | 400, 409                      | application/json              |
| errors.UpdatePaymentLinkError | 422                           | application/json              |
| errors.APIError               | 4XX, 5XX                      | \*/\*                         |

## disable

Disable a payment link.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="disablePaymentLink" method="delete" path="/accounts/{accountID}/payment-links/{paymentLinkCode}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.disable(account_id="c1cf000d-0dd9-4dec-bd5e-a88e135adf82", payment_link_code="uc7ZYKrMhi")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `account_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | The merchant account ID.                                            |                                                                     |
| `payment_link_code`                                                 | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 | uc7ZYKrMhi                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[operations.DisablePaymentLinkResponse](../../models/operations/disablepaymentlinkresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## get_qr_code

Retrieve the payment link encoded in a QR code. 

Use the `Accept` header to specify the format of the response. Supported formats are `application/json` and `image/png`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPaymentLinkQRCode" method="get" path="/accounts/{accountID}/payment-links/{paymentLinkCode}/qrcode" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.payment_links.get_qr_code(account_id="2f01a42a-aa5a-424f-9f47-6f8999ed05dc", payment_link_code="uc7ZYKrMhi")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `account_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | The merchant account ID.                                            |                                                                     |
| `payment_link_code`                                                 | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 | uc7ZYKrMhi                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[operations.GetPaymentLinkQRCodeResponse](../../models/operations/getpaymentlinkqrcoderesponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |