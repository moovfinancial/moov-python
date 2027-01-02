# RTAReversal

Details of an authorization reversal.


## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `type`                                                                         | [components.RTAReversalType](../../models/components/rtareversaltype.md)       | :heavy_check_mark:                                                             | Indicates whether a reversal undoes all or part of an authorization.           |
| `amount`                                                                       | [Optional[components.AmountDecimal]](../../models/components/amountdecimal.md) | :heavy_minus_sign:                                                             | The amount reversed.                                                           |