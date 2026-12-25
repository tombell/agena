# Agena

Agena is an experimental Gemini capsule framework for Blood 0.0.20.
The workspace contains two libraries and two runnable examples.

Agena serves Gemini requests over TLS 1.3 on IPv4 or IPv6 (defaulting to
`127.0.0.1`). It handles concurrent connections and uses the same router
for in-memory requests. Blood's native TLS implementation is pre-alpha and
unaudited; see [Deployment and hardening](#deployment-and-hardening) before
exposing a capsule beyond localhost.

| Package | Use |
|---|---|
| [agena](lib/agena) | Gemini protocol, router, Gemtext, static files and TLS runtime |
| [agena.testing](lib/agena.testing) | Inspect serialized responses in application tests |
| [hello](examples/hello) | Start a capsule with two routes and an in-memory test |
| [capsule](examples/capsule) | Run the local server, blog, search and file examples |

## Quickstart

Run these commands from the workspace root with Blood 0.0.20. The workspace
pins the toolchain and the lockfile pins Blood's TLS packages. A first build
may need network access to fetch them.

```fish
blood build hello.main -o hello
./hello /hello/Ada
```

```text
20 text/gemini
# Hello, Ada!
```

The workspace has multiple entry points. To build the full example, use
`blood build capsule.main -o agena`. The binary still accepts the original
request and TLS arguments.

## Try the full example in memory

Build with Blood 0.0.20 and pass a path with an optional query. These
requests print complete Gemini responses without a certificate or socket.

```fish
blood build capsule.main -o agena
./agena --help
./agena --request /
./agena --request /hello/Ada
./agena --request /input
./agena --request '/input?a+b%20c'
./agena --request /posts
./agena --request /posts/headings
./agena --request '/posts/search?link'
./agena --request /assets/ --public ./public
```

## Start a separate project

The libraries are local workspace packages. From this checkout, copy the
libraries and starter into a new directory. Choose an unused destination.

```fish
mkdir ../my-site
cp -R lib ../my-site/lib
cp -R examples/hello ../my-site/my-capsule
cd ../my-site
printf '%s\n' 'Workspace { toolchain: "0.0.20", members: ["lib/*", "my-capsule"] }' > workspace.blood
blood pkg lock
blood test my-capsule
blood build hello.main -o hello
./hello /hello/Ada
```

Edit `my-capsule/main.blood` to change the example. The directory name
can differ from the package name. If you rename the package, update the
namespace, manifest entry and build target together. To start from the
server example instead, copy [examples/capsule](examples/capsule) in place
of `examples/hello` and build `capsule.main`. Supply your own public
directory when using `--public`.

For an existing workspace, copy the two library directories into a member
glob and use the dependency declarations in the
[starter manifest](examples/hello/package.blood). Only tests use
`agena.testing`. The main library includes the native server and file APIs,
so Blood checks its filesystem, network and FFI grants even when calling
only the in-memory router. A program that provides `std.os.Libc` also needs
`ffi: Ffi {}` in its own [manifest](examples/capsule/package.blood).

## Test a handler

A test can call the same dispatcher as the running capsule. The
[starter test](examples/hello/main_tests.blood) uses the routes and handler
from [main.blood](examples/hello/main.blood).

```blood
namespace hello;

test "greet a named visitor without opening a socket" {
    let app = routes()?
    let reply = app.request("/hello/Ada") { fallback, req => greet(fallback, req) }
    let result = agena.testing.capture(reply)?
    assert result.status == 20
    assert result.meta == "text/gemini"
    assert result.text()? == "# Hello, Ada!\n"
}
```

`agena.testing.capture` runs the serializer, so invalid response metadata
fails the test. `result.body` contains the original bytes, including binary
data. `result.text()?` decodes UTF-8. A response without a body has an
empty byte vector. Use `reply.status()` for a status-only assertion.

## Register routes

The application chooses its route ID type. The inline dispatcher can capture
state and call handlers with different service requirements. This example
uses Agena from another workspace package.

```blood
namespace example;

priv enum Page { Home, Post }

test "application-defined routes" {
    let app: agena.App<Page> = agena.App.new("example.org", 1965)?
    app.route("/", .Home)?
    app.route("/posts/:slug", .Post)?

    let title = "My capsule"
    let reply = app.request("/posts/first") { page, req =>
        match page {
            .Home => agena.gemtext(title),
            .Post => agena.text(req.param("slug") ?? "missing"),
        }
    }
    assert reply.serialize()?.into_str()? == "20 text/plain; charset=utf-8\r\nfirst"
}
```

`App.request` builds a request for the configured host and port.
`App.handle` takes the complete request line as bytes including CRLF.
Both call the dispatcher only on a successful match. A fallible handler
can use `page_response(file) ?? agena.handler_failed()` in the dispatcher
to return 40 without exposing internal errors, or catch specific failures
and return an application-defined response.

- Routes match the encoded path. Query data stays separate. A named
  parameter such as `:slug` matches one nonempty segment. A terminal
  wildcard such as `/files/*path` captures everything after `/files/`,
  including an empty remainder. It does not match `/files`.
- Captures use ASCII identifiers and must be unique within a pattern.
  `req.param("slug")` returns the encoded value. Trailing and repeated
  slashes are significant.
- The first differing segment decides precedence among complete matches.
  Literals outrank parameters, which outrank wildcards. Registration order
  does not matter. Duplicate shapes such as `/posts/:id` and `/posts/:slug`
  fail with `RouteError.Conflict`.

## Build a Gemtext document

Use `Document` for dynamic [Gemtext](https://geminiprotocol.net/docs/gemtext-specification.gmi)
pages. `doc.render()` borrows the current markup as a string view.
`agena.document(doc)` creates a status 20 response with MIME type
`text/gemini`. The existing `agena.gemtext(source)` accepts a complete
trusted document.

```blood
namespace example;

priv fn index(title: str) -> agena.Response fails { agena.DocumentError } {
    let doc = agena.Document.new()
    doc.heading(title)
    doc.blank()
    doc.text("Browse the latest notes or search by title.")
    doc.link("/posts", "All posts")?
    doc.link("/posts/search", "Search titles")?
    agena.document(doc)
}
```

| Operation | Output |
|---|---|
| `heading`, `subheading`, `minor_heading` | One of three heading levels |
| `text`, `item`, `quote` | One plain line, list item or quotation |
| `blank()` | One blank line, including consecutive blanks |
| `link(target, label)?` | A link with an optional label. Pass `""` to omit it. |
| `preformatted(content, alt)?` | A fenced block. Pass `""` for no alt text. |
| `raw(markup)` | Trusted Gemtext with line endings normalized to LF |

Line-oriented methods replace embedded line breaks and controls with
spaces. `text` indents a line that would otherwise be parsed as markup.
Use separate calls for paragraphs. Only pass trusted markup to `raw`,
including balanced fences.

Pass URI references with spaces already encoded as `%20`. Invalid targets
raise `DocumentError.InvalidLink`. A preformatted block preserves indentation,
tabs and blank lines, normalizing line endings to LF. Three backticks at the
start of any content line would toggle the block closed, so the builder
raises `DocumentError.EmbeddedFence`. Both errors leave the document unchanged.

The sample index at `/posts` links to two articles and a search prompt.
Open `/posts/search` in a Gemini client to search titles, or try
`/posts/search?link` directly. The sample posts live in memory.

## Serve static files

Pass `--public ./public` to mount the sample directory at `/assets`.
Without this flag the example exposes only its dynamic routes.

```fish
./agena --request /assets/ --public ./public
./agena $certdir/cert.pem $certdir/key.pem --public ./public
```

For a single mount, register dynamic routes first, then call
`let site = app.static_files("/assets", "./public")?`. This moves the
router into a `StaticSite` with `index.gmi` as its default index. Use
`site.request` or `site.listen` with the same dispatcher as the router.
For custom options or multiple mounts, start with an empty site.

```blood
let site = agena.StaticSite.new(move app)
site.mount("/", "./public", agena.StaticOptions {})?
site.mount("/docs", "./manual", agena.StaticOptions {
    index: "welcome.gmi",
    listing: true,
})?
```

- Dynamic routes win, including a deliberate 51 from a handler. The longest
  matching mount prefix wins on a segment boundary. Missing files return 51.
- Directory requests without a trailing slash redirect with status 30 and
  retain the query. A directory's index takes precedence over a listing.
  Listings are disabled by default. Enabling them exposes the regular file
  and directory names in that mount, including dotfiles.
- Each path component is percent-decoded once. Empty components, dot
  segments, embedded separators and NUL bytes are rejected. Agena opens
  each component relative to its parent directory descriptor with symlink
  following disabled. It serves only regular files. Use a trusted mount
  path and keep private files and keys outside the tree.
- `.gmi` and `.gemini` use `text/gemini`. Other extensions use Blood's MIME
  database with `application/octet-stream` as the fallback. File bytes are
  preserved exactly.
- Network transfers use one open descriptor and read at most 16 KiB at a
  time, up to the original size. Replacing a path does not switch an active
  transfer to the new file. A premature EOF aborts the connection. The
  in-memory request API and `--request` collect the full response.

The shared TLS transport and static requests use Blood's POSIX file APIs.
In a consuming package, declare `ffi: Ffi {}` and the dependency grant above,
and provide `std.os.Libc` alongside `std.sys.Host` at the program root.

## Run the TLS server

Use Blood 0.0.20 and OpenSSL 3 or newer. On macOS, use Homebrew OpenSSL
if the system command is LibreSSL. From this directory in fish, generate
a temporary self-signed leaf certificate and start the server.

```fish
set certdir (mktemp -d)
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
    -days 1 -subj /CN=localhost \
    -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1' \
    -addext 'basicConstraints=critical,CA:FALSE' \
    -addext 'keyUsage=critical,digitalSignature' \
    -addext 'extendedKeyUsage=serverAuth' \
    -keyout $certdir/key.pem -out $certdir/cert.pem
blood build capsule.main -o agena
./agena $certdir/cert.pem $certdir/key.pem
```

In another terminal, fetch the page with Gemget. The insecure flag skips
certificate verification for this local self-signed test.

```fish
gemget --header --quiet --insecure -o - gemini://localhost/
```

Expected output

```text
Header: 20 text/gemini
# Hello, Gemini!
```

The listener stays up across requests. Press Ctrl-C to stop it, then remove
the temporary credentials in the first terminal.

```fish
rm $certdir/key.pem $certdir/cert.pem
rmdir $certdir
```

## Server runtime

`App.listen` loads a PEM certificate chain and unencrypted key. The
application host selects the TLS SNI name (omitted for IPv4/IPv6 literals,
which use the fallback identity) and Gemini authority. The listener binds
to `config.bind` (default `127.0.0.1`, supporting IPv4 and IPv6). If you
already own a `tls.TlsServer`, pass it to `App.serve` and close it after
the call returns.

This example serves `gemini://localhost:21968/hello/Ada` from another
workspace member. It expects the two PEM files in the working directory.

```blood
namespace example;
pub fn main() -> u8 {
    provide { std.sys.Host, std.os.Libc } {
        let app: agena.App<str> = agena.App.new("localhost", 21968) ?? return 1
        app.route("/hello/:name", "Welcome") ?? return 2
        let config = agena.ServerConfig { max_connections: 8 }
        app.listen("cert.pem", "key.pem", config) { greeting, req =>
            let name = req.param("name") ?? "friend"
            agena.text("$greeting, $name!")
        } ?? return 3
    }
    0
}
```

### Configure the server

The example accepts an optional [JSON limits file](examples/capsule/server.json).
Pass the two PEM paths first. For example, to load the sample limits and
override the read deadline, use the following command.

```fish
./agena $certdir/cert.pem $certdir/key.pem --config examples/capsule/server.json --read-ms 3000
```

In application code, use `agena.ServerConfig.from_json(source)?` or a
`ServerConfig` literal. The file accepts `"bind"` (an IPv4 or IPv6 literal
string) and the five numeric limits below using underscores, such as
`max_connections` and `read_ms`. Missing keys keep their defaults. Unknown
or repeated keys, invalid IP addresses, fractions, negative values, values
above 4,294,967,295 and zero outside `grace_ms` are rejected. Explicit
flags override a valid file in any argument order. Host, port, PEM paths
and the public directory are CLI settings. Duplicate flags are rejected.
Use `--help` to see both invocation modes.

The framework reports PEM and certificate errors as `agena.IdentityError`
with a `reason` string. This lets consumers handle startup errors without
importing the TLS package directly.

| Option | Default | Meaning |
|---|---:|---|
| `--config` | Built-in defaults | JSON server limits and bind file |
| `--public` | Disabled | Serve a directory under `/assets/` |
| `--host` | `localhost` | Capsule authority hostname or bracketed IPv6 literal |
| `--bind` | `127.0.0.1` | Listener IPv4 or IPv6 address (e.g. `::1`, `0.0.0.0`) |
| `--port` | 1965 | Listener and request authority port |
| `--max-connections` | 64 | Active sockets, including handshakes and TLS shutdown |
| `--handshake-ms` | 5000 | From accept until TLS opens |
| `--read-ms` | 5000 | From TLS open until a complete request line arrives |
| `--write-ms` | 5000 | From serialized reply through TLS shutdown |
| `--grace-ms` | 5000 | Maximum time to drain after a stop signal, or zero to abort |

At capacity, the listener pauses accepts and drains pending sockets up to
`max_connections`. Transient accept errors (`ECONNABORTED`, `ECONNRESET`,
`EMFILE`, `ENFILE`) drop the failing accept without terminating the server
loop so active connections can drain and release descriptors. New
connections can wait in the operating system's backlog. Deadlines apply to
whole phases, so sending a partial line does not extend the read deadline.
A client timeout or TLS failure closes that connection. Completed replies
end with `close_notify`.

SIGINT and SIGTERM close the listener and allow accepted clients to finish
within their existing deadlines and the grace period. A second signal
ends draining early. Handlers run synchronously on the readiness loop.
Blocking handler work delays all clients and signal processing. Dynamic responses are buffered in memory. Static
files are streamed, with synchronous disk reads on the same loop.

## Protocol API

The request and response functions work in memory without host capabilities.
They follow the [Gemini network specification](https://geminiprotocol.net/docs/protocol-specification.gmi).

- `parse_request(line)` takes bytes including CRLF. `parse_uri(uri)` takes a
  URI without the terminator. Both enforce the 1,024-byte URI limit.
- Use ASCII URIs with percent-encoded non-ASCII data. Hosts are lowercased,
  IPv6 literals retain brackets, and explicit ports must be 1–65535.
  Empty paths become `/`. Other paths retain their escapes and dot segments.
- `Request.query` holds the encoded query. `Request.input()` decodes it as
  UTF-8, preserves literal plus signs, and distinguishes absent and empty
  input. Invalid UTF-8 in the decoded answer raises `std.Malformed`.
- `Response.status()` returns the numeric status. `Response.serialize()`
  validates metadata and produces a complete byte buffer. Only `Success`
  carries a body. Use `gemtext(content)`, `text(content)`, or supply a MIME
  type and binary bytes directly. For client compatibility, Agena limits
  metadata to 1,024 UTF-8 bytes. Empty failure messages omit the separator.
- The example serves `/`, `/hello/:name`, `/input` and the `/posts` examples. It returns 51 for
  unknown paths, 53 for unsupported hosts, ports or schemes with an authority, and
  59 for malformed requests. No query data appears in error messages.

The local `/input` example returns a status 10 prompt. Answer in a Gemini
client or request `gemini://localhost/input?a+b%20c` directly to receive
`a+b c` as plain text. Use sample data only.

## Client identities

Gemini authenticates users with self-signed TLS client certificates under a
Trust-On-First-Use (TOFU) model (statuses 60, 61 and 62). Agena models a
presented client certificate as `agena.Identity` on `Request.identity`:

```blood
pub struct Identity {
    pub fingerprint: str          // lowercase SHA-256 hex digest of DER cert
    pub subject: Option<str>      // certificate CN or subject, if present
    pub valid: bool               // true when notBefore <= now <= notAfter
}
```

Use `req.has_identity()` and the status helpers
`agena.certificate_required(msg)` (60), `agena.unauthorised(msg)` (61), and
`agena.invalid_certificate(msg)` (62). Test certificate-gated handlers in
memory with `App.request_as`, `StaticSite.request_as`, or `App.handle_as`:

```blood
let member = agena.Identity { fingerprint: "abc123", subject: .Some("CN=Ada"), valid: true }
let reply = app.request_as("/whoami", move member) { id, req => dispatch(id, req) }
```

Blood's native `tls` package (`0.0.20`) does not support server-side TLS
`CertificateRequest` messages, so `App.listen` always sets
`req.identity = .None` (the example's `/whoami` route returns status 60).
An external TLS backend can populate `Identity` and dispatch through
`App.handle_as`.

## Deployment and hardening

### Production TLS backend investigation

| Capability | Blood native `tls` (`0.0.20`) | OpenSSL FFI backend (verified spike) |
|---|---|---|
| Security posture | Pre-alpha, unaudited (local use only) | Audited system OpenSSL (`libssl`/`libcrypto`) |
| TLS versions | TLS 1.3 only | TLS 1.2 and TLS 1.3 |
| Older / LibreSSL clients | Rejected (TLS 1.2 unsupported) | Supported (verified with LibreSSL 2.8.3) |
| Client certificates (60–62) | Unsupported (`req.identity` is always `.None`) | Supported via `SSL_VERIFY_PEER` TOFU callback + SHA-256 fingerprint |
| Build dependencies | Pure Blood (no external C headers) | Platform OpenSSL headers & libs (`-I`, `-L`, `-lssl -lcrypto`) |

We verified an OpenSSL FFI backend in Blood 0.0.20 using `extern service`
and a small C shim calling `agena.App.handle_as(line, identity, run)`.
OpenSSL handles TLS 1.2 and TLS 1.3, accepts self-signed client
certificates via a TOFU verify callback, checks `notBefore`/`notAfter`
validity, and passes the SHA-256 fingerprint and CN into `agena.Identity`.
Because Blood's manifest requires platform-specific `-I`/`-L` flags for
non-standard prefixes (such as Homebrew on macOS), OpenSSL is kept out of
`lib/agena`'s default dependencies so the core library stays portable.

For internet-facing deployments today, either terminate TLS in front of
Agena with an audited TLS backend or wrap `App.handle_as` with an OpenSSL
FFI listener matching your target platform.

### Interoperability and verified behaviour

- **TLS 1.3 & SNI:** Verified with OpenSSL 4 (`-tls1_3` with SNI and
  `-noservername` fallback) and Gemget. IPv4 (`127.0.0.1`) and IPv6
  (`::1` / `[::1]`) listeners omit IP literals from TLS SNI names per
  RFC 6066 and serve via the fallback identity.
- **TLS 1.2:** Blood's native `tls` rejects TLS 1.2 clients cleanly; use an
  OpenSSL backend when TLS 1.2 compatibility (such as LibreSSL clients) is
  required.
- **Protocol framing:** Enforces the 1,024-byte URI limit, CRLF
  termination, scheme/host/port authority checks (`53`), malformed URI
  rejection (`59`), metadata length/control-character validation, and
  graceful TLS `close_notify`.

### Resource handling and limitations

- **Connection & FD limits:** `max_connections` bounds active sockets. The
  accept loop drains pending sockets up to the cap and ignores transient
  `ECONNABORTED`, `ECONNRESET`, `EMFILE` and `ENFILE` errors rather than
  crashing. Set OS `nofile` limits above `2 * max_connections` when serving
  static files (each active file transfer holds one open file descriptor).
- **Synchronous event loop:** Handlers and 16 KiB static file reads run on
  the single readiness loop. Keep handlers fast and non-blocking.
- **Memory & credentials:** Dynamic responses are buffered in memory;
  static files stream in 16 KiB chunks over TLS. Private key PEM bytes are
  wiped after loading, and query strings are not emitted in error replies.

## Development checks

Run the workspace checks from the repository root.

```fish
blood test
blood check
blood lint
blood build hello.main -o hello
blood build capsule.main -o agena
```

To exercise just one consumer, use `blood test examples/hello` or
`blood test examples/capsule`. The examples use public package APIs, so
their builds also check the application manifests and package boundaries.
