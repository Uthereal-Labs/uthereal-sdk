# EndSessionRequest


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `agent_id`                                                             | *str*                                                                  | :heavy_check_mark:                                                     | Target agent UUID.                                                     |
| `session_id`                                                           | *str*                                                                  | :heavy_check_mark:                                                     | Session identifier.                                                    |
| `body`                                                                 | [Optional[models.ExternalSessionEnd]](../models/externalsessionend.md) | :heavy_minus_sign:                                                     | N/A                                                                    |