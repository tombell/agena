# ![Agena](docs/assets/banner.svg)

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

To try the Markdown blog example (posts loaded from `.md` files, tags, search, and static assets):

```fish
blood build blog.main -o blog
./blog --request /
./blog --request /posts/writing-gemtext-from-markdown
./blog --request '/search?Geminispace'
./blog --request /assets/colophon.txt
```

To try the feature-showcase example (`capsule`, including `/whoami` and `/input`):

```fish
blood build capsule.main -o agena
./agena --help
./agena --request /posts
./agena --request /assets/ --public ./examples/capsule/public
```

## Using Agena in a project

Add `agena` (and optionally `agena.testing` for tests) from Git in your Blood project:

```fish
blood pkg add github:tombell/agena@v0.1.0 --path pkg/agena
blood pkg add github:tombell/agena@v0.1.0 --path pkg/agena/testing --test
blood pkg lock
```

Or declare them directly in `package.blood` (add `ffi: Ffi {}` if your app calls `listen` or serves static files):

```blood
Package {
    name: "my-capsule"
    entry: "my_capsule.main"
    ffi: Ffi {}
    deps: [
        Dep { name: "agena", source: .Git { url: "https://github.com/tombell/agena", tag: "v0.1.0", path: "pkg/agena" }, caps: [.Fs, .Net], allow_ffi: true }
    ]
    test_deps: [
        Dep { name: "agena.testing", source: .Git { url: "https://github.com/tombell/agena", tag: "v0.1.0", path: "pkg/agena/testing" }, caps: [.Fs, .Net], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["agena", "tls"], caps: [.Fs] }
        Grant { via: ["agena", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

For local development inside a workspace, copy `pkg/` into your workspace (`members: ["pkg/**", "app"]`) and omit `source` and `grants` as in [examples/hello/package.blood](examples/hello/package.blood).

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
                .Post => {
                    let .Some(slug) = req.param("slug") else { return agena.not_found("Post not found") }
                    agena.text("Post: $slug\n")
                },
                .Search => {
                    let answer = req.input() ?? return agena.bad_request("Invalid UTF-8 input")
                    let .Some(q) = answer else { return agena.input("Search") }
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

Pass `--config examples/capsule/server.json`, `--bind ::1 --host '[::1]'`, `--port`, or `--public ./examples/capsule/public` to customize the server.

## Documentation

- [Protocol, routing, and Gemtext](docs/protocol.md) — URI rules, status codes, routing precedence, and Gemtext escaping
- [Server runtime and static files](docs/runtime.md) — event loop, timeouts, `ServerConfig`, path containment, and streaming
- [Deployment, TLS backends, and development](docs/deployment.md) — OpenSSL FFI findings, interoperability, limits, and workspace checks
- [examples/hello](examples/hello), [examples/blog](examples/blog), and [examples/capsule](examples/capsule) — runnable examples
