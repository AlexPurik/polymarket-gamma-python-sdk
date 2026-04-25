# Sports

## Overview

Sports-related endpoints including teams and game data

### Available Operations

* [list_teams](#list_teams) - List teams
* [get_team](#get_team) - Get team by id
* [list_sport_events_results](#list_sport_events_results) - List sport events results
* [get_sports_metadata](#get_sports_metadata) - Get sports metadata information
* [get_sports_market_types](#get_sports_market_types) - Get valid sports market types

## list_teams

List teams

### Example Usage

<!-- UsageSnippet language="python" operationID="listTeams" method="get" path="/teams" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.sports.list_teams()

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
| `league`                                                            | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `name`                                                              | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `abbreviation`                                                      | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.Team]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_team

Get team by id

### Example Usage

<!-- UsageSnippet language="python" operationID="getTeam" method="get" path="/teams/{id}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.sports.get_team(id=549981)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Team](../../models/team.md)**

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

    res = pg_client.sports.list_sport_events_results()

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

## get_sports_metadata

Get sports metadata information

### Example Usage

<!-- UsageSnippet language="python" operationID="getSportsMetadata" method="get" path="/sports" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.sports.get_sports_metadata()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.SportsMetadata]](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_sports_market_types

Get valid sports market types

### Example Usage

<!-- UsageSnippet language="python" operationID="getSportsMarketTypes" method="get" path="/sports/market-types" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.sports.get_sports_market_types()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SportsMarketTypesResponse](../../models/sportsmarkettypesresponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |