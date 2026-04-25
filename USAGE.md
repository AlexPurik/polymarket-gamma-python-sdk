<!-- Start SDK Example Usage [usage] -->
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