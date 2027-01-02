# RTAMetadata

Key-value pairs the integrator has stored on each resource involved in the authorization.


## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `account`                           | Dict[str, *str*]                    | :heavy_minus_sign:                  | Metadata stored on the account.     |
| `card`                              | Dict[str, *str*]                    | :heavy_minus_sign:                  | Metadata stored on the card.        |
| `cardholder`                        | Dict[str, *str*]                    | :heavy_minus_sign:                  | Metadata stored on the cardholder.  |
| `transaction`                       | Dict[str, *str*]                    | :heavy_minus_sign:                  | Metadata stored on the transaction. |