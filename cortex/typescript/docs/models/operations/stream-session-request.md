# StreamSessionRequest

## Example Usage

```typescript
import { StreamSessionRequest } from "@uthereal/cortex/models/operations/stream-session.js";

let value: StreamSessionRequest = {
  agentId: "232f8905-ac1d-4a9c-bc42-5ec9ed69f3e3",
  sessionId: "<id>",
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `agentId`                                                                   | *string*                                                                    | :heavy_check_mark:                                                          | Target agent UUID.                                                          |
| `sessionId`                                                                 | *string*                                                                    | :heavy_check_mark:                                                          | Session identifier.                                                         |
| `startIndex`                                                                | *number*                                                                    | :heavy_minus_sign:                                                          | First stream position to read (last position read plus one). Defaults to 0. |