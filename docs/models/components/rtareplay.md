# RTAReplay

Request body to replay messages: Moov delivers them to the endpoint again.

Send exactly one of `messageIDs`, `authorizationID`, or a time range (`startDateTime` and `endDateTime`).
`statuses` can only be combined with a time range.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `message_i_ds`                                                                     | List[*str*]                                                                        | :heavy_minus_sign:                                                                 | The IDs of the messages to replay.                                                 |
| `authorization_id`                                                                 | *Optional[str]*                                                                    | :heavy_minus_sign:                                                                 | Replay every message about this authorization.                                     |
| `start_date_time`                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)               | :heavy_minus_sign:                                                                 | Inclusive start of the time range of messages to replay. Requires `endDateTime`.   |
| `end_date_time`                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)               | :heavy_minus_sign:                                                                 | Exclusive end of the time range of messages to replay. Requires `startDateTime`.   |
| `statuses`                                                                         | List[[components.RTADeliveryStatus](../../models/components/rtadeliverystatus.md)] | :heavy_minus_sign:                                                                 | Only replay messages with these delivery statuses. Defaults to all statuses.       |