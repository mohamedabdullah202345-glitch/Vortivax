# Vortivax

**Software & Technology**

Vortivax is a software and technology brand focused on building thoughtful, useful, and well-designed digital products.

Our goal is to create technology that feels simple to use, reliable in practice, and carefully crafted in every detail.

---

## Vision

To build a recognizable technology brand and a growing ecosystem of software products that combine functionality, clarity, and thoughtful design.

## Brand Principles

- **Clarity:** Make complex things easier to understand and use.
- **Quality:** Prioritize reliability, consistency, and attention to detail.
- **Purpose:** Build products that solve real problems.
- **Simplicity:** Avoid unnecessary complexity.
- **Consistency:** Maintain a unified identity across products and platforms.

## Project Scope

Vortivax is a brand-level project, not a single application.

Its foundation includes:

- Brand identity and visual language.
- Design system and reusable design tokens.
- Shared development and logo standards.
- Documentation and project architecture.
- Brand preview and portfolio landing page.

## Repository Structure

```text
Vortivax/
├── assets/
│   └── logo/
│       ├── final-original-colors/
│       │   ├── vortivax-icon-transparent.svg
│       │   ├── vortivax-icon-dark.svg
│       │   └── vortivax-logo-technology.svg
│       └── master/
│           ├── vortivax-app-icon.png
│           └── vortivax-logo-dark.png
├── design-system/
│   ├── components.css
│   ├── tokens.css
│   └── tokens.json
├── docs/
│   ├── BRAND-GUIDELINES.md
│   ├── COMPONENTS.md
│   └── DESIGN-SYSTEM.md
├── preview/
│   └── vortivax-brand-preview.html
├── .gitignore
├── CHANGELOG.md
├── index.html
├── README.md
└── styles.css
```

## Brand Foundation

The current visual foundation uses:

- Dark-first interface background: `#090B10`.
- One primary brand blue: `#3B82F6`.
- Deep blue hover state: `#2563EB`.
- Inter typography.
- 4px spacing scale.
- Semantic design tokens.
- Reusable CSS primitives for buttons, form fields, textareas, selects, and cards.
- Dark theme is the current validated experience; light-theme tokens are defined but the site is not yet fully validated in light mode.

## Quick Start

Import the design tokens into a CSS project:

```css
@import "./design-system/tokens.css";
@import "./design-system/components.css";

:root {
  background: var(--vv-bg);
  color: var(--vv-text);
}
```

For light theme support:

```html
<html data-theme="light"></html>
```

To preview the brand assets and initial UI primitives locally, open `preview/vortivax-brand-preview.html` in your browser.

For component class names, HTML examples, and accessibility guidance, see [`docs/COMPONENTS.md`](./docs/COMPONENTS.md).

## Development Status

**Current Version:** 0.2.2  
**Status:** Foundation  
**Platform:** Brand-level foundation

This project is establishing its identity, design standards, documentation, and web presence.

## Roadmap

1. Establish the brand foundation.
2. Define the design system and tokens.
3. Establish logo and development standards.
4. Build and refine the Vortivax portfolio site.
5. Plan, build, and launch software products.

## Important Notes

- Original-color SVG assets are in `assets/logo/final-original-colors/`. The transparent icon is for dark backgrounds; the dark icon includes a background; the technology logo is a 16:9 cover.
- Reference PNGs remain in `assets/logo/master/`.
- Previous SVG drafts and legacy token files are archived and are not used in production.
- The logo retains its original blue, cyan, and white/silver palette. Interface action colors remain separate.

---

_Vortivax — Thoughtful Technology. Built with Purpose._

## User Guide

For a complete Arabic guide to the repository structure, every file's purpose, editing the website and brand preview, changing tokens and components, managing logo assets, and using Git safely, see [`docs/USER-GUIDE.md`](./docs/USER-GUIDE.md).
