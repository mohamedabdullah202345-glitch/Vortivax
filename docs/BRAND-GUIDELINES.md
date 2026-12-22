# Vortivax Brand Guidelines

**Version:** 0.2.0  
**Status:** Foundation  
**Design source of truth:** `design-system/tokens.json` and `design-system/tokens.css`

## 1. Brand Direction

Vortivax is a software and technology brand built around thoughtful, useful, and well-crafted digital products.

The identity should feel calm, confident, modern, and dependable. It should communicate technical capability without relying on visual noise.

### Design principles

- **Clarity:** Make information and interfaces easy to understand.
- **Purpose:** Every visual element should serve a clear function.
- **Quality:** Prioritize consistency, reliability, and careful execution.
- **Simplicity:** Avoid unnecessary complexity and decoration.
- **Consistency:** Use the same visual foundations across products and platforms.

Avoid excessive neon, large glows, busy gradients, and decorative effects that compete with content.

## 2. Brand Personality

Vortivax should communicate:

- **Confident:** Clear and deliberate, never loud.
- **Intelligent:** Structured thinking and thoughtful solutions.
- **Reliable:** Consistent behavior and predictable experiences.
- **Approachable:** Technology should feel understandable and usable.
- **Refined:** Attention to detail without unnecessary decoration.

## 3. Core Brand Colors

The interface uses a primary action blue. The original-color logo also uses cyan as a distinct brand accent.

| Role | Name | Value |
|---|---|---|
| Primary brand | Vortivax Blue | `#3B82F6` |
| Primary hover | Deep Blue | `#2563EB` |
| On-primary | White | `#FFFFFF` |

The original-color logo uses cyan `#00A8C6` to `#00BBD4`, blue `#2055D5` / `#2862E5` / `#285AD1`, and white/silver. Preserve these colors in the logo; use cyan selectively in interfaces, not as a replacement for action or status colors.

## Logo assets

Use the original-color SVGs in `assets/logo/`. The transparent icon is intended for dark backgrounds; the dark icon includes its background. The technology logo is a dark 16:9 cover. Keep `assets/logo/master/` as reference material. Avoid stretching or recoloring the logo.

## 4. Interface Color Foundations

### Dark theme (default)

| Role | Value |
|---|---|
| Background | `#090B10` |
| Surface | `#0F141F` |
| Elevated surface | `#151D2B` |
| Border | `#1E293B` |
| Primary text | `#FFFFFF` |
| Muted text | `#94A3B8` |

### Light theme

| Role | Value |
|---|---|
| Background | `#F8FAFC` |
| Surface | `#FFFFFF` |
| Elevated surface | `#F1F5F9` |
| Border | `#E2E8F0` |
| Primary text | `#0F172A` |
| Muted text | `#64748B` |

Use semantic CSS variables from the design system instead of hardcoding interface colors.

## 5. Typography

- **Primary typeface:** Inter.
- **Fallback:** system UI sans-serif stack.

| Weight | Value | Usage |
|---|---:|---|
| Regular | 400 | Body text |
| Medium | 500 | Controls and labels |
| Semibold | 600 | Subheadings and emphasis |
| Bold | 700 | Main headings, used selectively |

Maintain readable line lengths, comfortable line height, and a clear hierarchy.

## 6. Spacing and Shape

Use a 4px spacing base. Prefer the shared spacing tokens over arbitrary values.

| Token | Value |
|---|---:|
| Small radius | 8px |
| Medium radius | 12px |
| Large radius | 16px |
| Extra-large radius | 20px |

Use consistent spacing and restrained borders. Avoid decorative separators without a clear purpose.

## 7. Interaction and Motion

- Use Vortivax Blue for primary actions and selected states.
- Use status colors only for meaningful feedback.
- Provide visible keyboard focus.
- Disabled controls must remain understandable.
- Keep transitions purposeful, generally between 120ms and 260ms.
- Respect reduced-motion preferences.
- Never use animation as a substitute for clear feedback.

## 8. Accessibility

- Maintain sufficient contrast between text and backgrounds.
- Do not communicate important states using color alone.
- Support keyboard navigation.
- Make focus indicators clearly visible.
- Use readable text sizes.
- Respect reduced-motion preferences.
- Provide accessible names and labels for controls.

Accessibility is part of the design process, not a final polish step.

## 9. Themes

Dark is the default theme. Light theme uses the same semantic token names with adjusted neutral values.

Components must consume semantic tokens so both themes remain consistent.

## 10. Asset Usage

- Use approved logo assets consistently.
- Preserve logo proportions.
- Do not stretch, distort, or arbitrarily recolor the logo.
- Avoid backgrounds that reduce logo visibility.
- Keep icon styles consistent within each product.
- Do not introduce decorative assets without a clear purpose.

## 11. Logo Status

The original-color SVG assets in `assets/logo/` are the active visual assets described above. PNGs in `assets/logo/master/` remain reference archives. This does not imply final master approval or availability of light-background or horizontal navbar SVGs.

**Status:** Active SVG assets / final logo engineering approval pending.

## 12. Governance

Changes to core brand colors, typography, logo geometry, or design principles must be reflected in the design tokens and documented before adoption.

The design tokens are the single source of truth for shared visual values.

**Current version:** 0.2.0