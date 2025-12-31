# Header Section - Implementation Guide

## File Structure

Create the following file:
```
sections/ipod-header.liquid
```

This section will contain:
- Liquid markup
- Inline CSS (using `{% stylesheet %}`)
- Inline JavaScript (using `{% javascript %}`)

---

## Liquid Template Structure

### Section Schema

```liquid
{% schema %}
{
  "name": "iPod Header",
  "settings": [
    {
      "type": "image_picker",
      "id": "logo",
      "label": "Logo Image",
      "info": "Upload the Bassface logo (248x80px recommended)"
    },
    {
      "type": "text",
      "id": "logo_alt",
      "label": "Logo Alt Text",
      "default": "Bassface"
    },
    {
      "type": "text",
      "id": "badge_text",
      "label": "Badge Text",
      "default": "MERCH",
      "info": "Static badge text (future: will be dynamic)"
    },
    {
      "type": "text",
      "id": "fallback_title",
      "label": "Fallback Product Title",
      "default": "Browse Products",
      "info": "Shown when no product is selected"
    }
  ],
  "presets": [
    {
      "name": "iPod Header"
    }
  ]
}
{% endschema %}
```

### HTML Markup

```liquid
<header class="ipod-header" role="banner" data-ipod-header>
  <div class="ipod-header__container">

    {%- comment -%} Logo {%- endcomment -%}
    <div class="ipod-header__logo">
      <a href="{{ routes.root_url }}" aria-label="{{ section.settings.logo_alt }}">
        {%- if section.settings.logo -%}
          {{ section.settings.logo | image_url: width: 500 | image_tag:
            loading: 'eager',
            width: 248,
            height: 80,
            alt: section.settings.logo_alt,
            class: 'ipod-header__logo-img'
          }}
        {%- else -%}
          {%- comment -%} Fallback: Render logo SVG inline {%- endcomment -%}
          {% render 'icon', name: 'logo' %}
        {%- endif -%}
      </a>
    </div>

    {%- comment -%} Right side: Badge + Product Title {%- endcomment -%}
    <div class="ipod-header__right">

      {%- comment -%} Badge {%- endcomment -%}
      <div class="ipod-header__badge">
        <span class="ipod-header__badge-text">{{ section.settings.badge_text }}</span>
      </div>

      {%- comment -%} Product Title (Dynamic) {%- endcomment -%}
      <div class="ipod-header__title-container" data-title-container>
        <h1 class="ipod-header__title" data-product-title>
          {{ section.settings.fallback_title }}
        </h1>
      </div>

    </div>

  </div>
</header>
```

---

## CSS Implementation

### Layout Styles

```liquid
{% stylesheet %}
.ipod-header {
  position: relative;
  width: 100%;
  height: var(--header-height, 80px);
  background: var(--color-background, #F3F2EC);
  z-index: var(--z-header, 100);
}

.ipod-header__container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 100%;
  padding: 0 var(--page-margin, 16px);
  max-width: 100%;
}

/* Logo */
.ipod-header__logo {
  flex-shrink: 0;
}

.ipod-header__logo a {
  display: block;
  line-height: 0;
}

.ipod-header__logo-img {
  width: 180px;
  height: 58px;
  object-fit: contain;
}

/* Right side container */
.ipod-header__right {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-shrink: 1;
  min-width: 0; /* Allow flex items to shrink below content size */
}

/* Badge */
.ipod-header__badge {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  padding: 6px 16px 4px;
  background: #000000;
  border-radius: 6px;
  flex-shrink: 0;
}

.ipod-header__badge-text {
  font-family: var(--font-primary, 'Montserrat', sans-serif);
  font-weight: var(--weight-bold, 700);
  font-size: 12px;
  line-height: 18px;
  letter-spacing: -0.0002em;
  text-transform: uppercase;
  color: var(--color-text-light, #F3F2EC);
  white-space: nowrap;
}

/* Product Title Container */
.ipod-header__title-container {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  position: relative;
}

.ipod-header__title {
  font-family: var(--font-primary, 'Montserrat', sans-serif);
  font-weight: var(--weight-medium, 500);
  font-size: 16px;
  line-height: 23px;
  letter-spacing: -0.0002em;
  color: var(--color-text, #000000);
  margin: 0;
  white-space: nowrap;
  transition: transform var(--duration-normal, 300ms) var(--ease-out);
}

/* Marquee Animation */
.ipod-header__title--marquee {
  display: inline-block;
  animation: marquee-scroll linear infinite;
  will-change: transform;
}

@keyframes marquee-scroll {
  0% {
    transform: translateX(0%);
  }
  100% {
    transform: translateX(-100%);
  }
}

/* Pause marquee on hover (accessibility) */
.ipod-header__title--marquee:hover {
  animation-play-state: paused;
}

/* Reduced motion support */
@media (prefers-reduced-motion: reduce) {
  .ipod-header__title--marquee {
    animation: none;
    text-overflow: ellipsis;
    overflow: hidden;
  }
}

/* Tablet breakpoint */
@media (min-width: 834px) {
  .ipod-header {
    height: 100px;
  }

  .ipod-header__logo-img {
    width: 220px;
    height: 70px;
  }

  .ipod-header__right {
    gap: 24px;
  }

  .ipod-header__badge {
    padding: 7px 20px 5px;
    border-radius: 8px;
  }

  .ipod-header__badge-text {
    font-size: 14px;
    line-height: 20px;
  }

  .ipod-header__title {
    font-size: 20px;
    line-height: 29px;
  }
}

/* Desktop breakpoint */
@media (min-width: 1440px) {
  .ipod-header {
    height: 120px;
  }

  .ipod-header__logo-img {
    width: 248px;
    height: 80px;
  }

  .ipod-header__right {
    gap: 32px;
  }

  .ipod-header__badge {
    padding: 8px 24px 6px;
    border-radius: 8px;
  }

  .ipod-header__badge-text {
    font-size: 16px;
    line-height: 23px;
  }

  .ipod-header__title {
    font-size: 24px;
    line-height: 35px;
  }
}
{% endstylesheet %}
```

---

## JavaScript Implementation

### Dynamic Product Title Updates

```liquid
{% javascript %}
(function() {
  const header = document.querySelector('[data-ipod-header]');
  const titleElement = document.querySelector('[data-product-title]');
  const titleContainer = document.querySelector('[data-title-container]');

  if (!header || !titleElement || !titleContainer) return;

  let currentProductHandle = null;
  let marqueeCheckTimeout = null;

  /**
   * Update product title in header
   * @param {Object} productData - { title, handle, type }
   */
  function updateProductTitle(productData) {
    if (!productData || !productData.title) return;

    // Prevent unnecessary updates
    if (currentProductHandle === productData.handle) return;

    currentProductHandle = productData.handle;

    // Update title text
    titleElement.textContent = productData.title;

    // Check if marquee is needed
    checkMarquee();
  }

  /**
   * Check if title overflows and needs marquee
   */
  function checkMarquee() {
    // Clear existing timeout
    if (marqueeCheckTimeout) {
      clearTimeout(marqueeCheckTimeout);
    }

    // Wait for DOM to update
    marqueeCheckTimeout = setTimeout(() => {
      const containerWidth = titleContainer.offsetWidth;
      const textWidth = titleElement.scrollWidth;

      if (textWidth > containerWidth) {
        activateMarquee(textWidth, containerWidth);
      } else {
        deactivateMarquee();
      }
    }, 50);
  }

  /**
   * Activate marquee animation
   * @param {number} textWidth - Width of text content
   * @param {number} containerWidth - Width of container
   */
  function activateMarquee(textWidth, containerWidth) {
    const overflowAmount = textWidth - containerWidth;

    // Calculate duration: 50px per second
    const duration = Math.max(3, overflowAmount / 50);

    titleElement.classList.add('ipod-header__title--marquee');
    titleElement.style.animationDuration = `${duration}s`;
  }

  /**
   * Deactivate marquee animation
   */
  function deactivateMarquee() {
    titleElement.classList.remove('ipod-header__title--marquee');
    titleElement.style.animationDuration = '';
  }

  /**
   * Debounce function to limit update frequency
   * @param {Function} func - Function to debounce
   * @param {number} wait - Wait time in ms
   */
  function debounce(func, wait) {
    let timeout;
    return function executedFunction(...args) {
      const later = () => {
        clearTimeout(timeout);
        func(...args);
      };
      clearTimeout(timeout);
      timeout = setTimeout(later, wait);
    };
  }

  // Debounced update function (max 10 updates/second)
  const debouncedUpdate = debounce(updateProductTitle, 100);

  /**
   * Listen for product change events from carousel
   */
  if (window.Bassface) {
    Bassface.on('product:changed', (data) => {
      debouncedUpdate(data);
    });

    // Initialize with current product if available
    if (Bassface.state.currentProductHandle) {
      // Fetch product data from carousel or state
      const currentProduct = getCurrentProductData();
      if (currentProduct) {
        updateProductTitle(currentProduct);
      }
    }
  }

  /**
   * Get current product data from carousel
   * @returns {Object|null} Product data
   */
  function getCurrentProductData() {
    // This will be implemented by the carousel section
    // For now, return null and let carousel trigger updates
    return null;
  }

  /**
   * Handle window resize - recheck marquee
   */
  const debouncedResize = debounce(() => {
    if (titleElement.textContent) {
      checkMarquee();
    }
  }, 250);

  window.addEventListener('resize', debouncedResize);

  /**
   * Accessibility: Pause marquee on focus
   */
  titleElement.addEventListener('mouseenter', () => {
    if (titleElement.classList.contains('ipod-header__title--marquee')) {
      titleElement.style.animationPlayState = 'paused';
    }
  });

  titleElement.addEventListener('mouseleave', () => {
    if (titleElement.classList.contains('ipod-header__title--marquee')) {
      titleElement.style.animationPlayState = 'running';
    }
  });

  // Expose update function for external use
  window.BassfaceHeader = {
    updateTitle: updateProductTitle
  };

})();
{% endjavascript %}
```

---

## Integration with State Manager

### Event Flow

```
Product Carousel
    ↓ (detects centered product)
Bassface.emit('product:changed', { title, handle, type })
    ↓
Header JavaScript
    ↓ (updates title)
Check if marquee needed
    ↓
Activate/deactivate marquee
```

### State Manager Integration

The header listens for the `product:changed` event from the global state manager:

```javascript
Bassface.on('product:changed', (data) => {
  // data = { title, handle, type, index }
  updateProductTitle(data);
});
```

The carousel section is responsible for emitting this event when the centered product changes.

---

## Product Data Structure

The header expects product data in this format:

```javascript
{
  title: "HARDWELL T-SHIRT",      // Product title (required)
  handle: "hardwell-t-shirt",     // Product handle (required)
  type: "Merch",                  // Product type (optional)
  index: 0                        // Index in carousel (optional)
}
```

---

## Shopify Integration

### Getting Product Data

If you need to fetch product data dynamically:

```javascript
async function fetchProductData(handle) {
  try {
    const response = await fetch(`/products/${handle}.js`);
    const product = await response.json();
    return {
      title: product.title,
      handle: product.handle,
      type: product.type
    };
  } catch (error) {
    console.error('Failed to fetch product:', error);
    return null;
  }
}
```

### Initial Product Title

On page load, the header shows the fallback title from settings. The carousel section will emit the first `product:changed` event once it initializes, which will update the header.

---

## Performance Optimizations

### 1. Debouncing

Updates are debounced to max 10 per second (100ms delay):
```javascript
const debouncedUpdate = debounce(updateProductTitle, 100);
```

### 2. GPU Acceleration

Marquee uses CSS transforms (GPU-accelerated):
```css
.ipod-header__title--marquee {
  will-change: transform;
  animation: marquee-scroll linear infinite;
}
```

### 3. Lazy Marquee Check

Marquee calculation is delayed by 50ms to allow DOM to settle:
```javascript
setTimeout(() => {
  checkMarquee();
}, 50);
```

### 4. Resize Debouncing

Window resize events are debounced to 250ms:
```javascript
const debouncedResize = debounce(checkMarquee, 250);
```

---

## Accessibility Features

### 1. Semantic HTML
```html
<header role="banner">
  <h1>Product Title</h1>
</header>
```

### 2. Logo Alt Text
```liquid
{{ section.settings.logo | image_tag: alt: section.settings.logo_alt }}
```

### 3. Marquee Pause on Hover
```css
.ipod-header__title--marquee:hover {
  animation-play-state: paused;
}
```

### 4. Reduced Motion Support
```css
@media (prefers-reduced-motion: reduce) {
  .ipod-header__title--marquee {
    animation: none;
    text-overflow: ellipsis;
  }
}
```

### 5. Keyboard Navigation
Logo link is keyboard-accessible (native `<a>` element).

---

## Testing Checklist

### Visual Testing
- [ ] Logo displays correctly on all breakpoints
- [ ] Badge shows "MERCH" text with correct styling
- [ ] Product title displays in correct position
- [ ] Spacing matches Figma designs exactly
- [ ] Colors match design tokens

### Functional Testing
- [ ] Product title updates when carousel changes
- [ ] Marquee activates for long titles
- [ ] Marquee scrolls smoothly at correct speed
- [ ] Marquee loops continuously without pause
- [ ] Marquee pauses on hover
- [ ] Title updates are debounced (no flickering)
- [ ] No layout shift when title changes

### Responsive Testing
- [ ] Mobile (440px): All elements visible and properly sized
- [ ] Tablet (834px): All elements visible and properly sized
- [ ] Desktop (1440px): All elements visible and properly sized
- [ ] Resize window: Marquee recalculates correctly

### Accessibility Testing
- [ ] Logo has alt text
- [ ] Header has `role="banner"`
- [ ] Product title is readable by screen readers
- [ ] Marquee respects `prefers-reduced-motion`
- [ ] Keyboard navigation works (logo link)
- [ ] Color contrast passes WCAG AA (badge text)

### Performance Testing
- [ ] Marquee animation is smooth (60fps)
- [ ] No layout thrashing when updating title
- [ ] Debouncing prevents excessive updates
- [ ] No memory leaks (event listeners cleaned up)

### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

---

## Troubleshooting

### Issue: Marquee not activating

**Cause**: Text width not calculated correctly.

**Solution**: Ensure `white-space: nowrap` is set on title element, and check timing of marquee calculation.

### Issue: Title not updating

**Cause**: Event listener not registered or state manager not initialized.

**Solution**: Check that `window.Bassface` exists before registering listeners. Verify carousel is emitting `product:changed` events.

### Issue: Marquee stuttering

**Cause**: Animation not GPU-accelerated or too many repaints.

**Solution**: Ensure `will-change: transform` is set. Use CSS transforms, not position changes.

### Issue: Layout shift when title changes

**Cause**: Container width not constrained.

**Solution**: Set `min-width: 0` on flex container and `flex: 1` on title container.

---

## Future Enhancements

### 1. Dynamic Badge

Replace static "MERCH" with product type:

```javascript
function updateProductTitle(productData) {
  titleElement.textContent = productData.title;

  // Update badge dynamically
  if (productData.type) {
    badgeElement.textContent = productData.type.toUpperCase();
  }
}
```

### 2. Clickable Title

Make title link to product page:

```html
<a href="/products/{{ product.handle }}" class="ipod-header__title-link">
  <h1 class="ipod-header__title" data-product-title>
    {{ product.title }}
  </h1>
</a>
```

### 3. Sticky Header (Other Pages)

For non-homepage pages, make header sticky:

```css
.ipod-header--sticky {
  position: sticky;
  top: 0;
}
```

### 4. Search Integration

Add search icon to header:

```html
<button class="ipod-header__search" aria-label="Search">
  {% render 'icon', name: 'search' %}
</button>
```

---

## Dependencies

### Required Files
- `snippets/bassface-state.liquid` - State manager (must be loaded before header)
- `snippets/css-variables.liquid` - Design tokens
- `snippets/icon.liquid` - Logo SVG (if not using image_picker)

### Required Events
- `product:changed` - Emitted by carousel when centered product changes

### Optional Dependencies
- `sections/product-carousel.liquid` - Provides product data
- `sections/click-wheel.liquid` - Triggers carousel navigation

---

## Code Organization

### Single File Approach (Recommended)

Keep all code in `sections/ipod-header.liquid`:
- Liquid markup
- `{% stylesheet %}` block
- `{% javascript %}` block
- `{% schema %}` block

**Pros**:
- Single file to manage
- No external dependencies
- Easy to customize in theme editor

**Cons**:
- Larger file size
- Less code reusability

### Modular Approach (Alternative)

Split into multiple files:
- `sections/ipod-header.liquid` - Markup + schema
- `assets/ipod-header.css` - Styles
- `assets/ipod-header.js` - JavaScript

**Pros**:
- Better code organization
- Easier to maintain
- Can be cached separately

**Cons**:
- More files to manage
- Additional HTTP requests (unless bundled)

**Recommendation**: Use single file approach for simplicity, unless you have a build process for bundling assets.

---

## Implementation Order

1. **Create section file**: `sections/ipod-header.liquid`
2. **Add schema**: Define settings for logo, badge text, fallback title
3. **Add HTML markup**: Logo, badge, product title container
4. **Add CSS**: Layout, typography, marquee animation
5. **Add JavaScript**: Event listeners, marquee logic, state integration
6. **Test in theme editor**: Verify layout and styling
7. **Integrate with carousel**: Ensure product title updates correctly
8. **Test marquee**: Verify animation for long titles
9. **Test responsive**: Check all breakpoints
10. **Test accessibility**: Screen readers, keyboard navigation, reduced motion

---

## Example Usage in Template

Add to `templates/index.json`:

```json
{
  "sections": {
    "ipod-header": {
      "type": "ipod-header",
      "settings": {
        "logo_alt": "Bassface",
        "badge_text": "MERCH",
        "fallback_title": "Browse Products"
      }
    }
  },
  "order": ["ipod-header", "product-carousel", "click-wheel"]
}
```

---

## Notes for Developer

- **Follow Figma designs exactly**: Measurements are extracted from Figma CSS exports
- **Use design tokens**: Reference CSS custom properties from `css-variables.liquid`
- **Test marquee thoroughly**: Edge cases include very short titles, very long titles, and window resizing
- **Debounce updates**: Prevent performance issues from rapid product changes
- **Consider accessibility**: Marquee must pause on hover and respect reduced motion preferences
- **Mobile-first CSS**: Start with mobile styles, add tablet/desktop with media queries
- **GPU acceleration**: Use CSS transforms for smooth animations
- **Event-driven architecture**: Header reacts to events from carousel, doesn't poll for changes

---

## Questions for Developer

If you encounter issues or need clarification:

1. **Logo format**: Should we use SVG inline or image_picker? (Recommendation: image_picker for flexibility)
2. **Badge dynamic behavior**: When should badge become dynamic? (Future enhancement)
3. **Title clickability**: Should title link to product page? (Future enhancement)
4. **Marquee speed**: Is 50px/second the right speed? (Adjust based on user feedback)
5. **Fallback title**: What should display when no product is selected? (Currently: "Browse Products")

---

## Success Criteria

The header implementation is complete when:

- ✅ Logo displays correctly on all breakpoints
- ✅ Badge shows "MERCH" with correct styling
- ✅ Product title updates dynamically when carousel changes
- ✅ Marquee activates automatically for long titles
- ✅ Marquee scrolls smoothly and loops continuously
- ✅ Marquee pauses on hover (accessibility)
- ✅ Layout matches Figma designs exactly
- ✅ No layout shift when title changes
- ✅ Responsive on mobile, tablet, desktop
- ✅ Accessible to screen readers
- ✅ Respects reduced motion preferences
- ✅ Performs smoothly (60fps animations)
- ✅ All tests pass (visual, functional, accessibility, performance)
