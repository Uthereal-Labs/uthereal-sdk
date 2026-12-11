# ExternalSessionReceipt

## Example Usage

```typescript
import { ExternalSessionReceipt } from "@uthereal/cortex/models/external-session-receipt.js";

let value: ExternalSessionReceipt = {
  sessionId: "<id>",
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `sessionId`                                                             | *string*                                                                | :heavy_check_mark:                                                      | Session identifier.                                                     |
| `deliveryId`                                                            | *string*                                                                | :heavy_minus_sign:                                                      | Delivery identifier for a submitted message, answer, or control action. |