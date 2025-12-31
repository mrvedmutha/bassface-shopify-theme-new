# Product Carousel Section - Design Specifications

## Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  [300px] [300px] [600px CENTER] [300px] [300px]                │
│                                                                 │
│  ←────────────── Horizontal Scroll ──────────────→             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dimensions

### Desktop (1440px)

| Element | Width | Height | Scale | Notes |
|---------|-------|--------|-------|-------|
| Carousel Container | 1440px | 904px | - | Full viewport width, below header |
| Center Product Card | 600px | 600px | 1.0x | Active/focused product |
| Adjacent Product Card | 300px | 300px | 0.5x | Products on left/right of center |
| Product Image | 100% | 100% | - | Fills card, object-fit: contain |
| Gap Between Cards | 40px | - | - | Horizontal spacing |

**Visible Products**: 1 center + 4-6 adjacent (approximately 2-3 on each side)

**Carousel Track Width**:
```
Track width = (20 products × 300px) + (19 gaps × 40px) = 6760px
```

### Tablet (834px)

| Element | Width | Height | Scale | Notes |
|---------|-------|--------|-------|-------|
| Carousel Container | 834px | 734px | - | Full viewport width |
| Center Product Card | 500px | 500px | 1.0x | Active/focused product |
| Adjacent Product Card | 250px | 250px | 0.5x | Products on left/right |
| Product Image | 100% | 100% | - | Fills card |
| Gap Between Cards | 30px | - | - | Horizontal spacing |

**Visible Products**: 1 center + 2-4 adjacent

**Carousel Track Width**:
```
Track width = (20 products × 250px) + (19 gaps × 30px) = 5570px
```

### Mobile (440px)

| Element | Width | Height | Scale | Notes |
|---------|-------|--------|-------|-------|
| Carousel Container | 440px | 520px | - | Full viewport width |
| Center Product Card | 300px | 300px | 1.0x | Active/focused product |
| Adjacent Product Card | 150px | 150px | 0.5x | Partial visibility |
| Product Image | 100% | 100% | - | Fills card |
| Gap Between Cards | 20px | - | - | Horizontal spacing |

**Visible Products**: 1 center + 2 adjacent (1 on each side, partially visible)

**Carousel Track Width**:
```
Track width = (20 products × 150px) + (19 gaps × 20px) = 3380px
```

---

## Product Card Scaling

### Scale Transition

Products scale smoothly as they approach/leave the center:

```
Distance from center → Scale factor

0px (centered)     → 1.0x (600px)
300px              → 0.75x (450px)
600px              → 0.5x (300px)
900px+             → 0.5x (300px)
```

### Scale Calculation

```javascript
// Pseudo-code for scale calculation
const distanceFromCenter = Math.abs(cardCenter - viewportCenter);
const maxDistance = 600; // Distance at which scale reaches minimum

let scale = 1.0 - (distanceFromCenter / maxDistance) * 0.5;
scale = Math.max(0.5, Math.min(1.0, scale)); // Clamp between 0.5 and 1.0
```

### Scale Animation

- **Duration**: 300ms
- **Easing**: `cubic-bezier(0.33, 1, 0.68, 1)` (ease-out)
- **Property**: `transform: scale()`
- **GPU Acceleration**: Yes (use `will-change: transform`)

---

## Colors

### Background
- **Carousel Container**: `#F3F2EC` (Cream - matches page background)
- **Product Card**: Transparent (no background)
- **Product Image**: Transparent background (WebP/PNG with alpha)

### States
- **Default**: No border, no shadow
- **Centered**: No visual change (scale is the indicator)
- **Hover**: Optional subtle shadow (future enhancement)
- **Loading**: Gray placeholder `#E0E0E0`

---

## Spacing

### Horizontal Spacing

**Desktop**:
- Container padding: 0px (full bleed)
- Card gap: 40px
- First card offset: Calculate to center first product on load
- Last card offset: Calculate to center last product at end

**Tablet**:
- Container padding: 0px
- Card gap: 30px
- First/last card offset: Calculated

**Mobile**:
- Container padding: 0px
- Card gap: 20px
- First/last card offset: Calculated

### Vertical Spacing

**Desktop**:
- Top margin: 0px (directly below header)
- Bottom margin: `calc(var(--wheel-size) + var(--wheel-margin) + 40px)`
  - Ensures carousel doesn't overlap click wheel
  - Example: 232px + 32px + 40px = 304px

**Tablet**:
- Top margin: 0px
- Bottom margin: `calc(264px + 24px + 40px)` = 328px

**Mobile**:
- Top margin: 0px
- Bottom margin: `calc(232px + 20px + 40px)` = 292px

---

## Product Card Design

### Card Structure

```html
<div class="product-card" data-product-card>
  <div class="product-card__image-wrapper">
    <img class="product-card__image" src="..." alt="...">
  </div>
</div>
```

### Card Styles

```css
.product-card {
  width: 300px; /* Base size (adjacent) */
  height: 300px;
  flex-shrink: 0;
  transform: scale(0.5);
  transition: transform 300ms cubic-bezier(0.33, 1, 0.68, 1);
  will-change: transform;
}

.product-card--centered {
  transform: scale(1.0);
}

.product-card__image-wrapper {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px; /* Internal padding for breathing room */
}

.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: center;
}
```

---

## Carousel Container

### Container Styles

```css
.product-carousel {
  position: relative;
  width: 100%;
  height: 904px; /* Desktop */
  overflow: hidden; /* Hide scrollbar */
  background: var(--color-background);
  z-index: var(--z-carousel, 10);
}

.product-carousel__track {
  display: flex;
  gap: 40px; /* Desktop */
  height: 100%;
  align-items: center;
  padding: 0 calc(50vw - 300px); /* Center first product */
  overflow-x: auto;
  overflow-y: hidden;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch; /* iOS momentum scrolling */
}

/* Hide scrollbar */
.product-carousel__track::-webkit-scrollbar {
  display: none;
}

.product-carousel__track {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
```

### Scroll Snap

```css
.product-card {
  scroll-snap-align: center;
  scroll-snap-stop: always;
}
```

**Note**: Scroll snap ensures products snap to center when scrolling stops.

---

## Responsive Breakpoints

### Mobile (Default)

```css
.product-carousel {
  height: 520px;
}

.product-carousel__track {
  gap: 20px;
  padding: 0 calc(50vw - 150px);
}

.product-card {
  width: 150px;
  height: 150px;
}

.product-card--centered {
  transform: scale(2.0); /* 150px × 2.0 = 300px */
}
```

### Tablet (834px+)

```css
@media (min-width: 834px) {
  .product-carousel {
    height: 734px;
  }

  .product-carousel__track {
    gap: 30px;
    padding: 0 calc(50vw - 250px);
  }

  .product-card {
    width: 250px;
    height: 250px;
  }

  .product-card--centered {
    transform: scale(2.0); /* 250px × 2.0 = 500px */
  }
}
```

### Desktop (1440px+)

```css
@media (min-width: 1440px) {
  .product-carousel {
    height: 904px;
  }

  .product-carousel__track {
    gap: 40px;
    padding: 0 calc(50vw - 300px);
  }

  .product-card {
    width: 300px;
    height: 300px;
  }

  .product-card--centered {
    transform: scale(2.0); /* 300px × 2.0 = 600px */
  }
}
```

---

## Scroll Behavior

### Smooth Scrolling

```css
.product-carousel__track {
  scroll-behavior: smooth;
}
```

**Alternative**: Use JavaScript for more control over scroll animation:

```javascript
element.scrollTo({
  left: targetPosition,
  behavior: 'smooth'
});
```

### Scroll Snap

```css
.product-carousel__track {
  scroll-snap-type: x mandatory;
}

.product-card {
  scroll-snap-align: center;
  scroll-snap-stop: always;
}
```

**Behavior**: When user stops scrolling, carousel snaps to nearest product center.

---

## Touch Wheel Rotation Indicator

### Visual Design

When user presses and holds on the click wheel, a semi-transparent circle appears:

```css
.touch-wheel-indicator {
  position: absolute;
  width: 48px;
  height: 48px;
  background: rgba(243, 242, 236, 0.3);
  border-radius: 50%;
  pointer-events: none;
  opacity: 0;
  transition: opacity 150ms ease-out;
}

.touch-wheel-indicator--active {
  opacity: 1;
}
```

**Position**: Dynamically positioned on the click wheel outer ring at the touch point.

**Color**: `rgba(243, 242, 236, 0.3)` (30% opacity cream)

**Size**: 48px diameter (desktop), 40px (tablet), 36px (mobile)

---

## Loading States

### Skeleton Loader

While products are loading, show skeleton placeholders:

```css
.product-card--loading {
  background: linear-gradient(
    90deg,
    #E0E0E0 25%,
    #F0F0F0 50%,
    #E0E0E0 75%
  );
  background-size: 200% 100%;
  animation: skeleton-loading 1.5s ease-in-out infinite;
}

@keyframes skeleton-loading {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}
```

### Loading Spinner

For center product (priority load):

```css
.product-card__spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #E0E0E0;
  border-top-color: #E62727;
  border-radius: 50%;
  animation: spinner-rotate 0.8s linear infinite;
}

@keyframes spinner-rotate {
  to {
    transform: rotate(360deg);
  }
}
```

---

## Error States

### Image Load Failure

```css
.product-card__placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #F0F0F0;
  color: #999999;
}

.product-card__placeholder-icon {
  width: 64px;
  height: 64px;
  margin-bottom: 12px;
  opacity: 0.5;
}

.product-card__placeholder-text {
  font-size: 14px;
  font-weight: 500;
}
```

---

## Animations

### Scale Transition

```css
.product-card {
  transition: transform 300ms cubic-bezier(0.33, 1, 0.68, 1);
}
```

**Timing**: 300ms
**Easing**: Ease-out (smooth deceleration)
**Property**: `transform: scale()`

### Scroll Animation

**Native Smooth Scroll**:
```css
scroll-behavior: smooth;
```

**JavaScript Smooth Scroll** (more control):
```javascript
element.scrollTo({
  left: targetPosition,
  behavior: 'smooth'
});
```

**Duration**: ~500ms (browser default)

### Snap Animation

**Native Scroll Snap**:
```css
scroll-snap-type: x mandatory;
scroll-snap-align: center;
```

**Duration**: ~300ms (browser default)
**Easing**: Browser default (usually ease-out)

---

## Z-Index Layering

```css
.product-carousel {
  z-index: 10; /* var(--z-carousel) */
}

.product-card {
  z-index: 1;
}

.product-card--centered {
  z-index: 2; /* Slightly higher to ensure it's on top */
}
```

**Layer Order**:
- Click wheel: 300
- Menu overlay: 200
- Header: 100
- **Carousel: 10** ← This component
- Background: 1

---

## Accessibility

### Focus Styles

```css
.product-card:focus {
  outline: 3px solid #E62727;
  outline-offset: 4px;
}

.product-card:focus-visible {
  outline: 3px solid #E62727;
  outline-offset: 4px;
}

/* Hide outline for mouse users */
.product-card:focus:not(:focus-visible) {
  outline: none;
}
```

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  .product-carousel__track {
    scroll-behavior: auto;
  }

  .product-card {
    transition: none;
  }

  .product-card--loading {
    animation: none;
  }
}
```

---

## Performance Optimizations

### GPU Acceleration

```css
.product-card {
  will-change: transform;
  transform: translateZ(0); /* Force GPU layer */
}
```

**Note**: Use `will-change` sparingly, only on elements that will animate.

### Image Optimization

```css
.product-card__image {
  image-rendering: -webkit-optimize-contrast;
  image-rendering: crisp-edges;
}
```

### Lazy Loading

```html
<img loading="lazy" src="..." alt="...">
```

**Exception**: Center product should use `loading="eager"` for immediate load.

---

## Design Tokens Reference

```css
/* Colors */
--color-background: #F3F2EC;
--color-primary: #E62727;

/* Spacing */
--space-4: 16px;
--space-5: 20px;
--space-6: 24px;
--space-8: 32px;
--space-10: 40px;

/* Carousel Specific */
--carousel-gap-mobile: 20px;
--carousel-gap-tablet: 30px;
--carousel-gap-desktop: 40px;

--card-size-mobile: 150px;
--card-size-tablet: 250px;
--card-size-desktop: 300px;

--card-scale-center: 2.0;
--card-scale-adjacent: 1.0;

/* Transitions */
--duration-normal: 300ms;
--duration-slow: 500ms;
--ease-out: cubic-bezier(0.33, 1, 0.68, 1);

/* Z-Index */
--z-carousel: 10;
```

---

## Figma Design Reference

Refer to these files in `shopify-components-folder/`:
- `homepage-desktop/homepage-desktop.png` - Desktop carousel layout
- `homepage-desktop/homepage-desktop.css` - Extracted CSS values
- `homepage-tablet/homepage-tablet.png` - Tablet carousel layout
- `homepage-tablet/homepage-tablet.css` - Extracted CSS values
- `homepage-mobile/homepage-mobile.png` - Mobile carousel layout
- `homepage-mobile/homepage-mobile.css` - Extracted CSS values

**Important**: Match the Figma designs exactly. Measurements in this document are extracted from the Figma CSS exports.

---

## Visual States Summary

| State | Scale | Opacity | Border | Shadow | Notes |
|-------|-------|---------|--------|--------|-------|
| Adjacent | 0.5x | 1.0 | None | None | Default state |
| Centered | 1.0x | 1.0 | None | None | Active product |
| Loading | 0.5x/1.0x | 1.0 | None | None | Skeleton animation |
| Error | 0.5x/1.0x | 1.0 | None | None | Placeholder icon |
| Focus | Current | 1.0 | 3px red | None | Keyboard focus |

---

## Browser Compatibility

### CSS Features
- **Flexbox**: All modern browsers ✓
- **CSS Transforms**: All modern browsers ✓
- **CSS Transitions**: All modern browsers ✓
- **Scroll Snap**: All modern browsers ✓ (IE11 not supported)
- **CSS Custom Properties**: All modern browsers ✓

### JavaScript Features
- **Intersection Observer**: All modern browsers ✓ (polyfill available)
- **Scroll APIs**: All modern browsers ✓
- **Touch Events**: All modern browsers ✓

---

## Implementation Notes

### Centering First Product

To center the first product on page load:

```css
.product-carousel__track {
  padding-left: calc(50vw - 300px); /* Desktop */
  padding-right: calc(50vw - 300px);
}
```

**Calculation**:
```
Viewport width: 1440px
Half viewport: 720px
Half card width: 300px
Padding needed: 720px - 300px = 420px
```

### Smooth Scaling

Use CSS transforms for smooth scaling:

```css
.product-card {
  transform: scale(0.5);
  transform-origin: center center;
}
```

**Why**: Transforms are GPU-accelerated and don't trigger layout reflows.

### Scroll Performance

Use `requestAnimationFrame` for scroll event handling:

```javascript
let ticking = false;

function handleScroll() {
  if (!ticking) {
    window.requestAnimationFrame(() => {
      updateProductScales();
      detectCenteredProduct();
      ticking = false;
    });
    ticking = true;
  }
}

carousel.addEventListener('scroll', handleScroll);
```

---

## Testing Checklist

### Visual
- [ ] Products display in horizontal row
- [ ] Center product is 2x larger than adjacent
- [ ] Spacing matches Figma (40px/30px/20px gaps)
- [ ] First product centered on load
- [ ] Last product can be centered at end
- [ ] Transparent product images work
- [ ] Loading skeletons display correctly
- [ ] Error placeholders display correctly

### Responsive
- [ ] Mobile (440px): 150px cards, 20px gaps, 300px center
- [ ] Tablet (834px): 250px cards, 30px gaps, 500px center
- [ ] Desktop (1440px): 300px cards, 40px gaps, 600px center
- [ ] Resize: Carousel adapts smoothly

### Animation
- [ ] Scale transition is smooth (300ms)
- [ ] Scroll is smooth (no jank)
- [ ] Snap-to-center works correctly
- [ ] Touch wheel indicator appears/disappears
- [ ] Loading skeleton animates

### Accessibility
- [ ] Focus outline visible
- [ ] Reduced motion respected
- [ ] High contrast mode works

### Performance
- [ ] Scrolling at 60fps
- [ ] Images lazy load
- [ ] GPU acceleration active
- [ ] No layout thrashing

---

## Success Criteria

The carousel design is implemented correctly when:

- ✅ Layout matches Figma designs exactly
- ✅ Center product is 2x size of adjacent products
- ✅ Spacing and gaps are correct for each breakpoint
- ✅ Smooth scaling animation (300ms ease-out)
- ✅ Smooth scrolling with snap-to-center
- ✅ Responsive on mobile, tablet, desktop
- ✅ Loading and error states display correctly
- ✅ Accessible focus styles present
- ✅ Performance is smooth (60fps)
- ✅ All visual tests pass
