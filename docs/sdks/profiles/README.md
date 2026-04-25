# Profiles

## Overview

User profile management

### Available Operations

* [get_comments_by_user_address](#get_comments_by_user_address) - Get comments by user address
* [get_public_profile](#get_public_profile) - Get public profile by wallet address
* [get_public_profile_by_user_address](#get_public_profile_by_user_address) - Get public profile by user address

## get_comments_by_user_address

Get comments by user address

### Example Usage

<!-- UsageSnippet language="python" operationID="getCommentsByUserAddress" method="get" path="/comments/user_address/{user_address}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.profiles.get_comments_by_user_address(user_address="<value>")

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

## get_public_profile

Get public profile by wallet address

### Example Usage

<!-- UsageSnippet language="python" operationID="getPublicProfile" method="get" path="/public-profile" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.profiles.get_public_profile(address="0x7c3db723f1d4d8cb9c550095203b686cb11e5c6b")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `address`                                                           | *str*                                                               | :heavy_check_mark:                                                  | The wallet address (proxy wallet or user address)                   | 0x7c3db723f1d4d8cb9c550095203b686cb11e5c6b                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.PublicProfileResponse](../../models/publicprofileresponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PublicProfileError          | 400, 404                           | application/json                   |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |

## get_public_profile_by_user_address

Get public profile by user address

### Example Usage

<!-- UsageSnippet language="python" operationID="getPublicProfileByUserAddress" method="get" path="/profiles/user_address/{user_address}" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.profiles.get_public_profile_by_user_address(user_address="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `user_address`                                                      | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Profile](../../models/profile.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |