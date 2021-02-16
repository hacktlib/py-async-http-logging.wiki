The `http_logging.HttpLogFormatter` Class inherits from `logstash_async.formatter.LogstashFormatter` and provides basic functionality to generalize log messages for any backend (apart from LogStash)<sup name="text-logstash-inheritance">[[about LogStash inheritance]](#footnote-logstash-inheritance)</sup>.

Unless you want to change how log messages are formatted<sup name="text-log-messages-anatomy">[[log message anatomy]](#footnote-log-messages-anatomy)</sup> before sending to your host, you will not need to worry about a Formatter class. As a matter of fact, `AsyncHttpHandler` already instantiates a default `HttpLogFormatter` internally.

In case you do want to customize log messages formatting, here are some outlined instructions:

What you want can probably be accomplished by overriding the `build_log_message` method of the `HttpLogFormatter` Class:

```python
import logging
from http_logging import AsyncHttpHandler, HttpLogFormatter


# Build your own Log Formatter by inheriting from ours
class MyLogFormatter(HttpLogFormatter):

    # Override method that builds the log message
    def build_log_message(self, record: logging.LogRecord) -> dict:
        return = {
            'hello': 'world',
            'error_level': record.level,
            'error_name': record.name,
            'error_msg': record.msg
            ...
        }

handler = AsyncHttpHandler(
    host='my-domain.com',
    formatter=MyLogFormatter(),  # Override the formatter in Handler args
)

logger = logging.getLogger()
logger.addHandler(handler)
```

The `build_log_message` method should take a `record` argument (an instance of [`logging.LogRecord` ⧉](https://docs.python.org/3/library/logging.html#logging.LogRecord)) and return a JSON serializable `dict`.

You will probably want to take some values from `record` to build your log message. Take a look at the [Python documentation ⧉](https://docs.python.org/3/library/logging.html#logging.LogRecord) and check what is available.

Don't worry about including fields passed in the `extra` argument of your `Logger`<sup name="text-extra-arg">[[extra arg]](#footnote-extra-arg)</sup>, they will be included in the final message.

We advise not to override with the [`http_logging.HttpLogFormatter.format`](https://github.com/hacktlib/py-async-http-logging/blob/1e1c2e5690c4d414507885d374c7678d1c348c9f/src/http_logging/__init__.py#L243) method. If you do and implement incorrectly, bad things are likely to happen.

Alternatively, take a look at our own [`http_logging.HttpLogFormatter.build_log_message`](https://github.com/hacktlib/py-async-http-logging/blob/1e1c2e5690c4d414507885d374c7678d1c348c9f/src/http_logging/__init__.py#L217) implementation.

[Open an issue](https://github.com/hacktlib/py-async-http-logging/issues) in case you need any guidance.

---

## Footnotes

<sup name="footnote-logstash-inheritance">[about LogStash inheritance]</sup> Read more about [why we inherit from Python LogStash Async](Home#Acknowledgement) in our documentation [↩](#text-logstash-inheritance)

<sup name="footnote-log-messages-anatomy">[log message anatomy]</sup> Please refer to [Anatomy of POST requests sent to the HTTP host](Anatomy-of-POST-requests-send-to-the-HTTP-host) in the documentation. [↩](#text-log-messages-anatomy)

<sup name="footnote-extra-arg">[extra arg]</sup> Please refer to [Logging extra fields](Logging-extra-fields) in the documentation for more info. [↩](#text-extra-arg)
