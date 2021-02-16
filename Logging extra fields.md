Extra fields can be logged along with your messages as shown in the example below:

```python
import logging

logger = logging.getLogger()

# Notice the 'extra' argument
logger.error('Ooops, something went wrong', extra={'foo': 'bar'})
```

The dictionary object passed in the `extra` argument will then compose the log message structure sent to your host<sup name="text-requests-anatomy">[[requests anatomy]](#footnote-requests-anatomy)</sup>

For more information, please refer to the Python [logging documentation ⧉](https://docs.python.org/3/library/logging.html#:~:text=The%20fourth%20keyword%20argument%20is%20extra%20which%20can%20be%20used%20to%20pass%20a%20dictionary%20which%20is%20used%20to%20populate%20the%20__dict__%20of%20the%20LogRecord%20created%20for%20the%20logging%20event%20with%20user-defined%20attributes.).

---

## Footnotes

<sup name="footnote-requests-anatomy">[requests anatomy]</sup> Please refer to the [Anatomy of POST requests sent to the HTTP host](6.-Anatomy-of-POST-requests-sent-to-the-HTTP-host#Extra%20argument) in the documentation. [↩](#text-requests-anatomy)
