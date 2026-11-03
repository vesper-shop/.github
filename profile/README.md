<p align="center">
  <img src="header.jpg" alt="Qiye at dusk, looking back over the city lights">
</p>

<div align="center">
  <h1>Vesper</h1>
  <p><strong>A personal operating console, from the desktop to the phone.</strong></p>
  <p>Notes, photos, writing and the day's tools, behind one sign-in at <a href="https://you-find.me">you-find.me</a>.</p>
</div>

Vesper is one person's set of tools, built to stay open all day: capture a thought, keep a photo,
finish an article, glance at the day. Each piece is small and owns its own data; together they read
as one product, on the desktop, on the phone and on the web.

### Apps

| | |
| --- | --- |
| **[my-workspace](https://github.com/vesper-shop/my-workspace)** | The desktop console: dashboard, memos, moments, knowledge, music and planning in one local-first app · Tauri, Svelte, Rust |
| **[Vesper](https://github.com/vesper-shop/Vesper)** | Memos, Moment and Atlas, native on iPhone, iPad and Mac · SwiftUI |

### Sites

| | |
| --- | --- |
| **[my-memos](https://github.com/vesper-shop/my-memos)** · [memos.you-find.me](https://memos.you-find.me) | Short notes, kept on one timeline |
| **[my-moment](https://github.com/vesper-shop/my-moment)** · [moment.you-find.me](https://moment.you-find.me) | A photo stream, and the places it was taken |
| **[my-knowledge](https://github.com/vesper-shop/my-knowledge)** · [knowledge.you-find.me](https://knowledge.you-find.me) | A quiet blog built around finished writing |
| **[my-profile](https://github.com/vesper-shop/my-profile)** · [you-find.me](https://you-find.me) | The personal site, and the one sign-in for everything else |

### How it fits

```mermaid
flowchart LR
    Desktop[my-workspace] --> Sites
    Apple[Vesper for Apple] --> Sites
    Sites[Memos · Moment · Knowledge] --> Cloudflare[(Cloudflare Workers · D1 · R2)]
    Desktop -. sign-in .-> Gateway[you-find.me gateway]
    Apple -. sign-in .-> Gateway
    Sites -. sign-in .-> Gateway
```

Every site keeps its own records and exposes them through an open API and an MCP endpoint, so the
apps, scripts and AI clients all work from the same source.

### Also here

[my-design](https://github.com/vesper-shop/my-design) for the colours, type and characters ·
[my-monorepo](https://github.com/vesper-shop/my-monorepo) to start new projects ·
[my-env](https://github.com/vesper-shop/my-env) for the dev container ·
[my-gateway](https://github.com/vesper-shop/my-gateway) for routing services

<sub>Made by <a href="https://github.com/Pleasurecruise">@Pleasurecruise</a> · <a href="https://you-find.me">you-find.me</a></sub>
