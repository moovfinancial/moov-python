# RTATransactionType

Indicates whether the transaction is a purchase or a refund.

## Example Usage

```python
from moovio_sdk.models.components import RTATransactionType

value = RTATransactionType.PURCHASE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PURCHASE` | purchase   |
| `REFUND`   | refund     |