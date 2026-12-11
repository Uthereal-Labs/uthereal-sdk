# CancelSessionTurnRequest

## Example Usage

```typescript
import { CancelSessionTurnRequest } from "@uthereal/cortex/models/operations/cancel-session-turn.js";

let value: CancelSessionTurnRequest = {
  agentId: "64cca476-3e2b-4b11-8447-aca4412ce707",
  sessionId: "<id>",
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `agentId`                                                               | *string*                                                                | :heavy_check_mark:                                                      | Target agent UUID.                                                      |
| `sessionId`                                                             | *string*                                                                | :heavy_check_mark:                                                      | Session identifier.                                                     |
| `body`                                                                  | [models.ExternalSessionCancel](../../models/external-session-cancel.md) | :heavy_minus_sign:                                                      | N/A                                                                     |