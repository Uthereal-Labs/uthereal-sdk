# CreateSessionRequest

## Example Usage

```typescript
import { CreateSessionRequest } from "@uthereal/cortex/models/operations/create-session.js";

let value: CreateSessionRequest = {
  agentId: "01a4790b-4e5b-4314-b4f8-72bf949fbc64",
  idempotencyKey: "<value>",
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `agentId`                                                               | *string*                                                                | :heavy_check_mark:                                                      | Target agent UUID.                                                      |
| `idempotencyKey`                                                        | *string*                                                                | :heavy_check_mark:                                                      | Caller-supplied idempotency key for safe retries.                       |
| `body`                                                                  | [models.ExternalSessionCreate](../../models/external-session-create.md) | :heavy_minus_sign:                                                      | N/A                                                                     |