# Menu Overlay Section - Overview

## Purpose

The menu overlay is a navigation drawer that appears above the product carousel when the user clicks the MENU button on the click wheel. It provides access to main navigation links, search, and cart functionality in a compact horizontal bar design.

---

## Visual Design

The menu overlay consists of a single horizontal bar with:

### 1. Navigation Links (Left Side)
- **SHOP** - Links to collections/products page (active state on homepage)
- **ABOUT** - Links to about page
- **CONTACT** - Links to contact page

### 2. Utility Icons (Right Side)
- **Search Icon** - Opens search functionality
- **Cart Icon** - Opens cart drawer or links to cart page
- **Cart Badge** - Shows item count when cart has items

---

## Positioning

### Location
- **Position**: Fixed, above the click wheel
- **Alignment**: Horizontally centered
- **Z-Index**: 200 (below click wheel at 300, above carousel at 10)

### Spacing from Click Wheel
```
Bottom of menu = Top of click wheel + gap

Desktop: bottom = wheel_bottom + wheel_size + 16px
         bottom = 32px + 232px + 16px = 280px from viewport bottom

Tablet:  bottom = 24px + 264px + 16px = 304px from viewport bottom

Mobile:  bottom = 20px + 232px + 12px = 264px from viewport bottom
```

---

## States

### Hidden State (Default)
- Menu is not visible
- `Bassface.state.menuOpen = false`
- No DOM changes, just CSS visibility

### Visible State
- Menu slides up or fades in
- `Bassface.state.menuOpen = true`
- Body class: `menu-open`

### Active Link State
- Current page link has cream/light background
- Text color changes to black
- Example: "SHOP" is active on homepage

---

## User Interactions

### Opening the Menu
- **Trigger**: Click MENU button on click wheel
- **Animation**: Slide up from bottom (or fade in)
- **Duration**: 300ms
- **Easing**: Ease-out

### Closing the Menu
- **Triggers**:
  - Click MENU button again
  - Click outside the menu
  - Press Escape key
  - Navigate to a link
- **Animation**: Slide down (or fade out)
- **Duration**: 300ms

### Navigation Links
- **Click**: Navigate to page
- **Hover**: Subtle opacity change
- **Active**: Highlighted background

### Search Icon
- **Click**: Opens search modal or expands search input
- **Future Enhancement**: Inline search with results

### Cart Icon
- **Click**: Opens cart drawer or navigates to cart page
- **Badge**: Shows item count (updates in real-time)

---

## Responsive Behavior

### Desktop (1440px)
- Menu width: Auto (content-based) with max-width
- Padding: 16px 24px
- Gap between items: 16px
- Font size: 16px

### Tablet (834px)
- Menu width: Auto with max-width
- Padding: 14px 20px
- Gap between items: 12px
- Font size: 14px

### Mobile (440px)
- Menu width: Nearly full width (with margins)
- Padding: 12px 16px
- Gap between items: 8px
- Font size: 14px

---

## Integration Points

### With Click Wheel
- **MENU button**: Toggles menu visibility
- **Event**: Listens for `menu:toggled` event

### With State Manager
- **Reads**: `Bassface.state.menuOpen`
- **Writes**: Updates state on open/close
- **Emits**: `menu:toggled` event

### With Cart
- **Badge**: Updates when cart changes
- **Event**: Listens for `cart:updated` event

---

## Accessibility

### Keyboard Navigation
- **Tab**: Focus moves through menu items
- **Enter/Space**: Activate focused item
- **Escape**: Close menu

### Screen Reader
- **Role**: `navigation` with `aria-label`
- **State**: `aria-expanded` on menu container
- **Links**: Proper link text

### Focus Management
- When menu opens, focus moves to first item
- When menu closes, focus returns to MENU button

---

## Animation Details

### Open Animation
```css
@keyframes menu-slide-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### Close Animation
```css
@keyframes menu-slide-down {
  from {
    opacity: 1;
    transform: translateY(0);
  }
  to {
    opacity: 0;
    transform: translateY(20px);
  }
}
```

---

## Edge Cases

### No Cart Items
- Cart badge is hidden
- Cart icon still functional

### Current Page Link
- Link is visually highlighted
- Still clickable (refreshes page)

### Menu Already Open
- Clicking MENU closes it
- State toggles correctly

### Modal Open
- Menu should close when modal opens
- Or: Menu hidden behind modal backdrop

---

## Future Enhancements

1. **Inline Search**: Expand search input within menu bar
2. **Cart Preview**: Hover to see cart contents
3. **Mega Menu**: Dropdown with categories on SHOP hover
4. **User Account**: Add login/account icon
5. **Language Selector**: Multi-language support

---

## Files to Create

- `sections/menu-overlay.liquid` - Main menu section
- `assets/menu-overlay.css` - Styles (or inline)
- `assets/menu-overlay.js` - Interactions (or inline)

---

## Dependencies

### Required
- `snippets/bassface-state.liquid` - State management
- `snippets/icon.liquid` - Search and cart icons
- `snippets/css-variables.liquid` - Design tokens

### Optional
- `sections/click-wheel.liquid` - For MENU button integration
- Cart functionality for badge updates

---

## Testing Checklist

### Visual
- [ ] Menu appears above click wheel
- [ ] Correct spacing from wheel
- [ ] All links visible
- [ ] Active link highlighted
- [ ] Cart badge shows when items in cart

### Functional
- [ ] MENU button opens/closes menu
- [ ] Navigation links work
- [ ] Search icon triggers search
- [ ] Cart icon opens cart
- [ ] Click outside closes menu
- [ ] Escape key closes menu

### Responsive
- [ ] Mobile: Correct sizing and spacing
- [ ] Tablet: Correct sizing and spacing
- [ ] Desktop: Correct sizing and spacing

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader announces menu
- [ ] Focus management correct
- [ ] ARIA attributes present

---

## Success Criteria

The menu overlay is complete when:

- ✅ Menu opens/closes on MENU button click
- ✅ All navigation links work
- ✅ Active page link is highlighted
- ✅ Search and cart icons functional
- ✅ Cart badge updates in real-time
- ✅ Smooth open/close animations
- ✅ Responsive on all breakpoints
- ✅ Accessible via keyboard
- ✅ Proper focus management
- ✅ All tests pass
