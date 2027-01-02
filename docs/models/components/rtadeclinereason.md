# RTADeclineReason

Why a card authorization was declined. Some reasons can only come from Moov,
while others can come from either the integrator or Moov.

## Example Usage

```python
from moovio_sdk.models.components import RTADeclineReason

value = RTADeclineReason.INVALID_CARD

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `INVALID_CARD`                  | invalid-card                    |
| `EXPIRED_CARD`                  | expired-card                    |
| `CRYPTOGRAM_FAILED`             | cryptogram-failed               |
| `CVV_MISMATCH`                  | cvv-mismatch                    |
| `INCORRECT_PIN`                 | incorrect-pin                   |
| `PIN_TRIES_EXCEEDED`            | pin-tries-exceeded              |
| `CARD_CLOSED`                   | card-closed                     |
| `CARD_PAUSED`                   | card-paused                     |
| `LOST_CARD`                     | lost-card                       |
| `STOLEN_CARD`                   | stolen-card                     |
| `SANCTIONS_MATCH`               | sanctions-match                 |
| `INSUFFICIENT_FUNDS`            | insufficient-funds              |
| `EXCEEDS_AMOUNT_LIMIT`          | exceeds-amount-limit            |
| `EXCEEDS_FREQUENCY_LIMIT`       | exceeds-frequency-limit         |
| `TRANSACTION_NOT_PERMITTED`     | transaction-not-permitted       |
| `MERCHANT_BLOCKED`              | merchant-blocked                |
| `SUSPECTED_FRAUD`               | suspected-fraud                 |
| `AVS_MISMATCH`                  | avs-mismatch                    |
| `ACCOUNT_CLOSED`                | account-closed                  |
| `DO_NOT_HONOR`                  | do-not-honor                    |
| `STOP_PAYMENT`                  | stop-payment                    |
| `REVOKE_MERCHANT_AUTHORIZATION` | revoke-merchant-authorization   |
| `REVOKE_ALL_AUTHORIZATIONS`     | revoke-all-authorizations       |
| `OTHER`                         | other                           |