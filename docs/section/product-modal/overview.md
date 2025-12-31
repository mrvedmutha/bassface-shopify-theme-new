# Product Modal Section - Overview

## Purpose

The product modal displays detailed product information in an overlay without navigating away from the homepage. It uses the AppShell pattern with hash-based routing, allowing users to view product details, select variants, and add to cart while maintaining the immersive carousel experience.

---

## Visual Design

### Modal Structure
1. **Backdrop**: Blurred product image as background
2. **Content Card**: White/cream card with product details
3. **Click Wheel**: Remains visible (MENU becomes X to close)

### Content Card Elements
- Product title and badge
- Large product image
- Collapsible description
- Size/variant selector
- Add to cart button with price

---

## Opening the Modal

### Triggers
- Click CENTER button on click wheel
- Click on centered product card
- Direct URL with hash (e.g., `/#product-handle`)

### URL Behavior
- Opens: URL changes to `/#product-handle`
- Closes: URL changes to `/` (hash removed)
- Browser back: Closes modal

---

## Closing the Modal

### Triggers
- Click X button (MENU becomes X)
- Click backdrop
- Press Escape key
- Browser back button

---

## States

### Loading State
- Backdrop visible with blur
- Loading spinner in content area
- Fetching product section via AJAX

### Loaded State
- Product content displayed
- All interactions enabled

### Error State
- Error message displayed
- Retry button or auto-close

---

## Responsive Behavior

| Breakpoint | Card Width | Card Max-Height |
|------------|------------|-----------------|
| Mobile | 100% - 32px | 70vh |
| Tablet | 500px | 75vh |
| Desktop | 500px | 80vh |

---

## Integration Points

### With Click Wheel
- CENTER button opens modal
- MENU button (X) closes modal

### With Carousel
- Gets current product handle
- Modal shows selected product

### With State Manager
- `Bassface.state.modalOpen`
- `Bassface.state.currentProductHandle`

### With Cart
- Add to cart functionality
- Updates cart count on success

---

## Success Criteria

- ✅ Modal opens without page reload
- ✅ Hash-based routing works
- ✅ Product content loads via AJAX
- ✅ Backdrop shows blurred image
- ✅ Add to cart works
- ✅ Closes via multiple methods
- ✅ Accessible and responsive
