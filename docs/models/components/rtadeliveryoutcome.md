# RTADeliveryOutcome

The result of a delivery attempt.

## Example Usage

```python
from moovio_sdk.models.components import RTADeliveryOutcome

value = RTADeliveryOutcome.DELIVERED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `DELIVERED`        | delivered          |
| `THROTTLED`        | throttled          |
| `SETUP_ERROR`      | setup-error        |
| `REJECTED`         | rejected           |
| `SERVER_ERROR`     | server-error       |
| `TIMEOUT`          | timeout            |
| `TLS_ERROR`        | tls-error          |
| `CONNECTION_ERROR` | connection-error   |