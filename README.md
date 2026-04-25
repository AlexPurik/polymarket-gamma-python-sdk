# polymarket-gamma

Developer-friendly & type-safe Python SDK specifically catered to leverage *polymarket-gamma* API.

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=polymarket-gamma&utm_campaign=python)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)


<br /><br />
> [!IMPORTANT]
> This SDK is not yet ready for production use. To complete setup please follow the steps outlined in your [workspace](https://app.speakeasy.com/org/purevenue/my-workspace). Delete this section before > publishing to a package manager.

<!-- Start Summary [summary] -->
## Summary

Markets API: REST API specification for public endpoints used by the Markets service.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [polymarket-gamma](#polymarket-gamma)
  * [SDK Installation](#sdk-installation)
  * [IDE Support](#ide-support)
  * [SDK Example Usage](#sdk-example-usage)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Resource Management](#resource-management)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!TIP]
> To finish publishing your SDK to PyPI you must [run your first generation action](https://www.speakeasy.com/docs/github-setup#step-by-step-guide).


> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add git+<UNSET>.git
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install git+<UNSET>.git
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add git+<UNSET>.git
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from polymarket-gamma python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "polymarket-gamma",
# ]
# ///

from polymarket_gamma import PolymarketGamma

sdk = PolymarketGamma(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
from polymarket_gamma import PolymarketGamma


with PolymarketGamma() as pg_client:

    res = pg_client.gamma_status.get_gamma_status()

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from polymarket_gamma import PolymarketGamma

async def main():

    async with PolymarketGamma() as pg_client:

        res = await pg_client.gamma_status.get_gamma_status_async()

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Comments](docs/sdks/comments/README.md)

* [get_event_comments_count](docs/sdks/comments/README.md#get_event_comments_count) - Get event comment count
* [get_series_comments_count](docs/sdks/comments/README.md#get_series_comments_count) - Get series comment count
* [list_comments](docs/sdks/comments/README.md#list_comments) - List comments
* [get_comments_by_id](docs/sdks/comments/README.md#get_comments_by_id) - Get comments by comment id
* [get_comments_by_user_address](docs/sdks/comments/README.md#get_comments_by_user_address) - Get comments by user address

### [Events](docs/sdks/events/README.md)

* [list_events](docs/sdks/events/README.md#list_events) - List events
* [list_events_pagination](docs/sdks/events/README.md#list_events_pagination) - List events (paginated)
* [list_sport_events_results](docs/sdks/events/README.md#list_sport_events_results) - List sport events results
* [get_event](docs/sdks/events/README.md#get_event) - Get event by id
* [get_event_tweet_count](docs/sdks/events/README.md#get_event_tweet_count) - Get event tweet count
* [get_event_comments_count](docs/sdks/events/README.md#get_event_comments_count) - Get event comment count
* [get_event_tags](docs/sdks/events/README.md#get_event_tags) - Get event tags
* [get_event_by_slug](docs/sdks/events/README.md#get_event_by_slug) - Get event by slug
* [list_event_creators](docs/sdks/events/README.md#list_event_creators) - List event creators
* [get_event_creator](docs/sdks/events/README.md#get_event_creator) - Get event creator by id
* [list_events_keyset](docs/sdks/events/README.md#list_events_keyset) - List events (keyset pagination)

### [GammaStatus](docs/sdks/gammastatus/README.md)

* [get_gamma_status](docs/sdks/gammastatus/README.md#get_gamma_status) - Gamma API Health check

### [Markets](docs/sdks/markets/README.md)

* [list_markets](docs/sdks/markets/README.md#list_markets) - List markets
* [get_market](docs/sdks/markets/README.md#get_market) - Get market by id
* [get_market_description](docs/sdks/markets/README.md#get_market_description) - Get market description by id
* [get_market_tags](docs/sdks/markets/README.md#get_market_tags) - Get market tags by id
* [get_market_by_slug](docs/sdks/markets/README.md#get_market_by_slug) - Get market by slug
* [get_markets_information](docs/sdks/markets/README.md#get_markets_information) - Query markets by information filters
* [get_abridged_markets](docs/sdks/markets/README.md#get_abridged_markets) - Query abridged markets by information filters
* [list_markets_keyset](docs/sdks/markets/README.md#list_markets_keyset) - List markets (keyset pagination)

### [Profiles](docs/sdks/profiles/README.md)

* [get_comments_by_user_address](docs/sdks/profiles/README.md#get_comments_by_user_address) - Get comments by user address
* [get_public_profile](docs/sdks/profiles/README.md#get_public_profile) - Get public profile by wallet address
* [get_public_profile_by_user_address](docs/sdks/profiles/README.md#get_public_profile_by_user_address) - Get public profile by user address

### [Search](docs/sdks/searchsdk/README.md)

* [public_search](docs/sdks/searchsdk/README.md#public_search) - Search markets, events, and profiles

### [Series](docs/sdks/seriessdk/README.md)

* [list_series](docs/sdks/seriessdk/README.md#list_series) - List series
* [get_series](docs/sdks/seriessdk/README.md#get_series) - Get series by id
* [get_series_comments_count](docs/sdks/seriessdk/README.md#get_series_comments_count) - Get series comment count
* [get_series_summary_by_id](docs/sdks/seriessdk/README.md#get_series_summary_by_id) - Get series summary by id
* [get_series_summary_by_slug](docs/sdks/seriessdk/README.md#get_series_summary_by_slug) - Get series summary by slug

### [Sports](docs/sdks/sports/README.md)

* [list_teams](docs/sdks/sports/README.md#list_teams) - List teams
* [get_team](docs/sdks/sports/README.md#get_team) - Get team by id
* [list_sport_events_results](docs/sdks/sports/README.md#list_sport_events_results) - List sport events results
* [get_sports_metadata](docs/sdks/sports/README.md#get_sports_metadata) - Get sports metadata information
* [get_sports_market_types](docs/sdks/sports/README.md#get_sports_market_types) - Get valid sports market types

### [Tags](docs/sdks/tags/README.md)

* [list_tags](docs/sdks/tags/README.md#list_tags) - List tags
* [get_tag](docs/sdks/tags/README.md#get_tag) - Get tag by id
* [get_tag_by_slug](docs/sdks/tags/README.md#get_tag_by_slug) - Get tag by slug
* [get_related_tags_by_id](docs/sdks/tags/README.md#get_related_tags_by_id) - Get related tags (relationships) by tag id
* [get_related_tags_by_slug](docs/sdks/tags/README.md#get_related_tags_by_slug) - Get related tags (relationships) by tag slug
* [get_tags_related_to_a_tag_by_id](docs/sdks/tags/README.md#get_tags_related_to_a_tag_by_id) - Get tags related to a tag id
* [get_tags_related_to_a_tag_by_slug](docs/sdks/tags/README.md#get_tags_related_to_a_tag_by_slug) - Get tags related to a tag slug
* [get_event_tags](docs/sdks/tags/README.md#get_event_tags) - Get event tags
* [get_market_tags](docs/sdks/tags/README.md#get_market_tags) - Get market tags by id

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
from polymarket_gamma import PolymarketGamma
from polymarket_gamma.utils import BackoffStrategy, RetryConfig


with PolymarketGamma() as pg_client:

    res = pg_client.gamma_status.get_gamma_status(,
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    # Handle response
    print(res)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
from polymarket_gamma import PolymarketGamma
from polymarket_gamma.utils import BackoffStrategy, RetryConfig


with PolymarketGamma(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
) as pg_client:

    res = pg_client.gamma_status.get_gamma_status()

    # Handle response
    print(res)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`PolymarketGammaError`](./src/polymarket_gamma/errors/polymarketgammaerror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                                                             |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `err.message`      | `str`            | Error message                                                                           |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                                                      |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                                                   |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned.                                  |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                                                       |
| `err.data`         |                  | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```python
from polymarket_gamma import PolymarketGamma, errors


with PolymarketGamma() as pg_client:
    res = None
    try:

        res = pg_client.events.list_events_keyset(limit=20, ascending=True)

        # Handle response
        print(res)


    except errors.PolymarketGammaError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

        # Depending on the method different errors may be thrown
        if isinstance(e, errors.ValidationError):
            print(e.data.type)  # Optional[str]
            print(e.data.error)  # Optional[str]
```

### Error Classes
**Primary error:**
* [`PolymarketGammaError`](./src/polymarket_gamma/errors/polymarketgammaerror.py): The base class for HTTP error responses.

<details><summary>Less common errors (9)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`PolymarketGammaError`](./src/polymarket_gamma/errors/polymarketgammaerror.py)**:
* [`ValidationError`](./src/polymarket_gamma/errors/validationerror.py): Status code `422`. Applicable to 2 of 48 methods.*
* [`InternalError`](./src/polymarket_gamma/errors/internalerror.py): Internal server error (DB failures, cursor encode failures). Status code `500`. Applicable to 2 of 48 methods.*
* [`ServiceUnavailableError`](./src/polymarket_gamma/errors/serviceunavailableerror.py): Service unavailable when keyset pagination is not configured. Status code `503`. Applicable to 2 of 48 methods.*
* [`PublicProfileError`](./src/polymarket_gamma/errors/publicprofileerror.py): Error response for public profile endpoint. Applicable to 1 of 48 methods.*
* [`ResponseValidationError`](./src/polymarket_gamma/errors/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
from polymarket_gamma import PolymarketGamma


with PolymarketGamma(
    server_url="https://gamma-api.polymarket.com",
) as pg_client:

    res = pg_client.gamma_status.get_gamma_status()

    # Handle response
    print(res)

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from polymarket_gamma import PolymarketGamma
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = PolymarketGamma(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from polymarket_gamma import PolymarketGamma
from polymarket_gamma.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = PolymarketGamma(async_client=CustomClient(httpx.AsyncClient()))
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `PolymarketGamma` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
from polymarket_gamma import PolymarketGamma
def main():

    with PolymarketGamma() as pg_client:
        # Rest of application here...


# Or when using async:
async def amain():

    async with PolymarketGamma() as pg_client:
        # Rest of application here...
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from polymarket_gamma import PolymarketGamma
import logging

logging.basicConfig(level=logging.DEBUG)
s = PolymarketGamma(debug_logger=logging.getLogger("polymarket_gamma"))
```

You can also enable a default debug logger by setting an environment variable `POLYMARKETGAMMA_DEBUG` to true.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=polymarket-gamma&utm_campaign=python)
