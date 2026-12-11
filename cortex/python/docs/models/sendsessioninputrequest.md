# SendSessionInputRequest


## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `agent_id`                                                                     | *str*                                                                          | :heavy_check_mark:                                                             | Target agent UUID.                                                             |
| `session_id`                                                                   | *str*                                                                          | :heavy_check_mark:                                                             | Session identifier.                                                            |
| `idempotency_key`                                                              | *str*                                                                          | :heavy_check_mark:                                                             | Caller-supplied idempotency key for safe retries.                              |
| `body`                                                                         | [models.SendSessionInputRequestBody](../models/sendsessioninputrequestbody.md) | :heavy_check_mark:                                                             | N/A                                                                            |