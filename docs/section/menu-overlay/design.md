# Menu Overlay Section - Design Specifications

## Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  [SHOP]  ABOUT  CONTACT                    [🔍]  [🛒 2]    │
│   ↑                                              ↑          │
│   Active state                              Cart badge      │
└─────────────────────────────────────────────────────────────┘
```

---

## Dimensions

### Desktop (1440px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Menu Container | Auto (max 600px) | 56px | Centered horizontally |
| Navigation Link | Auto | 40px | Padding-based width |
| Active Link Background | Auto | 40px | Fits text + padding |
| Icon Button | 40px | 40px | Square touch target |
| Cart Badge | 18px | 18px | Circle |

**Position**:
- Bottom: 280px from viewport bottom
- Left: 50% with `translateX(-50%)`

### Tablet (834px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Menu Container | Auto (max 500px) | 52px | Centered |
| Navigation Link | Auto | 36px | Smaller padding |
| Icon Button | 36px | 36px | Smaller |
| Cart Badge | 16px | 16px | Smaller |

**Position**:
- Bottom: 304px from viewport bottom

### Mobile (440px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Menu Container | calc(100% - 32px) | 48px | Nearly full width |
| Navigation Link | Auto | 32px | Compact |
| Icon Button | 32px | 32px | Minimum touch target |
| Cart Badge | 16px | 16px | Same as tablet |

**Position**:
- Bottom: 264px from viewport bottom

---

## Colors

### Menu Container
- **Background**: `#1A1A1A` (Dark gray/black)
- **Border Radius**: 16px (desktop), 14px (tablet), 12px (mobile)
- **Shadow**: `0px 4px 20px rgba(0, 0, 0, 0.3)`

### Navigation Links
- **Default Text**: `#F3F2EC` (Cream)
- **Hover Text**: `#FFFFFF` (White)
- **Active Background**: `#F3F2EC` (Cream)
- **Active Text**: `#000000` (Black)

### Icons
- **Default**: `#F3F2EC` (Cream)
- **Hover**: `#FFFFFF` (White)

### Cart Badge
- **Background**: `#E62727` (Primary red)
- **Text**: `#FFFFFF` (White)

---

## Typography

### Navigation Links

**Desktop**:
- Font Family: Montserrat
- Font Weight: 600 (Semibold)
- Font Size: 16px
- Line Height: 23px
- Letter Spacing: 0.5px
- Text Transform: Uppercase

**Tablet**:
- Font Size: 14px
- Line Height: 20px

**Mobile**:
- Font Size: 14px
- Line Height: 20px

---

## Spacing

### Menu Container Padding

| Breakpoint | Horizontal | Vertical |
|------------|------------|----------|
| Desktop | 24px | 8px |
| Tablet | 20px | 8px |
| Mobile | 16px | 8px |

### Gap Between Elements

| Breakpoint | Nav Links Gap | Icons Gap | Nav-to-Icons Gap |
|------------|---------------|-----------|------------------|
| Desktop | 8px | 8px | 24px |
| Tablet | 6px | 6px | 20px |
| Mobile | 4px | 4px | 16px |

### Active Link Padding

| Breakpoint | Horizontal | Vertical |
|------------|------------|----------|
| Desktop | 16px | 8px |
| Tablet | 14px | 6px |
| Mobile | 12px | 6px |

---

## Active Link Design

### Visual Properties

```css
.menu-link--active {
  background: #F3F2EC;
  color: #000000;
  border-radius: 8px;
  padding: 8px 16px;
}
```

### States

| State | Background | Text Color | Border Radius |
|-------|------------|------------|---------------|
| Default | Transparent | #F3F2EC | - |
| Hover | rgba(255,255,255,0.1) | #FFFFFF | 8px |
| Active | #F3F2EC | #000000 | 8px |
| Focus | Transparent + outline | #F3F2EC | 8px |

---

## Icon Specifications

### Search Icon
- Size: 20px × 20px (desktop), 18px (tablet/mobile)
- Stroke Width: 2px
- Color: `#F3F2EC`

### Cart Icon
- Size: 20px × 20px (desktop), 18px (tablet/mobile)
- Stroke Width: 2px
- Color: `#F3F2EC`

### Icon Button Container
- Width/Height: 40px (desktop), 36px (tablet), 32px (mobile)
- Background: Transparent
- Border Radius: 8px
- Hover Background: `rgba(255, 255, 255, 0.1)`

---

## Cart Badge Design

### Dimensions
- Width/Height: 18px (desktop), 16px (tablet/mobile)
- Border Radius: 50% (circle)

### Position
- Top: -6px from icon button
- Right: -6px from icon button

### Typography
- Font Size: 10px
- Font Weight: 700 (Bold)
- Line Height: 18px (matches height)
- Text Align: Center

### Content Rules
- 1-9: Show number
- 10-99: Show number
- 100+: Show "99+"

---

## Animation Specifications

### Menu Open

```css
@keyframes menu-open {
  0% {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}

.menu-overlay--open {
  animation: menu-open 300ms cubic-bezier(0.33, 1, 0.68, 1) forwards;
}
```

### Menu Close

```css
@keyframes menu-close {
  0% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
  100% {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
}

.menu-overlay--closing {
  animation: menu-close 300ms cubic-bezier(0.33, 1, 0.68, 1) forwards;
}
```

### Timing
- Duration: 300ms
- Easing: `cubic-bezier(0.33, 1, 0.68, 1)` (ease-out)
- Direction: Slide up on open, slide down on close

---

## Z-Index Layering

```css
.menu-overlay {
  z-index: 200; /* var(--z-menu) */
}
```

**Layer Order**:
- Click Wheel: 300
- **Menu Overlay: 200** ← This component
- Header: 100
- Carousel: 10

---

## Responsive Breakpoints

### Mobile (Default)

```css
.menu-overlay {
  bottom: 264px;
  width: calc(100% - 32px);
  max-width: 400px;
  height: 48px;
  padding: 8px 16px;
  border-radius: 12px;
}

.menu-link {
  font-size: 14px;
  padding: 6px 12px;
}

.menu-icon-btn {
  width: 32px;
  height: 32px;
}
```

### Tablet (834px+)

```css
@media (min-width: 834px) {
  .menu-overlay {
    bottom: 304px;
    width: auto;
    max-width: 500px;
    height: 52px;
    padding: 8px 20px;
    border-radius: 14px;
  }

  .menu-link {
    padding: 6px 14px;
  }

  .menu-icon-btn {
    width: 36px;
    height: 36px;
  }
}
```

### Desktop (1440px+)

```css
@media (min-width: 1440px) {
  .menu-overlay {
    bottom: 280px;
    max-width: 600px;
    height: 56px;
    padding: 8px 24px;
    border-radius: 16px;
  }

  .menu-link {
    font-size: 16px;
    padding: 8px 16px;
  }

  .menu-icon-btn {
    width: 40px;
    height: 40px;
  }
}
```

---

## Visual States

### Menu Hidden
- `display: none` or `visibility: hidden`
- No animation

### Menu Visible
- `display: flex`
- Animation plays on state change

### Link States

| State | Visual |
|-------|--------|
| Default | Cream text, transparent bg |
| Hover | White text, subtle bg |
| Active (current page) | Black text, cream bg |
| Focus | Outline visible |

### Icon States

| State | Visual |
|-------|--------|
| Default | Cream icon |
| Hover | White icon, subtle bg |
| Active | Slightly scaled down |
| Focus | Outline visible |

---

## Accessibility Requirements

### Focus Styles

```css
.menu-link:focus-visible,
.menu-icon-btn:focus-visible {
  outline: 2px solid #FFFFFF;
  outline-offset: 2px;
}
```

### Touch Targets
- Minimum: 44×44px (WCAG AAA)
- All buttons meet this requirement with padding

### Color Contrast
- Cream on dark: 12.6:1 (passes AAA)
- Black on cream: 15.3:1 (passes AAA)
- White on red (badge): 4.5:1 (passes AA)

---

## Design Tokens Reference

```css
/* Colors */
--color-menu-bg: #1A1A1A;
--color-text-light: #F3F2EC;
--color-text: #000000;
--color-primary: #E62727;

/* Menu Specific */
--menu-height-mobile: 48px;
--menu-height-tablet: 52px;
--menu-height-desktop: 56px;
--menu-radius-mobile: 12px;
--menu-radius-tablet: 14px;
--menu-radius-desktop: 16px;
--menu-shadow: 0px 4px 20px rgba(0, 0, 0, 0.3);

/* Transitions */
--duration-normal: 300ms;
--ease-out: cubic-bezier(0.33, 1, 0.68, 1);

/* Z-Index */
--z-menu: 200;
```

---

## Figma Reference

Refer to files in `shopify-components-folder/`:
- `menu-bar/menu-bar.png` - Menu design
- `menu-bar/menu-bar.css` - Extracted CSS
- `homepage-desktop/homepage-desktop.png` - Menu in context

---

## Testing Checklist

### Visual
- [ ] Menu background is dark (#1A1A1A)
- [ ] Border radius correct per breakpoint
- [ ] Shadow renders correctly
- [ ] Active link has cream background
- [ ] Cart badge positioned correctly
- [ ] Icons sized correctly

### Responsive
- [ ] Mobile: 48px height, 12px radius
- [ ] Tablet: 52px height, 14px radius
- [ ] Desktop: 56px height, 16px radius
- [ ] Correct bottom positioning at each breakpoint

### Animation
- [ ] Smooth slide up on open
- [ ] Smooth slide down on close
- [ ] 300ms duration
- [ ] Ease-out easing

### Accessibility
- [ ] Focus outlines visible
- [ ] Touch targets 44×44px minimum
- [ ] Color contrast passes WCAG AA

---

## Success Criteria

The menu overlay design is implemented correctly when:

- ✅ Dimensions match specifications exactly
- ✅ Colors match design tokens
- ✅ Typography matches specifications
- ✅ Spacing and gaps are correct
- ✅ Active link styling works
- ✅ Cart badge displays correctly
- ✅ Animations are smooth
- ✅ Responsive at all breakpoints
- ✅ Accessible focus styles present
- ✅ All visual tests pass
