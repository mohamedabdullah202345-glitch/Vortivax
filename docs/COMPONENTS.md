# Vortivax UI Components

**Version:** 0.2.1  
**Status:** Initial CSS primitives  
**Source:** `design-system/components.css`

This document explains how to use the first reusable Vortivax UI primitives. They are framework-independent CSS classes, not React, Vue, or web components.

## 1. Available components

| Component | Base class | Available variants |
|---|---|---|
| Button | `.vv-button` | `--primary`, `--secondary`, `--ghost` |
| Button sizes | `.vv-button` | `--sm`, default, `--lg` |
| Input | `.vv-input` | Native input types |
| Textarea | `.vv-textarea` | Resizable multiline field |
| Select | `.vv-select` | Native select element |
| Field wrapper | `.vv-field` | Label and control layout |
| Label | `.vv-label` | Shared field label |
| Card | `.vv-card` | `.vv-card__title`, `.vv-card__description` |

## 2. Installation

Import both shared stylesheets into your project's main CSS file:

```css
@import url("./design-system/tokens.css");
@import url("./design-system/components.css");
```

Adjust the relative paths to match your project structure.

## 3. Button examples

```html
<button class="vv-button vv-button--primary" type="button">
  Save changes
</button>

<button class="vv-button vv-button--secondary" type="button">
  Cancel
</button>

<button class="vv-button vv-button--ghost" type="button">
  Learn more
</button>

<button class="vv-button vv-button--primary vv-button--sm" type="button">
  Small
</button>

<button class="vv-button vv-button--primary vv-button--lg" type="button">
  Large
</button>

<button class="vv-button vv-button--primary" type="button" disabled>
  Unavailable
</button>
```

Use native button elements and choose an appropriate `type`. Use `disabled` when the action is unavailable.

## 4. Form examples

```html
<label class="vv-field">
  <span class="vv-label">Email address</span>
  <input
    class="vv-input"
    type="email"
    name="email"
    autocomplete="email"
    placeholder="name@example.com"
  />
</label>

<label class="vv-field">
  <span class="vv-label">Message</span>
  <textarea
    class="vv-textarea"
    name="message"
    placeholder="Write a message..."
  ></textarea>
</label>

<label class="vv-field">
  <span class="vv-label">Country</span>
  <select class="vv-select" name="country">
    <option value="">Choose a country</option>
    <option value="eg">Egypt</option>
  </select>
</label>
```

Keep labels visible and programmatically associated with their controls. The wrapping `label` shown above provides that association.

## 5. Card example

```html
<article class="vv-card">
  <h2 class="vv-card__title">Project overview</h2>
  <p class="vv-card__description">
    A reusable content surface built with shared Vortivax tokens.
  </p>
</article>
```

## 6. Design and accessibility rules

- Use semantic HTML elements; the classes only provide styling.
- Keep visible labels on form controls.
- Preserve keyboard focus indicators; do not remove outlines without an accessible replacement.
- Use native `disabled` attributes for unavailable controls.
- Respect the reduced-motion preference already included in the stylesheet.
- Use semantic color and spacing tokens rather than adding unrelated hardcoded values.
- Test text contrast and component behavior in both dark and light themes before production use.

## 7. Current limitations

This is a deliberately small foundation, not a complete component library.

Not included yet: validation messages, error/success field states, icon buttons, loading buttons, checkboxes, radio groups, switches, dialogs, dropdown menus, tabs, tooltips, and toast notifications.

Add components only when a real product needs them and their behavior can be specified and tested.
