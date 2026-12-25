# Protocol, routing, and Gemtext

Agena's protocol, router, and Gemtext layers run in memory without host capabilities and follow the [Gemini network specification](https://geminiprotocol.net/docs/protocol-specification.gmi) and [Gemtext specification](https://geminiprotocol.net/docs/gemtext-specification.gmi).

## Request parsing

- `parse_request(line)` expects a complete request line including `\r\n`. `parse_uri(uri)` takes a URI without the terminator. Both enforce the 1,024-byte URI limit.
- URIs must be ASCII with complete percent escapes. Non-ASCII bytes, fragments (`#`), userinfo (`@`), and control characters fail with `RequestError.InvalidUri` (`59`).
- Schemes and hostnames are lowercased. IPv6 literals retain brackets (`[::1]`). Explicit ports must be `1`–`65535`; omitted ports default to `1965`.
- Empty paths normalize to `/`. Other paths preserve percent-escapes and dot segments.
- `Request.query` stores the raw encoded query (`None` when absent, `Some("")` for a bare `?`). `Request.input()` percent-decodes it once as UTF-8, keeps literal `+` signs intact, and fails with `std.Malformed` on invalid UTF-8.
- Non-`gemini` schemes, wrong hosts, and wrong ports return `53 Proxy refused`. Malformed or oversized requests return `59 Bad request`. Query strings are never echoed in error messages.

## Response serialization

- `Response.status()` returns the numeric status code. `Response.serialize()` validates metadata and writes the wire buffer.
- Only `Response.Success` carries a body. Helpers: `input`, `sensitive_input`, `gemtext`, `text`, `bytes`, `document`, `redirect`, `permanent_redirect`, `temporary_failure`, `handler_failed`, `slow_down`, `permanent_failure`, `not_found`, `bad_request`, `certificate_required`, `unauthorised`, `invalid_certificate`.
- Metadata is capped at 1,024 UTF-8 bytes and rejects control characters (including CR/LF and C1 controls) to prevent header injection. Empty failure messages omit the trailing space.
- `Success` validates RFC 2045 MIME types. `Redirect` and `PermanentRedirect` validate URI references.

## Routing rules

- Routes match the encoded path only; queries do not participate in matching.
- `:name` matches one non-empty path segment. Terminal `*name` (for example `/files/*path`) captures the remainder after the preceding slash, including an empty remainder, and does not match `/files`.
- Parameter names must be unique ASCII identifiers within a pattern. `req.param("name")` returns the encoded capture. Trailing and repeated slashes are significant.
- Precedence is decided at the first differing segment: literals outrank parameters, which outrank wildcards. Registration order does not matter. Equivalent shapes such as `/posts/:id` and `/posts/:slug` fail with `RouteError.Conflict`.
- Handlers run only on a match; unmatched requests return `51 Not found` (or fall through to `StaticSite` mounts).

## Gemtext builder

`agena.Document` constructs valid Gemtext safely from dynamic data:

| Method | Output |
|---|---|
| `heading`, `subheading`, `minor_heading` | `#`, `##`, `###` headings |
| `text`, `item`, `quote` | Plain line, `* ` item, `> ` quotation |
| `blank()` | Empty line (consecutive blanks allowed) |
| `link(target, label)?` | `=> target` or `=> target label` (pass `""` to omit label) |
| `preformatted(content, alt)?` | Fenced ```` ``` ```` block with optional alt text |
| `raw(markup)` | Trusted Gemtext with line endings normalized to LF |

- Line-oriented methods replace embedded line breaks and control characters with spaces. `text()` indents lines that would otherwise be parsed as Gemtext markup.
- `link()` requires pre-encoded URI references and raises `DocumentError.InvalidLink` on invalid targets.
- `preformatted()` preserves indentation, tabs, and blank lines (normalizing CRLF to LF) and raises `DocumentError.EmbeddedFence` if any line starts with ```` ``` ````.
- Errors leave the document unchanged.
