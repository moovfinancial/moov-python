# NetworkIdentifierProgram

The card program for a network identifier. `card-present` is returned when a separate enabled card-present assignment exists; once consolidated into a single acquiring assignment, only `acquiring` is returned.

## Example Usage

```python
from moovio_sdk.models.components import NetworkIdentifierProgram

value = NetworkIdentifierProgram.ACQUIRING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ACQUIRING`    | acquiring      |
| `PUSH`         | push           |
| `PULL`         | pull           |
| `CARD_PRESENT` | card-present   |