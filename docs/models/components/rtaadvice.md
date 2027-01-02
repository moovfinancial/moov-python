# RTAAdvice

Details of a decision the card network made without asking Moov.


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `network_response_code`                                                         | *Optional[str]*                                                                 | :heavy_minus_sign:                                                              | The raw response code the card network returned.                                |
| `stand_in`                                                                      | *bool*                                                                          | :heavy_check_mark:                                                              | Indicates whether the card network decided through its own stand-in processing. |