# RTAClearing

Details of a clearing.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `capture_sequence`                                                                      | *Optional[int]*                                                                         | :heavy_minus_sign:                                                                      | The position of this clearing among the clearings for the authorization, starting at 1. |
| `is_final_capture`                                                                      | *Optional[bool]*                                                                        | :heavy_minus_sign:                                                                      | Whether this is the last clearing for the authorization.                                |
| `original_authorization_amount`                                                         | [Optional[components.AmountDecimal]](../../models/components/amountdecimal.md)          | :heavy_minus_sign:                                                                      | The amount of the original authorization.                                               |
| `remaining_hold_amount`                                                                 | [Optional[components.AmountDecimal]](../../models/components/amountdecimal.md)          | :heavy_minus_sign:                                                                      | The amount still held on the authorization after this clearing.                         |