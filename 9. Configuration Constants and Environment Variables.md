## Constants

As [already explained](Home#Acknowledgement) in our documentation, Async HTTP Logging works based on the [Python LogStash](https://python-logstash-async.readthedocs.io/en/latest) library.

To set custom constant values, please override the Python LogStash ones:

```python
from http_logging import AsyncHttpHandler
from logstash_async import constants

constants.QUEUED_EVENTS_FLUSH_INTERVAL = 5.0
```

Make sure to override the constants **after** you import the `http_logging` Classes (e.g. `AsyncHttpHandler`), as demonstrated above. Otherwise, `http_logging` defaults might override the values you set.

For a reference of all constant values available, please refer to [Options for the asynchronous processing and formatting ⧉](https://python-logstash-async.readthedocs.io/en/latest/config.html#options-for-the-asynchronous-processing-and-formatting) in the Python LogStash documentation.

## Environment Variables

Optionally, Async HTTP Logging allows you to configure _some_ of these parameters as environment variables.

Here is a complete list:

- **`ASYNC_LOG_HTTP_PORT`**: _defaults to_ `80` _(converted to_ `int`_)_
- **`ASYNC_LOG_HTTPS_PORT`**: _defaults to_ `443` _(converted to_ `int`_)_
- **`ASYNC_LOG_DATABASE_PATH`**: _defaults to_ `'logging-cache.db'`
- **`ASYNC_LOG_TIMEOUT`**: _defaults to_ `5.0` _(converted to_ `float`_)_
- **`ASYNC_LOG_ENCODING`**: _defaults to_ [`sys.getfilesystemencoding()` ⧉](https://docs.python.org/3/library/sys.html#sys.getfilesystemencoding)
- **`ASYNC_LOG_QUEUE_CHECK_INTERVAL`**: _defaults to_ `1.0` _(converted to_ `float`_)_
- **`QUEUED_EVENTS_FLUSH_INTERVAL`**: _defaults to_ `5.0` _(converted to_ `float`_)_
- **`ASYNC_LOG_QUEUED_EVENTS_FLUSH_COUNT`**: _defaults to_ `10` _(converted to_ `int`_)_
- **`ASYNC_LOG_QUEUED_EVENTS_BATCH_SIZE`**: _defaults to_ `10` _(converted to_ `int`_)_
- **`ASYNC_LOG_DATABASE_TIMEOUT`**: _defaults to_ `2.5` _(converted to_ `float`_)_
