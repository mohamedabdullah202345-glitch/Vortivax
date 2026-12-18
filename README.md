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
│   ├── images/
│   └── logo/
│       ├── master/
│       │   ├── vortivax-app-icon.png
│       │   └── vortivax-logo-dark.png
│       ├── exports/
│       └── _archive/
│           ├── old-logos/
│           │   ├── vortivax-app-icon.svg
│           │   ├── vortivax-logo-dark.svg
│           │   └── vortivax-logo-light.svg
│           └── old-tokens/
│               ├── tokens.json
│               └── vortivax-tokens.css
├── design-system/
│   ├── tokens.css
│   └── tokens.json
├── docs/
│   ├── BRAND-GUIDELINES.md
│   ├── DESIGN-SYSTEM.md
│   ├── LOGO-ARCHITECTURE.md
│   ├── LOGO-ASSET-STRUCTURE.md
│   ├── LOGO-ENGINEERING-STATUS.md
│   ├── LOGO-EXPORT-STANDARDS.md
│   ├── LOGO-QUALITY-CHECKLIST.md
│   ├── LOGO-SCALING-STANDARDS.md
│   ├── LOGO-SPECIFICATION.md
│   └── LOGO-USAGE-STANDARDS.md
├── preview/
│   └── vortivax-brand-preview.html
├── .gitignore
├── CHANGELOG.md
├── index.html
├── README.md
└── styles.css
```

## Brand Foundation

The initial visual direction is based on:

- Calm, dark-first technology identity (`#090B10`).
- Restrained blue (`#2563EB`) and cyan (`#06B6D4`) accents with pure white (`#FFFFFF`).
- Inter typography.
- 4px spacing scale.
- Semantic design tokens.
- Dark and light theme support.

## Quick Start

Import the design tokens into a CSS project:

```css
@import "./design-system/tokens.css";
```

Example:

```css
:root {
  background: var(--vv-bg);
  color: var(--vv-text-primary);
}
```

For light theme support:

```html
<html data-theme="light"></html>
```

To preview the brand assets locally, open `preview/vortivax-brand-preview.html` in your browser.

## Development Status

**Current Version:** 0.1.0  
**Status:** Foundation  
**Repository:** Private  
**Platform:** Brand-level foundation

This project is currently establishing its identity, design standards, documentation, and web presence.

## Roadmap

1. Establish the brand foundation.
2. Define the design system and tokens.
3. Establish logo and development standards.
4. Build and refine the Vortivax portfolio site.
5. Plan, build, and launch software products.

## Important Notes

- Active master logos are stored in `assets/logo/master/` using stable filenames (`vortivax-app-icon.png` and `vortivax-logo-dark.png`) so future updates do not break HTML references.
- Previous SVG drafts and legacy token files are safely isolated under `assets/logo/_archive/` for reference only and are not used in production.
- A finalized production vector (SVG) set and sized exports (`assets/logo/exports/`) can be added in a future update.

---

_Vortivax — Thoughtful Technology. Built with Purpose._
