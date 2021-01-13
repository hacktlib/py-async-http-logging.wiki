Welcome to the Async HTTP Logging documentation.

The library was written for [Hackt CLI](https://hackt.app/?utm_source=github&utm_medium=link&utm_campaign=oss-py-async-http-logging) and open sourced for anyone interested.

---

![Test Coverage](https://raw.githubusercontent.com/hacktlib/py-async-http-logging/main/coverage.svg)
![Maintained](https://img.shields.io/maintenance/yes/2021)
[![Maintainability](https://img.shields.io/codeclimate/maintainability/hacktlib/py-async-http-logging)](https://codeclimate.com/github/hacktlib/py-async-http-logging)
[![Technical Debt](https://img.shields.io/codeclimate/tech-debt/hacktlib/py-async-http-logging)](https://codeclimate.com/github/hacktlib/py-async-http-logging)
[![Issues](https://img.shields.io/codeclimate/issues/hacktlib/py-async-http-logging)](https://codeclimate.com/github/hacktlib/py-async-http-logging/issues?category=complexity&engine_name%5B%5D=structure&engine_name%5B%5D=duplication)

[![Requirements Status](https://requires.io/github/hacktlib/py-async-http-logging/requirements.svg?branch=main)](https://requires.io/github/hacktlib/py-async-http-logging/requirements/?branch=main)
[![PyPI](https://img.shields.io/pypi/v/http_logging)](https://pypi.org/project/http_logging/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

[![Code Style](https://img.shields.io/badge/code%20style-PEP8-lightgrey)](https://github.com/hhatto/autopep8/)
[![Code Formatter](https://img.shields.io/badge/formatter-autopep8-lightgrey)](https://github.com/hhatto/autopep8/)
[![Test Framework](https://img.shields.io/badge/testing-pytest-lightgrey)](https://github.com/pytest-dev/pytest/)

---

## Sections

1. [Basic usage instructions](1.-Basic-Usage-Instructions)
2. [Handler Class](2.-Handler-Class)
3. [HTTP Transport Class](3.-HTTP-Transport-Class)
4. [Formatter Class](4.-Formatter-Class)
5. [Local caching with SQLite](5.-Local-caching-with-SQLite)
6. [Anatomy of POST requests sent to the HTTP host](6.-Anatomy-of-POST-requests-send-to-the-HTTP-host)
7. [Adding custom HTTP headers to requests](7.-Adding-custom-HTTP-headers-to-requests)
8. [Logging extra fields](8.-Logging-extra-fields)
9. [Configuration Constants and Environment Variables](9.-Configuration-Constants-and-Environment-Variables)


## Acknowledgement

**Async HTTP Logging** is almost entirely based on the [_Python LogStash Async_](https://python-logstash-async.readthedocs.io/en/latest/) library.

**Async HTTP Logging** consists basically of three Classes ([Handler](Handler-Class), [HTTP Transport](3.-HTTP-Transport-Class), [Formatter](Formatter-Class)) that wrap over the ones in _Python LogStash Async_.

We liked the approach used in _Python LogStash Async_, namely:

* Keeping log messages in a local cache using a SQLite database
* Sending log messages in batches
* Controlling time-to-live and timeout settings
* Customizing log messages, taking [extra fields from logging methods](https://docs.python.org/3/library/logging.html#logging.debug) and enriching with [LogRecord attributes](https://docs.python.org/3/library/logging.html#logrecord-attributes)

Although it's a great service, we didn't enjoy being limited to [Elastic LogStash](https://www.elastic.co/logstash). Async HTTP Logging is a transformation to a library agnostic to backend stack. To use it, you only need an HTTP API that accepts POST requests configured at your desired hostname.
