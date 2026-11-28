---
outline: deep
---

# URL Rewrites

**SWS** provides the ability to rewrite request URLs (routes) with Glob pattern-matching support.

URI rewrites are particularly useful with pattern matching ([globs](<https://en.wikipedia.org/wiki/Glob_(programming)>)), as the server can accept any URL that matches the pattern and let the client-side code decide what to display.

## Structure

URL rewrite rules should be defined mainly as an [Array of Tables](https://toml.io/en/v1.0.0#array-of-tables).

Each table entry should have the following key/value pairs:

- `host`: optional key containing a string hostname to be matched against the incoming host URI.
- `source`: key containing a string _glob pattern_.
- `destination`: file path with optional replacements (placeholders).

> [!INFO] Note
>
> The incoming request(s) will reach the `destination` only if the request(s) URI matches the `source` pattern.

Rules apply in order and the first match wins. A rewritten request is not matched against the rules again. [URL redirects](url-redirects.md) run before rewrites.

> [!WARNING] `redirect` was removed
>
> SWS fails to start on a rewrite with the `redirect` key. Move such a rule to [`[[advanced.redirects]]`](url-redirects.md) and set its status code with `kind`.

### Host

An optional host name the request must be addressed to. It is matched as the [`host` of URL redirects](url-redirects.md#host): ignoring letter case, comparing IPv6 addresses by value, and any port unless it names one.

### Source

It's a [Glob pattern](<https://en.wikipedia.org/wiki/Glob_(programming)>) that should match against the URI that is requesting a resource file.

The glob pattern functionality is powered by the [globset](https://docs.rs/globset/latest/globset/) crate which supports Standard Unix-style glob syntax.

Sources match the request path as SWS serves it, decoded and without empty or `.` segments. See [path matching](url-redirects.md#path-matching) for how to write spaces, non-ASCII and glob characters in a source.

> [!TIP] Glob pattern syntax
>
> For more details about the Glob pattern syntax check out the [globset documentation](https://docs.rs/globset/latest/globset/#syntax).

> [!WARNING] Matching of path separator in `*`
>
> Up to version `2.33.1` the wildcard `*` was matching the path separator.
> For example, `/{*}/{*}/` matched `/assets/images/logo/`.
>
> In later versions, the default has changed such that `*` does not match the path separator.

### Destination

The value should be a path starting with `/`, such as `/some/directory/file.html`, or an absolute URL, such as `http://internal.local/file.html`. SWS fails to start on any other value, on a destination with a fragment (`#`), and on characters a URI only holds percent-encoded.

The request query string is appended after the destination's own query, as for [URL redirects](url-redirects.md#destination). A destination that grows longer than a URI can be answers `414 URI Too Long`.

#### Replacements

Additionally, a `destination` supports replacements for every Glob pattern group that matches against the `source`.

Replacements order start from `0` to `n` and are defined with a dollar sign followed by an index (Glob pattern group occurrence). Groups are numbered as for [URL redirects](url-redirects.md#replacements): in `**/{*}.{png,gif}`, `$1` is the leading directory, `$2` the file name and `$3` the extension.

> [!TIP] Group your Glob patterns
>
> When using replacements, also group your Glob pattern by surrounding them with curly braces so every group should map to its corresponding replacement.<br>
> For example: `source = "**/{*}.{png,gif}"`

#### Destination processing

SWS performs an _internal_ redirect. It will attempt to retrieve the file denoted by the destination and send it to the client. While it is possible to specify an absolute URL here as well, it will always be processed by the same SWS instance. It will result by the request being mapped to a different [virtual host](virtual-hosting.md) however if a matching virtual host is present.

To send a redirect response to the client instead, use [URL redirects](url-redirects.md).

#### Trailing slash redirect

With [trailing slash redirect](trailing-slash-redirect.md) enabled, a request rewritten to a directory without a trailing slash gets a `308 Permanent Redirect`. The `Location` is the client's path with a `/` appended when that path rewrites to the same directory, so the rewrite destination stays hidden. Otherwise it is the rewritten path.

#### Different roots within the same virtual host

Normally, different root directories are only possible with different virtual hosts. Rewrites however allow exposing another root in a subdirectory for example. For that, you add an internal virtual host that isn't normally visible from outside, e.g. `internal.local`. You then rewrite the requests to the subdirectory to the internal virtual host. For example:

```toml
[general]
root = "/usr/srv/www"

[advanced]

[[advanced.rewrites]]
source = "/test/{**}"
destination = "http://internal.local/test/$1"

[[advanced.virtual-hosts]]
host = "internal.local"
root = "/usr/srv/alternative-root"
```

A request to `/index.html` will be mapped to `/usr/srv/www/index.html`, yet `/test/hi.txt` will be mapped to the file `/usr/srv/alternative-root/test/hi.txt`.

While the `internal.local` virtual host isn't normally accessed directly, this doesn't mean that it isn't possible for someone knowing (or guessing) its name. You should consider all files under the virtual host's root as public. Don't put any secrets in it even if these aren't accessible via rewrites.

## Examples

```toml
[advanced]

### URL Rewrites

# a. Simple route rewrite example
[[advanced.rewrites]]
source = "**/*.{png,ico,gif}"
destination = "/assets/generic1.png"

# b. Route rewrite example for a single host
[[advanced.rewrites]]
host = "docs.example.com"
source = "/{**}"
destination = "/docs/$1"

# c. Route rewrite example with destination replacements
[[advanced.rewrites]]
## Note that we're using curly braces to group the `*` wildcard.
## See https://docs.rs/globset/latest/globset/#syntax
source = "**/{*}.{png,gif}"
## For example, the destination will result in `/assets/abcdef.png`
destination = "/assets/$2.$3"
```

If you request something like:

```sh
curl -I http://localhost:8080/abcdef.png
```

Then the server logs (`--log-level debug --log-format pretty`) should look something like this:

```log
2026-11-28T21:47:33.749823+01:00 DEBUG static_web_server::url_rules::destination: url rule regex equivalent: (?i)^(/?|.*/)([^/]*)\.(png|gif)$
2026-11-28T21:47:33.749978+01:00 DEBUG static_web_server::url_rules::destination: url rule glob pattern captures: ["/abcdef.png", "/", "abcdef", "png"]
2026-11-28T21:47:33.750025+01:00 DEBUG static_web_server::url_rules::destination: url rule glob pattern destination: "/assets/$2.$3"
2026-11-28T21:47:33.750085+01:00 DEBUG static_web_server::url_rules::destination: url rule glob pattern destination replaced: "/assets/abcdef.png"
2026-11-28T21:47:33.752204+01:00  INFO static_web_server::log_addr: response method="HEAD" uri="/abcdef.png" status=200
```

The `(?i)` prefix appears on macOS and Windows only, where letter case is ignored.
