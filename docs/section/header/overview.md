# Header Section - Overview

## Purpose

The header section serves as the primary navigation and product information display for the Bassface theme homepage. It provides brand identity through the logo and dynamically displays the currently centered product's information.

---

## Components

The header consists of three main elements:

### 1. Logo (Left Side)
- **Bassface logo** with black burst icon
- Fixed position on the left side
- Clickable link to homepage
- Dimensions: 248px × 80px (desktop)

### 2. Badge (Right Side)
- Black rectangular badge with rounded corners
- Displays product category
- **Current implementation**: Static "MERCH" text
- **Future**: Dynamic product type/collection

### 3. Product Title (Right Side)
- Displays the title of the currently centered product in the carousel
- **Dynamic**: Updates automatically when user navigates through products
- **Marquee animation**: If title exceeds available width, it scrolls horizontally
- Positioned next to the badge

---

## Behavior

### Static Positioning
- The header does **NOT scroll** on the homepage
- Fixed at the top of the viewport
- No vertical scrolling on homepage (horizontal carousel only)
- **Note**: On other pages (About, Contact, etc.), header will be sticky - but that's a future implementation

### Dynamic Product Title Updates

The product title updates in real-time when:
1. User clicks **PREV** button on click wheel → Shows previous product title
2. User clicks **NEXT** button on click wheel → Shows next product title
3. User scrolls carousel with **mouse wheel** → Shows centered product title
4. User uses **swipe gesture** → Shows centered product title
5. User uses **touch wheel rotation** → Shows centered product title
6. Carousel **snaps to center** after scrolling stops → Shows centered product title

**Rule**: Whatever product is centered in the carousel = that product's title displays in the header.

### Marquee Animation

When the product title text is too long to fit within the available width:

1. **Trigger**: Automatically activates when text width > container width
2. **Animation**: Text scrolls from right to left (0% to 100%)
3. **Completion**: When text fully moves beyond viewport (100%), it restarts from 0%
4. **Loop**: Continuous loop with no pause/delay
5. **Speed**: Smooth, readable pace (approximately 3-5 seconds for full scroll)

**Example**:
```
Container width: 300px
Text width: 500px
→ Marquee activates
→ Text scrolls left until fully out of view
→ Restarts from beginning
→ Repeats continuously
```

---

## User Interactions

### Logo Click
- Clicking the logo returns user to homepage
- Standard e-commerce behavior

### Badge
- Currently non-interactive (static display)
- Future: May link to collection/category page

### Product Title
- Currently non-interactive (display only)
- Future: May link to product page or trigger modal

---

## Responsive Behavior

The header maintains the same layout across all breakpoints:

| Breakpoint | Logo Size | Badge Size | Title Width | Header Height |
|------------|-----------|------------|-------------|---------------|
| Mobile (440px) | 180px × 58px | 90px × 30px | ~150px | 48px |
| Tablet (834px) | 220px × 70px | 100px × 34px | ~250px | 56px |
| Desktop (1440px) | 248px × 80px | 116px × 37px | ~350px | 64px |

**Note**: Exact sizes should match the Figma designs provided in `shopify-components-folder/`.

---

## Integration Points

### With Product Carousel
- Listens for `product:changed` event from carousel
- Updates product title when centered product changes
- Receives product data (title, type, handle)

### With Click Wheel
- Listens for `carousel:prev` and `carousel:next` events
- Triggers product title update after carousel scrolls

### With State Manager
- Reads `Bassface.state.currentProductHandle` to get current product
- Subscribes to state changes via `Bassface.on('product:changed', callback)`

---

## Technical Requirements

### Performance
- Marquee animation must be smooth (60fps)
- Use CSS transforms for animation (not JavaScript)
- Debounce product title updates (max 1 update per 100ms)

### Accessibility
- Logo must have alt text
- Product title must be readable by screen readers
- Marquee should pause on hover (accessibility best practice)

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS animations supported
- JavaScript ES6+ features

---

## Future Enhancements

1. **Dynamic Badge**: Show product type/collection instead of static "MERCH"
2. **Clickable Title**: Link to product page or open modal
3. **Sticky Header**: On other pages (About, Contact), header becomes sticky on scroll
4. **Search Integration**: Add search icon/functionality to header
5. **Cart Icon**: Display cart count in header (currently in menu drawer)

---

## Files to Create

- `sections/ipod-header.liquid` - Main header section
- `snippets/product-title-marquee.liquid` - Marquee animation component
- `assets/header.css` - Header-specific styles (or inline in section)
- `assets/header.js` - Dynamic behavior (or inline in section)

---

## Dependencies

- `snippets/bassface-state.liquid` - State management
- `snippets/icon.liquid` - Logo SVG rendering
- Design tokens from `snippets/css-variables.liquid`
- Product data from Shopify (product.title, product.type)

---

## Testing Checklist

- [ ] Logo displays correctly on all breakpoints
- [ ] Badge displays "MERCH" text
- [ ] Product title updates when carousel changes
- [ ] Marquee activates for long titles
- [ ] Marquee scrolls smoothly without jank
- [ ] Marquee loops continuously
- [ ] Header layout matches Figma designs exactly
- [ ] No layout shift when title changes
- [ ] Accessible to screen readers
- [ ] Works on all target browsers
