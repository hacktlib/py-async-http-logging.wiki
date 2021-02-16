Async HTTP Logging caches your application log messages in a local SQLite database.

This cache is cleaned up every few seconds<sup name="text-constants-flush-frequency">[[flush frequency]](#footnote-constants-flush-frequency)</sup> or when the number of log messages reaches a certain threshold<sup name="text-constants-cache-size-limit">[[cache size limit]](#footnote-constants-cache-size-limit)</sup>. Log messages are sent in batches to your host.

Cached log messages not sent to the host (due to API downtime, for example) are kept in this local SQLite database.

The next time your application runs, Async HTTP Logging will retry sending of the pending log messages to the host.

If you set a time-to-live<sup name="text-ttl">[[TTL]](#footnote-ttl)</sup> argument when instantiating the `AsyncHttpHandler` class, log messages that are old enough will be removed from the local cache and **not sent** to the host.


---

## Footnotes

<sup name="footnote-constants-flush-frequency">[flush frequency]</sup> Cached log messages will be sent to the host every five seconds, which you can customize by setting the `constants.QUEUED_EVENTS_FLUSH_INTERVAL` constant or the `QUEUED_EVENTS_FLUSH_INTERVAL` environment variable [↩](#text-constants-)

<sup name="footnote-constants-cache-size-limit">[cache size limit]</sup> When the local cache has 10 or more log messages, the cache is automatically cleared and sent to the host. You can customize this threshold by setting the `constants.QUEUED_EVENTS_FLUSH_COUNT` constant or the `QUEUED_EVENTS_FLUSH_COUNT` environment variable. [↩](#text-constants-cache-size-limit)

<sup name="footnote-ttl">[TTL]</sup> Please refer to the [AsyncHttpHandler.event_ttl](Handler-Class#AsyncHttpHandler.event_ttl) attribute in the documentation. [↩](#text-ttl)
