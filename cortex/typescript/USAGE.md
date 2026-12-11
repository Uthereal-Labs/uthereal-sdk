<!-- Start SDK Example Usage [usage] -->
```typescript
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await cortex.sessions.create({
    agentId: "e8d671d7-e639-4e0c-bec7-e7cc40a3e978",
    idempotencyKey: "<value>",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->