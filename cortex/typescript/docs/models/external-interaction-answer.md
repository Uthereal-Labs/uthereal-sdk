# ExternalInteractionAnswer

## Example Usage

```typescript
import { ExternalInteractionAnswer } from "@uthereal/cortex/models/external-interaction-answer.js";

let value: ExternalInteractionAnswer = {
  interactionId: "<id>",
  optionId: "<id>",
};
```

## Fields

| Field                        | Type                         | Required                     | Description                  |
| ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- |
| `interactionId`              | *string*                     | :heavy_check_mark:           | Open interaction identifier. |
| `optionId`                   | *string*                     | :heavy_check_mark:           | Selected option identifier.  |