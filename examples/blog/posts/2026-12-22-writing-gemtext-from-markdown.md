---
title: Writing Gemtext from Markdown
date: 2026-12-22
summary: Converting CommonMark posts on disk into safe Gemtext documents.
tags: gemini, markdown, blood
---

Writing posts in Markdown lets you keep familiar tooling while serving native `text/gemini` over the wire.

## How the converter works

This example uses Blood's first-party `md` parser to stream block and inline events into an `agena.Document`:

```blood
let doc = agena.Document.new()
doc.heading(post.title)
render_markdown(post.body, mut doc)
agena.document(doc)
```

### Inline links

Because Gemtext puts links on their own `=>` lines rather than inline inside paragraphs, each paragraph emits its link targets immediately underneath:

* Headings map to `#`, `##`, and `###`.
* Blockquotes map to `>` lines.
* Fenced code blocks map directly to Gemtext preformatted blocks.

Check out [the Gemtext spec](https://geminiprotocol.net/docs/gemtext-specification.gmi) or browse [all posts](/posts).
