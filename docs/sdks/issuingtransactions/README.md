# IssuingTransactions

## Overview

### Available Operations

* [create_rta_config](#create_rta_config) - Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [get_rta_config](#get_rta_config) - Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [update_rta_config](#update_rta_config) - Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [list_rta_delivery_states](#list_rta_delivery_states) - List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list_rta_messages](#list_rta_messages) - List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [get_rta_message](#get_rta_message) - Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [replay_rta_messages](#replay_rta_messages) - Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.
* [create_rta_signing_secret](#create_rta_signing_secret) - Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [list_rta_signing_secrets](#list_rta_signing_secrets) - List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [retire_rta_signing_secret](#retire_rta_signing_secret) - Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [list_activity](#list_activity) - List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [get_activity](#get_activity) - Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list_authorizations](#list_authorizations) - List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [get_authorization](#get_authorization) - Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list_authorization_events](#list_authorization_events) - List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list](#list) - List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [get](#get) - Retrieves details of an issued card transaction associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

## create_rta_config

Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="createRTAConfig" method="post" path="/issuing/real-time-authorization/{accountID}/config" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.create_rta_config(account_id="<id>", notification_url="https://royal-precedent.info")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                            | Type                                                                                                                                                 | Required                                                                                                                                             | Description                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                                                         | *str*                                                                                                                                                | :heavy_check_mark:                                                                                                                                   | The Moov account that receives real-time authorization (RTA) messages.                                                                               |
| `notification_url`                                                                                                                                   | *str*                                                                                                                                                | :heavy_check_mark:                                                                                                                                   | The HTTPS URL that receives authorization outcomes and notifications.                                                                                |
| `notifications_enabled`                                                                                                                              | *Optional[bool]*                                                                                                                                     | :heavy_minus_sign:                                                                                                                                   | Whether Moov sends authorization outcomes and notifications to `notificationURL`.                                                                    |
| `server_capem`                                                                                                                                       | *Optional[str]*                                                                                                                                      | :heavy_minus_sign:                                                                                                                                   | Optional PEM-encoded CA certificates that Moov trusts for the server certificates of `notificationURL` and `decisionURL`, in addition to public CAs. |
| `decisions_enabled`                                                                                                                                  | *Optional[bool]*                                                                                                                                     | :heavy_minus_sign:                                                                                                                                   | Whether Moov sends authorization requests to `decisionURL`. Requires `notificationsEnabled`.                                                         |
| `decision_url`                                                                                                                                       | *Optional[str]*                                                                                                                                      | :heavy_minus_sign:                                                                                                                                   | The HTTPS URL that receives authorization requests. Required when `decisionsEnabled` is `true`.                                                      |
| `response_deadline_ms`                                                                                                                               | *Optional[int]*                                                                                                                                      | :heavy_minus_sign:                                                                                                                                   | How long, in milliseconds, Moov waits for a response to an authorization request.                                                                    |
| `fallback`                                                                                                                                           | [Optional[components.CreateRTAFallback]](../../models/components/creatertafallback.md)                                                               | :heavy_minus_sign:                                                                                                                                   | Fallback settings for a new configuration. Unset settings use Moov's defaults.                                                                       |
| `ledger_type`                                                                                                                                        | [Optional[components.RTALedgerType]](../../models/components/rtaledgertype.md)                                                                       | :heavy_minus_sign:                                                                                                                                   | Which system holds the card balances.                                                                                                                |
| `retries`                                                                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                     | :heavy_minus_sign:                                                                                                                                   | Configuration to override the default retry behavior of the client.                                                                                  |

### Response

**[operations.CreateRTAConfigResponse](../../models/operations/creatertaconfigresponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| errors.GenericError   | 400, 409              | application/json      |
| errors.RTAConfigError | 422                   | application/json      |
| errors.APIError       | 4XX, 5XX              | \*/\*                 |

## get_rta_config

Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getRTAConfig" method="get" path="/issuing/real-time-authorization/{accountID}/config" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.get_rta_config(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.GetRTAConfigResponse](../../models/operations/getrtaconfigresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## update_rta_config

Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateRTAConfig" method="patch" path="/issuing/real-time-authorization/{accountID}/config" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.update_rta_config(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                    | Type                                                                                                                                                                         | Required                                                                                                                                                                     | Description                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                                                                                 | *str*                                                                                                                                                                        | :heavy_check_mark:                                                                                                                                                           | The Moov account that receives real-time authorization (RTA) messages.                                                                                                       |
| `notifications_enabled`                                                                                                                                                      | *Optional[bool]*                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                           | Whether Moov sends authorization outcomes and notifications to `notificationURL`.<br/><br/>To pause all messages, set both `notificationsEnabled` and `decisionsEnabled` to `false`. |
| `notification_url`                                                                                                                                                           | *Optional[str]*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                           | The HTTPS URL that receives authorization outcomes and notifications.                                                                                                        |
| `server_capem`                                                                                                                                                               | *OptionalNullable[str]*                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                           | Optional PEM-encoded CA certificates that Moov trusts for the server certificates of `notificationURL` and `decisionURL`, in addition to public CAs.                         |
| `decisions_enabled`                                                                                                                                                          | *Optional[bool]*                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                           | Whether Moov sends authorization requests to `decisionURL`. Requires `notificationsEnabled`.                                                                                 |
| `decision_url`                                                                                                                                                               | *OptionalNullable[str]*                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                           | The HTTPS URL that receives authorization requests. Required when `decisionsEnabled` is `true`.                                                                              |
| `response_deadline_ms`                                                                                                                                                       | *OptionalNullable[int]*                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                           | How long, in milliseconds, Moov waits for a response to an authorization request.                                                                                            |
| `fallback`                                                                                                                                                                   | [Optional[components.UpdateRTAFallback]](../../models/components/updatertafallback.md)                                                                                       | :heavy_minus_sign:                                                                                                                                                           | Fallback settings to set. Send `null` to return a setting to Moov's default.                                                                                                 |
| `ledger_type`                                                                                                                                                                | [OptionalNullable[components.LedgerType]](../../models/components/ledgertype.md)                                                                                             | :heavy_minus_sign:                                                                                                                                                           | N/A                                                                                                                                                                          |
| `retries`                                                                                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                             | :heavy_minus_sign:                                                                                                                                                           | Configuration to override the default retry behavior of the client.                                                                                                          |

### Response

**[operations.UpdateRTAConfigResponse](../../models/operations/updatertaconfigresponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| errors.GenericError   | 400, 409              | application/json      |
| errors.RTAConfigError | 422                   | application/json      |
| errors.APIError       | 4XX, 5XX              | \*/\*                 |

## list_rta_delivery_states

List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listRTADeliveryStates" method="get" path="/issuing/real-time-authorization/{accountID}/delivery-states" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_rta_delivery_states(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.ListRTADeliveryStatesResponse](../../models/operations/listrtadeliverystatesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## list_rta_messages

List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listRTAMessages" method="get" path="/issuing/real-time-authorization/{accountID}/messages" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_rta_messages(account_id="<id>", count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                       | *str*                                                                                              | :heavy_check_mark:                                                                                 | The Moov account that receives real-time authorization (RTA) messages.                             |                                                                                                    |
| `after_message_id`                                                                                 | *Optional[str]*                                                                                    | :heavy_minus_sign:                                                                                 | Optional `messageID` of one of the account's messages. Returns only the messages created after it. |                                                                                                    |
| `count`                                                                                            | *Optional[int]*                                                                                    | :heavy_minus_sign:                                                                                 | Page size. Defaults to `20`, maximum `200`.                                                        | 20                                                                                                 |
| `start_date_time`                                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)                               | :heavy_minus_sign:                                                                                 | Optional date-time which inclusively filters all messages created after this date-time.            |                                                                                                    |
| `end_date_time`                                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                               | :heavy_minus_sign:                                                                                 | Optional date-time which exclusively filters all messages created before this date-time.           |                                                                                                    |
| `statuses`                                                                                         | List[[components.RTADeliveryStatus](../../models/components/rtadeliverystatus.md)]                 | :heavy_minus_sign:                                                                                 | Optional, comma-separated delivery statuses to filter results.                                     |                                                                                                    |
| `authorization_id`                                                                                 | *Optional[str]*                                                                                    | :heavy_minus_sign:                                                                                 | Optional ID of an authorization to return the messages about.                                      |                                                                                                    |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |                                                                                                    |

### Response

**[operations.ListRTAMessagesResponse](../../models/operations/listrtamessagesresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.GenericError         | 400                         | application/json            |
| errors.ListRTAMessagesError | 422                         | application/json            |
| errors.APIError             | 4XX, 5XX                    | \*/\*                       |

## get_rta_message

Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getRTAMessage" method="get" path="/issuing/real-time-authorization/{accountID}/messages/{messageID}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.get_rta_message(account_id="<id>", message_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `message_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The ID of the message.                                                 |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.GetRTAMessageResponse](../../models/operations/getrtamessageresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## replay_rta_messages

Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="replayRTAMessages" method="post" path="/issuing/real-time-authorization/{accountID}/replays" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.replay_rta_messages(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `account_id`                                                                       | *str*                                                                              | :heavy_check_mark:                                                                 | The Moov account that receives real-time authorization (RTA) messages.             |
| `message_i_ds`                                                                     | List[*str*]                                                                        | :heavy_minus_sign:                                                                 | The IDs of the messages to replay.                                                 |
| `authorization_id`                                                                 | *Optional[str]*                                                                    | :heavy_minus_sign:                                                                 | Replay every message about this authorization.                                     |
| `start_date_time`                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)               | :heavy_minus_sign:                                                                 | Inclusive start of the time range of messages to replay. Requires `endDateTime`.   |
| `end_date_time`                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)               | :heavy_minus_sign:                                                                 | Exclusive end of the time range of messages to replay. Requires `startDateTime`.   |
| `statuses`                                                                         | List[[components.RTADeliveryStatus](../../models/components/rtadeliverystatus.md)] | :heavy_minus_sign:                                                                 | Only replay messages with these delivery statuses. Defaults to all statuses.       |
| `retries`                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                   | :heavy_minus_sign:                                                                 | Configuration to override the default retry behavior of the client.                |

### Response

**[operations.ReplayRTAMessagesResponse](../../models/operations/replayrtamessagesresponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| errors.GenericError   | 400, 409              | application/json      |
| errors.RTAReplayError | 422                   | application/json      |
| errors.APIError       | 4XX, 5XX              | \*/\*                 |

## create_rta_signing_secret

Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="createRTASigningSecret" method="post" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.create_rta_signing_secret(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.CreateRTASigningSecretResponse](../../models/operations/creatertasigningsecretresponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| errors.GenericError | 400, 409            | application/json    |
| errors.APIError     | 4XX, 5XX            | \*/\*               |

## list_rta_signing_secrets

List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listRTASigningSecrets" method="get" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_rta_signing_secrets(account_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.ListRTASigningSecretsResponse](../../models/operations/listrtasigningsecretsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## retire_rta_signing_secret

Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="retireRTASigningSecret" method="delete" path="/issuing/real-time-authorization/{accountID}/signing-secrets/{signingSecretID}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.retire_rta_signing_secret(account_id="<id>", signing_secret_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `account_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `signing_secret_id`                                                    | *str*                                                                  | :heavy_check_mark:                                                     | N/A                                                                    |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |

### Response

**[operations.RetireRTASigningSecretResponse](../../models/operations/retirertasigningsecretresponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| errors.GenericError | 400, 409            | application/json    |
| errors.APIError     | 4XX, 5XX            | \*/\*               |

## list_activity

List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listIssuedCardActivity" method="get" path="/issuing/{accountID}/activity" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_activity(account_id="<id>", skip=60, count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                | *str*                                                                                                       | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `skip`                                                                                                      | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `issued_card_id`                                                                                            | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional ID of the issued card to filter results.                                                           |                                                                                                             |
| `authorized_user_account_id`                                                                                | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional identifier for the account of the card's authorized user.                                          |                                                                                                             |
| `statuses`                                                                                                  | List[[components.IssuingAuthorizationStatus](../../models/components/issuingauthorizationstatus.md)]        | :heavy_minus_sign:                                                                                          | Optional, comma-separated statuses of the activity to filter results.                                       |                                                                                                             |
| `start_date_time`                                                                                           | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which inclusively filters all activity created after this date-time.                     |                                                                                                             |
| `end_date_time`                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which exclusively filters all activity created before this date-time.                    |                                                                                                             |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[operations.ListIssuedCardActivityResponse](../../models/operations/listissuedcardactivityresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## get_activity

Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getIssuedCardActivity" method="get" path="/issuing/{accountID}/activity/{id}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.get_activity(account_id="<id>", id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `account_id`                                                                       | *str*                                                                              | :heavy_check_mark:                                                                 | The Moov business account for which cards have been issued.                        |
| `id`                                                                               | *str*                                                                              | :heavy_check_mark:                                                                 | The identifier for the activity item, either authorizationID or cardTransactionID. |
| `retries`                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                   | :heavy_minus_sign:                                                                 | Configuration to override the default retry behavior of the client.                |

### Response

**[operations.GetIssuedCardActivityResponse](../../models/operations/getissuedcardactivityresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## list_authorizations

List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listIssuedCardAuthorizations" method="get" path="/issuing/{accountID}/authorizations" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_authorizations(account_id="6465d95a-e945-4a49-8983-d74faa135bb4", skip=60, count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                | *str*                                                                                                       | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `skip`                                                                                                      | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `issued_card_id`                                                                                            | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional ID of the issued card to filter results.                                                           |                                                                                                             |
| `authorized_user_account_id`                                                                                | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional identifier for the account of the card's authorized user.                                          |                                                                                                             |
| `start_date_time`                                                                                           | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which inclusively filters all authorizations created after this date-time.               |                                                                                                             |
| `end_date_time`                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which exclusively filters all authorizations created before this date-time.              |                                                                                                             |
| `statuses`                                                                                                  | List[[components.IssuingAuthorizationStatus](../../models/components/issuingauthorizationstatus.md)]        | :heavy_minus_sign:                                                                                          | Optional, comma-separated statuses of the authorization to filter results.                                  |                                                                                                             |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[operations.ListIssuedCardAuthorizationsResponse](../../models/operations/listissuedcardauthorizationsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## get_authorization

Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getIssuedCardAuthorization" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.get_authorization(account_id="0ccac2cc-6692-44a9-b0d1-35a1892c2db2", authorization_id="d9ee8dde-b1eb-492f-bea1-d8e09bccbc52")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `account_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | The Moov business account for which cards have been issued.         |
| `authorization_id`                                                  | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[operations.GetIssuedCardAuthorizationResponse](../../models/operations/getissuedcardauthorizationresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## list_authorization_events

List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listIssuedCardAuthorizationEvents" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}/events" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list_authorization_events(account_id="f30f8cb3-64d8-4a5f-a427-965317fa559a", authorization_id="e6a0946d-f3d8-451e-9b1c-5bc346a95dd6", skip=60, count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                | *str*                                                                                                       | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `authorization_id`                                                                                          | *str*                                                                                                       | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `skip`                                                                                                      | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[operations.ListIssuedCardAuthorizationEventsResponse](../../models/operations/listissuedcardauthorizationeventsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## list

List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="listIssuedCardTransactions" method="get" path="/issuing/{accountID}/card-transactions" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.list(account_id="4efcb497-f915-4b6e-b973-e5e5bcc1fd34", skip=60, count=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `account_id`                                                                                                | *str*                                                                                                       | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `skip`                                                                                                      | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *Optional[int]*                                                                                             | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `issued_card_id`                                                                                            | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional ID of the issued card to filter results.                                                           |                                                                                                             |
| `authorized_user_account_id`                                                                                | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional identifier for the account of the card's authorized user.                                          |                                                                                                             |
| `merchant_name`                                                                                             | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Optional case-insensitive substring match on the merchant name to filter results.                           |                                                                                                             |
| `start_date_time`                                                                                           | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which inclusively filters all card transactions created after this date-time.            |                                                                                                             |
| `end_date_time`                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                        | :heavy_minus_sign:                                                                                          | Optional date-time which exclusively filters all card transactions created before this date-time.           |                                                                                                             |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[operations.ListIssuedCardTransactionsResponse](../../models/operations/listissuedcardtransactionsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |

## get

Retrieves details of an issued card transaction associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="python" operationID="getIssuedCardTransaction" method="get" path="/issuing/{accountID}/card-transactions/{cardTransactionID}" -->
```python
from moovio_sdk import Moov
from moovio_sdk.models import components


with Moov(
    security=components.Security(
        username="",
        password="",
    ),
) as moov:

    res = moov.issuing_transactions.get(account_id="b2b6e23c-a5aa-46a9-adb7-d12876e47288", card_transaction_id="d5a1aab9-eb96-409a-ab95-88ac99cf00a5")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `account_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | The Moov business account for which cards have been issued.         |
| `card_transaction_id`                                               | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[operations.GetIssuedCardTransactionResponse](../../models/operations/getissuedcardtransactionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |