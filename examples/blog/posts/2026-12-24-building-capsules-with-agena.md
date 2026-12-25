---
title: Building capsules with Agena
date: 2026-12-24
summary: Routing, search prompts, static assets, and in-memory testing in Blood.
tags: blood, agena
---

Agena keeps the protocol, router, and Gemtext builder independent of sockets so you can test every route in milliseconds.

## Key pieces in this example

1. Markdown files in `posts/` are parsed once at startup and sorted newest-first.
2. Dynamic routes handle `/`, `/posts/:slug`, `/tags/:tag`, and `/search`.
3. Static files under `public/` are mounted at `/assets/` with path-traversal protection.

```fish
blood build blog.main -o blog
./blog --request /
./blog --request /posts/building-capsules-with-agena
```

Visit the [colophon](/assets/colophon.txt) served from the static mount, or try [searching posts](/search).
