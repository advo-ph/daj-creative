# Design system

Moved out of the always-loaded instruction file on 2026-12-22, unchanged.

## Design System

**"Premium Editorial Minimalism"** — Gen-Z energy, magazine feel.

### Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--color-cream` | `#f5f2ec` | Page background |
| `--color-cream-mid` | `#ede9e0` | Section backgrounds (shop) |
| `--color-cream-dark` | `#ddd9d0` | Borders, hairlines |
| `--color-ink` | `#1a1a18` | Primary text, dark sections |
| `--color-ink-light` | `#6b6860` | Secondary text |
| `--color-ink-xlight` | `#9a9890` | Labels, hints |
| `--color-green` | `#5a8a2a` | Accent (Daj's pick) |
| `--color-green-dark` | `#3e6018` | Hover states |
| `--color-green-light` | `#8fc45a` | Dark section accent |

### Typography

| Font | Weight | Usage |
|------|--------|-------|
| Cormorant Garamond | 300 | All display headings, quotes, stats, footer brand |
| Cormorant Garamond | 300 italic | Emphasis (`<em>`) — always in green |
| DM Sans | 300-500 | Body text, nav, labels, buttons |

### UI Conventions

- Labels: 10-11px, uppercase, letter-spacing 0.08-0.14em
- Buttons: uppercase, 11px, 0.08em tracking, 2px border-radius
- Primary: ink background, cream text. Ghost: hairline cream-dark border.
- Borders: 0.5px solid cream-dark
- Section padding: 100-120px vertical, `clamp(24px, 5vw, 80px)` horizontal gutters
- Animations: `cubic-bezier(0.16, 1, 0.3, 1)` ease-out, scroll reveal with fade-up
- Custom cursor: dot that expands green on interactive elements
- Grain overlay: SVG noise at 2.5% opacity
- Mobile nav: circle clip-path animation centered on hamburger icon

### CSS Architecture

All styles live in `apps/web/src/index.css` — one file, using CSS custom properties from `@theme {}` block. Components use CSS class names from this file, not inline Tailwind utilities (to maintain 1:1 fidelity with the design).
