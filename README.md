# Tarwot Design System

Design tokens extracted from the [TARWOT Figma file](https://www.figma.com/design/d3684PaY8URZpONTUo3OUi/TARWOT) (Variables panel).

## Contents

- `tokens.css` — CSS custom properties for the Tarwot primitives (colors, typography, spacing, radii, border widths).
- `preview.html` — visual preview of the tokens (open in a browser).
- `tokens.md` — token reference.

## Usage

Import the tokens into your project:

```css
@import "./tokens.css";
```

Then use the variables:

```css
.card {
  background: var(--tarwot-surface-card);
  color: var(--tarwot-text-body);
  padding: var(--tarwot-space-400);
  border: var(--tarwot-border-width-25) solid var(--tarwot-border-card-light);
  border-radius: var(--tarwot-radius-200);
  font-family: var(--tarwot-font-body);
}
```

## Token groups

### Colors
- **Primitive scales (50–900):** cyan, blue, orange, white, black, red, yellow, green (+ `--tarwot-color-bg`).
- **Alias/semantic:** `brand` (cyan), `accent` (blue), `neutral-white`, `neutral-black`, `action-yellow`, `error` (red), `warning` (orange), `success` (green).
- **Mapped (context):** text, icon, surface, and border roles (e.g. `--tarwot-text-heading`, `--tarwot-surface-brand`, `--tarwot-border-primary-light`).

### Typography
- **Heading font:** `Asta Sans` (`--tarwot-font-heading`)
- **Body font:** `General Sans` (`--tarwot-font-body`)
- **Weights:** regular (400), medium (500), semibold (600), bold (700)

### Spacing / scale
`--tarwot-space-0` … `--tarwot-space-1800` mapped to `0,1,2,4,8,12,16,20,24,28,32,36,40,48,56,64,72,96,128,256,512` (px).

### Radii & border widths
- Radii: `--tarwot-radius-none/50/100/200/300/pill`
- Border widths: `--tarwot-border-width-none/25/50/100/200`

## Source
- Figma: [TARWOT](https://www.figma.com/design/d3684PaY8URZpONTUo3OUi/TARWOT)
- Extracted: 2026-12-08
