# RTABalanceChange

Indicates whether the transaction increases or decreases the cardholder's available balance.

## Example Usage

```python
from moovio_sdk.models.components import RTABalanceChange

value = RTABalanceChange.INCREASE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `INCREASE` | increase   |
| `DECREASE` | decrease   |