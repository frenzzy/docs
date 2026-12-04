---
outline: deep
---

# Logging

**`SWS`** emits structured logs. Each log entry carries a consistent set of base fields (`timestamp`, `level`, `message`, `target`) plus event-specific fields, so logs can be parsed by aggregation systems or read directly.

## Log Level

Set the level with the `-g, --log-level` option or the equivalent [SERVER_LOG_LEVEL](./../configuration/env#server-log-level) env.

Values are `error`, `warn`, `info`, `debug` and `trace`. The default is `error`, which is suited for production.

```sh
static-web-server \
    --port 8080 \
    --root ./my-public-dir \
    --log-level "info"
```

The default `error` level keeps production output limited to failures. Use `info` to see startup configuration and per-request logs, and `debug` or `trace` for diagnostics.

## Log Format

SWS writes logs as single-line JSON by default. Set the format with the `--log-format` option or the equivalent [SERVER_LOG_FORMAT](./../configuration/env#server-log-format) env.

### JSON format

The `json` format writes one JSON object per line to standard error. Every entry contains `timestamp`, `level`, `message` and `target`. Additional fields depend on the event.

```sh
static-web-server -p 8080 -d ./public/ -g info --log-format json
```

```json
{"timestamp":"2026-05-29T23:42:41.505241+02:00","level":"INFO","message":"starting Static Web Server","name":"static-web-server","version":"2.42.0","target":"static_web_server::server"}
{"timestamp":"2026-05-29T23:42:41.506488+02:00","level":"INFO","message":"log level","log_level":"info","target":"static_web_server::server"}
{"timestamp":"2026-05-29T23:42:41.506629+02:00","level":"INFO","message":"server bound to tcp socket","addr":"[::]:8080","target":"static_web_server::server"}
{"timestamp":"2026-05-29T23:42:41.506659+02:00","level":"INFO","message":"runtime worker threads","worker_threads":4,"target":"static_web_server::server"}
```

Feature configuration logs share a common `enabled` boolean field:

```json
{"timestamp":"2026-05-29T23:42:41.507288+02:00","level":"INFO","message":"compression static","enabled":true,"target":"static_web_server::compression_static"}
{"timestamp":"2026-05-29T23:42:41.507364+02:00","level":"INFO","message":"etag headers","enabled":true,"target":"static_web_server::etag"}
```

### Pretty format

The `pretty` format writes human-readable text, suited for local development. Fields appear after the message as `key=value` pairs.

```sh
static-web-server -p 8080 -d ./public/ -g info --log-format pretty
```

```log
2026-05-29T23:44:04.703047+02:00  INFO static_web_server::server: starting Static Web Server name="static-web-server" version="2.42.0"
2026-05-29T23:44:04.704137+02:00  INFO static_web_server::compression: auto compression enabled=true formats=deflate,gzip,brotli,zstd compression_level=Default
2026-05-29T23:44:05.724579+02:00  INFO static_web_server::log_addr: response http.request.method="GET" url.path="/" http.response.status_code=200 http.response.body.size=1250 duration=0.000412 user_agent.original="curl/8.7.1"
```

## Log Date-Timestamp

SWS uses the local system time for the `timestamp` field by default to respect the host's timezone. The POSIX [TZ](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html) environment variable overrides the timezone. Timestamps are RFC 3339 and include the UTC offset.

Use the default system timezone (e.g. CET "UTC +1"):

```sh
$ static-web-server -p 8788 -d /var/public/ -g info
# {"timestamp":"2026-02-26T22:26:56.369326294+01:00","level":"INFO","message":"starting Static Web Server","name":"static-web-server","version":"2.41.0","target":"static_web_server::server"}
```

Use a particular timezone via the `TZ` env (e.g. PET "UTC -5"):

```sh
$ TZ="America/Lima" \
    static-web-server -p 8788 -d /var/public/ -g info
# {"timestamp":"2026-02-26T16:25:55.345113713-05:00","level":"INFO","message":"starting Static Web Server","name":"static-web-server","version":"2.41.0","target":"static_web_server::server"}
```

## Log output with ANSI

The `pretty` format does not output ANSI escape codes by default. Enable colors and other text formatting with the boolean `--log-with-ansi` option or the equivalent [SERVER_LOG_WITH_ANSI](./../configuration/env#server-log-with-ansi) env. This option has no effect on the `json` format.

```sh
static-web-server -p 8788 -d ./public/ -g trace --log-format pretty --log-with-ansi
```

## Per-request logging

When the level is `info` or lower, SWS logs one `response` line per request, once the response body is sent or aborted. This includes responses that end the request early, such as redirects or `405 Method Not Allowed`. Requests to the [health endpoints](./health-endpoint.md) (`/livez` and `/readyz`) are logged at `debug` level instead, and no line is logged when SWS fails to build a response.

```sh
curl "http://localhost:8080/index.html?v=2"
```

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "response",
  "http.request.method": "GET",
  "url.path": "/index.html",
  "url.query": "v=2",
  "http.response.status_code": 200,
  "http.response.body.size": 1250,
  "duration": 0.000412,
  "user_agent.original": "curl/8.7.1",
  "target": "static_web_server::log_addr"
}
```

The field names follow the OpenTelemetry [semantic conventions for HTTP](https://opentelemetry.io/docs/specs/semconv/http/http-spans/#http-server), so a log collector can map them without renaming. Only `duration` is specific to SWS. Fields without a value are omitted.

| Field                          | Value                                                                                                                                               | Example         |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `http.request.method`          | Request method. `_OTHER` for a method other than `CONNECT`, `DELETE`, `GET`, `HEAD`, `OPTIONS`, `PATCH`, `POST`, `PUT` and `TRACE` (case-sensitive) | `GET`           |
| `http.request.method_original` | Method as sent by the client, only when `http.request.method` is `_OTHER`                                                                           | `PROPFIND`      |
| `url.path`                     | Path as sent by the client, before [URL Rewrites](./url-rewrites)                                                                                   | `/index.html`   |
| `url.query`                    | Query as sent by the client, without the `?`. Omitted when empty                                                                                    | `v=2`           |
| `http.response.status_code`    | Response status code                                                                                                                                | `200`           |
| `http.response.body.size`      | Response body bytes sent, after compression. Omitted for `HEAD`, `204` and `304`, which send no body                                                | `1250`          |
| `duration`                     | Seconds from the start of the request until the body is sent, with microsecond precision                                                            | `0.000412`      |
| `user_agent.original`          | `User-Agent` header, cut to 4096 bytes and ending with `...` when longer                                                                            | `curl/8.7.1`    |
| `client.address`               | Client IP address, see [Client addresses](#client-addresses)                                                                                        | `203.0.113.195` |
| `network.peer.address`         | IP address of the connection peer, with `--log-remote-address` only                                                                                 | `127.0.0.1`     |

The `pretty` [log format](#log-format) uses the same names, e.g. `http.request.method="GET"`. With [trace context logging](#logging-trace-context), the `trace_id`, `span_id` and `trace_flags` fields are added.

A method outside the list above, e.g. `curl -X PROPFIND http://localhost:8080/`, is logged as:

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "response",
  "http.request.method": "_OTHER",
  "http.request.method_original": "PROPFIND",
  "url.path": "/",
  "http.response.status_code": 405,
  "http.response.body.size": 330,
  "duration": 0.000222,
  "user_agent.original": "curl/8.7.1",
  "target": "static_web_server::log_addr"
}
```

### Error responses

`4xx` and `5xx` responses also log a `WARN` line with the `static_web_server::error_page` target. It has the method, URL and status fields of the `response` line, plus `error` with the reason phrase. Its `url.path` and `url.query` are taken after [URL Rewrites](./url-rewrites).

```json
{
  "timestamp": "2026-05-29T23:43:47.151402+02:00",
  "level": "WARN",
  "http.request.method": "GET",
  "url.path": "/missing.css",
  "http.response.status_code": 404,
  "error": "Not Found",
  "target": "static_web_server::error_page"
}
```

### Client addresses

No address is logged by default. `client.address` is the first one available of:

1. The `X-Forwarded-For` client, with `--log-forwarded-for`, from a [trusted proxy](#trusted-proxies).
2. The `X-Real-IP` address, with `--log-x-real-ip`, from a [trusted proxy](#trusted-proxies).
3. The remote address of the connection, with `--log-remote-address`.

`network.peer.address` is always the remote address of the connection, with `--log-remote-address` only. Behind a proxy, it is the proxy.

For example, with `--trusted-proxies "::1"` and a client `203.0.113.195`:

| Options                                    | Request                                               | `client.address` | `network.peer.address` |
| ------------------------------------------ | ----------------------------------------------------- | ---------------- | ---------------------- |
| `--log-remote-address`                     | direct from `192.168.1.126`                           | `192.168.1.126`  | `192.168.1.126`        |
| `--log-forwarded-for`                      | from `::1` with `X-Forwarded-For: 203.0.113.195`      | `203.0.113.195`  | (none)                 |
| `--log-forwarded-for --log-remote-address` | from `::1` with `X-Forwarded-For: 203.0.113.195`      | `203.0.113.195`  | `::1`                  |
| `--log-x-real-ip`                          | from `::1` with `X-Real-IP: 203.0.113.195`            | `203.0.113.195`  | (none)                 |
| `--log-forwarded-for`                      | from `127.0.0.1` (not trusted) with `X-Forwarded-For` | (none)           | (none)                 |
| `--log-forwarded-for --log-remote-address` | from `127.0.0.1` (not trusted) with `X-Forwarded-For` | `127.0.0.1`      | `127.0.0.1`            |

IPv4-mapped IPv6 addresses (`::ffff:a.b.c.d`), as seen on the default dual-stack `::` listener, are logged as IPv4 (`a.b.c.d`), also in the `%{remote_addr}`, `%{x_real_ip}` and `%{forwarded_for}` [access log tokens](#tokens).

## Log Remote Addresses

Enable it with the boolean `--log-remote-address` option or the equivalent [SERVER_LOG_REMOTE_ADDRESS](./../configuration/env#server-log-remote-address) env. Disabled by default. The remote address is logged as `network.peer.address`, and as `client.address` when no proxy header gives one.

```sh
static-web-server -a "0.0.0.0" -p 8080 -d docker/public/ -g info --log-remote-address=true
```

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "response",
  "http.request.method": "GET",
  "url.path": "/",
  "http.response.status_code": 200,
  "http.response.body.size": 1250,
  "duration": 0.000412,
  "user_agent.original": "curl/8.7.1",
  "client.address": "192.168.1.126",
  "network.peer.address": "192.168.1.126",
  "target": "static_web_server::log_addr"
}
```

## Logging Client IP from X-Real-IP header

Some proxies send the client IP in the `X-Real-IP` header. Enable it with the `--log-x-real-ip` option or the equivalent [SERVER_LOG_X_REAL_IP](../configuration/env#server-log-x-real-ip) env. For requests from a [trusted proxy](#trusted-proxies), the header is logged as `client.address`, unless `--log-forwarded-for` gives one. A value that is not an IP address is ignored.

```sh
static-web-server -p 8080 -d docker/public/ -g info --log-x-real-ip --trusted-proxies "::1"
curl "http://[::1]:8080" --header "X-Real-IP: 203.0.113.195"
```

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "response",
  "http.request.method": "GET",
  "url.path": "/",
  "http.response.status_code": 200,
  "http.response.body.size": 1250,
  "duration": 0.000412,
  "user_agent.original": "curl/8.7.1",
  "client.address": "203.0.113.195",
  "target": "static_web_server::log_addr"
}
```

## Trusted proxies

Any client can send `X-Real-IP` or `X-Forwarded-For`, so SWS logs these headers only for requests coming from the proxy IPs listed in the `--trusted-proxies` option or the equivalent [SERVER_TRUSTED_PROXIES](../configuration/env#server-trusted-proxies) env, a comma-separated list of IPs.

The list is empty by default, which trusts no one: the headers are never logged until it is set, and SWS logs a warning at startup when they are set to be logged without trusted proxies. IPv4 entries also match their IPv4-mapped IPv6 form (`::ffff:a.b.c.d`), as seen on the default dual-stack `::` listener. Over a [Unix domain socket](./unix-domain-socket.md) peers have no IP address, so the headers are never logged.

## Logging Client IP from X-Forwarded-For header

Behind a reverse proxy, the remote address of the connection is the proxy, not the client. The proxy can send the [X-Forwarded-For header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For), a comma-separated list that starts with the client IP followed by intermediate proxies.

Enable it with the `--log-forwarded-for` option or the equivalent [SERVER_LOG_FORWARDED_FOR](../configuration/env#server-log-forwarded-for) env. For requests from a [trusted proxy](#trusted-proxies), the client address is the rightmost entry of the header that is not a trusted proxy, logged as `client.address`. List intermediate proxies in `--trusted-proxies` too:

```sh
static-web-server -a "::" -p 8080 -d docker/public/ -g info --log-forwarded-for \
    --trusted-proxies "::1,2001:db8:85a3:8d3:1319:8a2e:370:7348"
curl "http://[::1]:8080" --header "X-Forwarded-For: 203.0.113.195, 2001:db8:85a3:8d3:1319:8a2e:370:7348"
```

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "response",
  "http.request.method": "GET",
  "url.path": "/",
  "http.response.status_code": 200,
  "http.response.body.size": 1250,
  "duration": 0.000412,
  "user_agent.original": "curl/8.7.1",
  "client.address": "203.0.113.195",
  "target": "static_web_server::log_addr"
}
```

The same request from `127.0.0.1`, which is not a trusted proxy, or with an invalid header such as `X-Forwarded-For: <iframe src=//malware.attack>`, logs no `client.address`. SWS parses the header and ignores invalid addresses to prevent log poisoning. Add `--log-remote-address` to log the proxy as `network.peer.address`.

## Access Log Format

**`SWS`** can write one access log line per request in a format you define, for example the nginx or NCSA combined format. The line is written when the response body is finished, so it carries the status code, the number of body bytes sent and the duration of the whole transfer.

This feature is disabled by default. Set a format with the `--access-log-format` option, the equivalent [SERVER_ACCESS_LOG_FORMAT](./../configuration/env#server-access-log-format) env or the `access-log-format` key under `[general]` in the [TOML file](./../configuration/file). When a format is set, it replaces the `response` line described in [Per-request logging](#per-request-logging).

```sh
static-web-server -p 8080 -d ./public/ -g info \
    --access-log-format '%{remote_addr} - [%{timestamp}] "%{method} %{uri} %{version}" %{status} %{bytes} "%{referer}" "%{user_agent}"'
```

```toml
[general]
access-log-format = '%{remote_addr} - [%{timestamp}] "%{method} %{uri} %{version}" %{status} %{bytes} "%{referer}" "%{user_agent}"'
```

### Tokens

A token is written as `%{name}`. `%%` writes a literal `%`. Any other text is copied as is. SWS validates the format at startup and refuses to start on an unknown token, an unclosed `%{` or a `%` followed by another character.

| Token              | Value                                                                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `%{method}`        | Request method, e.g. `GET`                                                                                                                                                                              |
| `%{uri}`           | Path and query of the request URI as sent by the client, before [URL Rewrites](./url-rewrites), without scheme or authority. For a `CONNECT` request, the authority-form target, e.g. `example.com:443` |
| `%{version}`       | HTTP version, e.g. `HTTP/1.1`                                                                                                                                                                           |
| `%{status}`        | Response status code                                                                                                                                                                                    |
| `%{bytes}`         | Number of response body bytes sent, after on-the-fly compression, without the headers. `-` when no body bytes were sent, always for `HEAD`, `204` and `304` (like `%b` in the Common Log Format)        |
| `%{duration}`      | Time from the start of request handling until the response body is finished, in seconds with microsecond precision                                                                                      |
| `%{remote_addr}`   | Remote IP address of the connection                                                                                                                                                                     |
| `%{x_real_ip}`     | `X-Real-IP` address, see [Logging Client IP from X-Real-IP header](#logging-client-ip-from-x-real-ip-header)                                                                                            |
| `%{forwarded_for}` | Client address from `X-Forwarded-For`, the rightmost entry not in trusted proxies, see [Logging Client IP from X-Forwarded-For header](#logging-client-ip-from-x-forwarded-for-header)                  |
| `%{host}`          | Host as sent by the client, before [URL Rewrites](./url-rewrites): the request URI authority (HTTP/2 `:authority` or an absolute-form request target) without user info, else the `Host` header         |
| `%{user_agent}`    | `User-Agent` header                                                                                                                                                                                     |
| `%{referer}`       | `Referer` header                                                                                                                                                                                        |
| `%{timestamp}`     | Local time when the line is written, in the Common Log Format, e.g. `29/May/2026:23:43:47 +0200`, honoring `TZ`                                                                                         |

A token without a value, or with an empty one, is written as `-`. `%{x_real_ip}` and `%{forwarded_for}` need no `--log-x-real-ip` or `--log-forwarded-for`: those options only change the default request line. Like them, the two tokens are logged only for requests from a [trusted proxy](#trusted-proxies) and are `-` otherwise.

### Output

The rendered line is the `message` of a log entry with the `static_web_server::access_logs` target, at the `info` level. The default log level is `error`, so pass `--log-level info` (or `debug`, `trace`) to see it. Requests to the [health endpoints](./health-endpoint) (`/livez` and `/readyz`) are logged at the `debug` level. A request that fails before SWS builds a response is not logged. If the client closes the connection before the body is fully sent, the line is still written, with the bytes sent so far and the time until the transfer ended. With the `json` format:

```json
{
  "timestamp": "2026-05-29T23:43:47.151533+02:00",
  "level": "INFO",
  "message": "192.168.1.126 - [29/May/2026:23:43:47 +0200] \"GET / HTTP/1.1\" 200 1250 \"-\" \"curl/8.7.1\"",
  "target": "static_web_server::access_logs"
}
```

### Escaping

The URI and the `Host`, `User-Agent` and `Referer` headers come from the client. SWS writes bytes outside printable ASCII, `"` and `\` in them as `\xHH` (uppercase hex), so a client cannot close a quoted field or inject a fake log line. For example, the `User-Agent` value `x" 200 "forged` is logged as `x\x22 200 \x22forged`.

An escaped value longer than 4 KiB is cut and ends with `...`, so a large header cannot produce a large log line.

## Logging Trace Context

When SWS runs behind a proxy or load balancer that starts or continues a [W3C Trace Context](https://www.w3.org/TR/trace-context/) trace, the proxy forwards a `traceparent` request header. SWS can add the trace context of that header to its log lines, so a log backend can link them to the trace and to the logs of other services.

This feature is disabled by default. Enable it with the boolean `--log-trace-context` option, the equivalent [SERVER_LOG_TRACE_CONTEXT](./../configuration/env#server-log-trace-context) env or the `log-trace-context` key under `[general]` in the [TOML file](./../configuration/file). It requires the `json` [log format](#log-format): SWS refuses to start with `--log-trace-context` and another format.

When enabled and the request has a valid `traceparent` header, the log lines written for the request get three top-level fields, as recommended by the OpenTelemetry [Trace Context in Non-OTLP Log Formats](https://opentelemetry.io/docs/specs/otel/compatibility/logging_trace_context/) specification:

- `trace_id`: the `trace-id` of the header (32 lowercase hex characters).
- `span_id`: the `parent-id` of the header (16 lowercase hex characters), which is the span of the caller. SWS does not create spans of its own.
- `trace_flags`: the `trace-flags` of the header (2 lowercase hex characters). For a `traceparent` version higher than `00`, only the `sampled` flag is kept (`01` or `00`), since the other flags are not defined by version `00`.

The fields are added to the per-request line (the `response` line of [Per-request logging](#per-request-logging), or the line of the [Access Log Format](#access-log-format) when one is set) and to the other lines logged while the request is handled or its response body is sent, such as the `error_page` warning of a `404`. Lines logged outside the request handler, such as connection errors or lines of the HTTPS redirect listener, do not get them. The fields are added at every log level, e.g. to the `404` warning when the level is `warn`.

```sh
static-web-server -p 8787 -d ./public/ -g info --log-format json --log-trace-context
```

```sh
curl "http://localhost:8787/missing.css" \
    --header "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
```

```json
{"timestamp":"2026-09-28T10:39:57.103712+02:00","level":"WARN","http.request.method":"GET","url.path":"/missing.css","http.response.status_code":404,"error":"Not Found","target":"static_web_server::error_page","span_id":"00f067aa0ba902b7","trace_flags":"01","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736"}
{"timestamp":"2026-09-28T10:39:57.103890+02:00","level":"INFO","message":"response","http.request.method":"GET","url.path":"/missing.css","http.response.status_code":404,"http.response.body.size":153,"duration":0.000412,"user_agent.original":"curl/8.7.1","target":"static_web_server::log_addr","span_id":"00f067aa0ba902b7","trace_flags":"01","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736"}
```

SWS only reads the header. It does not generate trace IDs, export spans or change the headers of the request or the response. Missing, invalid or repeated `traceparent` headers are ignored; see the specification's [versioning rules](https://www.w3.org/TR/trace-context/#versioning-of-traceparent).

Unlike `X-Real-IP` and `X-Forwarded-For`, which are logged only from [trusted proxies](#trusted-proxies), the `traceparent` header is taken from any client. A client that reaches SWS directly can put the trace ID of its choice on the log lines of its requests, so the fields are only reliable behind a proxy that sets or replaces the header (see [Denial of service](https://www.w3.org/TR/trace-context/#denial-of-service) in the specification).

## File Logging

By default **SWS** writes log records to standard error. The `--log-file` option additionally streams every record to a file on disk, in **addition** to `stderr`. This is useful for production deployments where `stderr` is captured by a service manager but a durable on-disk copy is also required.

### Options

| CLI option          | Environment variable                                      | TOML key   | Description                                                                                                                                             |
| ------------------- | --------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--log-file <PATH>` | [`SERVER_LOG_FILE`](../configuration/env#server-log-file) | `log-file` | Filesystem path to stream log records to in addition to `stderr`. Missing parent directories are created on startup. The file is opened in append mode. |

The file uses the format selected by [`--log-format`](./logging.md#log-format) (`json` by default) and the level selected by [`--log-level`](./logging.md#log-level). ANSI escape codes are **always disabled** for file output regardless of `--log-with-ansi`, so the file stays parsable.

### Example

```sh
static-web-server \
    --port 8080 \
    --root ./my-public-dir \
    --log-level info \
    --log-format json \
    --log-file /var/log/sws/server.log
```

Every log record is now written twice: once to stderr (so `systemd`/`journalctl`, Docker logging drivers, etc. continue to work) and once to `/var/log/sws/server.log`.

### Concurrency and performance

- File writes are performed by a dedicated background worker thread using a lock-free queue. The request path never blocks on disk I/O, regardless of how slow or congested the underlying filesystem is.
- The default queue capacity (`128,000` lines) is large enough that messages are dropped only under extreme back-pressure, as a right trade-off for a server hot path where blocking the request path on disk would be far worse than losing a debug line.
- File writes are **append-only**: SWS never rewrites or truncates the log file, so log shippers (Fluent Bit, Vector, Filebeat, etc.) can tail it safely.

### Log rotation

SWS does **not** rotate the file itself. Use an external tool such as [`logrotate`](https://linux.die.net/man/8/logrotate) with the `copytruncate` strategy, or have your log shipper rotate via `dateext` on a schedule. A minimal `logrotate.d` snippet:

```text
/var/log/sws/server.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
    copytruncate
}
```

`copytruncate` is recommended because SWS keeps the file descriptor open for the lifetime of the process, a plain `move + create` rotation would leave SWS writing to the rotated (now-renamed) file until restart.

### TOML configuration

```toml
[general]
log-level = "info"
log-format = "json"
log-file = "/var/log/sws/server.log"
```

### Permissions

The log file and any missing parent directories are created with the process umask. To restrict access, set a tighter umask before launching SWS, or create the directory with the desired ownership and mode ahead of time:

```sh
install -d -m 0750 -o sws -g sws /var/log/sws
```
