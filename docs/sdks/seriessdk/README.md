# Series

## Overview

Series management and related operations

### Available Operations

* [list_series](#list_series) - List series
* [get_series](#get_series) - Get series by id
* [get_series_comments_count](#get_series_comments_count) - Get series comment count
* [get_series_summary_by_id](#get_series_summary_by_id) - Get series summary by id
* [get_series_summary_by_slug](#get_series_summary_by_slug) - Get series summary by slug

## list_series

List series

### Example Usage

<!-- UsageSnippet language="python" operationID="listSeries" method="get" path="/series" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.series.list_series()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `offset`                                                            | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `order`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Comma-separated list of fields to order by                          |
| `ascending`                                                         | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `slug`                                                              | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `categories_ids`                                                    | List[*int*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `categories_labels`                                                 | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `closed`                                                            | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `include_chat`                                                      | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `recurrence`                                                        | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `exclude_events`                                                    | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Series]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_series

Get series by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getSeries" method="get" path="/series/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.series.get_series(id=57215)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `include_chat`                                                      | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Series](../../models/series.md)**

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

    res = pg_client.series.get_series_comments_count(id=888911)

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

## get_series_summary_by_id

Get series summary by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getSeriesSummaryById" method="get" path="/series-summary/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.series.get_series_summary_by_id(id=776724)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SeriesSummary](../../models/seriessummary.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_series_summary_by_slug

Get series summary by slug

### Example Usage

<!-- UsageSnippet language="python" operationID="getSeriesSummaryBySlug" method="get" path="/series-summary/slug/{slug}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.series.get_series_summary_by_slug(slug="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `slug`                                                              | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SeriesSummary](../../models/seriessummary.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |