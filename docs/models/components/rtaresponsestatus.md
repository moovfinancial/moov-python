# RTAResponseStatus

Identifies what happened to the integrator's response to a request for an authorization decision.

## Example Usage

```python
from moovio_sdk.models.components import RTAResponseStatus

value = RTAResponseStatus.RECEIVED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `RECEIVED`      | received        |
| `LATE`          | late            |
| `TIMEOUT`       | timeout         |
| `INVALID`       | invalid         |
| `NOT_REQUESTED` | not-requested   |