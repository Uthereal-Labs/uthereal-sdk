# ErrorOutput


## Fields

| Field                              | Type                               | Required                           | Description                        |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `code`                             | *str*                              | :heavy_check_mark:                 | Machine-readable error code.       |
| `detail`                           | *str*                              | :heavy_check_mark:                 | Human-readable error description.  |
| `details`                          | Dict[str, *Any*]                   | :heavy_minus_sign:                 | Optional structured error context. |