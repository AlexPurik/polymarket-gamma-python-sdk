# Events

## Overview

Event management and event-related operations

### Available Operations

* [list_events](#list_events) - List events
* [list_events_pagination](#list_events_pagination) - List events (paginated)
* [list_sport_events_results](#list_sport_events_results) - List sport events results
* [get_event](#get_event) - Get event by id
* [get_event_tweet_count](#get_event_tweet_count) - Get event tweet count
* [get_event_comments_count](#get_event_comments_count) - Get event comment count
* [get_event_tags](#get_event_tags) - Get event tags
* [get_event_by_slug](#get_event_by_slug) - Get event by slug
* [list_event_creators](#list_event_creators) - List event creators
* [get_event_creator](#get_event_creator) - Get event creator by id
* [list_events_keyset](#list_events_keyset) - List events (keyset pagination)

## list_events

List events

### Example Usage

<!-- UsageSnippet language="python" operationID="listEvents" method="get" path="/events" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.list_events()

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
| `tag_id`                                                             | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `exclude_tag_id`                                                     | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `slug`                                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_slug`                                                           | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `related_tags`                                                       | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `active`                                                             | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `archived`                                                           | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `featured`                                                           | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `cyom`                                                               | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_chat`                                                       | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_template`                                                   | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `recurrence`                                                         | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `closed`                                                             | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_min`                                                      | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_max`                                                      | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_min`                                                         | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_max`                                                         | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_min`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_max`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[List[models.Event]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_events_pagination

List events (paginated)

### Example Usage

<!-- UsageSnippet language="python" operationID="listEventsPagination" method="get" path="/events/pagination" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.list_events_pagination()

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
| `include_chat`                                                      | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `include_template`                                                  | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `recurrence`                                                        | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.EventsPagination](../../models/eventspagination.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_sport_events_results

List sport events results

### Example Usage

<!-- UsageSnippet language="python" operationID="listSportEventsResults" method="get" path="/events/results" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.list_sport_events_results()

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
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Event]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_event

Get event by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getEvent" method="get" path="/events/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event(id=50772)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `include_chat`                                                      | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `include_template`                                                  | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Event](../../models/event.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_event_tweet_count

Get event tweet count

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventTweetCount" method="get" path="/events/{id}/tweet-count" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event_tweet_count(id=253502)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.EventTweetCount](../../models/eventtweetcount.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_event_comments_count

Get event comment count

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventCommentsCount" method="get" path="/events/{id}/comments/count" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event_comments_count(id=977661)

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

## get_event_tags

Get event tags

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventTags" method="get" path="/events/{id}/tags" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event_tags(id=813048)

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

## get_event_by_slug

Get event by slug

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventBySlug" method="get" path="/events/slug/{slug}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event_by_slug(slug="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `slug`                                                              | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `include_chat`                                                      | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `include_template`                                                  | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Event](../../models/event.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_event_creators

List event creators

### Example Usage

<!-- UsageSnippet language="python" operationID="listEventCreators" method="get" path="/events/creators" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.list_event_creators()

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
| `creator_name`                                                      | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `creator_handle`                                                    | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.EventCreator]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_event_creator

Get event creator by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getEventCreator" method="get" path="/events/creators/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.get_event_creator(id=614029)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.EventCreator](../../models/eventcreator.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## list_events_keyset

Returns events using cursor-based (keyset) pagination for stable, efficient paging through large result sets. Use `next_cursor` from each response as `after_cursor` in the next request. The `offset` parameter is explicitly rejected; use `after_cursor` instead.


### Example Usage

<!-- UsageSnippet language="python" operationID="listEventsKeyset" method="get" path="/events/keyset" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.events.list_events_keyset(limit=20, ascending=True)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `limit`                                                              | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | Maximum number of results to return (max 500)                        |
| `order`                                                              | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Comma-separated list of JSON field names to order by                 |
| `ascending`                                                          | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | Sort direction. Only used when order is set.                         |
| `after_cursor`                                                       | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Opaque cursor token from a previous response's next_cursor           |
| `offset`                                                             | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | Not allowed. Returns 422 if provided.                                |
| `id`                                                                 | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `slug`                                                               | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `closed`                                                             | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `live`                                                               | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `featured`                                                           | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `cyom`                                                               | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `title_search`                                                       | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_min`                                                      | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `liquidity_max`                                                      | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_min`                                                         | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `volume_max`                                                         | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_date_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_min`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `end_date_max`                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_time_min`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `start_time_max`                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_id`                                                             | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_slug`                                                           | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `exclude_tag_id`                                                     | List[*int*]                                                          | :heavy_minus_sign:                                                   | Tag IDs to exclude. Cannot overlap with tag_id.                      |
| `related_tags`                                                       | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `tag_match`                                                          | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `series_id`                                                          | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `game_id`                                                            | List[*int*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `event_date`                                                         | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `event_week`                                                         | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `featured_order`                                                     | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `recurrence`                                                         | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `created_by`                                                         | List[*str*]                                                          | :heavy_minus_sign:                                                   | N/A                                                                  |
| `parent_event_id`                                                    | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `include_children`                                                   | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `partner_slug`                                                       | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | When set, external_partners are attached to matching events          |
| `include_chat`                                                       | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | When true, includes Chats and Series.Chats relations                 |
| `include_template`                                                   | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | When true, includes Templates relation                               |
| `include_best_lines`                                                 | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | When true, includes BestLines relation                               |
| `locale`                                                             | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[models.KeysetEventsResponse](../../models/keyseteventsresponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.ValidationError             | 422                                | application/json                   |
| errors.InternalError               | 500                                | application/json                   |
| errors.ServiceUnavailableError     | 503                                | application/json                   |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |