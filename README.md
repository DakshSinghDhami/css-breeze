# css-breeze 🌬️

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg?style=flat-square)
![Size](https://img.shields.io/badge/size-~5KB-green.svg?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow.svg?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)
![Dark Theme](https://img.shields.io/badge/theme-dark-1a1d27.svg?style=flat-square)

A **minimal CSS framework** (~5KB) with utility classes — think Tailwind but **tiny**. Built for developers who want a lightweight, dark-themed starting point without the bloat.

---

## ✨ Features

- **12-column grid system** with responsive breakpoints
- **Flexbox utilities** — direction, wrap, justify, align, gap
- **Typography scale** — major third modular scale, headings, font families
- **Dark color palette** — carefully curated dark theme with semantic colors
- **Spacing system** — margin & padding with a consistent scale (0–5rem)
- **Component styles** — buttons, inputs, cards, badges
- **Utility classes** — display, position, sizing, borders, shadows, opacity
- **Responsive breakpoints** — xs, sm, md, lg, xl
- **Zero dependencies** — single CSS file output

---

## 📦 Installation

### CDN

```html
<link rel="stylesheet" href="https://unpkg.com/css-breeze@1.0.0/dist/css-breeze.min.css">
```

### npm

```bash
npm install css-breeze
```

```js
import 'css-breeze/dist/css-breeze.css';
```

### Manual

Download [`css-breeze.min.css`](./dist/css-breeze.min.css) and include it in your project:

```html
<link rel="stylesheet" href="path/to/css-breeze.min.css">
```

---

## 🚀 Quick Start

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My App</title>
  <link rel="stylesheet" href="https://unpkg.com/css-breeze@1.0.0/dist/css-breeze.min.css" />
</head>
<body>
  <div class="container py-8">
    <h1 class="text-4xl font-bold mb-4">Hello, css-breeze!</h1>
    <p class="text-secondary mb-6">A minimal CSS framework with utility classes.</p>

    <!-- Grid example -->
    <div class="row mb-6">
      <div class="col-6 col-md-4 mb-4">
        <div class="card">Column 1</div>
      </div>
      <div class="col-6 col-md-4 mb-4">
        <div class="card">Column 2</div>
      </div>
      <div class="col-12 col-md-4 mb-4">
        <div class="card">Column 3</div>
      </div>
    </div>

    <!-- Buttons -->
    <div class="flex gap-4 mb-6">
      <button class="btn btn-primary">Primary</button>
      <button class="btn btn-secondary">Secondary</button>
      <button class="btn btn-ghost">Ghost</button>
      <button class="btn btn-danger">Danger</button>
    </div>

    <!-- Card -->
    <div class="card card-elevated">
      <div class="card-header">
        <h3 class="h4">Card Title</h3>
      </div>
      <p class="text-secondary">This is an elevated card with a header.</p>
      <div class="card-footer flex justify-between items-center">
        <span class="badge badge-primary">Active</span>
        <button class="btn btn-sm btn-primary">Action</button>
      </div>
    </div>
  </div>
</body>
</html>
```

---

## 🎨 Grid System

12-column flexbox grid with responsive breakpoints:

| Breakpoint | Min Width | Class Prefix |
|------------|-----------|-------------|
| Extra Small | < 576px | `.col-` |
| Small | ≥ 576px | `.col-sm-` |
| Medium | ≥ 768px | `.col-md-` |
| Large | ≥ 992px | `.col-lg-` |
| Extra Large | ≥ 1200px | `.col-xl-` |

```html
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">Responsive column</div>
  <div class="col-12 col-md-6 col-lg-8">Responsive column</div>
</div>
```

---

## 🎨 Color Palette

css-breeze ships with a dark theme out of the box:

| Token | Value | Usage |
|-------|-------|-------|
| `--bz-bg-primary` | `#0f1117` | Main background |
| `--bz-bg-secondary` | `#1a1d27` | Card/surface background |
| `--bz-bg-tertiary` | `#252836` | Hover/highlight background |
| `--bz-text-primary` | `#e8eaed` | Primary text |
| `--bz-text-secondary` | `#9aa0a6` | Secondary/muted text |
| `--bz-primary` | `#7c8aff` | Accent/primary action |
| `--bz-success` | `#4dc34d` | Success states |
| `--bz-warning` | `#fbd359` | Warning states |
| `--bz-danger` | `#ed6d6d` | Danger/error states |

Full brand color scales (50–900) available for: blue, green, red, yellow, purple, teal.

---

## 📐 Spacing Scale

Margin and padding utilities using a consistent scale:

| Class | Value |
|-------|-------|
| `m-1`, `p-1` | 0.25rem (4px) |
| `m-2`, `p-2` | 0.5rem (8px) |
| `m-4`, `p-4` | 1rem (16px) |
| `m-8`, `p-8` | 2rem (32px) |
| `m-12`, `p-12` | 3rem (48px) |
| `m-20`, `p-20` | 5rem (80px) |

Directional variants: `mt-`, `mr-`, `mb-`, `ml-`, `mx-`, `my-`, `pt-`, `pr-`, `pb-`, `pl-`, `px-`, `py-`.

---

## 🔤 Typography

| Class | Size | Weight |
|-------|------|--------|
| `.h1` / `h1` | 2.25rem / 36px | 700 |
| `.h2` / `h2` | 1.875rem / 30px | 700 |
| `.h3` / `h3` | 1.5rem / 24px | 600 |
| `.h4` / `h4` | 1.25rem / 20px | 600 |
| `.text-xs` | 0.75rem (12px) | — |
| `.text-sm` | 0.875rem (14px) | — |
| `.text-base` | 1rem (16px) | — |
| `.text-lg`–`.text-6xl` | Up to 3.75rem (60px) | — |

---

## 🧩 Components

### Buttons
```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary btn-lg">Large</button>
<button class="btn btn-primary btn-block">Full Width</button>
```

### Inputs
```html
<label class="label" for="email">Email</label>
<input class="input" type="email" id="email" placeholder="you@example.com" />
<span class="input-hint">We'll never share your email.</span>
```

### Cards
```html
<div class="card card-elevated">
  <div class="card-header">Header</div>
  <p>Card content</p>
  <div class="card-footer">Footer</div>
</div>
```

### Badges
```html
<span class="badge badge-primary">Active</span>
<span class="badge badge-success">Done</span>
<span class="badge badge-warning">Pending</span>
<span class="badge badge-danger">Error</span>
```

---

## 📱 Responsive Breakpoints

```css
/* Hide on specific breakpoints */
.hide-xs  /* hidden below 576px */
.hide-sm  /* hidden 576–767px */
.hide-md  /* hidden 768–991px */
.hide-lg  /* hidden 992–1199px */
.hide-xl  /* hidden 1200px+ */
```

---

## ⚙️ Customization

Override CSS custom properties to theme css-breeze:

```css
:root {
  --bz-bg-primary: #0a0a0f;
  --bz-primary: #a78bfa;
  --bz-font-sans: 'Inter', system-ui, sans-serif;
  --bz-container-max: 1400px;
}
```

---

## 📦 Build

```bash
# Clone & build
git clone https://github.com/DakshSinghDhami/css-breeze.git
cd css-breeze
npm run build
```

The build concatenates all source modules into `dist/css-breeze.css`.

---

## 📄 License

MIT © [Daksh Singh Dhami](https://github.com/DakshSinghDhami)
