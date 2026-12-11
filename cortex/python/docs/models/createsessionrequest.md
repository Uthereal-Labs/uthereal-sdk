# CreateSessionRequest


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `agent_id`                                                                   | *str*                                                                        | :heavy_check_mark:                                                           | Target agent UUID.                                                           |
| `idempotency_key`                                                            | *str*                                                                        | :heavy_check_mark:                                                           | Caller-supplied idempotency key for safe retries.                            |
| `body`                                                                       | [Optional[models.ExternalSessionCreate]](../models/externalsessioncreate.md) | :heavy_minus_sign:                                                           | N/A                                                                          |