---
inclusion: always
---

# Design System Rules – HRMS Offer Letter Prototype

## Stack
- Vanilla HTML, CSS, JavaScript (no framework, no build tool)
- Google Fonts: IBM Plex Sans (400, 500, 600)
- No Tailwind — use CSS custom properties defined in `styles.css`

## Design Tokens (CSS variables in `styles.css`)

### Colors
| Token | Value | Usage |
|---|---|---|
| `--color-white` | `#ffffff` | Surfaces, cards |
| `--color-bg` | `#f6f7f8` | Page background, inner backgrounds |
| `--color-border` | `#e3e3e5` | Card borders |
| `--color-border-divider` | `#e0e3eb` | Section dividers |
| `--color-text-default` | `#0e0e11` | Primary body text |
| `--color-text-label` | `#505361` | Labels, topbar text |
| `--color-text-placeholder` | `#8f9198` | Placeholder / description text |
| `--color-text-secondary` | `#3b3b3b` | Form field labels |
| `--color-text-body` | `#2b2b2b` | Button labels, filled values |
| `--color-text-muted` | `#808080` | Empty input text |
| `--color-text-heading` | `#3d445c` | Page titles (H5) |
| `--color-text-inverse` | `#e6e6e6` | Text on dark buttons |
| `--color-text-accent` | `#ed1b36` | Required asterisk, error states |
| `--color-icon-bg` | `#f2f2f2` | Card icon container background |
| `--color-avatar-bg` | `#f0f4ff` | User avatar background |
| `--color-active-tab` | `#f0f8ff` | Active sidebar nav item |
| `--color-btn-black` | `#000000` | Primary button background |
| `--color-btn-border` | `#a6a5a5` | Secondary button border |
| `--color-input-border` | `#e6e6e6` | Default input border |
| `--color-input-border-active` | `#cccccc` | Filled/hover input border |
| `--color-disabled-border` | `#ededed` | Collapsed/disabled card border |

### Typography
| Style | Font | Weight | Size | Line Height |
|---|---|---|---|---|
| Body / body-one-liner | IBM Plex Sans | 400 | 14px | 20px |
| Utility / label | IBM Plex Sans | 500 | 14px | 20px |
| Utility / badges | IBM Plex Sans | 500 | 12px | 16px |
| B1 / body1_semibold | IBM Plex Sans | 600 | 16px | 24px |
| B2 / body2_default | IBM Plex Sans | 500 | 14px | 20px |
| Headings / H5 | IBM Plex Sans | 600 | 20px | 28px |

### Spacing
- Card padding: `16px`
- Card gap: `24px` (between cards), `16px` (within sections)
- Form grid gap: `24px` (rows), `48px` (columns in 3-col grids)
- Button padding: `8px 16px`
- Input padding: `12px`

### Shadows
- Elevation (expander button): `0 0 0 1px rgba(0,0,0,.05), 0 2px 4px -1px rgba(0,0,0,.06), 0 4px 6px -1px rgba(0,0,0,.1)`

## Component Patterns

### Sidebar
- Width: 88px (expanded icon-only mode)
- Active nav item: `background: var(--color-active-tab)`, `border-radius: 8px`
- Icons: 20×20px inline SVG

### Topbar
- Height: 57px
- Search bar: pill shape (`border-radius: 100px`), background `var(--color-bg)`
- Avatar: 36×36px circle, initials

### Cards
- `border-radius: 8px`, `border: 1px solid var(--color-border)`
- Disabled/collapsed cards use `var(--color-disabled-border)`
- Card header: icon (32×32 with `var(--color-icon-bg)`) + title + right actions
- Divider: `1px solid var(--color-border-divider)`

### Buttons
- Primary: `background: #000`, `color: var(--color-text-inverse)`, `border-radius: 4px`
- Secondary: `background: white`, `border: 0.5px solid var(--color-btn-border)`, `border-radius: 4px`
- Size: `padding: 8px 16px`, `font-size: 14px`, `font-weight: 500`

### Form Inputs (dropdown style)
- Border: `1px solid var(--color-input-border)`, `border-radius: 6px`
- Padding: `12px`
- Placeholder text: `var(--color-text-muted)`
- Filled text: `var(--color-text-body)`
- Trailing chevron icon

### Radio Buttons
- Circle: 16×16px, border `2px solid #ccc`
- Selected: border `2px solid #000`, inner dot 8×8px black

## Project Structure
```
hrms/
  index.html       # All 5 screens (SPA with JS screen switching)
  styles.css       # All styles + CSS custom properties
  .kiro/
    steering/
      design-system.md   # This file
    hooks/
      figma-code-connect.kiro.hook
```

## Screen Flow
1. **Screen 1** – Job Details form (source radio + dropdowns) → Next
2. **Screen 2** – Candidate Details form → Next
3. **Screen 3** – Offer Details form (with Job + Candidate summaries) → Next
4. **Screen 4** – Invoice/Offer Letter Preview → Submit
5. **Screen 5** – Submitted confirmation → Close

## Figma File
- File key: `Kg1An58lo3SsAbfxcJRJll`
- Node IDs: `95:17720`, `103:19504`, `103:19987`, `103:21487`, `103:21687`

## Figma Design System (TDS)
- Design system file key: `fPg3J4ckTHzyIQp8PrqDjT`
- Library name: 🟥 TDS
- Library key: `lk-851cbaa519b9931f49c5621cfb7c11d6e96505428730e16c9385e44b07a48367e74fd08c0685c32ddd4afefdf6b55d265e9dceb71a0d70333ec535ef74fa9c79`

### TDS Component Mapping (Figma → Code)
When implementing from Figma designs, always check the TDS library first using `search_design_system` with the library key above. Map TDS components to the existing vanilla HTML/CSS patterns in this project:

| TDS Component | Code Pattern | CSS Classes |
|---|---|---|
| Button (Black, Standard) | `<button class="btn btn-p">` | `.btn`, `.btn-p` |
| Button (White, Outlined) | `<button class="btn btn-s">` | `.btn`, `.btn-s` |
| Radio Button (Outlined, Small) | `<div class="ro-c">` / `<div class="ro-c sel">` | `.ro-c`, `.ro-c.sel`, `.ro-lb` |
| Input Field (Standard, Default) | `<div class="fi no-chev"><input>` | `.fi`, `.fi.no-chev` |
| Input Field (with dropdown) | `<div class="fi"><select>` | `.fi` (includes chevron pseudo-element) |
| Icon Container | `<div class="cd-ico">` | `.cd-ico` |
| Cards | `<div class="cd">` | `.cd`, `.cd.off`, `.cd.collapsed` |
| Search Field | `<div class="tb-search"><input>` | `.tb-search` |
| Date Picker | `<div class="fi no-chev"><input type="date">` | `.fi.no-chev` |

### Workflow for Figma-to-Code
1. Always call `search_design_system` with the TDS library key to find matching components
2. Use `get_design_context` on the target Figma node to get layout and structure
3. Convert React/Tailwind output to vanilla HTML/CSS using the design tokens above
4. Reuse existing CSS classes — never duplicate component styles
5. Validate against the Figma screenshot for visual parity
