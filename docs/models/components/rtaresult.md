# RTAResult

The decision made on a card authorization.

## Example Usage

```python
from moovio_sdk.models.components import RTAResult

value = RTAResult.APPROVED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `APPROVED`           | approved             |
| `PARTIALLY_APPROVED` | partially-approved   |
| `DECLINED`           | declined             |