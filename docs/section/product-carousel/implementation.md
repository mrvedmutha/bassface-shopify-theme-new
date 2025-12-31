# Product Carousel Section - Implementation Guide

## File Structure

Create the following file:
```
sections/product-carousel.liquid
```

This section will contain:
- Liquid markup for product loop
- Inline CSS (using `{% stylesheet %}`)
- Inline JavaScript (using `{% javascript %}`)

---

## Liquid Template Structure

### Section Schema

```liquid
{% schema %}
{
  "name": "Product Carousel",
  "settings": [
    {
      "type": "range",
      "id": "product_count",
      "label": "Number of Products",
      "min": 1,
      "max": 50,
      "step": 1,
      "default": 20,
      "info": "Number of products to display (default: 20 most recent)"
    },
    {
      "type": "select",
      "id": "product_sort",
      "label": "Sort Products By",
      "options": [
        { "value": "created-descending", "label": "Newest first" },
        { "value": "created-ascending", "label": "Oldest first" },
        { "value": "title-ascending", "label": "A-Z" },
        { "value": "title-descending", "label": "Z-A" }
      ],
      "default": "created-descending"
    }
  ],
  "presets": [
    {
      "name": "Product Carousel"
    }
  ]
}
{% endschema %}
```

### HTML Markup

```liquid
{%- comment -%} Get products {%- endcomment -%}
{%- assign product_limit = section.settings.product_count | default: 20 -%}
{%- assign product_sort = section.settings.product_sort | default: 'created-descending' -%}

{%- paginate collections.all.products by product_limit -%}
  {%- assign products = collections.all.products | sort: product_sort -%}

  <section class="product-carousel" data-product-carousel>
    <div class="product-carousel__track" data-carousel-track>

      {%- for product in products limit: product_limit -%}
        <div
          class="product-card {% if forloop.first %}product-card--centered{% endif %}"
          data-product-card
          data-product-handle="{{ product.handle }}"
          data-product-title="{{ product.title | escape }}"
          data-product-type="{{ product.type | escape }}"
          data-product-index="{{ forloop.index0 }}"
          tabindex="0"
          role="button"
          aria-label="{{ product.title }}"
        >
          <div class="product-card__image-wrapper">
            {%- if product.featured_image -%}
              {{ product.featured_image | image_url: width: 1000 | image_tag:
                loading: forloop.first ? 'eager' : 'lazy',
                class: 'product-card__image',
                widths: '400, 600, 800, 1000',
                sizes: '(min-width: 1440px) 600px, (min-width: 834px) 500px, 300px',
                alt: product.title
              }}
            {%- else -%}
              {%- comment -%} Placeholder {%- endcomment -%}
              <div class="product-card__placeholder">
                {% render 'icon', name: 'product-placeholder' %}
                <span class="product-card__placeholder-text">No Image</span>
              </div>
            {%- endif -%}
          </div>
        </div>
      {%- endfor -%}

      {%- comment -%} Empty state {%- endcomment -%}
      {%- if products.size == 0 -%}
        <div class="product-carousel__empty">
          <p>No products available</p>
        </div>
      {%- endif -%}

    </div>
  </section>

{%- endpaginate -%}
```

---

## CSS Implementation

```liquid
{% stylesheet %}
/* Carousel Container */
.product-carousel {
  position: relative;
  width: 100%;
  height: 520px; /* Mobile default */
  overflow: hidden;
  background: var(--color-background, #F3F2EC);
  z-index: var(--z-carousel, 10);
}

/* Carousel Track (Scrollable Container) */
.product-carousel__track {
  display: flex;
  gap: 20px; /* Mobile default */
  height: 100%;
  align-items: center;
  padding: 0 calc(50vw - 75px); /* Center first product (mobile) */
  overflow-x: auto;
  overflow-y: hidden;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  cursor: grab;
}

.product-carousel__track:active {
  cursor: grabbing;
}

/* Hide scrollbar */
.product-carousel__track::-webkit-scrollbar {
  display: none;
}

.product-carousel__track {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Product Card */
.product-card {
  width: 150px; /* Mobile base size */
  height: 150px;
  flex-shrink: 0;
  transform: scale(1.0);
  transition: transform 300ms cubic-bezier(0.33, 1, 0.68, 1);
  will-change: transform;
  scroll-snap-align: center;
  scroll-snap-stop: always;
  outline: none;
  cursor: pointer;
}

.product-card--centered {
  transform: scale(2.0); /* 150px × 2.0 = 300px */
  z-index: 2;
}

.product-card:focus-visible {
  outline: 3px solid var(--color-primary, #E62727);
  outline-offset: 4px;
}

/* Image Wrapper */
.product-card__image-wrapper {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
}

/* Product Image */
.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: center;
  user-select: none;
  -webkit-user-drag: none;
}

/* Placeholder */
.product-card__placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #F0F0F0;
  color: #999999;
  border-radius: 8px;
}

.product-card__placeholder-text {
  font-size: 12px;
  font-weight: 500;
  margin-top: 8px;
}

/* Empty State */
.product-carousel__empty {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  color: #999999;
}

/* Loading State */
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

/* Reduced Motion */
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

/* Tablet Breakpoint */
@media (min-width: 834px) {
  .product-carousel {
    height: 734px;
  }

  .product-carousel__track {
    gap: 30px;
    padding: 0 calc(50vw - 125px); /* Center first product */
  }

  .product-card {
    width: 250px;
    height: 250px;
  }

  .product-card--centered {
    transform: scale(2.0); /* 250px × 2.0 = 500px */
  }
}

/* Desktop Breakpoint */
@media (min-width: 1440px) {
  .product-carousel {
    height: 904px;
  }

  .product-carousel__track {
    gap: 40px;
    padding: 0 calc(50vw - 150px); /* Center first product */
  }

  .product-card {
    width: 300px;
    height: 300px;
  }

  .product-card--centered {
    transform: scale(2.0); /* 300px × 2.0 = 600px */
  }
}
{% endstylesheet %}
```

---

## JavaScript Implementation

```liquid
{% javascript %}
(function() {
  const carousel = document.querySelector('[data-product-carousel]');
  const track = document.querySelector('[data-carousel-track]');
  const cards = document.querySelectorAll('[data-product-card]');

  if (!carousel || !track || cards.length === 0) return;

  // State
  let currentIndex = 0;
  let isScrolling = false;
  let scrollTimeout = null;

  /**
   * Initialize carousel
   */
  function init() {
    setupIntersectionObserver();
    setupScrollListeners();
    setupClickWheelIntegration();
    setupKeyboardNavigation();
    setupCardClickHandlers();

    // Set initial product
    updateCurrentProduct(0);
  }

  /**
   * Setup Intersection Observer for center detection
   */
  function setupIntersectionObserver() {
    const options = {
      root: track,
      rootMargin: '0px',
      threshold: [0, 0.25, 0.5, 0.75, 1.0]
    };

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        const card = entry.target;
        const index = parseInt(card.dataset.productIndex);

        // Check if card is in center zone
        const rect = card.getBoundingClientRect();
        const viewportCenter = window.innerWidth / 2;
        const cardCenter = rect.left + (rect.width / 2);
        const distanceFromCenter = Math.abs(cardCenter - viewportCenter);

        // Update scale based on distance from center
        updateCardScale(card, distanceFromCenter);

        // Detect centered product
        if (distanceFromCenter < 100 && entry.intersectionRatio > 0.5) {
          if (currentIndex !== index) {
            updateCurrentProduct(index);
          }
        }
      });
    }, options);

    cards.forEach(card => observer.observe(card));
  }

  /**
   * Update card scale based on distance from center
   */
  function updateCardScale(card, distanceFromCenter) {
    const maxDistance = 600;
    let scale = 2.0 - (distanceFromCenter / maxDistance) * 1.0;
    scale = Math.max(1.0, Math.min(2.0, scale));

    card.style.transform = `scale(${scale})`;

    // Update centered class
    if (scale > 1.8) {
      card.classList.add('product-card--centered');
    } else {
      card.classList.remove('product-card--centered');
    }
  }

  /**
   * Setup scroll event listeners
   */
  function setupScrollListeners() {
    let ticking = false;

    track.addEventListener('scroll', () => {
      if (!ticking) {
        window.requestAnimationFrame(() => {
          handleScroll();
          ticking = false;
        });
        ticking = true;
      }
    });

    // Detect scroll end for snap
    track.addEventListener('scroll', () => {
      isScrolling = true;
      clearTimeout(scrollTimeout);

      scrollTimeout = setTimeout(() => {
        isScrolling = false;
        snapToNearestProduct();
      }, 150);
    });

    // Mouse wheel horizontal scroll
    track.addEventListener('wheel', (e) => {
      if (Math.abs(e.deltaY) > Math.abs(e.deltaX)) {
        e.preventDefault();
        track.scrollLeft += e.deltaY;
      }
    }, { passive: false });
  }

  /**
   * Handle scroll event
   */
  function handleScroll() {
    // Update scales for all visible cards
    cards.forEach(card => {
      const rect = card.getBoundingClientRect();
      const viewportCenter = window.innerWidth / 2;
      const cardCenter = rect.left + (rect.width / 2);
      const distanceFromCenter = Math.abs(cardCenter - viewportCenter);

      updateCardScale(card, distanceFromCenter);
    });
  }

  /**
   * Snap to nearest product
   */
  function snapToNearestProduct() {
    const viewportCenter = window.innerWidth / 2;
    let nearestCard = null;
    let minDistance = Infinity;

    cards.forEach(card => {
      const rect = card.getBoundingClientRect();
      const cardCenter = rect.left + (rect.width / 2);
      const distance = Math.abs(cardCenter - viewportCenter);

      if (distance < minDistance) {
        minDistance = distance;
        nearestCard = card;
      }
    });

    if (nearestCard) {
      scrollToCard(nearestCard);
    }
  }

  /**
   * Scroll to specific card
   */
  function scrollToCard(card) {
    const cardRect = card.getBoundingClientRect();
    const trackRect = track.getBoundingClientRect();
    const cardCenter = cardRect.left + (cardRect.width / 2);
    const viewportCenter = window.innerWidth / 2;
    const scrollOffset = cardCenter - viewportCenter;

    track.scrollBy({
      left: scrollOffset,
      behavior: 'smooth'
    });
  }

  /**
   * Update current product
   */
  function updateCurrentProduct(index) {
    if (index < 0 || index >= cards.length) return;

    currentIndex = index;
    const card = cards[index];

    const productData = {
      title: card.dataset.productTitle,
      handle: card.dataset.productHandle,
      type: card.dataset.productType,
      index: index
    };

    // Update global state
    if (window.Bassface) {
      Bassface.state.currentProductIndex = index;
      Bassface.state.currentProductHandle = productData.handle;
      Bassface.emit('product:changed', productData);
    }
  }

  /**
   * Setup click wheel integration
   */
  function setupClickWheelIntegration() {
    if (!window.Bassface) return;

    // Listen for prev/next events
    Bassface.on('carousel:prev', () => {
      scrollToPrevious();
    });

    Bassface.on('carousel:next', () => {
      scrollToNext();
    });

    // Listen for select event (open modal)
    Bassface.on('carousel:select', () => {
      openProductModal();
    });
  }

  /**
   * Scroll to previous product
   */
  function scrollToPrevious() {
    const newIndex = Math.max(0, currentIndex - 1);
    if (newIndex !== currentIndex) {
      scrollToCard(cards[newIndex]);
      updateCurrentProduct(newIndex);
    }
  }

  /**
   * Scroll to next product
   */
  function scrollToNext() {
    const newIndex = Math.min(cards.length - 1, currentIndex + 1);
    if (newIndex !== currentIndex) {
      scrollToCard(cards[newIndex]);
      updateCurrentProduct(newIndex);
    }
  }

  /**
   * Open product modal
   */
  function openProductModal() {
    const currentCard = cards[currentIndex];
    if (currentCard && window.Bassface) {
      const handle = currentCard.dataset.productHandle;
      Bassface.openModal(handle);
    }
  }

  /**
   * Setup keyboard navigation
   */
  function setupKeyboardNavigation() {
    track.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowLeft') {
        e.preventDefault();
        scrollToPrevious();
      } else if (e.key === 'ArrowRight') {
        e.preventDefault();
        scrollToNext();
      } else if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        openProductModal();
      }
    });
  }

  /**
   * Setup card click handlers
   */
  function setupCardClickHandlers() {
    cards.forEach((card, index) => {
      card.addEventListener('click', () => {
        if (index === currentIndex) {
          // If already centered, open modal
          openProductModal();
        } else {
          // Otherwise, scroll to this card
          scrollToCard(card);
          updateCurrentProduct(index);
        }
      });
    });
  }

  // Initialize
  init();

  // Expose API for external use
  window.BassfaceCarousel = {
    scrollToProduct: (index) => {
      if (index >= 0 && index < cards.length) {
        scrollToCard(cards[index]);
        updateCurrentProduct(index);
      }
    },
    getCurrentIndex: () => currentIndex,
    getProductCount: () => cards.length
  };

})();
{% endjavascript %}
```

---

## Touch Wheel Rotation Implementation

The touch wheel rotation feature requires additional JavaScript in the click wheel section. Here's how the carousel should respond:

### In Click Wheel Section

```javascript
// In sections/click-wheel.liquid

// Listen for touch wheel rotation
let rotationAngle = 0;
let lastAngle = 0;

function handleTouchWheelRotation(angle) {
  const angleDelta = angle - lastAngle;
  lastAngle = angle;

  // Convert angle to scroll amount
  const scrollAmount = angleDelta * 5; // Adjust multiplier for sensitivity

  // Scroll carousel
  const track = document.querySelector('[data-carousel-track]');
  if (track) {
    track.scrollLeft += scrollAmount;
  }
}
```

### Rotation Detection Algorithm

```javascript
function calculateRotationAngle(centerX, centerY, touchX, touchY) {
  const deltaX = touchX - centerX;
  const deltaY = touchY - centerY;
  const angle = Math.atan2(deltaY, deltaX) * (180 / Math.PI);
  return angle;
}

// Usage
wheelElement.addEventListener('touchmove', (e) => {
  const touch = e.touches[0];
  const rect = wheelElement.getBoundingClientRect();
  const centerX = rect.left + (rect.width / 2);
  const centerY = rect.top + (rect.height / 2);

  const angle = calculateRotationAngle(centerX, centerY, touch.clientX, touch.clientY);
  handleTouchWheelRotation(angle);
});
```

---

## Product Data Structure

### Liquid Variables Available

```liquid
product.title           → "HARDWELL T-SHIRT"
product.handle          → "hardwell-t-shirt"
product.type            → "Merch"
product.featured_image  → Image object
product.price           → 2999 (cents)
product.available       → true/false
```

### Data Attributes on Cards

```html
data-product-handle="hardwell-t-shirt"
data-product-title="HARDWELL T-SHIRT"
data-product-type="Merch"
data-product-index="0"
```

---

## Performance Optimizations

### 1. Intersection Observer

Use Intersection Observer instead of scroll events for better performance:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // Card is visible, load image if needed
      lazyLoadImage(entry.target);
    }
  });
}, { threshold: 0.1 });
```

### 2. RequestAnimationFrame

Use RAF for smooth scroll handling:

```javascript
let ticking = false;

track.addEventListener('scroll', () => {
  if (!ticking) {
    window.requestAnimationFrame(() => {
      updateCardScales();
      ticking = false;
    });
    ticking = true;
  }
});
```

### 3. Debouncing

Debounce product change events:

```javascript
let productChangeTimeout = null;

function updateCurrentProduct(index) {
  clearTimeout(productChangeTimeout);

  productChangeTimeout = setTimeout(() => {
    // Emit product changed event
    Bassface.emit('product:changed', productData);
  }, 100);
}
```

### 4. GPU Acceleration

Use CSS transforms for smooth animations:

```css
.product-card {
  will-change: transform;
  transform: translateZ(0) scale(1.0);
}
```

---

## Accessibility Implementation

### ARIA Attributes

```html
<section
  class="product-carousel"
  role="region"
  aria-label="Product carousel"
  aria-live="polite"
>
  <div class="product-carousel__track" role="list">
    <div
      class="product-card"
      role="listitem"
      aria-label="Product: HARDWELL T-SHIRT"
      aria-current="true"
      tabindex="0"
    >
      <!-- Product content -->
    </div>
  </div>
</section>
```

### Keyboard Navigation

```javascript
track.addEventListener('keydown', (e) => {
  switch(e.key) {
    case 'ArrowLeft':
      e.preventDefault();
      scrollToPrevious();
      break;
    case 'ArrowRight':
      e.preventDefault();
      scrollToNext();
      break;
    case 'Enter':
    case ' ':
      e.preventDefault();
      openProductModal();
      break;
    case 'Home':
      e.preventDefault();
      scrollToCard(cards[0]);
      break;
    case 'End':
      e.preventDefault();
      scrollToCard(cards[cards.length - 1]);
      break;
  }
});
```

### Screen Reader Announcements

```javascript
function announceProductChange(productTitle) {
  const announcement = document.createElement('div');
  announcement.setAttribute('role', 'status');
  announcement.setAttribute('aria-live', 'polite');
  announcement.className = 'sr-only';
  announcement.textContent = `Now viewing: ${productTitle}`;

  document.body.appendChild(announcement);

  setTimeout(() => {
    document.body.removeChild(announcement);
  }, 1000);
}
```

---

## Integration with State Manager

### Event Flow

```
User scrolls carousel
    ↓
Intersection Observer detects centered product
    ↓
updateCurrentProduct(index) called
    ↓
Bassface.state updated
    ↓
Bassface.emit('product:changed', data)
    ↓
Header listens and updates title
```

### State Manager Integration

```javascript
// Update global state
if (window.Bassface) {
  Bassface.state.currentProductIndex = index;
  Bassface.state.currentProductHandle = productData.handle;
  Bassface.emit('product:changed', productData);
}

// Listen for external events
Bassface.on('carousel:prev', () => scrollToPrevious());
Bassface.on('carousel:next', () => scrollToNext());
Bassface.on('carousel:select', () => openProductModal());
```

---

## Testing Implementation

### Unit Tests

```javascript
// Test scroll to product
function testScrollToProduct() {
  BassfaceCarousel.scrollToProduct(5);
  assert(BassfaceCarousel.getCurrentIndex() === 5);
}

// Test boundary conditions
function testBoundaries() {
  BassfaceCarousel.scrollToProduct(-1); // Should stay at 0
  assert(BassfaceCarousel.getCurrentIndex() === 0);

  BassfaceCarousel.scrollToProduct(999); // Should stay at max
  assert(BassfaceCarousel.getCurrentIndex() === 19);
}
```

### Integration Tests

```javascript
// Test header integration
function testHeaderIntegration() {
  BassfaceCarousel.scrollToProduct(3);

  setTimeout(() => {
    const headerTitle = document.querySelector('[data-product-title]');
    assert(headerTitle.textContent === cards[3].dataset.productTitle);
  }, 500);
}
```

---

## Troubleshooting

### Issue: Products not snapping to center

**Cause**: Scroll snap not working correctly.

**Solution**: Ensure CSS scroll-snap properties are set:
```css
.product-carousel__track {
  scroll-snap-type: x mandatory;
}

.product-card {
  scroll-snap-align: center;
}
```

### Issue: Scaling not smooth

**Cause**: Not using GPU acceleration.

**Solution**: Add `will-change` and `translateZ`:
```css
.product-card {
  will-change: transform;
  transform: translateZ(0) scale(1.0);
}
```

### Issue: Product change events firing too frequently

**Cause**: No debouncing.

**Solution**: Add debounce to product change detection:
```javascript
let debounceTimeout = null;

function updateCurrentProduct(index) {
  clearTimeout(debounceTimeout);
  debounceTimeout = setTimeout(() => {
    // Emit event
  }, 100);
}
```

### Issue: Images not loading

**Cause**: Lazy loading not working.

**Solution**: Check Intersection Observer setup and ensure `loading="lazy"` attribute is set.

---

## Implementation Checklist

### Setup
- [ ] Create `sections/product-carousel.liquid`
- [ ] Add schema with settings
- [ ] Add Liquid product loop
- [ ] Add CSS styles
- [ ] Add JavaScript

### Core Functionality
- [ ] Horizontal scrolling works
- [ ] Products display in row
- [ ] Center product scales up
- [ ] Snap-to-center works
- [ ] Product change detection works

### Scroll Methods
- [ ] Mouse wheel scrolls horizontally
- [ ] Swipe gesture works on mobile
- [ ] Click wheel PREV/NEXT buttons work
- [ ] Touch wheel rotation works (implemented in click wheel)
- [ ] Free drag/scroll works

### Integration
- [ ] State manager integration
- [ ] Header updates on product change
- [ ] Click wheel integration
- [ ] Product modal opens on select

### Performance
- [ ] Intersection Observer implemented
- [ ] RequestAnimationFrame used
- [ ] Debouncing implemented
- [ ] GPU acceleration enabled
- [ ] Images lazy load

### Accessibility
- [ ] ARIA attributes added
- [ ] Keyboard navigation works
- [ ] Screen reader announcements
- [ ] Focus styles visible
- [ ] Reduced motion support

### Testing
- [ ] Visual tests pass
- [ ] Functional tests pass
- [ ] Responsive tests pass
- [ ] Performance tests pass
- [ ] Accessibility tests pass

---

## Success Criteria

The carousel implementation is complete when:

- ✅ 20 products display horizontally
- ✅ Center product scales to 2x size
- ✅ All 5 scroll methods work
- ✅ Snap-to-center works smoothly
- ✅ Product change detection is accurate
- ✅ Header updates correctly
- ✅ Click wheel integration works
- ✅ Performance is smooth (60fps)
- ✅ Accessible to keyboard and screen readers
- ✅ All tests pass

---

## Next Steps

After implementing the carousel:

1. **Test thoroughly** on all devices and browsers
2. **Integrate with click wheel** section
3. **Integrate with header** section
4. **Integrate with product modal** section
5. **Optimize performance** if needed
6. **Add analytics** tracking (optional)
7. **User testing** and feedback

---

## Notes for Developer

- **Use Intersection Observer**: More performant than scroll events
- **Debounce events**: Prevent excessive updates
- **GPU acceleration**: Use CSS transforms for smooth animations
- **Test on real devices**: Touch interactions behave differently
- **Consider edge cases**: Less than 20 products, no products, image load failures
- **Accessibility first**: Ensure keyboard and screen reader support
- **Performance monitoring**: Use Chrome DevTools to check for jank
- **Mobile optimization**: Test swipe gestures thoroughly

---

## Questions for Developer

If you encounter issues:

1. **Scroll snap not working?** Check browser support and CSS properties
2. **Scaling not smooth?** Ensure GPU acceleration is enabled
3. **Product change detection inaccurate?** Adjust Intersection Observer thresholds
4. **Touch wheel rotation not working?** Implement in click wheel section first
5. **Performance issues?** Profile with DevTools and optimize bottlenecks
