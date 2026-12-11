<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
from uthereal_cortex import Cortex


with Cortex(
    api_key="<YOUR_BEARER_TOKEN_HERE>",
) as cortex:

    res = cortex.sessions.create(agent_id="e8d671d7-e639-4e0c-bec7-e7cc40a3e978", idempotency_key="<value>")

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from uthereal_cortex import Cortex

async def main():

    async with Cortex(
        api_key="<YOUR_BEARER_TOKEN_HERE>",
    ) as cortex:

        res = await cortex.sessions.create_async(agent_id="e8d671d7-e639-4e0c-bec7-e7cc40a3e978", idempotency_key="<value>")

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->