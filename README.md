# Agena

A Gemini capsule framework for Blood `0.0.20`.

Agena provides Gemini request/response handling, path routing, a safe Gemtext builder, static file serving, client certificate identity support, in-memory testing, and a concurrent TLS 1.3 server.

> Blood's native `tls` package is pre-alpha and unaudited. Use `App.listen` locally only; see [docs/deployment.md](docs/deployment.md) for production TLS options.

## Quickstart

From this repository (requires Blood `0.0.20`):

```fish
blood build hello.main -o hello
./hello /hello/Ada
```

```text
20 text/gemini
# Hello, Ada!
```

To try the full example (blog, search input, `/whoami`, static files):

```fish
blood build capsule.main -o agena
./agena --help
./agena --request /posts
./agena --request /assets/ --public ./public
```

## Using Agena in a project

Agena is currently a local Blood workspace library. Copy `lib/` and the starter into a new directory:

```fish
mkdir ../my-capsule
cp -R lib ../my-capsule/lib
cp -R examples/hello ../my-capsule/app
cd ../my-capsule
printf '%s\n' 'Workspace { toolchain: "0.0.20", members: ["lib/*", "app"] }' > workspace.blood
blood pkg lock
blood test app
```

See [examples/hello/package.blood](examples/hello/package.blood) and [examples/capsule/package.blood](examples/capsule/package.blood) for the required dependency grants.

## Routing and handlers

Define your own route enum, register patterns (literals, `:param`, and terminal `*wildcard`), and dispatch in a closure that can capture application state:

```blood
namespace example;

priv enum Page { Home, Post, Search }

pub fn main() -> u8 {
    provide { std.sys.Host, std.os.Libc } {
        let app: agena.App<Page> = agena.App.new("localhost", 1965) ?? return 1
        app.route("/", .Home) ?? return 2
        app.route("/posts/:slug", .Post) ?? return 2
        app.route("/search", .Search) ?? return 2

        let config = agena.ServerConfig { max_connections: 64 }
        app.listen("cert.pem", "key.pem", config) { page, req =>
            match page {
                .Home => agena.gemtext("# Hello, Gemini!\n"),
                .Post => agena.text(req.param("slug") ?? "missing"),
                .Search => {
                    let answer = req.input() ?? return agena.handler_failed()
                    let .Some(q) = answer else { return .Input { prompt: "Search" } }
                    agena.text("Results for: $q\n")
                },
            }
        } ?? return 3
    }
    0
}
```

## Building Gemtext

Use `agena.Document` to render dynamic Gemtext safely (embedded newlines, control characters, and markup prefixes in plain text are sanitized automatically):

```blood
priv fn index(title: str) -> agena.Response fails { agena.DocumentError } {
    let doc = agena.Document.new()
    doc.heading(title)
    doc.blank()
    doc.text("Welcome to my capsule.")
    doc.link("/posts", "Recent posts")?
    agena.document(doc)
}
```

## Static files

Register dynamic routes first, then wrap the router with one or more directory mounts. Dynamic routes always take precedence over static files.

```blood
let site = app.static_files("/assets", "./public")?
site.listen("cert.pem", "key.pem", agena.ServerConfig {}) { page, req =>
    dispatch(page, req)
}?
```

For multiple mounts or custom options (`index`, `listing`):

```blood
let site = agena.StaticSite.new(move app)
site.mount("/", "./public", agena.StaticOptions {})?
site.mount("/docs", "./manual", agena.StaticOptions {
    index: "welcome.gmi",
    listing: true,
})?
```

## Client certificates

Gemini uses self-signed client certificates (statuses `60`–`62`). Inspect `req.identity` in handlers and test certificate-gated routes with `request_as`:

```blood
priv fn account(req: agena.Request) -> agena.Response {
    let .Some(id) = req.identity else {
        return agena.certificate_required("Client certificate required")
    }
    if !id.valid { return agena.invalid_certificate("Certificate expired") }
    agena.text("Hello ${id.subject ?? id.fingerprint}\n")
}
```

> Blood's native `tls` package does not support server-side `CertificateRequest`, so `App.listen` leaves `req.identity` as `.None`. External TLS backends can pass identities through `App.handle_as`.

## Testing without sockets

Use `App.request` (or `App.request_as` / `StaticSite.request`) with `agena.testing.capture` to test handlers through the full router and serializer:

```blood
test "greet visitor" {
    let app = routes()?
    let reply = app.request("/hello/Ada") { page, req => dispatch(page, req) }
    let res = agena.testing.capture(reply)?
    assert res.status == 20
    assert res.meta == "text/gemini"
    assert res.text()? == "# Hello, Ada!\n"
}
```

## Running the local TLS server

Generate a temporary self-signed certificate (OpenSSL 3+) and start the example server:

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

Fetch from another terminal:

```fish
gemget --header --quiet --insecure -o - gemini://localhost/
```

Pass `--config examples/capsule/server.json`, `--bind ::1 --host '[::1]'`, `--port`, or `--public ./public` to customize the server.

## Documentation

- [Protocol, routing, and Gemtext](docs/protocol.md) — URI rules, status codes, routing precedence, and Gemtext escaping
- [Server runtime and static files](docs/runtime.md) — event loop, timeouts, `ServerConfig`, path containment, and streaming
- [Deployment, TLS backends, and development](docs/deployment.md) — OpenSSL FFI findings, interoperability, limits, and workspace checks
- [examples/hello](examples/hello) and [examples/capsule](examples/capsule) — runnable examples
