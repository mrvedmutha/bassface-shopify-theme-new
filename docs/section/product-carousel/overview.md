# Product Carousel Section - Overview

## Purpose

The product carousel is the centerpiece of the Bassface homepage, providing an immersive horizontal scrolling experience inspired by the iPod interface. It displays the 20 most recent products in a single horizontal row, with the centered product highlighted and enlarged.

---

## Core Functionality

### Product Display
- **Quantity**: 20 most recent products from the Shopify store
- **Layout**: Single horizontal row (no grid, no wrapping)
- **Sorting**: Latest products first (most recent uploads)
- **Images**: Transparent WebP product images on cream background
- **Aspect Ratio**: 1:1 (square)

### Center Product Highlighting
- **Active Product**: The product closest to the center of the viewport
- **Visual Treatment**: Scaled up (1.15-1.2x larger than adjacent products)
- **State Tracking**: Current centered product is tracked in global state
- **Header Sync**: Centered product's title displays in header

### Horizontal Scrolling
- **Direction**: Left to right (horizontal only, no vertical scroll)
- **Behavior**: Smooth, continuous scrolling
- **Snap-to-Center**: When scrolling stops, nearest product snaps to center
- **Infinite Scroll**: No (fixed 20 products, scrollable from first to last)

---

## Scroll Methods

The carousel supports **5 different scroll methods**, all synchronized:

### 1. Mouse Wheel Scroll
- **Input**: Mouse wheel up/down
- **Behavior**: Scrolls carousel horizontally
- **Speed**: Based on scroll velocity (fast scroll = fast movement)
- **Platform**: Desktop only

### 2. Swipe Gesture
- **Input**: Touch drag on mobile/tablet
- **Behavior**: Drag to scroll, release to snap
- **Momentum**: Continues scrolling after release (inertia)
- **Platform**: Mobile and tablet (touch devices)

### 3. Click Wheel PREV/NEXT Buttons
- **Input**: Click PREV (left) or NEXT (right) button on click wheel
- **Behavior**: Scroll one product at a time
- **Animation**: Smooth scroll to next/previous product
- **Snap**: Always snaps to center after scroll
- **Platform**: All devices

### 4. Touch Wheel Rotation
- **Input**: Press and hold on click wheel outer ring, then rotate finger/mouse
- **Behavior**: Circular rotation controls scroll direction and speed
- **Clockwise**: Scrolls products left to right
- **Counter-clockwise**: Scrolls products right to left
- **Speed**: Based on rotation velocity (fast rotation = fast scroll)
- **Visual Feedback**: Semi-transparent circle indicator shows touch point
- **Platform**: All devices (optimized for touch)

### 5. Free Scroll/Drag
- **Input**: Click and drag on carousel (desktop)
- **Behavior**: Direct manipulation of carousel position
- **Release**: Snaps to nearest product center
- **Platform**: Desktop (mouse drag)

---

## Snap-to-Center Behavior

### When Snap Occurs
- User stops scrolling (any method)
- User releases touch/mouse
- Scroll momentum ends
- Click wheel PREV/NEXT button pressed

### Snap Animation
- **Duration**: 300-500ms
- **Easing**: Ease-out (smooth deceleration)
- **Target**: Nearest product to viewport center
- **Result**: Product perfectly centered in viewport

### Why Snap?
- Ensures there's always a "current" product
- Provides clear visual focus
- Enables header to display correct product title
- Improves user experience (no ambiguity)

---

## Product Change Detection

### Detection Method
The carousel uses **Intersection Observer API** to detect which product is centered:

1. **Observer Setup**: Each product card is observed
2. **Threshold**: Product is "centered" when >50% visible in center zone
3. **Event Emission**: When centered product changes, emit `product:changed` event
4. **State Update**: Update `Bassface.state.currentProductHandle`
5. **Header Update**: Header listens for event and updates product title

### Center Zone
```
Viewport Width: 1440px
Center Zone: 600px wide (centered)
Left Edge: 420px from left
Right Edge: 1020px from left

Product is "centered" when its center point is within this zone.
```

### Debouncing
- Product change events are debounced to prevent rapid firing
- Max 10 events per second (100ms debounce)
- Prevents header from flickering during fast scrolls

---

## Product Card Structure

Each product card contains:

### Image
- **Source**: `product.featured_image`
- **Format**: WebP (preferred) or PNG
- **Background**: Transparent
- **Object Fit**: Contain (show full product)
- **Lazy Loading**: Yes (images load as they enter viewport)

### Product Title (Hidden)
- Not displayed on card (shown in header instead)
- Stored in `data-product-title` attribute
- Used for accessibility and state management

### Product Handle
- Stored in `data-product-handle` attribute
- Used for modal opening and state tracking

### Product Type
- Stored in `data-product-type` attribute
- Used for badge display (future enhancement)

---

## Responsive Behavior

### Desktop (1440px)
- **Center Product**: 600px × 600px
- **Adjacent Products**: 300px × 300px
- **Visible Products**: 1 center + 4-6 adjacent (2-3 on each side)
- **Gap**: 40px between products
- **Scale**: Center product at 1.0x, adjacent at ~0.5x

### Tablet (834px)
- **Center Product**: 500px × 500px
- **Adjacent Products**: 250px × 250px
- **Visible Products**: 1 center + 2-4 adjacent
- **Gap**: 30px between products
- **Scale**: Center product at 1.0x, adjacent at ~0.5x

### Mobile (440px)
- **Center Product**: 300px × 300px
- **Adjacent Products**: 150px × 150px
- **Visible Products**: 1 center + 2 adjacent (1 on each side, partial)
- **Gap**: 20px between products
- **Scale**: Center product at 1.0x, adjacent at ~0.5x

**Note**: Exact sizes should match Figma designs in `shopify-components-folder/`.

---

## User Interactions

### Product Selection
- **Action**: Click center button on click wheel
- **Result**: Opens product modal with details
- **Modal Content**: Product image, title, description, size selector, add to cart
- **URL**: Updates to `/#product-handle` (hash-based routing)

### Product Navigation
- **PREV Button**: Scroll to previous product
- **NEXT Button**: Scroll to next product
- **Mouse Wheel**: Scroll freely through products
- **Swipe**: Drag to scroll on touch devices
- **Touch Wheel**: Rotate to scroll

### Boundary Behavior
- **First Product**: Cannot scroll further left (hard stop)
- **Last Product**: Cannot scroll further right (hard stop)
- **No Infinite Loop**: Carousel does not wrap around

---

## Integration Points

### With Header
- **Event**: Emits `product:changed` when centered product changes
- **Data**: Sends `{ title, handle, type, index }`
- **Result**: Header updates product title

### With Click Wheel
- **PREV Button**: Listens for `carousel:prev` event
- **NEXT Button**: Listens for `carousel:next` event
- **CENTER Button**: Listens for `carousel:select` event
- **Touch Wheel**: Listens for `carousel:rotate` event

### With State Manager
- **Reads**: `Bassface.state.products` (array of product data)
- **Writes**: `Bassface.state.currentProductIndex`
- **Writes**: `Bassface.state.currentProductHandle`
- **Emits**: `product:changed` event

### With Product Modal
- **Trigger**: Center button click opens modal
- **Data**: Passes current product handle to modal
- **Modal**: Fetches product details via Section Rendering API

---

## Performance Considerations

### Lazy Loading
- **Images**: Load only when entering viewport (Intersection Observer)
- **Priority**: Center product loads first (eager loading)
- **Adjacent**: Load as user scrolls (lazy loading)

### Smooth Scrolling
- **Method**: CSS `scroll-behavior: smooth` or JavaScript smooth scroll
- **GPU Acceleration**: Use CSS transforms for scaling
- **60fps Target**: Ensure animations run at 60fps

### Debouncing
- **Product Change**: Debounce to 100ms (max 10 events/second)
- **Scroll Events**: Use `requestAnimationFrame` for scroll handling
- **Resize Events**: Debounce to 250ms

### Memory Management
- **Event Listeners**: Clean up on component unmount
- **Intersection Observers**: Disconnect when not needed
- **Image Loading**: Cancel pending loads when scrolling fast

---

## Accessibility

### Keyboard Navigation
- **Tab**: Focus on carousel container
- **Arrow Left**: Scroll to previous product
- **Arrow Right**: Scroll to next product
- **Enter**: Open product modal (if centered product focused)

### Screen Readers
- **Carousel Label**: `aria-label="Product carousel"`
- **Product Cards**: `aria-label="Product: [title]"`
- **Current Product**: `aria-current="true"` on centered product
- **Live Region**: Announce product changes

### Focus Management
- **Visible Focus**: Clear focus outline on carousel
- **Focus Trap**: When modal opens, trap focus inside modal
- **Focus Return**: Return focus to carousel when modal closes

---

## Technical Requirements

### Browser Support
- **Modern Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Intersection Observer**: Required (polyfill if needed)
- **CSS Transforms**: Required for smooth animations
- **Touch Events**: Required for mobile/tablet

### Performance Targets
- **First Contentful Paint**: < 2 seconds
- **Time to Interactive**: < 3 seconds
- **Scroll Performance**: 60fps (no jank)
- **Image Load Time**: < 1 second per image

### Data Requirements
- **Product Count**: Exactly 20 products
- **Product Data**: Title, handle, featured_image, type
- **Image Format**: WebP (preferred) or PNG
- **Image Size**: 1000×1000px minimum

---

## Edge Cases

### Less Than 20 Products
- **Behavior**: Display all available products
- **Layout**: Center products in viewport
- **Scroll**: Disable if all products fit in viewport

### No Products
- **Behavior**: Show empty state message
- **Message**: "No products available"
- **Action**: Link to admin to add products

### Image Load Failure
- **Behavior**: Show placeholder image
- **Placeholder**: Gray square with product icon
- **Retry**: Attempt to reload image on user interaction

### Slow Network
- **Behavior**: Show loading skeleton
- **Progressive**: Load center product first, then adjacent
- **Feedback**: Show loading indicator

---

## Future Enhancements

### 1. Product Filtering
- Filter by collection, type, or tag
- Update carousel dynamically without page reload

### 2. Product Search
- Search products within carousel
- Scroll to matching product

### 3. Infinite Scroll
- Load more products as user reaches end
- Pagination or infinite loading

### 4. 3D Product Rotation
- Replace static images with 360° product views
- Rotate product on touch wheel rotation

### 5. Product Quick View
- Hover over product to see quick details
- Add to cart without opening modal

---

## Files to Create

- `sections/product-carousel.liquid` - Main carousel section
- `snippets/product-card.liquid` - Individual product card
- `assets/carousel.css` - Carousel-specific styles (or inline)
- `assets/carousel.js` - Scroll logic and interactions (or inline)

---

## Dependencies

### Required
- `snippets/bassface-state.liquid` - State management
- `snippets/icon.liquid` - Placeholder icons
- `snippets/css-variables.liquid` - Design tokens
- Shopify product data (via Liquid)

### Optional
- `sections/product-modal-shell.liquid` - Product modal
- `sections/click-wheel.liquid` - Navigation controls
- Intersection Observer polyfill (for older browsers)

---

## Testing Checklist

### Visual
- [ ] Products display in horizontal row
- [ ] Center product is larger than adjacent
- [ ] Spacing matches Figma designs
- [ ] Images load correctly
- [ ] Transparent backgrounds work

### Functional
- [ ] Mouse wheel scrolls carousel
- [ ] Swipe gesture works on mobile
- [ ] PREV/NEXT buttons scroll one product
- [ ] Touch wheel rotation scrolls carousel
- [ ] Snap-to-center works after scrolling
- [ ] Product change detection works
- [ ] Header updates when product changes

### Responsive
- [ ] Mobile: Correct sizes and spacing
- [ ] Tablet: Correct sizes and spacing
- [ ] Desktop: Correct sizes and spacing
- [ ] Resize: Carousel adapts correctly

### Performance
- [ ] Scrolling is smooth (60fps)
- [ ] Images lazy load
- [ ] No memory leaks
- [ ] Debouncing prevents excessive events

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader announces products
- [ ] Focus visible on carousel
- [ ] ARIA labels present

### Edge Cases
- [ ] Less than 20 products handled
- [ ] No products shows empty state
- [ ] Image load failure shows placeholder
- [ ] Slow network shows loading state

---

## Success Criteria

The product carousel is complete when:

- ✅ 20 most recent products display horizontally
- ✅ Center product is highlighted (larger scale)
- ✅ All 5 scroll methods work correctly
- ✅ Snap-to-center works smoothly
- ✅ Product change detection is accurate
- ✅ Header updates when product changes
- ✅ Click wheel integration works
- ✅ Responsive on all breakpoints
- ✅ Performance is smooth (60fps)
- ✅ Accessible to keyboard and screen readers
- ✅ All tests pass
