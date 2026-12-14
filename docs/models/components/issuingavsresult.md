# IssuingAVSResult

The result of Moov's address verification (AVS) check.

## Example Usage

```python
from moovio_sdk.models.components import IssuingAVSResult

value = IssuingAVSResult.FULL_MATCH

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `FULL_MATCH`         | full-match           |
| `ADDRESS_MATCH_ONLY` | address-match-only   |
| `POSTAL_MATCH_ONLY`  | postal-match-only    |
| `NO_MATCH`           | no-match             |
| `NOT_REQUESTED`      | not-requested        |
| `UNAVAILABLE`        | unavailable          |
| `NOT_CHECKED`        | not-checked          |