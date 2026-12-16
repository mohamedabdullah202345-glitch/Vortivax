# Vortivax Design System

Version: 0.1
Status: Foundation
Source of truth: tokens/tokens.json

## 1. Purpose

The Vortivax Design System defines shared visual and
interaction standards for products built under the Vortivax brand.

Its purpose is to create consistency, accessibility,
maintainability, and a recognizable product experience.

## 2. Design Principles

- Clarity: Interfaces should be easy to understand.
- Consistency: Shared patterns should behave consistently.
- Simplicity: Avoid unnecessary visual complexity.
- Accessibility: Design for readable and usable interfaces.
- Responsiveness: Support different screen sizes.
- Feedback: Make system states clear to users.

## 3. Foundations

Use the following files as the design foundation:

- tokens/tokens.json
- tokens/vortivax-tokens.css
- docs/BRAND-GUIDELINES.md

Do not introduce new global design values without
reviewing the existing tokens.

## 4. Color

- Use semantic color tokens instead of hardcoded colors.
- Support both dark and light themes.
- Use primary colors for important actions.
- Use status colors consistently for success, warning, and danger.
- Maintain sufficient contrast between text and backgrounds.

## 5. Typography

- Use the shared Vortivax font stack.
- Follow the defined font sizes and weights.
- Use consistent line heights.
- Maintain clear heading and body-text hierarchy.

## 6. Spacing and Layout

- Use spacing tokens for margins, padding, and gaps.
- Keep layouts structured and uncluttered.
- Align related elements consistently.
- Avoid arbitrary spacing values when a token exists.

## 7. Shape and Elevation

- Use the shared radius tokens.
- Use borders and shadows to establish hierarchy.
- Avoid excessive shadows and decorative effects.

## 8. Components

Future products should share consistent component behavior.

Core component inventory:

- Button
- Input
- Textarea
- Select
- Checkbox
- Radio
- Switch
- Card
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

Each component should define:

- Purpose
- Variants
- Sizes
- Interaction states
- Accessibility behavior

## 9. Interaction States

Interactive components should account for:

- Default
- Hover
- Focus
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

## 11. Motion

- Use the shared motion tokens.
- Keep transitions purposeful and subtle.
- Avoid unnecessary movement.
- Respect reduced-motion preferences.

## 12. Responsive Design

Products should be usable across supported screen sizes.

Layouts should adapt without clipping, overlapping,
or making important controls difficult to access.

## 13. Implementation Rules

- Reuse shared tokens.
- Avoid duplicated component styles.
- Keep components modular.
- Document important design decisions.
- Test components in both themes.

## 14. Governance

The Design System is a shared foundation, not a frozen specification.

Changes should be reviewed, documented, and validated
before being adopted across products.

---

Vortivax Design System — Foundation v0.1
