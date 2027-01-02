# RTADeliveryStatus

The delivery status of a real-time authorization (RTA) message.

## Example Usage

```python
from moovio_sdk.models.components import RTADeliveryStatus

value = RTADeliveryStatus.PENDING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `DELIVERED` | delivered   |
| `FAILED`    | failed      |