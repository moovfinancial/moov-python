# TicketPaymentReport

A payment report that a ticket was created from.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `reason`                                                                                | *str*                                                                                   | :heavy_check_mark:                                                                      | Why the payment was reported, such as `sent-by-mistake` or `suspected-scam`.            |
| `subreason`                                                                             | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | A more specific reason, such as `wrong-person` or `wrong-amount` for `sent-by-mistake`. |
| `payment_id`                                                                            | *str*                                                                                   | :heavy_check_mark:                                                                      | ID of the reported payment.                                                             |
| `payment_type`                                                                          | [components.TicketPaymentType](../../models/components/ticketpaymenttype.md)            | :heavy_check_mark:                                                                      | Whether the reported payment is a payout or a request.                                  |