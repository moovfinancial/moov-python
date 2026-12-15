# CreateRTAFallback

Fallback settings for a new configuration. Unset settings use Moov's defaults.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `timeout`                                                                              | [Optional[components.RTAFallbackAction]](../../models/components/rtafallbackaction.md) | :heavy_minus_sign:                                                                     | The result Moov sends to the card network when a fallback applies.                     |
| `invalid`                                                                              | [Optional[components.RTAFallbackAction]](../../models/components/rtafallbackaction.md) | :heavy_minus_sign:                                                                     | The result Moov sends to the card network when a fallback applies.                     |