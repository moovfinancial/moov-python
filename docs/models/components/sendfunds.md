# SendFunds

Underwriting data for the send-funds capabilities, grouped by payment method.


## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ach`                                                                                        | [Optional[components.SendFundsAch]](../../models/components/sendfundsach.md)                 | :heavy_minus_sign:                                                                           | Underwriting data for the `send-funds.ach` capability.                                       |
| `push_to_card`                                                                               | [Optional[components.SendFundsPushToCard]](../../models/components/sendfundspushtocard.md)   | :heavy_minus_sign:                                                                           | Underwriting data for the `send-funds.push-to-card` capability.                              |
| `rtp`                                                                                        | [Optional[components.SendFundsRtp]](../../models/components/sendfundsrtp.md)                 | :heavy_minus_sign:                                                                           | Underwriting data for the `send-funds.rtp` capability.                                       |
| `instant_bank`                                                                               | [Optional[components.SendFundsInstantBank]](../../models/components/sendfundsinstantbank.md) | :heavy_minus_sign:                                                                           | Underwriting data for the `send-funds.instant-bank` capability.                              |