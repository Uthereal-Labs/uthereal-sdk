# CancelSessionTurnRequest


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `agent_id`                                                                   | *str*                                                                        | :heavy_check_mark:                                                           | Target agent UUID.                                                           |
| `session_id`                                                                 | *str*                                                                        | :heavy_check_mark:                                                           | Session identifier.                                                          |
| `body`                                                                       | [Optional[models.ExternalSessionCancel]](../models/externalsessioncancel.md) | :heavy_minus_sign:                                                           | N/A                                                                          |