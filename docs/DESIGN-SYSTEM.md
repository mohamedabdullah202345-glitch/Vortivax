# Vortivax Design System

**Version:** 0.2.0  
**Status:** Foundation  
**Source of truth:** `design-system/tokens.json` and `design-system/tokens.css`

## 1. Purpose

The Vortivax Design System defines shared visual foundations and interaction standards for products built under the Vortivax brand.

Its purpose is to create consistency, accessibility, maintainability, and a recognizable product experience.

## 2. Design Principles

- **Clarity:** Interfaces should be easy to understand.
- **Consistency:** Shared patterns should behave consistently.
- **Simplicity:** Avoid unnecessary visual complexity.
- **Accessibility:** Design for readable and usable interfaces.
- **Responsiveness:** Support different screen sizes.
- **Feedback:** Make system states clear to users.

## 3. Foundations

The canonical foundation files are:

- `design-system/tokens.json` — structured design values.
- `design-system/tokens.css` — CSS custom properties used by interfaces.
- `design-system/components.css` — reusable CSS primitives for core interface components.
- `docs/BRAND-GUIDELINES.md` — brand direction and usage rules.

Do not create competing global values in individual products. If a shared value changes, update the source tokens first.

## 4. Color

- Use semantic color tokens instead of hardcoded interface colors.
- Vortivax Blue (`#3B82F6`) is the single primary brand color.
- Deep Blue (`#2563EB`) is reserved for hover and pressed emphasis.
- Original-color SVG logos use cyan `#00A8C6`–`#00BBD4` and blue `#2055D5` / `#2862E5` / `#285AD1`. These are logo colors; interface action tokens remain unchanged.
- Use semantic tokens for dark and light theme values. The current marketing site and preview remain dark-first; light mode is not considered fully supported until all surfaces and states are validated.
- Use status colors consistently for success, warning, danger, and information.
- Maintain sufficient contrast between text and backgrounds.

Logo assets live in `assets/logo/final-original-colors/`; use the original SVGs rather than raster references for the brand preview.

## 5. Typography

- Use the shared Inter font stack.
- Use the defined font-weight tokens.
- Maintain consistent line heights.
- Keep a clear heading and body-text hierarchy.

## 6. Spacing and Layout

- Use the 4px spacing scale.
- Prefer spacing tokens for margins, padding, and gaps.
- Keep layouts structured and uncluttered.
- Align related elements consistently.

## 7. Shape and Elevation

Use the shared radius tokens:

- Small: 8px.
- Medium: 12px.
- Large: 16px.
- Extra large: 20px.

Use borders and restrained shadows to establish hierarchy. Avoid excessive effects.

## 8. Components

Initial reusable CSS primitives are available in `design-system/components.css`:

- Button: primary, secondary, and ghost variants; small, default, and large sizes; disabled and focus-visible states.
- Input: native input types, with placeholder, disabled, and focus-visible states.
- Textarea: resizable multiline field with shared field styling.
- Select: native select element with shared field styling.
- Card: reusable content surface with title and description styles.
- Field and Label: shared form-field layout and label styles.

These are framework-independent CSS classes, not React, Vue, or web components. Usage examples and current limitations are documented in `docs/COMPONENTS.md`.

Planned component inventory for future shared UI work:

- Checkbox
- Radio
- Switch
- Dialog
- Dropdown
- Tooltip
- Tabs
- Badge
- Toast
- Navigation
- Loading Indicator
- Empty State
- Error State

Add components when a real product needs them and their behavior can be specified and tested. Each component should define its purpose, variants, sizes, interaction states, and accessibility behavior.

## 9. Interaction States

Interactive components should account for:

- Default
- Hover
- Focus-visible
- Active
- Disabled
- Loading
- Error, when applicable

Do not rely on color alone to communicate state.

## 10. Accessibility

- Use semantic interface elements.
- Support keyboard navigation.
- Provide visible focus indicators.
- Use readable text contrast.
- Associate form fields with labels.
- Provide accessible names for controls.
- Respect reduced-motion preferences.

## 11. Motion

Use the shared motion tokens. Keep transitions purposeful and subtle, and avoid unnecessary movement.

## 12. Responsive Design

Products should be usable across supported screen sizes. Layouts must adapt without clipping, overlapping, or making important controls difficult to access.

## 13. Implementation Rules

- Import `design-system/tokens.css` and `design-system/components.css`.
- Reuse shared tokens.
- Avoid duplicated component styles; extend the shared primitives instead.
- Keep components modular.
- Document important design decisions.
- Test components in both themes.

## 14. Governance

The Design System is a shared foundation, not a frozen specification. Changes should be reviewed, documented, and validated before adoption across products.

---

Vortivax Design System — Foundation v0.2.0

## Theme readiness

The token stylesheet defines both dark and light semantic values. The current Vortivax marketing site and brand preview are dark-first and are not yet fully validated in light mode; do not describe the site as fully light-theme supported until all surfaces, overlays, borders, and contrast states have been reviewed. The marketing site's existing `.btn` classes are legacy page styles; the `.vv-*` classes are the reusable foundation primitives. Consolidate them only during a deliberate site UI implementation, not as an incidental cleanup.
