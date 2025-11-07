# @vjsplus-j/galaxy-styles

<div align="center">

🎨 **Galaxy Theme Style Library** 🎨

[![npm version](https://img.shields.io/npm/v/@vjsplus-j/galaxy-styles.svg)](https://www.npmjs.com/package/@vjsplus-j/galaxy-styles)
[![license](https://img.shields.io/npm/l/@vjsplus-j/galaxy-styles.svg)](https://github.com/vjsplus-j/galaxy-styles/blob/main/LICENSE)

A complete design system - including design tokens, mixins, themes, and more

[中文文档](./README.zh-CN.md)

</div>

---

## ✨ Features

- 🎨 **Complete Design Tokens** - Colors, typography, spacing, radius, shadows, animations
- 🪄 **Powerful Mixin System** - Glass morphism, gradients, responsive, utility functions
- 🌌 **Galaxy Theme** - Dark theme based on galaxy aesthetics
- 📦 **On-demand Import** - Support for SCSS modular imports
- 🎭 **TypeScript Friendly** - CSS variable support
- 💪 **Zero Dependencies** - Only requires sass compiler

---

## 📦 Installation

```bash
# npm
npm install @vjsplus-j/galaxy-styles

# yarn
yarn add @vjsplus-j/galaxy-styles

# pnpm
pnpm add @vjsplus-j/galaxy-styles
```

**Install sass (if not already installed):**
```bash
npm install -D sass
```

---

## 🚀 Quick Start

### Method 1: Import Compiled CSS

```js
// main.ts
import '@vjsplus-j/galaxy-styles'
```

### Method 2: Use in SCSS

```scss
// Import complete style system
@use '@vjsplus-j/galaxy-styles/styles' as *;

// Or import on demand
@use '@vjsplus-j/galaxy-styles/tokens/colors' as *;
@use '@vjsplus-j/galaxy-styles/mixins/glass' as *;

.my-card {
  @include glass-card;
  color: $text-primary;
}
```

---

## 🎨 Design Tokens

### Color System

```scss
@use '@vjsplus-j/galaxy-styles/tokens/colors' as *;

// Brand colors
$color-primary: #42a5f5;        // Galaxy blue
$color-secondary: #4dd0e1;      // Cyan
$color-accent: #5c6bc0;         // Indigo

// Functional colors
$color-success: #66bb6a;
$color-warning: #ffa726;
$color-danger: #ef5350;
$color-info: #78909c;

// Text colors (dark theme)
$text-primary: #ffffff;
$text-secondary: rgba(255, 255, 255, 0.65);

// Gradients
$gradient-primary: linear-gradient(135deg, #42a5f5 0%, #4dd0e1 100%);
$gradient-rainbow: linear-gradient(...);
```

### Spacing System

```scss
@use '@vjsplus-j/galaxy-styles/tokens/spacing' as *;

$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 16px;
$spacing-lg: 24px;
$spacing-xl: 28px;
```

### Other Tokens

- **typography** - Font system
- **radius** - Border radius system
- **shadows** - Shadow and glow effects
- **animations** - Animation durations and keyframes

---

## 🪄 Mixins

### Glass Morphism

```scss
@use '@vjsplus-j/galaxy-styles/mixins/glass' as *;

.my-card {
  @include glass-card;      // Glass card
}

.my-button {
  @include glass-button;    // Glass button
}

.my-navbar {
  @include glass-navbar;    // Glass navbar
}
```

### Gradient Effects

```scss
@use '@vjsplus-j/galaxy-styles/mixins/gradient' as *;

.title {
  @include gradient-text-primary;    // Gradient text
}

.background {
  @include nebula-gradient;          // Nebula gradient
  @include grid-pattern;             // Grid pattern
}

.border {
  @include gradient-border(2px);    // Gradient border
}
```

### Responsive

```scss
@use '@vjsplus-j/galaxy-styles/mixins/responsive' as *;

.element {
  font-size: 14px;

  @include md-up {        // ≥768px
    font-size: 16px;
  }

  @include mobile {       // <768px
    padding: 12px;
  }

  @include desktop {      // ≥1024px
    padding: 24px;
  }
}
```

### Utility Mixins

```scss
@use '@vjsplus-j/galaxy-styles/mixins/utils' as *;

.container {
  @include flex-center;              // Flexbox center
  @include custom-scrollbar;         // Custom scrollbar
}

.text {
  @include text-ellipsis;            // Single line ellipsis
  @include text-ellipsis-multi(2);   // Multi-line ellipsis
}

.button {
  @include hover-lift;               // Hover lift effect
}
```

---

## 🌈 Theme System

### Using CSS Variables

The style library automatically injects CSS variables into `:root`:

```css
.my-component {
  color: var(--text-primary);
  background: var(--bg-elevated);
  border-color: var(--border-base);
}
```

### Available Theme Classes

```html
<div class="glass-card">Glass card</div>
<button class="glass-button">Glass button</button>
<h1 class="gradient-text">Gradient text</h1>
<button class="gradient-button">Gradient button</button>
```

---

## 📖 Complete Module List

### Design Tokens

| Module | Path | Description |
|--------|------|-------------|
| Colors | `tokens/colors` | Brand colors, functional colors, gradients |
| Typography | `tokens/typography` | Font families, sizes, weights |
| Spacing | `tokens/spacing` | 20+ spacing scales |
| Radius | `tokens/radius` | Border radius sizes |
| Shadows | `tokens/shadows` | Shadows and glow effects |
| Animations | `tokens/animations` | Durations, easings, keyframes |

### Mixins

| Module | Path | Description |
|--------|------|-------------|
| Glass | `mixins/glass` | Glass morphism effects |
| Gradient | `mixins/gradient` | Gradient effects |
| Responsive | `mixins/responsive` | Breakpoints and media queries |
| Utils | `mixins/utils` | Layout, text utilities |

### Core Styles

| Module | Path | Description |
|--------|------|-------------|
| Reset | `core/reset` | CSS reset |
| Base | `core/base` | Base element styles |

### Themes

| Module | Path | Description |
|--------|------|-------------|
| Galaxy Dark | `themes/galaxy-dark` | Default theme |

---

## 🎯 Usage Example

### Vue Component

```vue
<template>
  <div class="hero-section">
    <h1 class="title">Galaxy Theme</h1>
    <p class="description">Beautiful design system</p>
    <button class="cta-button">Get Started</button>
  </div>
</template>

<style lang="scss" scoped>
@use '@vjsplus-j/galaxy-styles/tokens/colors' as *;
@use '@vjsplus-j/galaxy-styles/tokens/spacing' as *;
@use '@vjsplus-j/galaxy-styles/mixins/glass' as *;
@use '@vjsplus-j/galaxy-styles/mixins/gradient' as *;
@use '@vjsplus-j/galaxy-styles/mixins/responsive' as *;

.hero-section {
  @include glass-card;
  padding: $spacing-2xl;
  text-align: center;

  @include mobile {
    padding: $spacing-lg;
  }
}

.title {
  @include gradient-text-rainbow;
  font-size: 48px;
  margin-bottom: $spacing-lg;

  @include mobile {
    font-size: 32px;
  }
}

.description {
  color: $text-secondary;
  font-size: 18px;
  margin-bottom: $spacing-xl;
}

.cta-button {
  @include gradient-primary;
  @include hover-lift;
  padding: $spacing-md $spacing-xl;
  border-radius: 12px;
  color: white;
  font-weight: 600;
  border: none;
  cursor: pointer;
}
</style>
```

---

## 📚 Related Projects

- [@vjsplus-j/vue-starfall](https://github.com/vjsplus-j/vue-starfall) - Galaxy theme component library

---

## 🤝 Contributing

Issues and Pull Requests are welcome!

---

## 📄 License

[MIT](LICENSE)

Copyright © 2025 李飞恒. All rights reserved.

---

<div align="center">

**Made with ❤️ by 李飞恒**

</div>
