# Server runtime and static files

## Event loop and connection lifecycle

`App.listen`, `App.serve`, and `StaticSite.listen` run a single non-blocking readiness loop (`std.sys.Poll`) over IPv4 or IPv6 (`config.bind`, default `127.0.0.1`):

1. **Accept:** Pauses listener registration while active connections equal `max_connections`. When readable, drains pending sockets up to `max_connections` until `WouldBlock`. Transient accept errors (`ECONNABORTED`, `ECONNRESET`, `EMFILE`, `ENFILE`) are ignored so existing connections can drain and release descriptors.
2. **TLS handshake:** Uses Blood's `tls.io.Handshake` with `handshake_ms` deadline. Per RFC 6066, IPv4 and bracketed IPv6 hosts omit SNI DNS names and serve through the fallback identity.
3. **Request read:** Reads up to `URI_LIMIT + 2` (1,026) bytes or the first LF within `read_ms`. Partial reads do not extend the deadline.
4. **Dispatch and write:** Executes the handler synchronously on the loop. Dynamic replies are buffered in memory; static files stream in 16 KiB chunks. Writes and `close_notify` must finish within `write_ms`.
5. **Shutdown:** `SIGINT` and `SIGTERM` close the listener immediately and drain active connections up to `grace_ms` (or abort immediately when `grace_ms` is `0`). A second signal ends draining early.

If you already own a `tls.TlsServer`, pass it to `App.serve` and close it after `serve` returns. `App.listen` loads PEM files, wipes the private key buffer after loading, and reports PEM/key failures as `agena.IdentityError`.

## Configuration

`ServerConfig` fields and JSON keys (loaded via `ServerConfig.from_json`):

| Field / JSON key | CLI flag (`capsule`) | Default | Notes |
|---|---|---:|---|
| `bind` | `--bind` | `127.0.0.1` | IPv4 or IPv6 address literal (e.g. `::1`, `0.0.0.0`) |
| `max_connections` | `--max-connections` | `64` | Active sockets across handshake, read, write, and close |
| `handshake_ms` | `--handshake-ms` | `5000` | Accept to TLS open |
| `read_ms` | `--read-ms` | `5000` | TLS open to complete request line |
| `write_ms` | `--write-ms` | `5000` | Serialized reply through TLS `close_notify` |
| `grace_ms` | `--grace-ms` | `5000` | Drain window after signal (`0` aborts immediately) |

JSON parsing rejects unknown keys, duplicate keys, invalid IP literals, negative/fractional values, values above `u32::MAX`, and zero for any limit other than `grace_ms`. In `examples/capsule`, explicit CLI flags override JSON values regardless of order; `--host` (default `localhost`), `--port` (default `1965`), and `--public` are CLI-only.

## Static file serving

`StaticSite` wraps an `App` with one or more directory mounts (`app.static_files(prefix, root)` or `StaticSite.new(move app)` + `site.mount(prefix, root, options)`):

- **Precedence:** Dynamic routes always win, including a deliberate `51` returned by a handler. Among mounts, the longest matching segment-boundary prefix wins.
- **Directories:** Requests without a trailing slash redirect (`30`) preserving the query string. Index files (default `index.gmi`) take precedence over directory listings (`listing: false` by default). Enabling listings exposes regular file and directory names in that mount, including dotfiles.
- **Path containment:** Each component is percent-decoded once; empty segments, `.`, `..`, embedded separators, and NUL bytes return `51`. Every component is opened relative to its parent directory descriptor with symlink following disabled (`O_NOFOLLOW` / `AT_SYMLINK_NOFOLLOW`). Only regular files are served (FIFOs, devices, and symlinks are rejected).
- **MIME types:** `.gmi` and `.gemini` map to `text/gemini`; other extensions use Blood's MIME database with `application/octet-stream` as fallback.
- **Streaming:** Network responses hold one open descriptor and read at most 16 KiB per chunk up to the original `fstat` size. Replacing a file on disk does not affect an in-flight transfer; premature EOF aborts the connection. In-memory `StaticSite.request` collects the full body.

## Manifest and capability requirements

`pkg/agena` bundles the native server and descriptor-relative file APIs, so Blood checks its `.Fs`, `.Net`, and `allow_ffi: true` dependency grants even when calling only the in-memory router. Binaries that provide `std.os.Libc` (for `listen` or `StaticSite.request`) also require `ffi: Ffi {}` in their own `package.blood`.
