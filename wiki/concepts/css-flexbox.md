---
title: CSS Flexbox
type: concept
tags: [css, flexbox, layout, frontend, web]
sources: [html-css-notes]
created: 2026-05-13
updated: 2026-05-13
---

# CSS Flexbox

Flexible Box Layout — CSS layout model designed to align and distribute space among items in a container when sizes are unknown or dynamic. Solves common alignment problems (centering, even distribution, equal-height columns) that were historically painful with floats or inline-block. See [[entities/html]] for document structure and [[entities/bootstrap]] for a utility-class layer built on top of Flexbox.

Activate with `display: flex` on a **container**; child elements become **flex items**.

---

## Container Properties

### `display: flex`

```css
.container {
  display: flex;       /* block-level flex container */
  /* display: inline-flex; — inline-level flex container */
}
```

### `flex-direction`

Defines the **main axis** — which direction items flow.

| Value | Effect |
|-------|--------|
| `row` *(default)* | Left to right |
| `row-reverse` | Right to left |
| `column` | Top to bottom |
| `column-reverse` | Bottom to top |

### `flex-wrap`

Controls whether items wrap onto multiple lines when they overflow.

| Value | Effect |
|-------|--------|
| `nowrap` *(default)* | Single line; items may shrink |
| `wrap` | Items wrap to next line |
| `wrap-reverse` | Items wrap in reverse order |

### `flex-flow`

Shorthand for `flex-direction` + `flex-wrap`.

```css
flex-flow: row wrap;    /* most common responsive combo */
```

### `justify-content`

Aligns items along the **main axis** (horizontal by default).

| Value | Effect |
|-------|--------|
| `flex-start` *(default)* | Items packed at start |
| `flex-end` | Items packed at end |
| `center` | Items centered |
| `space-between` | Even gaps, no outer gap |
| `space-around` | Even gaps + half-gap at edges |
| `space-evenly` | Equal gaps everywhere |

### `align-items`

Aligns items along the **cross axis** (vertical by default).

| Value | Effect |
|-------|--------|
| `stretch` *(default)* | Items fill container height |
| `flex-start` | Items at cross-axis start |
| `flex-end` | Items at cross-axis end |
| `center` | Items centered vertically |
| `baseline` | Items aligned by text baseline |

---

## Item Properties

### `align-self`

Overrides `align-items` for a **single flex item**.

```css
.special-item {
  align-self: center;   /* center just this item, others follow align-items */
}
```

Values: `auto` (inherit from container) | `flex-start` | `flex-end` | `center` | `baseline` | `stretch`

### `justify-self`

Aligns a **single item** along the main axis (overrides `justify-content` for that item).

```css
.special-item {
  justify-self: flex-end;
}
```

---

## Common Patterns

```css
/* Center a single item both axes */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Responsive card row that wraps */
.card-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

/* Sidebar layout: nav left, content right */
.layout {
  display: flex;
  flex-direction: row;
}
.sidebar { flex: 0 0 250px; }
.main    { flex: 1; }
```

---

> [!gap] Not covered: `flex-grow`, `flex-shrink`, `flex-basis` shorthand; `order` property; CSS Grid (complementary two-dimensional layout system).
