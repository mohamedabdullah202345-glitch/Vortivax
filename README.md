# Vortivax Brand Kit

Starter foundation generated from the visual direction discussed:

- Calm dark-first technology identity
- Restrained blue and cyan accents
- Inter typography
- 4px spacing scale
- Reusable semantic tokens for dark and light themes

## Files

- `tokens/vortivax-tokens.css` — CSS custom properties and a few starter primitives.
- `tokens/tokens.json` — platform-neutral token source.
- `assets/vortivax-symbol-dark.svg` — editable SVG symbol on dark background.
- `assets/vortivax-app-icon.svg` — editable square app icon.
- `docs/BRAND-GUIDELINES.md` — usage rules and design direction.

## Quick use

Import the CSS file into your app:

```css
@import "./tokens/vortivax-tokens.css";
```

Then use variables such as `var(--vv-bg)`, `var(--vv-surface)`,
`var(--vv-primary)`, and `var(--vv-text-primary)`.

To switch to light theme, set `data-theme="light"` on the root element:

```html
<html data-theme="light"></html>
```

## Important

This is v0.1: a practical starting point, not a final production design system.
The SVG mark is a manually constructed approximation based on the supplied image.
Confirm the exact master logo geometry before shipping public-facing brand assets.
