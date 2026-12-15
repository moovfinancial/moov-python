# RTAFallbackAction

The result Moov sends to the card network when a fallback applies.

## Example Usage

```python
from moovio_sdk.models.components import RTAFallbackAction

value = RTAFallbackAction.USE_PRELIMINARY

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `USE_PRELIMINARY` | use-preliminary   |
| `DECLINE`         | decline           |