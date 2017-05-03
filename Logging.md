On App Engine Flex, syslog is no longer supported like it was on the Standard Environment.

The officially recommended logging method is to use the `\Google\Cloud\Logging\LoggingClient` [class](https://cloud.google.com/appengine/docs/flexible/php/writing-application-logs), but this method requires blocking calls to the Logs API via either REST or gRPC.

To minimise latency and reduce the amount we have to worry about dealing with errors (handling what to do if we can't talk to the API), we have taken the path of writing structured logs to the file-system for the fluentd sidecar to submit to the logs API asynchronously.

## Structured Logs for Fluentd
### Location & Handlers
The fluentd sidecar will pick up logs from these locations:
 * /var/log/app_engine/app/*.log
 * /var/log/app_engine/app/*.json (structured).
 * /var/log/app_engine/custom_logs/*.log
 * /var/log/app_engine/custom_logs/*.json (structured).

For our applications, we will be using the Monolog handler at `\Google\Cloud\Core\Logger\AppEngineFlexHandler`

At the time of writing, this writes to `/var/log/app_engine/app/app.$pid.json`, where `$pid` is the process ID of the PHP process to avoid multiple simultaneous writes, as a non-threaded version of PHP is used.
### Formatting
When we talk about the structured logs, we are writing out a json_encode'd array that includes extra details about the request, namely the severity (syslog style) and the traceId from the `X-Cloud-Trace-Context` header.

By including the traceId in the log messages, we allow the Logs API to include these log lines as children under the main `nginx.request` log line for the request, emulating as closely as possible the behaviour of App Engine Standard.

This JSON encoded string is appended to the log file, with one JSON object per line, followed by a newline which will trigger the fluentd sidecar to submit to the Logs API.
### Context & Extra Data
Laravel supports passing in an extra array of data when logging, to provide context to the log entry.

```php
Log::error('Example message...', ['var1' => 123, 'var2' => 'string45']);
```

By default, these are stringified as part of the formatting process and appear as part of the log line, but when running on GCP it is possible to take advantage of the `jsonPayload` format of the Logs API.

In this library (see [here](https://github.com/a1comms/GaeFlexSupportL5/blob/master/src/A1comms/GaeFlexSupportL5/Logger/AppEngineFlexFormatter.php#L63), we only include the text message in the message field of the log and instead include the additional data from the monolong "context" and "extra" arrays in the JSON object we send to the logs, which the fluentd plugin will automatically convert into a `jsonPayload`.