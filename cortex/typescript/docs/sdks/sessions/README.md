# Sessions

## Overview

Create, interact with, stream, cancel, and end Cortex agent sessions.

### Available Operations

* [create](#create) - Create Session
* [sendInput](#sendinput) - Send Session Input
* [stream](#stream) - Stream Session
* [cancel](#cancel) - Cancel Session Turn
* [end](#end) - End Session

## create

Create a new session for an agent, optionally with an initial message.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createSession" method="post" path="/v1/agents/{agent_id}/sessions" -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.create({
    agentId: "e8d671d7-e639-4e0c-bec7-e7cc40a3e978",
    idempotencyKey: "<value>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { CortexCore } from "@uthereal/cortex/core.js";
import { sessionsCreate } from "@uthereal/cortex/funcs/sessions-create.js";

// Use `CortexCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const cortex = new CortexCore({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await sessionsCreate(cortex, {
    agentId: "e8d671d7-e639-4e0c-bec7-e7cc40a3e978",
    idempotencyKey: "<value>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("sessionsCreate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateSessionRequest](../../models/operations/create-session-request.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ExternalSessionReceipt](../../models/external-session-receipt.md)\>**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.ErrorOutput                          | 400, 401, 402, 403, 404, 409, 413, 422, 429 | application/json                            |
| errors.ErrorOutput                          | 503                                         | application/json                            |
| errors.CortexDefaultError                   | 4XX, 5XX                                    | \*/\*                                       |

## sendInput

Send a message or answer open interaction prompts for an active session.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="sendSessionInput" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}" -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.sendInput({
    agentId: "1dfc7ca5-3057-4311-8b5b-f5f2618db06c",
    sessionId: "<id>",
    idempotencyKey: "<value>",
    body: {
      answers: [],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { CortexCore } from "@uthereal/cortex/core.js";
import { sessionsSendInput } from "@uthereal/cortex/funcs/sessions-send-input.js";

// Use `CortexCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const cortex = new CortexCore({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await sessionsSendInput(cortex, {
    agentId: "1dfc7ca5-3057-4311-8b5b-f5f2618db06c",
    sessionId: "<id>",
    idempotencyKey: "<value>",
    body: {
      answers: [],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("sessionsSendInput failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.SendSessionInputRequest](../../models/operations/send-session-input-request.md)                                                                                    | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ExternalSessionReceipt](../../models/external-session-receipt.md)\>**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.ErrorOutput                          | 400, 401, 402, 403, 404, 409, 413, 422, 429 | application/json                            |
| errors.ErrorOutput                          | 503                                         | application/json                            |
| errors.CortexDefaultError                   | 4XX, 5XX                                    | \*/\*                                       |

## stream

Stream session events as NDJSON, one SessionStreamLine per line, until the read lease ends or the session ends.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="streamSession" method="get" path="/v1/agents/{agent_id}/sessions/{session_id}/stream" -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.stream({
    agentId: "89c14b66-0083-409f-8770-9ba4cd6e0f7a",
    sessionId: "<id>",
  });

  for await (const event of result) {
    // Handle the event
    console.log(event);
  }
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { CortexCore } from "@uthereal/cortex/core.js";
import { sessionsStream } from "@uthereal/cortex/funcs/sessions-stream.js";

// Use `CortexCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const cortex = new CortexCore({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await sessionsStream(cortex, {
    agentId: "89c14b66-0083-409f-8770-9ba4cd6e0f7a",
    sessionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    for await (const event of result) {
    // Handle the event
    console.log(event);
  }
  } else {
    console.log("sessionsStream failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StreamSessionRequest](../../models/operations/stream-session-request.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[JsonLStream<models.SessionStreamLine>](../../models/.md)\>**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |

## cancel

Cancel the currently running turn in a session.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="cancelSessionTurn" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}/cancel" -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.cancel({
    agentId: "2331a281-2c5d-4651-abca-253ac7111b92",
    sessionId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { CortexCore } from "@uthereal/cortex/core.js";
import { sessionsCancel } from "@uthereal/cortex/funcs/sessions-cancel.js";

// Use `CortexCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const cortex = new CortexCore({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await sessionsCancel(cortex, {
    agentId: "2331a281-2c5d-4651-abca-253ac7111b92",
    sessionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("sessionsCancel failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CancelSessionTurnRequest](../../models/operations/cancel-session-turn-request.md)                                                                                  | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ExternalSessionReceipt](../../models/external-session-receipt.md)\>**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |

## end

Retire an active session.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="endSession" method="post" path="/v1/agents/{agent_id}/sessions/{session_id}/end" -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.end({
    agentId: "ae364632-59ed-47a3-b8fd-08b002cbfa3c",
    sessionId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { CortexCore } from "@uthereal/cortex/core.js";
import { sessionsEnd } from "@uthereal/cortex/funcs/sessions-end.js";

// Use `CortexCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const cortex = new CortexCore({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await sessionsEnd(cortex, {
    agentId: "ae364632-59ed-47a3-b8fd-08b002cbfa3c",
    sessionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("sessionsEnd failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.EndSessionRequest](../../models/operations/end-session-request.md)                                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ExternalSessionReceipt](../../models/external-session-receipt.md)\>**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.ErrorOutput                     | 400, 401, 403, 404, 409, 413, 422, 429 | application/json                       |
| errors.ErrorOutput                     | 503                                    | application/json                       |
| errors.CortexDefaultError              | 4XX, 5XX                               | \*/\*                                  |