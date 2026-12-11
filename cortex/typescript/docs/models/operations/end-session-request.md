# EndSessionRequest

## Example Usage

```typescript
import { EndSessionRequest } from "@uthereal/cortex/models/operations/end-session.js";

let value: EndSessionRequest = {
  agentId: "2ada5ede-e1a8-475b-b88a-64eb8bafc1e9",
  sessionId: "<id>",
};
```

## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `agentId`                                                         | *string*                                                          | :heavy_check_mark:                                                | Target agent UUID.                                                |
| `sessionId`                                                       | *string*                                                          | :heavy_check_mark:                                                | Session identifier.                                               |
| `body`                                                            | [models.ExternalSessionEnd](../../models/external-session-end.md) | :heavy_minus_sign:                                                | N/A                                                               |