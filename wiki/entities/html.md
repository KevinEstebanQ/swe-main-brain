---
title: HTML
type: entity
tags: [html, html5, web, frontend, markup, semantic]
sources: [html-css-notes]
created: 2026-05-13
updated: 2026-05-13
---

# HTML

HyperText Markup Language — the structure layer of the web. HTML5 adds semantic structural tags and native embedding for media. Pairs with [[concepts/css-flexbox]] for layout and [[entities/bootstrap]] for rapid UI. Used in [[entities/django]] templates via `{% block %}` and `{{ variable }}` syntax.

---

## Document Structure

Every HTML document follows this skeleton:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
    <link rel="stylesheet" href="styles.css">
    <meta name="author" content="Name">
  </head>
  <body>
    <!-- visible content here -->
  </body>
</html>
```

- `<!DOCTYPE html>` — required declaration; tells browser to use HTML5 mode.
- `<head>` — metadata only; nothing visible here.
- `<body>` — all rendered content.

---

## Common Elements

### Text & Headings

| Tag | Purpose |
|-----|---------|
| `<h1>`–`<h6>` | Headings — h1 largest, h6 smallest |
| `<p>` | Paragraph block |
| `<br>` | Inline line break (void tag, no closing) |

### Links

```html
<a href="https://ibm.com">IBM</a>                  <!-- same tab -->
<a href="https://ibm.com" target="_blank">IBM</a>  <!-- new tab -->
<a href="#section-id">Jump to section</a>          <!-- same-page anchor -->
```

### Lists

```html
<!-- Unordered -->
<ul>
  <li>Item</li>
</ul>

<!-- Ordered -->
<ol>
  <li>Step one</li>
</ol>
```

### Tables

```html
<table>
  <tr>
    <th>Header 1</th><th>Header 2</th>
  </tr>
  <tr>
    <td>Data A</td><td>Data B</td>
  </tr>
</table>
```

### Images

```html
<img src="path/to/image.png" alt="Descriptive text" width="300" height="200">
```

- `alt` is required — used by screen readers and shown if image fails to load.
- `src` accepts a URL or a relative file path.

### Div

```html
<div class="card">
  <h2>Title</h2>
  <p>Content</p>
</div>
```

`<div>` has no semantic meaning — use for styling groups with CSS. Browser inserts line break before and after.

---

## HTML5 Semantic / Structural Elements

Semantic tags communicate the *role* of content to browsers and screen readers — prefer them over `<div>` when content has a specific meaning.

| Tag | Role |
|-----|------|
| `<section>` | Themed content block; usually has a heading |
| `<article>` | Self-contained, re-publishable content (blog post, card) |
| `<header>` | Introductory content / nav bar for a page or section |
| `<footer>` | Bottom-of-page info: copyright, contact links |
| `<nav>` | Group of navigational links |
| `<aside>` | Supplementary content (sidebar, related info) |
| `<figure>` | Self-contained media with optional caption |
| `<figcaption>` | Caption for a `<figure>` element |

```html
<body>
  <article>
    <header><h1>Article Title</h1></header>
    <section id="intro">
      <p>Introduction text...</p>
    </section>
    <aside>
      <h4>Related</h4>
      <p>Further reading...</p>
    </aside>
    <footer><p>Published today.</p></footer>
  </article>
</body>
```

**`<section>` vs `<article>`** — `<article>` content makes sense on its own (can be extracted and re-published); `<section>` groups related content that needs the surrounding page for context.

---

## HTML5 Embedding Elements

```html
<!-- Audio with fallback sources -->
<audio controls>
  <source src="track.mp3" type="audio/mpeg">
  <source src="track.ogg" type="audio/ogg">
  Your browser does not support audio.
</audio>

<!-- Canvas (JS draws into it) -->
<canvas id="myCanvas">Your browser does not support canvas.</canvas>
<script>
  const ctx = document.getElementById("myCanvas").getContext("2d");
  ctx.fillRect(0, 0, 100, 100);
</script>

<!-- Embed external resource -->
<embed type="text/html" src="other_page.html">

<!-- Subtitles for video -->
<video>
  <source src="video.mp4" type="video/mp4">
  <track src="en.vtt" kind="subtitles" srclang="en" label="English">
</video>
```

---

## Quick Reference Cheatsheet

| Tag / Syntax | Description |
|--------------|-------------|
| `<!-- comment -->` | HTML comment (not rendered) |
| `<!DOCTYPE html>` | Document type declaration |
| `<a href="url">text</a>` | Hyperlink |
| `<div>` | Generic container (non-semantic) |
| `<h1>` | Level-1 heading |
| `<img src="" alt="">` | Image |
| `<link rel="stylesheet" href="">` | External CSS link |
| `<meta name="" content="">` | Page metadata |
| `<ol>` / `<ul>` | Ordered / unordered list |
| `<script>` | Inline or linked JavaScript |
| `<table>` / `<tr>` / `<th>` / `<td>` | Table structure |
| `<title>` | Browser tab title (in `<head>`) |

---

> [!gap] Not covered: HTML forms and input validation, `<canvas>` API depth, accessibility (ARIA attributes), web components, meta tags for SEO.
