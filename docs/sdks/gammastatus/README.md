# GammaStatus

## Overview

Gamma API status and health check

### Available Operations

* [get_gamma_status](#get_gamma_status) - Gamma API Health check

## get_gamma_status

Gamma API Health check

### Example Usage

<!-- UsageSnippet language="python" operationID="getGammaStatus" method="get" path="/status" -->
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.gamma_status.get_gamma_status()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[str](../../models/.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.PolymarketGammaDefaultError | 4XX, 5XX                           | \*/\*                              |