# SessionFactsLine

## Example Usage

```typescript
import { SessionFactsLine } from "@uthereal/cortex/models/session-stream-line.js";

let value: SessionFactsLine = {
  at: "<value>",
  facts: [],
};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `at`                                                | *string*                                            | :heavy_check_mark:                                  | N/A                                                 |
| `facts`                                             | [models.SessionEvent](../models/session-event.md)[] | :heavy_check_mark:                                  | N/A                                                 |