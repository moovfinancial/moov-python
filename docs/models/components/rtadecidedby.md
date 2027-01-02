# RTADecidedBy

Identifies who made the decision on a card authorization.

## Example Usage

```python
from moovio_sdk.models.components import RTADecidedBy

value = RTADecidedBy.INTEGRATOR

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `INTEGRATOR`       | integrator         |
| `MOOV_PRELIMINARY` | moov-preliminary   |
| `MOOV_FALLBACK`    | moov-fallback      |
| `MOOV_STIP`        | moov-stip          |
| `MOOV_HARD_CHECK`  | moov-hard-check    |