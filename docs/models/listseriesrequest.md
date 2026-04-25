# ListSeriesRequest


## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `limit`                                    | *Optional[int]*                            | :heavy_minus_sign:                         | N/A                                        |
| `offset`                                   | *Optional[int]*                            | :heavy_minus_sign:                         | N/A                                        |
| `order`                                    | *Optional[str]*                            | :heavy_minus_sign:                         | Comma-separated list of fields to order by |
| `ascending`                                | *Optional[bool]*                           | :heavy_minus_sign:                         | N/A                                        |
| `slug`                                     | List[*str*]                                | :heavy_minus_sign:                         | N/A                                        |
| `categories_ids`                           | List[*int*]                                | :heavy_minus_sign:                         | N/A                                        |
| `categories_labels`                        | List[*str*]                                | :heavy_minus_sign:                         | N/A                                        |
| `closed`                                   | *Optional[bool]*                           | :heavy_minus_sign:                         | N/A                                        |
| `include_chat`                             | *Optional[bool]*                           | :heavy_minus_sign:                         | N/A                                        |
| `recurrence`                               | *Optional[str]*                            | :heavy_minus_sign:                         | N/A                                        |
| `exclude_events`                           | *Optional[bool]*                           | :heavy_minus_sign:                         | N/A                                        |