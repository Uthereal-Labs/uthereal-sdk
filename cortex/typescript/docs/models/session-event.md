# SessionEvent

## Example Usage

```typescript
import { SessionEvent } from "@uthereal/cortex/models/session-event.js";

let value: SessionEvent = {
  type: "<value>",
  data: "<value>",
};
```

## Fields

| Field                              | Type                               | Required                           | Description                        |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `type`                             | *string*                           | :heavy_check_mark:                 | N/A                                |
| `scope`                            | [models.Scope](../models/scope.md) | :heavy_minus_sign:                 | N/A                                |
| `data`                             | *any*                              | :heavy_check_mark:                 | N/A                                |