# RTASigningSecret

A secret Moov uses to sign real-time authorization messages (`X-Moov-Signature`).

Moov signs each message with the `primary` secret and, when one exists, the `secondary` secret, one signature for each.

A message is valid if any signature matches a non-retired secret you have, so you can deploy a new secret at any time after you generate it.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `signing_secret_id`                                                                    | *str*                                                                                  | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `status`                                                                               | [components.RTASigningSecretStatus](../../models/components/rtasigningsecretstatus.md) | :heavy_check_mark:                                                                     | Where a signing secret is in its rotation.                                             |
| `created_on`                                                                           | [date](https://docs.python.org/3/library/datetime.html#date-objects)                   | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `retired_on`                                                                           | [date](https://docs.python.org/3/library/datetime.html#date-objects)                   | :heavy_minus_sign:                                                                     | N/A                                                                                    |