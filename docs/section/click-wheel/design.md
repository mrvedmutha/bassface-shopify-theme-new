# Click Wheel Section - Design Specifications

## Overall Dimensions

### Desktop (1440px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Outer Ring (Red Circle) | 232px | 232px | Perfect circle |
| Inner Button (Cream Circle) | 80px | 80px | Perfect circle, centered |
| Touch Indicator Circle | 48px | 48px | Semi-transparent, appears on press |

**Position**:
- Bottom: 32px from viewport bottom
- Left: 50% (centered horizontally)
- Transform: `translateX(-50%)` for perfect centering

### Tablet (834px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Outer Ring | 264px | 264px | Larger on tablet |
| Inner Button | 92px | 92px | Proportionally larger |
| Touch Indicator Circle | 40px | 40px | Slightly smaller |

**Position**:
- Bottom: 24px from viewport bottom
- Left: 50% (centered)

### Mobile (440px)

| Element | Width | Height | Notes |
|---------|-------|--------|-------|
| Outer Ring | 232px | 232px | Same as desktop |
| Inner Button | 80px | 80px | Same as desktop |
| Touch Indicator Circle | 36px | 36px | Smallest size |

**Position**:
- Bottom: 20px from viewport bottom
- Left: 50% (centered)

---

## Colors

### Outer Ring
- **Background**: `#E62727` (Primary red)
- **Shadow**: `0px 4px 20px rgba(0, 0, 0, 0.2)`
- **Border**: None

### Inner Button
- **Background**: `#F3F3F3` (Light cream)
- **Shadow**: `0px 4px 4px rgba(0, 0, 0, 0.25)`
- **Border**: None
- **Active State**: Scale to 0.95x

### Button Text/Icons
- **Color**: `#F3F3F3` (Cream on red background)
- **MENU Text**: White/cream
- **Icons**: White/cream SVG fills

### Touch Indicator Circle
- **Background**: `rgba(243, 242, 236, 0.3)` (30% opacity cream)
- **Border**: None
- **Shadow**: None

### Cart Badge
- **Background**: `#000000` (Black)
- **Text Color**: `#F3F2EC` (Cream)
- **Border**: None

---

## Button Positioning

### MENU Button (Top)

**Desktop (232px wheel)**:
- Position: Top center of outer ring
- Top: 12px from outer ring edge
- Left: 50% (centered horizontally)
- Transform: `translateX(-50%)`

**Tablet (264px wheel)**:
- Top: 14px from edge
- Left: 50% (centered)

**Mobile (232px wheel)**:
- Top: 12px from edge
- Left: 50% (centered)

### PREV Button (Left)

**Desktop**:
- Position: Left center of outer ring
- Left: 12px from outer ring edge
- Top: 50% (centered vertically)
- Transform: `translateY(-50%)`

**Tablet**:
- Left: 14px from edge
- Top: 50% (centered)

**Mobile**:
- Left: 12px from edge
- Top: 50% (centered)

### NEXT Button (Right)

**Desktop**:
- Position: Right center of outer ring
- Right: 12px from outer ring edge
- Top: 50% (centered vertically)
- Transform: `translateY(-50%)`

**Tablet**:
- Right: 14px from edge
- Top: 50% (centered)

**Mobile**:
- Right: 12px from edge
- Top: 50% (centered)

### PLAY/PAUSE Button (Bottom)

**Desktop**:
- Position: Bottom center of outer ring
- Bottom: 12px from outer ring edge
- Left: 50% (centered horizontally)
- Transform: `translateX(-50%)`

**Tablet**:
- Bottom: 14px from edge
- Left: 50% (centered)

**Mobile**:
- Bottom: 12px from edge
- Left: 50% (centered)

### Center Button

**All Breakpoints**:
- Position: Absolute center of wheel
- Top: 50%
- Left: 50%
- Transform: `translate(-50%, -50%)`

---

## Typography

### MENU Text

**Desktop**:
- Font Family: Montserrat
- Font Weight: 700 (Bold)
- Font Size: 24px
- Line Height: 29px
- Text Transform: Uppercase
- Color: `#F3F3F3` (Cream)
- Letter Spacing: 0px

**Tablet**:
- Font Size: 26px
- Line Height: 32px

**Mobile**:
- Font Size: 20px
- Line Height: 24px

### Cart Badge Text

**All Breakpoints**:
- Font Family: Montserrat
- Font Weight: 700 (Bold)
- Font Size: 10px
- Line Height: 10px
- Color: `#F3F2EC` (Cream)
- Text Align: Center

---

## Icon Specifications

### Button Icons

**Desktop**:
- Icon Size: 30px × 30px
- Stroke Width: 2px
- Color: `#F3F3F3` (Cream)

**Tablet**:
- Icon Size: 34px × 34px
- Stroke Width: 2.5px

**Mobile**:
- Icon Size: 26px × 26px
- Stroke Width: 2px

### Icon Types

| Button | Icon | Description |
|--------|------|-------------|
| PREV | Double chevron left | `‹‹` or SVG |
| NEXT | Double chevron right | `››` or SVG |
| PLAY | Play triangle | `▶` or SVG |
| PAUSE | Two vertical bars | `❚❚` or SVG |
| MENU (Modal) | X symbol | `✕` or SVG |

---

## Cart Badge Design

### Dimensions

**All Breakpoints**:
- Width: 18px
- Height: 18px
- Border Radius: 50% (perfect circle)

### Position

**Relative to MENU Button**:
- Top: -6px (offset above button)
- Right: -6px (offset to the right)
- Position: Absolute

### Content

- **Single Digit (1-9)**: Display number
- **Double Digit (10-99)**: Display number
- **100+**: Display "99+"

### Animation

**On Count Change**:
```css
@keyframes badge-pop {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}
```

**Duration**: 300ms
**Easing**: Ease-out

---

## Touch Indicator Circle

### Dimensions

| Breakpoint | Diameter | Opacity |
|------------|----------|---------|
| Desktop | 48px | 0.3 (30%) |
| Tablet | 40px | 0.3 |
| Mobile | 36px | 0.3 |

### Visual Properties

- **Background**: `rgba(243, 242, 236, 0.3)`
- **Border Radius**: 50% (perfect circle)
- **Border**: None
- **Shadow**: None
- **Pointer Events**: None (doesn't block interactions)

### Position

**Dynamic Positioning**:
- Positioned on the outer ring at the touch point
- Calculated based on touch coordinates relative to wheel center
- Constrained to the outer ring area (between outer edge and inner button)

### Animation

**Fade In (on press)**:
```css
transition: opacity 150ms ease-out;
opacity: 0 → 1;
```

**Fade Out (on release)**:
```css
transition: opacity 150ms ease-out;
opacity: 1 → 0;
```

**Position Update**:
- No transition (instant update)
- Follows touch point in real-time

---

## Button States

### Default State

**All Buttons**:
- Opacity: 1.0
- Scale: 1.0
- Cursor: Pointer

### Hover State

**All Buttons**:
- Opacity: 0.8
- Transition: 150ms ease-out

### Active/Pressed State

**Outer Ring Buttons**:
- Opacity: 0.6
- Transition: 100ms ease-out

**Center Button**:
- Scale: 0.95
- Transition: 150ms ease-out

### Disabled State

**All Buttons**:
- Opacity: 0.4
- Cursor: Not-allowed
- Pointer Events: None

---

## Shadows

### Outer Ring Shadow

```css
box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.2);
```

**Properties**:
- Offset X: 0px
- Offset Y: 4px
- Blur: 20px
- Color: Black at 20% opacity

### Inner Button Shadow

```css
box-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
```

**Properties**:
- Offset X: 0px
- Offset Y: 4px
- Blur: 4px
- Color: Black at 25% opacity

---

## Z-Index Layering

```css
.click-wheel {
  z-index: 300; /* var(--z-wheel) */
}

.click-wheel__ring {
  z-index: 1;
}

.click-wheel__button {
  z-index: 2;
}

.click-wheel__center {
  z-index: 3;
}

.click-wheel__badge {
  z-index: 4; /* Highest, always visible */
}

.touch-indicator {
  z-index: 2; /* Same as buttons */
}
```

**Layer Order**:
- Toast/Notifications: 600
- Product Modal: 500
- Modal Backdrop: 400
- **Click Wheel: 300** ← This component
- Menu Overlay: 200
- Header: 100

---

## Responsive Breakpoints

### Mobile (Default)

```css
.click-wheel {
  width: 232px;
  height: 232px;
  bottom: 20px;
}

.click-wheel__center {
  width: 80px;
  height: 80px;
}

.touch-indicator {
  width: 36px;
  height: 36px;
}
```

### Tablet (834px+)

```css
@media (min-width: 834px) {
  .click-wheel {
    width: 264px;
    height: 264px;
    bottom: 24px;
  }

  .click-wheel__center {
    width: 92px;
    height: 92px;
  }

  .touch-indicator {
    width: 40px;
    height: 40px;
  }
}
```

### Desktop (1440px+)

```css
@media (min-width: 1440px) {
  .click-wheel {
    width: 232px;
    height: 232px;
    bottom: 32px;
  }

  .click-wheel__center {
    width: 80px;
    height: 80px;
  }

  .touch-indicator {
    width: 48px;
    height: 48px;
  }
}
```

---

## Animations

### Button Press Animation

```css
@keyframes button-press {
  0% { transform: scale(1); }
  50% { transform: scale(0.95); }
  100% { transform: scale(1); }
}
```

**Duration**: 150ms
**Easing**: Ease-out

### Badge Pop Animation

```css
@keyframes badge-pop {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}
```

**Duration**: 300ms
**Easing**: Ease-out
**Trigger**: When cart count changes

### Touch Indicator Fade

```css
.touch-indicator {
  opacity: 0;
  transition: opacity 150ms ease-out;
}

.touch-indicator--active {
  opacity: 1;
}
```

---

## Visual States

### MENU Button States

| State | Label | Icon | Badge Visible |
|-------|-------|------|---------------|
| Default | "MENU" | None | Yes (if cart has items) |
| Modal Open | None | "✕" (X) | No |
| Menu Open | "MENU" | None | Yes |

### PLAY Button States

| State | Icon | Color |
|-------|------|-------|
| Stopped | Play triangle | Cream |
| Playing | Pause bars | Cream |
| Loading | Spinner | Cream |

---

## Touch Wheel Indicator Positioning

### Calculation

```javascript
// Get wheel center
const wheelRect = wheelElement.getBoundingClientRect();
const centerX = wheelRect.left + (wheelRect.width / 2);
const centerY = wheelRect.top + (wheelRect.height / 2);

// Get touch point
const touchX = event.clientX;
const touchY = event.clientY;

// Calculate angle
const angle = Math.atan2(touchY - centerY, touchX - centerX);

// Calculate indicator position on outer ring
const ringRadius = wheelRect.width / 2;
const indicatorRadius = 24; // Half of indicator size
const indicatorDistance = ringRadius - indicatorRadius - 12; // 12px from edge

const indicatorX = centerX + Math.cos(angle) * indicatorDistance;
const indicatorY = centerY + Math.sin(angle) * indicatorDistance;

// Position indicator
indicator.style.left = `${indicatorX}px`;
indicator.style.top = `${indicatorY}px`;
```

### Constraints

- **Minimum Distance from Center**: Inner button radius + 10px
- **Maximum Distance from Center**: Outer ring radius - indicator radius - 12px
- **Allowed Area**: Donut-shaped area between inner button and outer edge

---

## Accessibility

### Focus Styles

```css
.click-wheel__button:focus-visible {
  outline: 3px solid #FFFFFF;
  outline-offset: 4px;
}

.click-wheel__center:focus-visible {
  outline: 3px solid #E62727;
  outline-offset: 4px;
}
```

### Touch Targets

**Minimum Size**: 44×44px (WCAG AAA)

| Button | Touch Area | Meets WCAG AAA |
|--------|------------|----------------|
| MENU | ~60×40px | ✅ Yes |
| PREV | ~40×40px | ❌ Close (increase padding) |
| NEXT | ~40×40px | ❌ Close (increase padding) |
| PLAY | ~40×40px | ❌ Close (increase padding) |
| CENTER | 80×80px | ✅ Yes |

**Recommendation**: Add invisible padding to PREV/NEXT/PLAY buttons to reach 44×44px minimum.

---

## Design Tokens Reference

```css
/* Colors */
--color-primary: #E62727;
--color-surface: #F3F3F3;
--color-text-light: #F3F2EC;
--color-badge-bg: #000000;

/* Click Wheel Specific */
--wheel-size: 232px / 264px / 232px; /* mobile / tablet / desktop */
--wheel-inner-size: 80px / 92px / 80px;
--wheel-margin: 20px / 24px / 32px;
--wheel-shadow: 0px 4px 20px rgba(0, 0, 0, 0.2);
--wheel-inner-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);

/* Touch Indicator */
--indicator-size: 36px / 40px / 48px;
--indicator-opacity: 0.3;

/* Badge */
--badge-size: 18px;
--badge-offset: -6px;

/* Transitions */
--duration-fast: 150ms;
--duration-normal: 300ms;
--ease-out: cubic-bezier(0.33, 1, 0.68, 1);

/* Z-Index */
--z-wheel: 300;
```

---

## Figma Design Reference

Refer to these files in `shopify-components-folder/`:
- `ipod-button/player-button-main.png` - Main click wheel design
- `ipod-button/player-button-scroll-touch.png` - Touch wheel indicator
- `ipod-button/play-button-with-notification-badge.png` - Cart badge
- `ipod-button/ipod-button.css` - Extracted CSS values
- `ipod-button/other-page-btn-show.css` - Simplified button for other pages

**Important**: Match the Figma designs exactly. The touch indicator circle is visible in `player-button-scroll-touch.png` between the MENU and NEXT buttons.

---

## Browser Compatibility

### CSS Features
- **Border Radius (50%)**: All modern browsers ✓
- **Box Shadow**: All modern browsers ✓
- **CSS Transforms**: All modern browsers ✓
- **CSS Transitions**: All modern browsers ✓
- **RGBA Colors**: All modern browsers ✓

### JavaScript Features
- **Touch Events**: All modern browsers ✓
- **Pointer Events**: All modern browsers ✓
- **Math.atan2**: All browsers ✓

---

## Implementation Notes

### Perfect Circle

Ensure outer ring and inner button are perfect circles:

```css
.click-wheel__ring {
  width: 232px;
  height: 232px;
  border-radius: 50%;
  aspect-ratio: 1 / 1; /* Enforce square */
}
```

### Centering

Use flexbox or absolute positioning for perfect centering:

```css
.click-wheel {
  position: fixed;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
}
```

### Button Positioning

Use absolute positioning relative to wheel container:

```css
.click-wheel__button--menu {
  position: absolute;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
}
```

### Touch Indicator

Use fixed positioning and update via JavaScript:

```css
.touch-indicator {
  position: fixed;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(243, 242, 236, 0.3);
  pointer-events: none;
  opacity: 0;
  transition: opacity 150ms ease-out;
  transform: translate(-50%, -50%); /* Center on coordinates */
}
```

---

## Testing Checklist

### Visual
- [ ] Click wheel is perfectly circular
- [ ] All buttons positioned correctly
- [ ] Cart badge displays in correct position
- [ ] Touch indicator appears at touch point
- [ ] Shadows render correctly
- [ ] Colors match design tokens

### Responsive
- [ ] Mobile (440px): 232px wheel, 20px bottom margin
- [ ] Tablet (834px): 264px wheel, 24px bottom margin
- [ ] Desktop (1440px): 232px wheel, 32px bottom margin

### States
- [ ] MENU button shows "MENU" by default
- [ ] MENU button shows "✕" when modal open
- [ ] PLAY button shows play/pause based on state
- [ ] Cart badge shows/hides based on cart count
- [ ] Touch indicator appears/disappears correctly

### Interactions
- [ ] Buttons have hover states
- [ ] Buttons have active states
- [ ] Center button scales on press
- [ ] Touch indicator follows touch point
- [ ] Badge animates on count change

### Accessibility
- [ ] Focus outlines visible
- [ ] Touch targets meet 44×44px minimum
- [ ] ARIA labels present
- [ ] Keyboard navigation works

---

## Success Criteria

The click wheel design is implemented correctly when:

- ✅ Dimensions match Figma exactly
- ✅ Colors match design tokens
- ✅ All buttons positioned correctly
- ✅ Cart badge displays and animates
- ✅ Touch indicator appears and follows touch
- ✅ Shadows render correctly
- ✅ Responsive on all breakpoints
- ✅ All states display correctly
- ✅ Accessible focus styles present
- ✅ All visual tests pass
