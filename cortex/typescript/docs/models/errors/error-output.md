# ErrorOutput

## Example Usage

```typescript
import { ErrorOutput } from "@uthereal/cortex/models/errors/error-output.js";

// No examples available for this model
```

## Fields

| Field                              | Type                               | Required                           | Description                        |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `code`                             | *string*                           | :heavy_check_mark:                 | Machine-readable error code.       |
| `detail`                           | *string*                           | :heavy_check_mark:                 | Human-readable error description.  |
| `details`                          | Record<string, *any*>              | :heavy_minus_sign:                 | Optional structured error context. |