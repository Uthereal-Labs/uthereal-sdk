# Uthereal Cortex SDKs & MCP

Connect to Uthereal Cortex agents over typed session SDKs or Streamable HTTP MCP.

## Packages

| Package | Language | Transport | Directory |
| --- | --- | --- | --- |
| `@uthereal/cortex` | TypeScript (ESM) | Fetch + typed `JsonLStream` | [`typescript/`](./typescript/) |
| `uthereal-cortex` | Python (sync + async) | `httpx` + typed `JsonLStream` / `JsonLStreamAsync` | [`python/`](./python/) |

## Authentication

Authenticate every request with an agent-scoped Cortex API key (`ssv_...`) as a Bearer token:

```text
Authorization: Bearer ssv_...
```

| Surface | Required scope | Endpoint prefix |
| --- | --- | --- |
| Session SDKs | `sessions:run` | `https://cortex.uthereal.ai/v1/agents/{agent_id}/sessions` |
| Streamable HTTP MCP | `mcp:invoke` | `https://cortex.uthereal.ai/v1/agents/{agent_id}/mcp` |

Default base URL is `https://cortex.uthereal.ai`. Override it with `serverURL` (TypeScript) or `server_url` (Python).

## Session Operations

| Method (TypeScript) | Method (Python) | HTTP Route | Idempotency |
| --- | --- | --- | --- |
| `sessions.create` | `sessions.create` / `create_async` | `POST /v1/agents/{agent_id}/sessions` | `Idempotency-Key` required |
| `sessions.sendInput` | `sessions.send_input` / `send_input_async` | `POST /v1/agents/{agent_id}/sessions/{session_id}` | `Idempotency-Key` required |
| `sessions.stream` | `sessions.stream` / `stream_async` | `GET /v1/agents/{agent_id}/sessions/{session_id}/stream` | Resumable via `startIndex` |
| `sessions.cancel` | `sessions.cancel` / `cancel_async` | `POST /v1/agents/{agent_id}/sessions/{session_id}/cancel` | — |
| `sessions.end` | `sessions.end` / `end_async` | `POST /v1/agents/{agent_id}/sessions/{session_id}/end` | — |

## TypeScript Quickstart

```bash
pnpm add @uthereal/cortex
```

```ts
import { randomUUID } from "node:crypto";
import { Cortex } from "@uthereal/cortex";

const cortex = new Cortex({
  apiKey: process.env.UTHEREAL_CORTEX_API_KEY!,
});

const agentId = "00000000-0000-0000-0000-000000000000";

const receipt = await cortex.sessions.create({
  agentId,
  idempotencyKey: randomUUID(),
  body: { message: "Summarize our latest release." },
});

let nextIndex = 0;
let done = false;

while (!done) {
  const stream = await cortex.sessions.stream({
    agentId,
    sessionId: receipt.sessionId,
    startIndex: nextIndex,
  });

  let leaseEnded = false;
  for await (const line of stream) {
    if ("dollarEve" in line) {
      if (line.next !== undefined) nextIndex = line.next;
      if (line.dollarEve === "stream.lease-ended") {
        leaseEnded = true;
        break;
      }
      if (line.dollarEve === "stream.ended") {
        done = true;
        break;
      }
      continue;
    }

    nextIndex += 1;
    if ("facts" in line) {
      for (const event of line.facts) {
        if (event.type === "content.completed") {
          console.log(event.data);
        }
        if (event.type === "turn.settled") {
          done = true;
        }
      }
    }
  }

  if (!leaseEnded) break;
}

await cortex.sessions.end({ agentId, sessionId: receipt.sessionId });
```

## Python Quickstart

```bash
uv add uthereal-cortex
```

```python
import os
from uuid import uuid4
from uthereal_cortex import Cortex, models

agent_id = "00000000-0000-0000-0000-000000000000"

with Cortex(api_key=os.environ["UTHEREAL_CORTEX_API_KEY"]) as cortex:
    receipt = cortex.sessions.create(
        agent_id=agent_id,
        idempotency_key=str(uuid4()),
        message="Summarize our latest release.",
    )

    next_index = 0
    done = False

    while not done:
        lease_ended = False
        with cortex.sessions.stream(
            agent_id=agent_id,
            session_id=receipt.session_id,
            start_index=next_index,
        ) as stream:
            for line in stream:
                if isinstance(line, models.SessionControlLine):
                    if line.next is not None:
                        next_index = line.next
                    if line.dollar_eve == "stream.lease-ended":
                        lease_ended = True
                        break
                    if line.dollar_eve == "stream.ended":
                        done = True
                        break
                    continue

                next_index += 1
                if isinstance(line, models.SessionFactsLine):
                    for event in line.facts:
                        if event.type == "content.completed":
                            print(event.data)
                        if event.type == "turn.settled":
                            done = True

        if not lease_ended:
            break

    cortex.sessions.end(agent_id=agent_id, session_id=receipt.session_id)
```

Use `create_async`, `send_input_async`, `stream_async`, `cancel_async`, and `end_async` with `async with Cortex(...) as cortex:` for asynchronous Python applications.

## Streaming & Resume Semantics

`GET /v1/agents/{agent_id}/sessions/{session_id}/stream` returns NDJSON (`application/x-ndjson`), one `SessionStreamLine` per line:

| Line shape | Meaning | Cursor update |
| --- | --- | --- |
| `SessionFactsLine` (`at`, `facts`) | Durable session events | Increment `nextIndex` by 1 |
| `SessionProgressLine` (`progress`) | Ephemeral progress event (for example `content.delta`) | Increment `nextIndex` by 1 |
| `SessionControlLine` (`$eve` / `dollarEve`, optional `next`) | Stream lifecycle control message | Set `nextIndex = line.next` when present |

Reconnect with `startIndex = nextIndex` when you receive `stream.lease-ended`. Stop reading when you receive `stream.ended` or the target `turn.settled` event.

## Streamable HTTP MCP

Every agent exposes a Streamable HTTP MCP server at:

```text
POST https://cortex.uthereal.ai/v1/agents/{agent_id}/mcp
```

Authenticate with an agent-scoped API key (`ssv_...`) that has the `mcp:invoke` scope:

```json
{
  "mcpServers": {
    "uthereal-cortex-agent": {
      "url": "https://cortex.uthereal.ai/v1/agents/<agent_id>/mcp",
      "headers": {
        "Authorization": "Bearer ssv_..."
      }
    }
  }
}
```

The MCP server exposes the `ask_agent` tool (`{ "question": "..." }`) and returns grounded answers with citations.

## OpenAPI Contract

The public OpenAPI 3.1 contract lives at [`contracts/openapi.json`](./contracts/openapi.json).
