# StreamSessionRequest


## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `agent_id`                                                                  | *str*                                                                       | :heavy_check_mark:                                                          | Target agent UUID.                                                          |
| `session_id`                                                                | *str*                                                                       | :heavy_check_mark:                                                          | Session identifier.                                                         |
| `start_index`                                                               | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | First stream position to read (last position read plus one). Defaults to 0. |