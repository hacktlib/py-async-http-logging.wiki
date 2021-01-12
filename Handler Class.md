This is the primary Class you'll be using on this library. Use it by instantiating and adding to your [`Logger`](https://docs.python.org/3/library/logging.html#logger-objects) object(s) using the [`addHandler()`](https://docs.python.org/3/library/logging.html#logging.Logger.addHandler) method.

Example:

```python
import logging
from http_logging import AsyncHttpHandler

logger = logging.getLogger()
logger.addHandler(AsyncHttpHandler(host='your-domain.com'))
```

Use the `Logger` as you would normally do:

```python
logger.info('Informational message...')
logger.error('Ooops, something went wrong!')
```

Log messages are cached locally<sup name="text-sqlite-cache">[[SQLite cache]](#footnote-sqlite-cache)</sup> and delivered in batches to your host in POST requests<sup name="text-post-request-anatomy">[[Request anatomy]](#footnote-post-request-anatomy)</sup>.


## API Reference: `http_logging.AsyncHttpHandler`

### Attributes

- **`host`** (`str`) [_required_]

    Provide the hostname where log messages should be delivered. E.g. `my-domain.com`. Do not provide a path or query strings, such as `my-domain.com/path?query=string`

    Use `localhost` or `127.0.0.1` in local test/debug environments

- **`port`** (`int`) [_optional, defaults to_ `None`]

    Port number for the HTTP connection to host. If not provided, `port` number will be omited in the request URL.

- **`path`** (`str`) [_optional, defaults to_ `None`]

    URL path for the HTTP connection url. Will be appended to host. If your host is `my-domain.com` and `path` is `app/logs`, the URL will be `my-domain.com/app/logs`.

- **`query_strings`** (`Dict[str, str]`) [_optional, defaults to_ `None`]

    Query strings to build HTTP connection URL. If `query_strings` are set to `{'foo': 'bar', 'hello': 'world'}`, for example, the URL will be: `my-domain.com?foo=bar&hello=world`.

- **`timeout`** (`int`, _in seconds_) [_optional, defaults to_ `5.0`]

    Timeout limit for the HTTP connection to host. Optionally set with a constants or environment variable[3].

- **`database_path`** (`str`) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

- **``** (``) [_optional, defaults to_ ``]

    .

transport: Transport = None,
formatter: logging.Formatter = None,
custom_headers: Callable = None,
ssl_enable: bool = True,
ssl_verify: bool = True,
keyfile=None,
certfile=None,
ca_certs=None,
enable: bool = True,
event_ttl: int = None,
encoding: str = ENCODING,
use_logging: bool = False,


### Methods


<sup name="footnote-sqlite-cache">[SQLite cache]</sup> Refer to [Local caching with SQLite](Local-Caching-with-SQLite) in the documentation [↩ back](#text-sqlite-cache)

<sup name="footnote-post-request-anatomy">[POST request anatomy]</sup> Refer to [Anatomy of POST requests sent to the HTTP host](Anatomy-of-POST-requests-sent-to-the-HTTP-host) in the documentation [↩ back](#text-post-request-anatomy)

<sup>3</sup>: Refer to [Configuration Constants and Environment Variables](Configuration-Constants-and-Environment-Variables)
