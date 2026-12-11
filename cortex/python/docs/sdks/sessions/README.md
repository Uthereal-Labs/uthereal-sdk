# Sessions

## Overview

Create, interact with, stream, cancel, and end Cortex agent sessions.

### Available Operations

* [create](#create) - Create Session
* [send_input](#send_input) - Send Session Input
* [stream](#stream) - Stream Session
* [cancel](#cancel) - Cancel Session Turn
* [end](#end) - End Session

## create

Create a new session for an agent, optionally with an initial message.

### Example Usage

<!-- UsageSnippet language="python" operationID="createSession" method="post" path="/v1/agents/{agent_id}/sessions" -->
```python
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.create(agent_id="e8d671d7-e639-4e0c-bec7-e7cc40a3e978", idempotency_key="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Target agent UUID.                                                  |
| `idempotency_key`                                                   | *str*                                                               | :heavy_check_mark:                                                  | Caller-supplied idempotency key for safe retries.                   |
| `message`                                                           | *OptionalNullable[str]*                                             | :heavy_minus_sign:                                                  | Optional initial message to start the first turn.                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ExternalSessionReceipt](../../models/externalsessionreceipt.md)**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.ErrorOutput                          | 400, 401, 402, 403, 404, 409, 413, 422, 429 | application/json                            |
| errors.ErrorOutput                          | 503                                         | application/json                            |
| errors.CortexDefaultError                   | 4XX, 5XX                                    | \*/\*                                       |

## send_input

Send a message or answer open interaction prompts for an active session.

### Example Usage

<!-- UsageSnippet language="python" operationID="sendSessionInput" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}" -->
```python
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.send_input(agent_id="1dfc7ca5-3057-4311-8b5b-f5f2618db06c", session_id="<id>", idempotency_key="<value>", body={
        "answers": [],
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `agent_id`                                                                        | *str*                                                                             | :heavy_check_mark:                                                                | Target agent UUID.                                                                |
| `session_id`                                                                      | *str*                                                                             | :heavy_check_mark:                                                                | Session identifier.                                                               |
| `idempotency_key`                                                                 | *str*                                                                             | :heavy_check_mark:                                                                | Caller-supplied idempotency key for safe retries.                                 |
| `body`                                                                            | [models.SendSessionInputRequestBody](../../models/sendsessioninputrequestbody.md) | :heavy_check_mark:                                                                | N/A                                                                               |
| `retries`                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                  | :heavy_minus_sign:                                                                | Configuration to override the default retry behavior of the client.               |

### Response

**[models.ExternalSessionReceipt](../../models/externalsessionreceipt.md)**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.ErrorOutput                          | 400, 401, 402, 403, 404, 409, 413, 422, 429 | application/json                            |
| errors.ErrorOutput                          | 503                                         | application/json                            |
| errors.CortexDefaultError                   | 4XX, 5XX                                    | \*/\*                                       |

## stream

Stream session events as NDJSON, one SessionStreamLine per line, until the read lease ends or the session ends.

### Example Usage

<!-- UsageSnippet language="python" operationID="streamSession" method="get" path="/v1/agents/{agent_id}/sessions/{session_id}/stream" -->
```python
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.stream(agent_id="89c14b66-0083-409f-8770-9ba4cd6e0f7a", session_id="<id>", start_index=0)

    with res as jsonl_stream:
        for event in jsonl_stream:
            # handle event
            print(event, flush=True)

```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `agent_id`                                                                  | *str*                                                                       | :heavy_check_mark:                                                          | Target agent UUID.                                                          |
| `session_id`                                                                | *str*                                                                       | :heavy_check_mark:                                                          | Session identifier.                                                         |
| `start_index`                                                               | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | First stream position to read (last position read plus one). Defaults to 0. |
| `retries`                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)            | :heavy_minus_sign:                                                          | Configuration to override the default retry behavior of the client.         |

### Response

**[Union[jsonl.JsonLStream[models.SessionStreamLine], jsonl.JsonLStreamAsync[models.SessionStreamLine]]](../../models/.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |

## cancel

Cancel the currently running turn in a session.

### Example Usage

<!-- UsageSnippet language="python" operationID="cancelSessionTurn" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}/cancel" -->
```python
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.cancel(agent_id="2331a281-2c5d-4651-abca-253ac7111b92", session_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Target agent UUID.                                                  |
| `session_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | Session identifier.                                                 |
| `turn_id`                                                           | *OptionalNullable[str]*                                             | :heavy_minus_sign:                                                  | Optional turn identifier to cancel.                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ExternalSessionReceipt](../../models/externalsessionreceipt.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |

## end

Retire an active session.

### Example Usage

<!-- UsageSnippet language="python" operationID="endSession" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}/end" -->
```python
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.end(agent_id="ae364632-59ed-47a3-b8fd-08b002cbfa3c", session_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Target agent UUID.                                                  |
| `session_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | Session identifier.                                                 |
| `reason`                                                            | *OptionalNullable[str]*                                             | :heavy_minus_sign:                                                  | Optional reason for ending the session.                             |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ExternalSessionReceipt](../../models/externalsessionreceipt.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |