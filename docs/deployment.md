# Deployment, TLS backends, and development

## TLS backend comparison

Blood `0.0.20`'s native `tls` package is **pre-alpha and unaudited**. Do not expose `App.listen` directly to the public internet.

| Capability | Blood native `tls` (`0.0.20`) | OpenSSL FFI backend (verified spike) |
|---|---|---|
| Security posture | Pre-alpha, unaudited (local use only) | Audited system OpenSSL (`libssl` / `libcrypto`) |
| TLS versions | TLS 1.3 only | TLS 1.2 and TLS 1.3 |
| Older / LibreSSL clients | Rejected (TLS 1.2 unsupported) | Supported (verified with LibreSSL 2.8.3) |
| Client certificates (`60`–`62`) | Unsupported (`req.identity` is always `.None`) | Supported via `SSL_VERIFY_PEER` TOFU callback + SHA-256 fingerprint |
| Build dependencies | Pure Blood | Platform OpenSSL headers and libraries (`-I`, `-L`, `-lssl -lcrypto`) |

### OpenSSL FFI findings

We verified an OpenSSL FFI backend in Blood `0.0.20` using `extern service` and a small C shim dispatching into `agena.App.handle_as(line, identity, run)`. The shim negotiated TLS 1.2 and TLS 1.3 (tested against OpenSSL 4.1.1 and macOS Python's LibreSSL 2.8.3), accepted self-signed client certificates via a TOFU verify callback, validated `notBefore`/`notAfter`, and populated `agena.Identity` with the lowercase SHA-256 certificate fingerprint and CN.

Because Blood's manifest requires platform-specific `-I` / `-L` flags for non-standard prefixes (such as Homebrew on macOS), OpenSSL is not a default dependency of `pkg/agena`. For internet-facing deployments today, terminate TLS with an audited proxy in front of Agena or wrap `App.handle_as` with an OpenSSL FFI listener for your target platform.

## Interoperability and limitations

- **TLS 1.3 & SNI:** Verified with OpenSSL 4 (`-tls1_3` with SNI and `-noservername` fallback) and Gemget on both IPv4 (`127.0.0.1`) and IPv6 (`::1` / `[::1]`).
- **TLS 1.2:** Rejected cleanly by Blood's native `tls` stack; requires an OpenSSL backend or TLS terminator if TLS 1.2 clients must be supported.
- **File descriptors:** Set OS `nofile` limits above `2 * max_connections` when serving static files (each active file transfer holds one open file descriptor alongside the socket).
- **Single-threaded loop:** Handlers and static file reads run synchronously on the readiness loop. Keep handlers fast and non-blocking.
- **Credentials & logging:** Private key PEM bytes are wiped after loading. Query strings are not included in error replies.

## Workspace layout and checks

| Package | Purpose |
|---|---|
| [pkg/agena](../pkg/agena) | Protocol, router, Gemtext, static files, and native TLS runtime |
| [pkg/agena/testing](../pkg/agena/testing) | In-memory response capture for application tests |
| [examples/hello](../examples/hello) | Minimal two-route starter and test |
| [examples/blog](../examples/blog) | Full Markdown-backed blog (frontmatter, tags, search, static assets) |
| [examples/capsule](../examples/capsule) | Protocol and runtime showcase (`/input`, `/whoami`, static files) |

Run workspace checks from the repository root with Blood `0.0.20`:

```fish
blood test
blood check
blood lint
blood build hello.main -o hello
blood build blog.main -o blog
blood build capsule.main -o agena
```

To test a single example package, run `blood test examples/hello` or `blood test examples/capsule`.
