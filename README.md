# Evo Kiln brand assets

| File | Use |
| --- | --- |
| `logo.svg` | Square mark for the site header, README embeds and app about screens. |
| `favicon.svg` | Browser tab icon. |

Both assets are self-contained: a warm dark tile with a fire-gradient K, so
they keep their edge on light and dark pages. The K stays legible at 24 px; use
`favicon.svg` at 16 px.

## Usage

```html
<img src="/logo.svg" alt="Evo Kiln" width="32" height="32">
```

The Dioxus CLI 0.7 copies this `public/` directory verbatim into the web build
(`public_dir` defaults to `public`), so the files are served from the site
root.

The favicon is not wired yet. L0 adds the document link to the docs app head:

```rust
document::Link { rel: "icon", r#type: "image/svg+xml", href: "/favicon.svg" }
```

No `Dioxus.toml` change is needed for the files themselves. Keep the names
stable: the site header and external documentation use these paths.
