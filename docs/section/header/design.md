# Header Section - Design Specifications

## Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  [LOGO]                           [BADGE] Product Title     │
│  248×80px                          116×37   ~350px          │
└─────────────────────────────────────────────────────────────┘
   ↑                                  ↑
   40px margin                        40px margin
```

---

## Dimensions

### Desktop (1440px)

| Element | Width | Height | Position |
|---------|-------|--------|----------|
| Header Container | 1440px | 120px | Top of viewport |
| Logo | 248px | 80px | Left: 40px, Top: 24px |
| Badge | 116px | 37px | Right: ~332px, Top: 44px |
| Product Title | ~216px (flexible) | 35px | Right: 40px, Top: 43px |

### Tablet (834px)

| Element | Width | Height | Position |
|---------|-------|--------|----------|
| Header Container | 834px | 100px | Top of viewport |
| Logo | 220px | 70px | Left: 24px, Top: 20px |
| Badge | 100px | 34px | Right: ~250px, Top: 36px |
| Product Title | ~180px (flexible) | 30px | Right: 24px, Top: 36px |

### Mobile (440px)

| Element | Width | Height | Position |
|---------|-------|--------|----------|
| Header Container | 440px | 80px | Top of viewport |
| Logo | 180px | 58px | Left: 16px, Top: 16px |
| Badge | 90px | 30px | Right: ~150px, Top: 28px |
| Product Title | ~120px (flexible) | 26px | Right: 16px, Top: 28px |

---

## Colors

### Logo
- **Color**: `#000000` (Black)
- **Background**: Transparent
- **Burst icon**: Black fills

### Badge
- **Background**: `#000000` (Black)
- **Text Color**: `#F3F2EC` (Cream)
- **Border Radius**: 8px

### Product Title
- **Text Color**: `#000000` (Black)
- **Background**: Transparent

### Header Background
- **Background**: `#F3F2EC` (Cream - matches page background)
- **Border**: None
- **Shadow**: None (flat design)

---

## Typography

### Logo Text
- **Font Family**: Montserrat
- **Font Weight**: 700 (Bold)
- **Font Size**: Varies by breakpoint (part of logo SVG)
- **Text Transform**: Uppercase ("BASSFACE")

### Badge Text
- **Font Family**: Jost (or Montserrat as fallback)
- **Font Weight**: 700 (Bold)
- **Font Size**:
  - Desktop: 16px
  - Tablet: 14px
  - Mobile: 12px
- **Line Height**:
  - Desktop: 23px
  - Tablet: 20px
  - Mobile: 18px
- **Letter Spacing**: -0.0002em
- **Text Transform**: Uppercase ("MERCH")
- **Color**: `#F3F2EC` (Cream)

### Product Title
- **Font Family**: Jost (or Montserrat as fallback)
- **Font Weight**: 500 (Medium)
- **Font Size**:
  - Desktop: 24px
  - Tablet: 20px
  - Mobile: 16px
- **Line Height**:
  - Desktop: 35px
  - Tablet: 29px
  - Mobile: 23px
- **Letter Spacing**: -0.0002em
- **Color**: `#000000` (Black)
- **Text Transform**: None (sentence case)

---

## Spacing

### Horizontal Spacing

**Desktop (1440px)**:
- Left margin: 40px
- Right margin: 40px
- Gap between badge and title: 32px

**Tablet (834px)**:
- Left margin: 24px
- Right margin: 24px
- Gap between badge and title: 24px

**Mobile (440px)**:
- Left margin: 16px
- Right margin: 16px
- Gap between badge and title: 16px

### Vertical Spacing

**Desktop**:
- Logo top margin: 24px
- Badge/Title top margin: 44px (vertically centered in 120px header)

**Tablet**:
- Logo top margin: 20px
- Badge/Title top margin: 36px (vertically centered in 100px header)

**Mobile**:
- Logo top margin: 16px
- Badge/Title top margin: 28px (vertically centered in 80px header)

---

## Badge Design

### Visual Specifications

```css
.badge {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  padding: 8px 24px 6px;
  background: #000000;
  border-radius: 8px;
}
```

**Desktop**:
- Width: 116px (auto-sized by content + padding)
- Height: 37px
- Padding: 8px 24px 6px 24px
- Border Radius: 8px

**Tablet**:
- Width: 100px
- Height: 34px
- Padding: 7px 20px 5px 20px
- Border Radius: 8px

**Mobile**:
- Width: 90px
- Height: 30px
- Padding: 6px 16px 4px 16px
- Border Radius: 6px

---

## Product Title Container

### Width Calculation

The product title has a **flexible width** that depends on available space:

**Desktop**:
```
Available width = 1440px - (logo width + left margin + badge width + gap + right margin)
Available width = 1440px - (248px + 40px + 116px + 32px + 40px)
Available width = 964px

Title max width = ~350px (to leave breathing room)
```

**Tablet**:
```
Available width = 834px - (220px + 24px + 100px + 24px + 24px)
Available width = 442px

Title max width = ~250px
```

**Mobile**:
```
Available width = 440px - (180px + 16px + 90px + 16px + 16px)
Available width = 122px

Title max width = ~120px
```

### Overflow Behavior

When product title text exceeds max width:
- **Trigger**: Text width > container width
- **Action**: Activate marquee animation
- **Fallback**: If marquee fails, use `text-overflow: ellipsis`

---

## Marquee Animation Specifications

### Animation Properties

```css
@keyframes marquee {
  0% {
    transform: translateX(0%);
  }
  100% {
    transform: translateX(-100%);
  }
}

.product-title--marquee {
  animation: marquee 5s linear infinite;
}
```

### Timing

- **Duration**: 5 seconds (adjust based on text length)
- **Timing Function**: `linear` (constant speed)
- **Iteration**: `infinite` (continuous loop)
- **Delay**: 0s (no pause between loops)

### Calculation

For dynamic duration based on text length:
```javascript
const textWidth = element.scrollWidth;
const containerWidth = element.offsetWidth;
const overflowAmount = textWidth - containerWidth;

// Speed: 50px per second
const duration = overflowAmount / 50;
element.style.animationDuration = `${duration}s`;
```

### Visual Behavior

1. **Start**: Text begins at 0% position (fully visible)
2. **Scroll**: Text moves left at constant speed
3. **End**: Text reaches -100% position (fully out of view)
4. **Restart**: Immediately jumps back to 0% and repeats

**No fade effect** - hard cut from end to beginning.

### Accessibility

- **Pause on hover**: `animation-play-state: paused` when user hovers
- **Reduced motion**: Disable animation if user prefers reduced motion
  ```css
  @media (prefers-reduced-motion: reduce) {
    .product-title--marquee {
      animation: none;
      text-overflow: ellipsis;
      overflow: hidden;
      white-space: nowrap;
    }
  }
  ```

---

## Responsive Breakpoints

### Mobile First Approach

```css
/* Mobile (default) */
.header {
  height: 80px;
  padding: 16px;
}

/* Tablet and up */
@media (min-width: 834px) {
  .header {
    height: 100px;
    padding: 20px 24px;
  }
}

/* Desktop and up */
@media (min-width: 1440px) {
  .header {
    height: 120px;
    padding: 24px 40px;
  }
}
```

---

## Z-Index Layering

```css
.header {
  z-index: var(--z-header); /* 100 */
}

.header__logo {
  z-index: 1;
}

.header__badge {
  z-index: 1;
}

.header__product-title {
  z-index: 1;
}
```

Header sits below:
- Click wheel (z-index: 300)
- Menu overlay (z-index: 200)

Header sits above:
- Product carousel (z-index: 10)
- Page background (z-index: 1)

---

## Visual States

### Default State
- All elements visible
- Product title shows current centered product
- Marquee active if text overflows

### Loading State
- Logo visible immediately
- Badge shows "MERCH"
- Product title shows placeholder or first product

### Error State
- Logo visible
- Badge shows "MERCH"
- Product title shows fallback text: "Browse Products"

---

## Design Tokens Reference

Use these CSS custom properties from `snippets/css-variables.liquid`:

```css
/* Colors */
--color-background: #F3F2EC;
--color-text: #000000;
--color-text-light: #F3F2EC;

/* Typography */
--font-primary: 'Montserrat', sans-serif;
--text-lg: 18px / 20px / 22px; /* mobile / tablet / desktop */
--text-xl: 24px / 28px / 32px;
--weight-medium: 500;
--weight-bold: 700;

/* Spacing */
--page-margin: 16px / 24px / 40px;
--header-height: 48px / 56px / 64px;

/* Transitions */
--duration-normal: 300ms;
--ease-out: cubic-bezier(0.33, 1, 0.68, 1);
```

---

## Figma Design Reference

Refer to these files in `shopify-components-folder/`:
- `homepage-desktop/homepage-desktop.png` - Desktop layout
- `homepage-tablet/homepage-tablet.png` - Tablet layout
- `homepage-mobile/homepage-mobile.png` - Mobile layout
- `badge.png` - Badge component detail
- `badge.css` - Badge CSS specifications

**Important**: Match the Figma designs exactly. Measurements in this document are extracted from the Figma CSS exports.

---

## Implementation Notes

### Logo SVG
- Use inline SVG or external SVG file
- Ensure all paths are black (`#000000`)
- Maintain aspect ratio on resize
- Add `aria-label="Bassface"` for accessibility

### Badge
- Use flexbox for centering text
- Auto-size width based on content
- Fixed height per breakpoint
- Consider using `<span>` or `<div>` (not `<button>` since non-interactive)

### Product Title
- Use `<h1>` or `<div>` depending on SEO strategy
- Wrap in container with `overflow: hidden`
- Apply marquee animation conditionally via JavaScript
- Ensure smooth animation with `will-change: transform`

### Performance
- Use CSS transforms for marquee (GPU-accelerated)
- Avoid layout thrashing when updating title
- Debounce title updates to max 10 updates/second
- Lazy-load logo SVG if large file size

---

## Accessibility Requirements

- Logo must have alt text or aria-label
- Badge text must be readable (sufficient contrast)
- Product title must be announced by screen readers
- Marquee must pause on hover
- Marquee must respect `prefers-reduced-motion`
- Header must have semantic HTML (`<header>` tag)
- Landmark role: `role="banner"`

---

## Browser Compatibility

- CSS Grid/Flexbox: All modern browsers
- CSS Animations: All modern browsers
- CSS Custom Properties: All modern browsers
- JavaScript ES6+: All modern browsers (transpile if needed)

**No IE11 support required** (Shopify dropped IE11 support).
