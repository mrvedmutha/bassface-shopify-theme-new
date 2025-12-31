# Bassface Theme - Design Tokens

This document defines all design values extracted from the Figma designs, translated into CSS custom properties for implementation.

---

## Color Palette

### Primary Colors

| Token | Hex | RGB | Usage |
|-------|-----|-----|-------|
| `--color-primary` | `#E62727` | `rgb(230, 39, 39)` | Click wheel, accents, badges |
| `--color-background` | `#F3F2EC` | `rgb(243, 242, 236)` | Page background |
| `--color-surface` | `#F3F3F3` | `rgb(243, 243, 243)` | Buttons, cards |
| `--color-text` | `#000000` | `rgb(0, 0, 0)` | Primary text |
| `--color-text-light` | `#FFFFFF` | `rgb(255, 255, 255)` | Text on dark |
| `--color-menu-bg` | `#1A1A1A` | `rgb(26, 26, 26)` | Menu bar background |

### State Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-badge` | `#E62727` | Notification badges |
| `--color-badge-text` | `#FFFFFF` | Badge text |
| `--color-active` | `#F3F2EC` | Active menu item bg |
| `--color-active-text` | `#000000` | Active menu item text |

---

## Typography

### Font Families

| Token | Value | Usage |
|-------|-------|-------|
| `--font-primary` | `'Montserrat', sans-serif` | Body text, UI |
| `--font-wheel` | `'Montserrat', sans-serif` | Click wheel labels |
| `--font-logo` | `'Montserrat', sans-serif` | Logo text |

### Font Sizes

| Token | Mobile | Tablet | Desktop | Usage |
|-------|--------|--------|---------|-------|
| `--text-xs` | 10px | 11px | 12px | Badges, small labels |
| `--text-sm` | 12px | 13px | 14px | Captions |
| `--text-base` | 14px | 15px | 16px | Body text |
| `--text-md` | 16px | 17px | 18px | Menu items |
| `--text-lg` | 18px | 20px | 22px | Product titles |
| `--text-xl` | 24px | 28px | 32px | Page headings |
| `--text-wheel` | 14px | 16px | 14px | Click wheel text |

### Font Weights

| Token | Value | Usage |
|-------|-------|-------|
| `--weight-regular` | 400 | Body text |
| `--weight-medium` | 500 | UI elements |
| `--weight-semibold` | 600 | Headings |
| `--weight-bold` | 700 | Click wheel labels, logos |

---

## Spacing

### Base Scale (8px grid)

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 4px | Tight spacing |
| `--space-2` | 8px | Small gaps |
| `--space-3` | 12px | Component padding |
| `--space-4` | 16px | Standard padding |
| `--space-5` | 20px | Section gaps |
| `--space-6` | 24px | Large gaps |
| `--space-8` | 32px | Section padding |
| `--space-10` | 40px | Major sections |
| `--space-12` | 48px | Page margins |

### Layout Spacing

| Token | Mobile | Tablet | Desktop | Usage |
|-------|--------|--------|---------|-------|
| `--page-margin` | 16px | 24px | 40px | Edge padding |
| `--header-height` | 48px | 56px | 64px | Header area |
| `--wheel-margin` | 20px | 24px | 32px | Bottom spacing |

---

## Click Wheel Dimensions

### Sizes by Breakpoint

| Token | Mobile (440px) | Tablet (834px) | Desktop (1440px) |
|-------|----------------|----------------|------------------|
| `--wheel-size` | 232px | 264px | 232px |
| `--wheel-inner-size` | 80px | 92px | 80px |
| `--wheel-button-size` | 44px | 50px | 44px |

### Component Measurements

| Token | Value | Description |
|-------|-------|-------------|
| `--wheel-border-radius` | 50% | Circular shape |
| `--wheel-inner-ratio` | 0.345 | Inner circle = 34.5% of wheel |
| `--wheel-shadow` | `0 4px 20px rgba(0,0,0,0.15)` | Drop shadow |
| `--wheel-inner-shadow` | `inset 0 2px 4px rgba(0,0,0,0.1)` | Inner button shadow |

### Icon Sizes

| Token | Value | Usage |
|-------|-------|-------|
| `--icon-wheel` | 24px | Wheel button icons |
| `--icon-menu` | 20px | Menu bar icons |
| `--icon-header` | 18px | Header icons |

---

## Menu Bar Dimensions

| Token | Mobile | Tablet | Desktop |
|-------|--------|--------|---------|
| `--menu-height` | 48px | 52px | 56px |
| `--menu-radius` | 12px | 14px | 16px |
| `--menu-item-padding` | 12px 16px | 14px 20px | 16px 24px |
| `--menu-gap` | 8px | 12px | 16px |

---

## Simplified Bar (Other Pages)

| Token | Value | Description |
|-------|-------|-------------|
| `--bar-width` | 220px | Fixed width |
| `--bar-height` | 48px | Fixed height |
| `--bar-radius` | 24px | Pill shape |
| `--bar-border` | 2px solid #E62727 | Red border |
| `--bar-background` | #F3F2EC | Cream fill |

---

## Product Carousel

### Card Dimensions

| Token | Mobile | Tablet | Desktop |
|-------|--------|--------|---------|
| `--card-width` | 200px | 280px | 320px |
| `--card-active-scale` | 1.15 | 1.2 | 1.15 |
| `--card-gap` | 20px | 30px | 40px |

### Image Settings

| Token | Value | Description |
|-------|-------|-------------|
| `--image-aspect` | 1 / 1 | Square ratio |
| `--image-object-fit` | contain | Show full product |
| `--image-max-height` | 60vh | Limit height |

---

## Badge Styles

### MERCH Badge

| Property | Value |
|----------|-------|
| Background | `#000000` |
| Text Color | `#FFFFFF` |
| Font Size | 10px |
| Font Weight | 700 |
| Padding | 4px 10px |
| Border Radius | 4px |
| Text Transform | uppercase |
| Letter Spacing | 0.5px |

### Notification Badge (Cart/Menu)

| Property | Value |
|----------|-------|
| Background | `#E62727` |
| Text Color | `#FFFFFF` |
| Size | 18px (circle) |
| Font Size | 10px |
| Font Weight | 700 |
| Position | top-right, offset -6px |

---

## Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Subtle lift |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.1)` | Cards |
| `--shadow-lg` | `0 10px 25px rgba(0,0,0,0.15)` | Modals |
| `--shadow-wheel` | `0 4px 20px rgba(0,0,0,0.2)` | Click wheel |

---

## Transitions & Animations

### Durations

| Token | Value | Usage |
|-------|-------|-------|
| `--duration-fast` | 150ms | Hover states |
| `--duration-normal` | 300ms | Standard transitions |
| `--duration-slow` | 500ms | Page transitions |
| `--duration-scroll` | 800ms | Carousel scroll |

### Easings

| Token | Value | Usage |
|-------|-------|-------|
| `--ease-out` | `cubic-bezier(0.33, 1, 0.68, 1)` | Default |
| `--ease-in-out` | `cubic-bezier(0.65, 0, 0.35, 1)` | Symmetric |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Bouncy |

---

## Z-Index Layers

| Token | Value | Usage |
|-------|-------|-------|
| `--z-base` | 1 | Default content |
| `--z-carousel` | 10 | Product carousel |
| `--z-header` | 100 | Site header |
| `--z-menu` | 200 | Menu overlay |
| `--z-wheel` | 300 | Click wheel |
| `--z-modal-backdrop` | 400 | Modal background |
| `--z-modal` | 500 | Modal content |
| `--z-toast` | 600 | Notifications |

---

## Breakpoints

| Token | Value | Description |
|-------|-------|-------------|
| `--bp-mobile` | 440px | Mobile max |
| `--bp-tablet` | 834px | Tablet breakpoint |
| `--bp-desktop` | 1440px | Desktop breakpoint |
| `--bp-wide` | 1920px | Wide screens |

### Media Queries

```css
/* Mobile (default) */
/* styles */

/* Tablet and up */
@media (min-width: 834px) { }

/* Desktop and up */
@media (min-width: 1440px) { }
```

---

## CSS Custom Properties Implementation

```css
:root {
  /* Colors */
  --color-primary: #E62727;
  --color-background: #F3F2EC;
  --color-surface: #F3F3F3;
  --color-text: #000000;
  --color-text-light: #FFFFFF;
  --color-menu-bg: #1A1A1A;

  /* Typography */
  --font-primary: 'Montserrat', sans-serif;
  --font-wheel: 'Montserrat', sans-serif;

  /* Click Wheel - Mobile Default */
  --wheel-size: 232px;
  --wheel-inner-size: 80px;

  /* Spacing */
  --page-margin: 16px;
  --header-height: 48px;

  /* Transitions */
  --duration-normal: 300ms;
  --ease-out: cubic-bezier(0.33, 1, 0.68, 1);

  /* Z-Index */
  --z-wheel: 300;
  --z-modal: 500;
}

@media (min-width: 834px) {
  :root {
    --wheel-size: 264px;
    --wheel-inner-size: 92px;
    --page-margin: 24px;
    --header-height: 56px;
  }
}

@media (min-width: 1440px) {
  :root {
    --wheel-size: 232px;
    --wheel-inner-size: 80px;
    --page-margin: 40px;
    --header-height: 64px;
  }
}
```

---

## Icon Reference

| Icon Name | Usage | Size |
|-----------|-------|------|
| `menu` | Click wheel MENU button | 24px |
| `close` | Close modal/menu | 24px |
| `prev` | Previous product | 24px |
| `next` | Next product | 24px |
| `play` | Play music | 24px |
| `pause` | Pause music | 24px |
| `stop` | Stop music | 24px |
| `search` | Search in menu | 20px |
| `cart` | Cart in menu | 20px |
| `logo` | Bassface logo | 32px |
