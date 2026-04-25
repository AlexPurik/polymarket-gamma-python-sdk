# Markets

## Overview

Market data and market-related operations

### Available Operations

* [list_markets](#list_markets) - List markets
* [get_market](#get_market) - Get market by id
* [get_market_description](#get_market_description) - Get market description by id
* [get_market_tags](#get_market_tags) - Get market tags by id
* [get_market_by_slug](#get_market_by_slug) - Get market by slug
* [get_markets_information](#get_markets_information) - Query markets by information filters
* [get_abridged_markets](#get_abridged_markets) - Query abridged markets by information filters
* [list_markets_keyset](#list_markets_keyset) - List markets (keyset pagination)

## list_markets

List markets

### Example Usage

<!-- UsageSnippet language="python" operationID="listMarkets" method="get" path="/markets" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.list_markets(closed=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `limit`                                                              | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `offset`                                                             | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `order`                                                              | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Comma-separated list of fields to order by                           |
| `ascending`                                                          | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `id`                                                                 | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `slug`                                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `clob_token_ids`                                                     | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `condition_ids`                                                      | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `market_maker_address`                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_min`                                                  | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_max`                                                  | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_min`                                                     | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_max`                                                     | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_min`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_max`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_id`                                                             | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `related_tags`                                                       | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `cyom`                                                               | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `uma_resolution_status`                                              | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `game_id`                                                            | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `sports_market_types`                                                | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `rewards_min_size`                                                   | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `question_ids`                                                       | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_tag`                                                        | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `closed`                                                             | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[List[models.Market]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_market

Get market by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarket" method="get" path="/markets/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_market(id=625194)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `include_tag`                                                       | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Market](../../models/market.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_market_description

Get market description by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketDescription" method="get" path="/markets/{id}/description" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_market_description(id=300475)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.MarketDescription](../../models/marketdescription.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_market_tags

Get market tags by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketTags" method="get" path="/markets/{id}/tags" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_market_tags(id=147419)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Tag]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_market_by_slug

Get market by slug

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketBySlug" method="get" path="/markets/slug/{slug}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_market_by_slug(slug="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `slug`                                                              | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `include_tag`                                                       | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Market](../../models/market.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_markets_information

Query markets by information filters

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketsInformation" method="post" path="/markets/information" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_markets_information()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `slug`                                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `closed`                                                             | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `clob_token_ids`                                                     | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `condition_ids`                                                      | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `market_maker_address`                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_min`                                                  | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_max`                                                  | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_min`                                                     | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_max`                                                     | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_min`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_max`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `related_tags`                                                       | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_id`                                                             | *OptionalNullable[int]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `cyom`                                                               | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `uma_resolution_status`                                              | *OptionalNullable[str]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `game_id`                                                            | *OptionalNullable[str]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `sports_market_types`                                                | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `rewards_min_size`                                                   | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `question_ids`                                                       | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_tags`                                                       | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[List[models.Market]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_abridged_markets

Query abridged markets by information filters

### Example Usage

<!-- UsageSnippet language="python" operationID="getAbridgedMarkets" method="post" path="/markets/abridged" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.get_abridged_markets()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `slug`                                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `closed`                                                             | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `clob_token_ids`                                                     | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `condition_ids`                                                      | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `market_maker_address`                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_min`                                                  | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_num_max`                                                  | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_min`                                                     | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_num_max`                                                     | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_min`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_max`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `related_tags`                                                       | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_id`                                                             | *OptionalNullable[int]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `cyom`                                                               | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `uma_resolution_status`                                              | *OptionalNullable[str]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `game_id`                                                            | *OptionalNullable[str]*                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `sports_market_types`                                                | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `rewards_min_size`                                                   | *OptionalNullable[float]*                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `question_ids`                                                       | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_tags`                                                       | *OptionalNullable[bool]*                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[List[models.Market]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_markets_keyset

Returns markets using cursor-based (keyset) pagination for stable, efficient paging through large result sets. Use `next_cursor` from each response as `after_cursor` in the next request. The `offset` parameter is explicitly rejected; use `after_cursor` instead.


### Example Usage

<!-- UsageSnippet language="python" operationID="listMarketsKeyset" method="get" path="/markets/keyset" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.markets.list_markets_keyset(limit=20, ascending=True, closed=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `limit`                                                                             | *Optional[int]*                                                                     | :heavy_minus_sign:                                                                  | Maximum number of results to return (max 1000)                                      |
| `order`                                                                             | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | Comma-separated list of JSON field names to order by, e.g. volume_num,liquidity_num |
| `ascending`                                                                         | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | Sort direction. Only used when order is set.                                        |
| `after_cursor`                                                                      | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | Opaque cursor token from a previous response's next_cursor                          |
| `offset`                                                                            | *Optional[int]*                                                                     | :heavy_minus_sign:                                                                  | Not allowed. Returns 422 if provided.                                               |
| `id`                                                                                | List[*int*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `slug`                                                                              | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `closed`                                                                            | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `decimalized`                                                                       | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `clob_token_ids`                                                                    | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `condition_ids`                                                                     | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `question_ids`                                                                      | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `market_maker_address`                                                              | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `liquidity_num_min`                                                                 | *Optional[float]*                                                                   | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `liquidity_num_max`                                                                 | *Optional[float]*                                                                   | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `volume_num_min`                                                                    | *Optional[float]*                                                                   | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `volume_num_max`                                                                    | *Optional[float]*                                                                   | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `start_date_min`                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `start_date_max`                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `end_date_min`                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `end_date_max`                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `tag_id`                                                                            | List[*int*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `related_tags`                                                                      | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `tag_match`                                                                         | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `cyom`                                                                              | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `rfq_enabled`                                                                       | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `uma_resolution_status`                                                             | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `game_id`                                                                           | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `sports_market_types`                                                               | List[*str*]                                                                         | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `include_tag`                                                                       | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | When true, includes Tags relation on each market                                    |
| `locale`                                                                            | *Optional[str]*                                                                     | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `retries`                                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                    | :heavy_minus_sign:                                                                  | Configuration to override the default retry behavior of the client.                 |

### Response

**[models.KeysetMarketsResponse](../../models/keysetmarketsresponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.ValidationError             | 422                                | application/json                   |
| errors.InternalError               | 500                                | application/json                   |
| errors.ServiceUnavailableError     | 503                                | application/json                   |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |