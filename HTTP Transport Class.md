The `http_logging.AsyncHttpTransport` Class inherits from `logstash_async.transport.HttpTransport` and provides basic functionality to generalize HTTP connections for any backend (apart from LogStash)<sup name="text-logstash-inheritance">[[about LogStash inheritance]](#footnote-logstash-inheritance)</sup>.

In general, you will not need to instantiate your own `AsyncHttpTransport` objects, since `AsyncHttpHandler` already does that for you when instantiated<sup name="text-AsyncHttpHandler.transport">[[AsyncHttpHandler.transport]](#footnote-AsyncHttpHandler.transport)</sup>.

Three main reasons to create our own HTTP transport class:

1. Extend the `send` method and remove the `auth` argument to requests to host (particular to how LogStash works, but we wanted an approach agnostic to the backend stack)
1. Enable adding a path<sup name="text-AsyncHttpHandler.path">[[AsyncHttpHandler.path]](#footnote-AsyncHttpHandler.path)</sup> to the URL, making it more flexible in connecting to virtually any HTTP API out there
1. Allow setting custom HTTP headers in requests to host<sup name="text-custom-headers">[[custom headers]](#footnote-custom-headers)</sup>

## Usage

The `AsyncHttpTransport` is used as an argument to the `AsyncHttpHandler` Class<sup name="text-AsyncHttpHandler">[[AsyncHttpHandler]](#footnote-AsyncHttpHandler)</sup>:

```python
from http_logging import AsyncHttpHandler, AsyncHttpTransport

host = 'my-domain.com'

handler = AsyncHttpHandler(
    host=host,
    transport=AsyncHttpTransport(
        host=host,
    )
)
```

---

## Footnotes

<sup name="footnote-logstash-inheritance">[about LogStash inheritance]</sup> Read more about [why we inherit from Python LogStash Async](Home#Acknowledgement) in our documentation [↩](#text-logstash-inheritance)

<sup name="footnote-AsyncHttpHandler.transport">[AsyncHttpHandler.transport]</sup> Please refer to the [AsyncHttpHandler.transport](Handler-Class#AsyncHttpHandler.transport) API reference. [↩](#text-AsyncHttpHandler.transport)

<sup name="footnote-AsyncHttpHandler.path">[AsyncHttpHandler.path]</sup> Please refer to the [AsyncHttpHandler.path](Handler-Class#AsyncHttpHandler.path) attribute API reference. [↩](#text-AsyncHttpHandler.path)

<sup name="footnote-custom-headers">[custom headers]</sup> Please refer to [Adding custom HTTP headers to requests](Adding-custom-HTTP-headers-to-requests) in the documentation. [↩](#text-custom-headers)

<sup name="footnote-AsyncHttpHandler">[AsyncHttpHandler]</sup> Please refer to the [Handler Class](Handler-Class) documentation. [↩](#text-AsyncHttpHandler)
