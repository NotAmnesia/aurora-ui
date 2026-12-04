# Aurora UI

A carefully crafted pure CSS component library focused on **neon** and **glassmorphism** aesthetics.

Dark-mode first. Zero JavaScript required for core components. Extremely lightweight.

## Features

- Glass panels with realistic blur
- Neon glow buttons & text
- Soft gradients and borders
- Fully responsive
- Easy to customize via CSS variables
- No build step

## Quick Start

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/NotAmnesia/aurora-ui@main/aurora.css">
```

Or download `aurora.css` and use it locally.

## Components

### Glass Card
```html
<div class="aurora-card">
  <h3>Glass Card</h3>
  <p>Soft blur with subtle border and neon accent.</p>
</div>
```

### Neon Button
```html
<button class="aurora-btn">Get Started</button>
<button class="aurora-btn aurora-btn-outline">Secondary</button>
```

### Neon Text
```html
<h1 class="aurora-text">Aurora</h1>
```

### Badge
```html
<span class="aurora-badge">New</span>
```

## Customization

Override these CSS variables:

```css
:root {
  --aurora-accent: #ff4d9e;
  --aurora-accent-2: #c084fc;
  --aurora-bg: #0a0a0f;
  --aurora-glass: rgba(255, 255, 255, 0.05);
  --aurora-blur: 16px;
}
```

## License

MIT

---

Built by [x3](https://github.com/NotAmnesia)