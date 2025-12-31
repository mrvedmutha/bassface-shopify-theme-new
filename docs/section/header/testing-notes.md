# Testing Notes for iPod Header

## Files Created/Modified

### Created
- `sections/ipod-header.liquid` - Main header section
- `snippets/bassface-state.liquid` - State manager
- `snippets/icon.liquid` - SVG icon renderer

### Modified
- `snippets/css-variables.liquid` - Added Bassface design tokens
- `layout/theme.liquid` - Added bassface-state.liquid render

---

## What to Test

### Visual Tests
- [ ] Logo displays on left side of header
- [ ] Badge displays with black background and cream text
- [ ] Product title displays next to badge
- [ ] Header background is cream (#F3F2EC)
- [ ] Spacing matches design specs (16px mobile, 24px tablet, 40px desktop margins)

### Functional Tests
- [ ] Logo links to homepage (routes.root_url)
- [ ] Product title updates when `Bassface.emit('product:changed', {title, handle})` is called
- [ ] Marquee activates when title text exceeds container width
- [ ] Marquee scrolls smoothly from right to left
- [ ] Marquee pauses on hover
- [ ] Title updates are debounced (no flickering on rapid changes)

### Responsive Tests
- [ ] Mobile (440px): Header height 80px, logo 180x58px
- [ ] Tablet (834px): Header height 100px, logo 220x70px
- [ ] Desktop (1440px): Header height 120px, logo 248x80px
- [ ] Marquee recalculates on window resize

### Accessibility Tests
- [ ] Logo has alt text via aria-label
- [ ] Header has role="banner"
- [ ] Marquee respects prefers-reduced-motion
- [ ] Color contrast passes WCAG AA (badge text)

### Edge Cases
- [ ] Very long product title (50+ characters) - marquee should activate
- [ ] Very short product title (5 characters) - no marquee
- [ ] No logo uploaded - fallback SVG displays
- [ ] Empty product title - fallback text shows

---

## How to Test Product Title Updates

Since the carousel is not yet implemented, test manually in browser console:

```javascript
// Test title update
Bassface.emit('product:changed', {
  title: 'HARDWELL T-SHIRT',
  handle: 'hardwell-t-shirt',
  type: 'Merch'
});

// Test long title (should trigger marquee)
Bassface.emit('product:changed', {
  title: 'SUPER LONG PRODUCT TITLE THAT SHOULD DEFINITELY TRIGGER THE MARQUEE ANIMATION',
  handle: 'long-title-product',
  type: 'Merch'
});

// Test short title (no marquee)
Bassface.emit('product:changed', {
  title: 'Cap',
  handle: 'cap',
  type: 'Merch'
});
```

---

## Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)
