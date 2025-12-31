# Test Cases for iPod Header Section

## Setup

- **URL to test**: Shopify preview URL or `http://localhost:9292`
- **Viewport sizes**:
  - Mobile: 440px × 900px
  - Tablet: 834px × 1024px
  - Desktop: 1440px × 900px
- **Files under test**:
  - `sections/ipod-header.liquid`
  - `snippets/bassface-state.liquid`
  - `snippets/icon.liquid`

---

## Visual Tests

### Test 1: Logo displays correctly on left side
**What it tests:** Logo positioning and visibility
**Steps:**
1. Navigate to homepage
2. Locate the header element
3. Find the logo element within header
**Expected:** Logo is visible and positioned on the left side of the header

```javascript
import { test, expect } from '@playwright/test';

test('Logo displays on left side of header', async ({ page }) => {
  await page.goto('/');

  const header = page.locator('header[role="banner"]');
  await expect(header).toBeVisible();

  const logo = header.locator('.header__logo');
  await expect(logo).toBeVisible();

  // Verify logo is on the left side
  const headerBox = await header.boundingBox();
  const logoBox = await logo.boundingBox();

  // Logo should be within left 50% of header
  expect(logoBox.x).toBeLessThan(headerBox.width / 2);
});
```

---

### Test 2: Badge displays with correct styling
**What it tests:** Badge background color and text color
**Steps:**
1. Navigate to homepage
2. Locate the badge element
3. Check background and text colors
**Expected:** Badge has black background (#000000) and cream text (#F3F2EC)

```javascript
test('Badge has correct colors', async ({ page }) => {
  await page.goto('/');

  const badge = page.locator('.header__badge');
  await expect(badge).toBeVisible();

  // Check background color
  const bgColor = await badge.evaluate(el =>
    getComputedStyle(el).backgroundColor
  );
  expect(bgColor).toBe('rgb(0, 0, 0)'); // #000000

  // Check text color
  const textColor = await badge.evaluate(el =>
    getComputedStyle(el).color
  );
  expect(textColor).toBe('rgb(243, 242, 236)'); // #F3F2EC

  // Check badge text content
  await expect(badge).toHaveText('MERCH');
});
```

---

### Test 3: Product title displays next to badge
**What it tests:** Product title positioning relative to badge
**Steps:**
1. Navigate to homepage
2. Locate badge and product title elements
3. Compare their positions
**Expected:** Product title is positioned to the right of the badge

```javascript
test('Product title displays next to badge', async ({ page }) => {
  await page.goto('/');

  const badge = page.locator('.header__badge');
  const title = page.locator('.header__product-title');

  await expect(badge).toBeVisible();
  await expect(title).toBeVisible();

  const badgeBox = await badge.boundingBox();
  const titleBox = await title.boundingBox();

  // Title should be to the right of badge
  expect(titleBox.x).toBeGreaterThan(badgeBox.x + badgeBox.width);
});
```

---

### Test 4: Header background color
**What it tests:** Header background is cream color
**Steps:**
1. Navigate to homepage
2. Check header background color
**Expected:** Background is #F3F2EC (cream)

```javascript
test('Header has cream background', async ({ page }) => {
  await page.goto('/');

  const header = page.locator('header[role="banner"]');

  const bgColor = await header.evaluate(el =>
    getComputedStyle(el).backgroundColor
  );

  expect(bgColor).toBe('rgb(243, 242, 236)'); // #F3F2EC
});
```

---

## Functional Tests

### Test 5: Logo links to homepage
**What it tests:** Logo click navigates to root URL
**Steps:**
1. Navigate to any page
2. Click the logo
3. Verify navigation to homepage
**Expected:** User is redirected to homepage

```javascript
test('Logo links to homepage', async ({ page }) => {
  await page.goto('/collections/all');

  const logoLink = page.locator('.header__logo-link');
  await logoLink.click();

  await expect(page).toHaveURL('/');
});
```

---

### Test 6: Product title updates via Bassface.emit
**What it tests:** Title updates when product:changed event is emitted
**Steps:**
1. Navigate to homepage
2. Emit product:changed event with new title
3. Verify title text updates
**Expected:** Product title displays the new title

```javascript
test('Product title updates on Bassface.emit', async ({ page }) => {
  await page.goto('/');

  const title = page.locator('.header__product-title-text');

  // Emit product change event
  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'HARDWELL T-SHIRT',
      handle: 'hardwell-t-shirt',
      type: 'Merch'
    });
  });

  // Wait for title to update
  await expect(title).toHaveText('HARDWELL T-SHIRT');
});
```

---

### Test 7: Marquee activates on long title
**What it tests:** Marquee animation triggers when text overflows
**Steps:**
1. Navigate to homepage
2. Emit product:changed with very long title
3. Check for marquee class
**Expected:** Marquee animation class is applied

```javascript
test('Marquee activates on long title', async ({ page }) => {
  await page.goto('/');

  const titleContainer = page.locator('.header__product-title');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'SUPER LONG PRODUCT TITLE THAT SHOULD TRIGGER MARQUEE',
      handle: 'long-title',
      type: 'Merch'
    });
  });

  // Wait for marquee class to be applied
  await expect(titleContainer).toHaveClass(/marquee-active/);
});
```

---

### Test 8: Marquee pauses on hover
**What it tests:** Animation pauses when user hovers
**Steps:**
1. Trigger marquee with long title
2. Hover over title
3. Check animation-play-state
**Expected:** Animation is paused

```javascript
test('Marquee pauses on hover', async ({ page }) => {
  await page.goto('/');

  const titleContainer = page.locator('.header__product-title');

  // Trigger marquee
  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'SUPER LONG PRODUCT TITLE THAT SHOULD TRIGGER MARQUEE',
      handle: 'long-title',
      type: 'Merch'
    });
  });

  await titleContainer.hover();

  const playState = await titleContainer.evaluate(el =>
    getComputedStyle(el.querySelector('.header__product-title-text')).animationPlayState
  );

  expect(playState).toBe('paused');
});
```

---

## Responsive Tests

### Test 9: Mobile viewport (440px)
**What it tests:** Header dimensions at mobile breakpoint
**Steps:**
1. Set viewport to 440px width
2. Navigate to homepage
3. Measure header and logo dimensions
**Expected:** Header height 80px, logo 180x58px

```javascript
test('Mobile viewport dimensions', async ({ page }) => {
  await page.setViewportSize({ width: 440, height: 900 });
  await page.goto('/');

  const header = page.locator('header[role="banner"]');
  const logo = page.locator('.header__logo');

  const headerBox = await header.boundingBox();
  const logoBox = await logo.boundingBox();

  expect(headerBox.height).toBe(80);
  expect(logoBox.width).toBeCloseTo(180, 0);
  expect(logoBox.height).toBeCloseTo(58, 0);
});
```

---

### Test 10: Tablet viewport (834px)
**What it tests:** Header dimensions at tablet breakpoint
**Steps:**
1. Set viewport to 834px width
2. Navigate to homepage
3. Measure header and logo dimensions
**Expected:** Header height 100px, logo 220x70px

```javascript
test('Tablet viewport dimensions', async ({ page }) => {
  await page.setViewportSize({ width: 834, height: 1024 });
  await page.goto('/');

  const header = page.locator('header[role="banner"]');
  const logo = page.locator('.header__logo');

  const headerBox = await header.boundingBox();
  const logoBox = await logo.boundingBox();

  expect(headerBox.height).toBe(100);
  expect(logoBox.width).toBeCloseTo(220, 0);
  expect(logoBox.height).toBeCloseTo(70, 0);
});
```

---

### Test 11: Desktop viewport (1440px)
**What it tests:** Header dimensions at desktop breakpoint
**Steps:**
1. Set viewport to 1440px width
2. Navigate to homepage
3. Measure header and logo dimensions
**Expected:** Header height 120px, logo 248x80px

```javascript
test('Desktop viewport dimensions', async ({ page }) => {
  await page.setViewportSize({ width: 1440, height: 900 });
  await page.goto('/');

  const header = page.locator('header[role="banner"]');
  const logo = page.locator('.header__logo');

  const headerBox = await header.boundingBox();
  const logoBox = await logo.boundingBox();

  expect(headerBox.height).toBe(120);
  expect(logoBox.width).toBeCloseTo(248, 0);
  expect(logoBox.height).toBeCloseTo(80, 0);
});
```

---

### Test 12: Marquee recalculates on resize
**What it tests:** Marquee state updates when window resizes
**Steps:**
1. Set desktop viewport with long title (no marquee)
2. Resize to mobile viewport
3. Check if marquee activates
**Expected:** Marquee activates when container shrinks

```javascript
test('Marquee recalculates on resize', async ({ page }) => {
  await page.setViewportSize({ width: 1440, height: 900 });
  await page.goto('/');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'MEDIUM LENGTH TITLE HERE',
      handle: 'medium-title',
      type: 'Merch'
    });
  });

  const titleContainer = page.locator('.header__product-title');

  // Resize to mobile
  await page.setViewportSize({ width: 440, height: 900 });
  await page.waitForTimeout(300);

  // Check marquee activated
  await expect(titleContainer).toHaveClass(/marquee-active/);
});
```

---

## Accessibility Tests

### Test 13: Logo has aria-label
**What it tests:** Logo accessibility for screen readers
**Steps:**
1. Navigate to homepage
2. Check logo for aria-label attribute
**Expected:** Logo has descriptive aria-label

```javascript
test('Logo has aria-label', async ({ page }) => {
  await page.goto('/');

  const logo = page.locator('.header__logo');
  await expect(logo).toHaveAttribute('aria-label', /bassface/i);
});
```

---

### Test 14: Header has banner role
**What it tests:** Header semantic landmark
**Steps:**
1. Navigate to homepage
2. Check header for role attribute
**Expected:** Header has role="banner"

```javascript
test('Header has banner role', async ({ page }) => {
  await page.goto('/');

  const header = page.locator('header[role="banner"]');
  await expect(header).toBeVisible();
});
```

---

### Test 15: Marquee respects prefers-reduced-motion
**What it tests:** Animation disabled for users who prefer reduced motion
**Steps:**
1. Enable reduced motion preference
2. Trigger long title
3. Check animation is disabled
**Expected:** No marquee animation

```javascript
test('Marquee respects prefers-reduced-motion', async ({ page }) => {
  await page.emulateMedia({ reducedMotion: 'reduce' });
  await page.goto('/');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'SUPER LONG PRODUCT TITLE THAT WOULD TRIGGER MARQUEE',
      handle: 'long-title',
      type: 'Merch'
    });
  });

  const titleText = page.locator('.header__product-title-text');
  const animation = await titleText.evaluate(el =>
    getComputedStyle(el).animation
  );

  expect(animation).toMatch(/none/);
});
```

---

### Test 16: Badge color contrast
**What it tests:** Badge text meets WCAG AA contrast ratio
**Steps:**
1. Navigate to homepage
2. Check badge background and text colors
**Expected:** Contrast ratio >= 4.5:1

```javascript
test('Badge meets WCAG AA contrast', async ({ page }) => {
  await page.goto('/');

  const badge = page.locator('.header__badge');

  const colors = await badge.evaluate(el => ({
    bg: getComputedStyle(el).backgroundColor,
    text: getComputedStyle(el).color
  }));

  // #000000 bg with #F3F2EC text = 15.5:1 contrast ratio
  // This passes WCAG AA (4.5:1) and AAA (7:1)
  expect(colors.bg).toBe('rgb(0, 0, 0)');
  expect(colors.text).toBe('rgb(243, 242, 236)');
});
```

---

## Edge Case Tests

### Test 17: Very long product title
**What it tests:** Marquee activates for 50+ character titles
**Steps:**
1. Navigate to homepage
2. Emit very long title
3. Check marquee activates
**Expected:** Marquee animation is active

```javascript
test('Very long title triggers marquee', async ({ page }) => {
  await page.goto('/');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'THIS IS A VERY LONG PRODUCT TITLE WITH MORE THAN FIFTY CHARACTERS',
      handle: 'very-long-title',
      type: 'Merch'
    });
  });

  const titleContainer = page.locator('.header__product-title');
  await expect(titleContainer).toHaveClass(/marquee-active/);
});
```

---

### Test 18: Very short product title
**What it tests:** No marquee for short titles
**Steps:**
1. Navigate to homepage
2. Emit short title (5 characters)
3. Check marquee does NOT activate
**Expected:** No marquee animation

```javascript
test('Short title does not trigger marquee', async ({ page }) => {
  await page.goto('/');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: 'Cap',
      handle: 'cap',
      type: 'Merch'
    });
  });

  const titleContainer = page.locator('.header__product-title');
  await expect(titleContainer).not.toHaveClass(/marquee-active/);
});
```

---

### Test 19: Fallback logo displays
**What it tests:** Default SVG shows when no logo uploaded
**Steps:**
1. Navigate to homepage (with no custom logo)
2. Check logo element exists
**Expected:** Fallback SVG logo is visible

```javascript
test('Fallback logo displays when no custom logo', async ({ page }) => {
  await page.goto('/');

  const logo = page.locator('.header__logo svg');
  await expect(logo).toBeVisible();
});
```

---

### Test 20: Empty product title fallback
**What it tests:** Fallback text shows when title is empty
**Steps:**
1. Navigate to homepage
2. Emit empty title
3. Check fallback text displays
**Expected:** "Browse Products" or similar fallback text

```javascript
test('Empty title shows fallback text', async ({ page }) => {
  await page.goto('/');

  await page.evaluate(() => {
    Bassface.emit('product:changed', {
      title: '',
      handle: '',
      type: ''
    });
  });

  const title = page.locator('.header__product-title-text');
  const text = await title.textContent();

  expect(text.length).toBeGreaterThan(0);
});
```

---

## Test Suite Summary

| Category | Tests | Coverage |
|----------|-------|----------|
| Visual | 4 | Logo, badge, title, background |
| Functional | 4 | Links, events, marquee |
| Responsive | 4 | Mobile, tablet, desktop, resize |
| Accessibility | 4 | ARIA, roles, motion, contrast |
| Edge Cases | 4 | Long/short titles, fallbacks |
| **Total** | **20** | |
