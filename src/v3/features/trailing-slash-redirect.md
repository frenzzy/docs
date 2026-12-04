# Trailing Slash Redirect

**`SWS`** provides automatic trailing slash redirect support for directory requests.

This feature is enabled by default and can be controlled by the boolean `--redirect-trailing-slash` option or the equivalent [SERVER_REDIRECT_TRAILING_SLASH](../configuration/env.md#server-redirect-trailing-slash) env.

```sh
static-web-server \
    --port 8080 \
    --root ./my-public-dir \
    --redirect-trailing-slash true
```

When enabled, a request for a directory without a trailing slash, such as `/docs`, gets a `308 Permanent Redirect` to `/docs/`. This also applies to requests [rewritten](url-rewrites.md#trailing-slash-redirect) to a directory.

A regular file requested with a trailing slash, such as `/app.js/`, answers `404 Not Found`.
