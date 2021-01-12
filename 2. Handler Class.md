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

Only the most relevant attributes are listed here. The `AsyncHttpHandler` Class inherits from `logstash_async.AsyncronousLogstashHandler` Class ([understand more](Home#Acknowledgement)). For more info on all attributes supported, please refer to the <a href="https://python-logstash-async.readthedocs.io/en/latest/config.html#options-for-configuring-the-log-handler" target="_blank">Python LogStash Async docs ⧉</a>

- **`host`** (`str`) [_required_]

    Provide the hostname where log messages should be delivered. E.g. `my-domain.com`. Do not provide a path or query strings, such as `my-domain.com/path?query=string`

    Use `localhost` or `127.0.0.1` in local test/debug environments

- **`port`** (`int`) [_optional, defaults to_ `None`]

    Port number for the HTTP connection to host. If not provided, `port` number will be omited in the request URL.

- **`path`** (`str`) [_optional, defaults to_ `None`]

    URL path for the HTTP connection url. Will be appended to host. If your host is `my-domain.com` and `path` is `app/logs`, the URL will be `my-domain.com/app/logs`.

- **`query_strings`** (`Dict[str, str]`) [_optional, defaults to_ `None`]

    Query strings to build HTTP connection URL. If `query_strings` are set to `{'foo': 'bar', 'hello': 'world'}`, for example, the URL will be: `my-domain.com?foo=bar&hello=world`.

- **`timeout`** (`float`, _in seconds_) [_optional, defaults to_ `5.0`]

    Timeout limit for the HTTP connection to host. Optionally configure with the `ASYNC_LOG_TIMEOUT` environment variable<sup name="text-env-vars">[[Environment Variables]](#footnote-env-vars)</sup>.

- **`database_path`** (`str`) [_optional, defaults to_ `'logging-cache.db'`]

    Path for the local SQLite database file that stores log messages cache. Optionally configure with the `ASYNC_LOG_DATABASE_PATH` environment variable<sup name="text-env-vars">[[Environment Variables]](#footnote-env-vars)</sup>.

- **`transport`** ([`http_logging.AsyncHttpTransport`](HTTP-Transport-Class)) [_optional, defaults to_ [`http_logging.AsyncHttpTransport(...)`](HTTP-Transport-Class)]

    HTTP Transport object. Usually you won't need to set this attribute. If not provided, the `AsyncHttpTransport` Class is instantiated with the arguments passed to the `AsyncHttpHandler` Class.

    For more details, please refer to the [HTTP Transport Class](HTTP-Transport-Class) documentation.

- **`formatter`** ([`http_logging.HttpLogFormatter()`](HTTP-Formatter-Class)) [_optional, defaults to_ [`http_logging.HttpLogFormatter()`](HTTP-Formatter-Class)]

    Customize how log messages are formatted before sending to the host. If not provided, the `HttpLogFormatter` Class is instantiated with its default attribute values.

    For more details, please refer to the [HTTP Formatter Class](HTTP-Formatter-Class) documentation.

- **`custom_headers`** (`Callable`) [_optional, defaults to_ `None`]

    Pass in a function (or another `Callable`) that returns a `Dict[str, str]` object. The result from this function will be appended to the default HTTP headers in requests sent to the host.
    
    For more information, please refer to [Adding custom HTTP headers to requests](Adding-custom-HTTP-headers-to-requests) in the documentation.

- **`ssl_enable`** (`bool`) [_optional, defaults to_ `True`]

    Whether SSL should be enabled for the connection to your host.

- **`ssl_verify`** (`bool`) [_optional, defaults to_ `True`]

    Whether host server's SSL certificate should be verified on each connection.

- <span name="AsyncHttpHandler.event_ttl">**`event_ttl`** (`int`, _in seconds_) [_optional, defaults to_ `None`]</span>

    Time-to-live (TTL) for messages that are waiting to be published. If a message is beyond it's TTL, it will be deleted from the cache and will not be published to the host. <sup>[[Python LogStash Async docs] ⧉](https://python-logstash-async.readthedocs.io/en/latest/config.html#options-for-configuring-the-log-handler)</sup>

    If not supplied, log messages will never be deleted from cache.

- **`enable`** (`bool`) [_optional, defaults to_ `True`]

    Optionally set to `False` in order to disable HTTP logging in local testing/debugging tasks, for example.


### Methods

- **`flush`** (_no args taken_)

    Manually send cached log messages to the host.
    
    For more info, please refer to [Trigger event flushing ⧉](https://python-logstash-async.readthedocs.io/en/latest/usage.html#trigger-event-flushing) in the Python LogStash Async documentation.

- **`shutdown`** (_no args taken_)

    Terminate the HTTP logging background thread and close the requests session object<sup name="text-requests-session-obj">[[requests session]](#footnote-requests-session-obj)</sup>.

    You usually will not need to call this method. The library tears down resources automatically when your program exits. Use this only if you need to terminate the HTTP logging before your program ends.

---

## Footnotes

<sup name="footnote-sqlite-cache">[SQLite cache]</sup> Refer to [Local caching with SQLite](Local-Caching-with-SQLite) in the documentation [↩](#text-sqlite-cache)

<sup name="footnote-post-request-anatomy">[POST request anatomy]</sup> Refer to [Anatomy of POST requests sent to the HTTP host](Anatomy-of-POST-requests-sent-to-the-HTTP-host) in the documentation [↩](#text-post-request-anatomy)

<sup name="footnote-env-vars">[Environment Variables]</sup>: Refer to [Configuration Constants and Environment Variables](Configuration-Constants-and-Environment-Variables) in the documentation [↩](#text-env-vars)

<sup name="footnote-requests-session-obj">[requests session]</sup> Async HTTP Logging uses a [Session object](https://2.python-requests.org/en/master/user/advanced/#session-objects) from the Python [requests library](https://2.python-requests.org/en/master/) to handle HTTP connections [↩](#text-requests-session-obj)
