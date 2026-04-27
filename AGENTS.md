# RCTI Test — Agent Guide

## Project Overview

A single-file vanilla HTML/CSS/JS personality quiz app (Robocon-style "robot team personality test"). No framework, no build tools, no package manager, no test infrastructure. The entire application lives in `RCTI.html` with an accompanying `img.jpg` asset.

## Commands

There are **no build, lint, or test commands** — this is a static web page opened directly in a browser. No `package.json`, no config files of any kind.

- **To run**: open `RCTI.html` in a browser (double-click or `npx serve .`)
- **To lint/format**: none configured. If you add tooling, prefer standard patterns (ESLint + Prettier for JS).
- **To test**: no test framework exists. If tests are needed, prefer a lightweight in-browser approach or Vitest.

## Code Style Guidelines

### HTML

- `lang="zh-CN"`, mobile viewport meta with `user-scalable=no`
- Self-contained: `<style>` in `<head>`, `<script>` at end of `<body>`
- All interactive elements use `id` attributes for `getElementById` lookups
- Class names are kebab-case (`.progress-bar`, `.option-item`, `.result-code`)

### CSS

- Flattened, compact style: `property:value;` with no spaces after colons in multi-property rules
- Single-line rule blocks for simple selectors, multi-line for complex ones
- Google Fonts via `@import` (Orbitron, JetBrains Mono)
- CSS custom properties are **not** used (avoid adding them unless necessary for consistency)
- `backdrop-filter` always paired with `-webkit-backdrop-filter`
- Animations via `@keyframes` with descriptive names (`gridMove`, `float`, `shimmer`, `fadeIn`)
- Responsive at `520px` breakpoint
- Color palette: dark blue/cyan theme (`#060b18`, `#00d4ff`, `#0a1222`, `#c8d8f0`)

### JavaScript

- **IIFE pattern**: `(function(){ ... })();` — no modules, no imports
- **`var` exclusively** — no `let`/`const`
- **Function declarations**: `function name(){}` — no arrow functions
- **String concatenation** with `+` — no template literals (but agents may use them when adding new code)
- **DOM**: `document.getElementById()`, `innerHTML`, `element.onclick = function(){}`
- **Variable naming**: camelCase (`currentIndex`, `renderStart`, `computeResult`)
- **Data**: plain arrays of objects and object literals
- **No error handling**: no try/catch (add if introducing async or risky operations)
- **No TypeScript**: plain JS only
- **Strings**: Simplified Chinese throughout the UI

### Structure

- Questions: array of `{text, options: [{letter, desc}]}`
- Dimension mapping: array of dimension strings indexed to questions
- Profiles: object keyed by 4-letter code (e.g. `CGRX`) with `{name, desc}`
- State: module-level vars (`currentIndex`, `answers[]`)
- Functions: `renderStart()` → `renderQuestion()` → `computeResult()` → `showResult()`

### Adding Features

- Keep everything in `RCTI.html` unless the file becomes unwieldy (unlikely for this scope)
- New dimensions or profile codes must maintain the 4-letter pattern and scoring logic in `computeResult()`
- UI additions should follow the existing cyber/sci-fi visual theme (dark background, gradients, glow effects)
- New options/badges use single uppercase letters (`C`, `A`, `G`, `R`, `P`, `X`, `F`)
- Avoid external dependencies — only `qrcodejs` (loaded from CDN) is allowed for QR code generation
- QR code feature: floating circular "QR" button (bottom-right), opens a modal with a QR code of `window.location.href`
