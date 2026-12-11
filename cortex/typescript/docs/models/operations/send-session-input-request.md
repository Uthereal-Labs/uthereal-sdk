# SendSessionInputRequest

## Example Usage

```typescript
import { SendSessionInputRequest } from "@uthereal/cortex/models/operations/send-session-input.js";

let value: SendSessionInputRequest = {
  agentId: "74fd3089-0c09-4027-af2f-e87761e33527",
  sessionId: "<id>",
  idempotencyKey: "<value>",
  body: {
    message: "<value>",
  },
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `agentId`                                         | *string*                                          | :heavy_check_mark:                                | Target agent UUID.                                |
| `sessionId`                                       | *string*                                          | :heavy_check_mark:                                | Session identifier.                               |
| `idempotencyKey`                                  | *string*                                          | :heavy_check_mark:                                | Caller-supplied idempotency key for safe retries. |
| `body`                                            | *operations.SendSessionInputRequestBody*          | :heavy_check_mark:                                | N/A                                               |