# CollectFunds

Underwriting data for the collect-funds capabilities, grouped by payment method.


## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ach`                                                                                                | [Optional[components.CollectFundsAch]](../../models/components/collectfundsach.md)                   | :heavy_minus_sign:                                                                                   | Underwriting data for the `collect-funds.ach` capability.                                            |
| `card_payments`                                                                                      | [Optional[components.CollectFundsCardPayments]](../../models/components/collectfundscardpayments.md) | :heavy_minus_sign:                                                                                   | Underwriting data for the `collect-funds.card-payments` capability.                                  |