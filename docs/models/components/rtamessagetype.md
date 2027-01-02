# RTAMessageType

Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message.

## Example Usage

```python
from moovio_sdk.models.components import RTAMessageType

value = RTAMessageType.AUTHORIZATION_REQUEST

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `AUTHORIZATION_REQUEST`  | authorization-request    |
| `AUTHORIZATION_OUTCOME`  | authorization-outcome    |
| `AUTHORIZATION_ADVICE`   | authorization-advice     |
| `AUTHORIZATION_REVERSAL` | authorization-reversal   |
| `AUTHORIZATION_EXPIRED`  | authorization-expired    |
| `CLEARING`               | clearing                 |
| `CLEARING_FORCE_POST`    | clearing-force-post      |