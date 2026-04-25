# Comments

## Overview

Comment system and user interactions

### Available Operations

* [get_event_comments_count](#get_event_comments_count) - Get event comment count
* [get_series_comments_count](#get_series_comments_count) - Get series comment count
* [list_comments](#list_comments) - List comments
* [get_comments_by_id](#get_comments_by_id) - Get comments by comment id
* [get_comments_by_user_address](#get_comments_by_user_address) - Get comments by user address

## get_event_comments_count

Get event comment count

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventCommentsCount" method="get" path="/events/{id}/comments/count" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.comments.get_event_comments_count(id=977661)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Count](../../models/count.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_series_comments_count

Get series comment count

### Example Usage

<!-- UsageSnippet language="python" operationID="getSeriesCommentsCount" method="get" path="/series/{id}/comments/count" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.comments.get_series_comments_count(id=888911)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Count](../../models/count.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_comments

List comments

### Example Usage

<!-- UsageSnippet language="python" operationID="listComments" method="get" path="/comments" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.comments.list_comments()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                             | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `limit`                                                               | *Optional[int]*                                                       | :heavy_minus_sign:                                                    | N/A                                                                   |
| `offset`                                                              | *Optional[int]*                                                       | :heavy_minus_sign:                                                    | N/A                                                                   |
| `order`                                                               | *Optional[str]*                                                       | :heavy_minus_sign:                                                    | Comma-separated list of fields to order by                            |
| `ascending`                                                           | *Optional[bool]*                                                      | :heavy_minus_sign:                                                    | N/A                                                                   |
| `parent_entity_type`                                                  | [Optional[models.ParentEntityType]](../../models/parententitytype.md) | :heavy_minus_sign:                                                    | N/A                                                                   |
| `parent_entity_id`                                                    | *Optional[int]*                                                       | :heavy_minus_sign:                                                    | N/A                                                                   |
| `get_positions`                                                       | *Optional[bool]*                                                      | :heavy_minus_sign:                                                    | N/A                                                                   |
| `holders_only`                                                        | *Optional[bool]*                                                      | :heavy_minus_sign:                                                    | N/A                                                                   |
| `retries`                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)      | :heavy_minus_sign:                                                    | Configuration to override the default retry behavior of the client.   |

### Response

**[List[models.Comment]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_comments_by_id

Get comments by comment id

### Example Usage

<!-- UsageSnippet language="python" operationID="getCommentsById" method="get" path="/comments/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.comments.get_comments_by_id(id=976559)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `get_positions`                                                     | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Comment]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_comments_by_user_address

Get comments by user address

### Example Usage

<!-- UsageSnippet language="python" operationID="getCommentsByUserAddress" method="get" path="/comments/user_address/{user_address}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.comments.get_comments_by_user_address(user_address="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `user_address`                                                      | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `offset`                                                            | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `order`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Comma-separated list of fields to order by                          |
| `ascending`                                                         | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Comment]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |