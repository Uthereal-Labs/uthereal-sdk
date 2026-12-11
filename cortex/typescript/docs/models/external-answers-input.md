# ExternalAnswersInput

## Example Usage

```typescript
import { ExternalAnswersInput } from "@uthereal/cortex/models/external-answers-input.js";

let value: ExternalAnswersInput = {
  answers: [
    {
      interactionId: "<id>",
      optionId: "<id>",
    },
  ],
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `answers`                                                                      | [models.ExternalInteractionAnswer](../models/external-interaction-answer.md)[] | :heavy_check_mark:                                                             | Answers to open approvals or user-input prompts.                               |