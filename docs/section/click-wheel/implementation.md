# Click Wheel Section - Implementation Guide

## File Structure

Create the following file:
```
sections/click-wheel.liquid
```

This section will contain:
- Liquid markup for the wheel structure
- Inline CSS (using `{% stylesheet %}`)
- Inline JavaScript (using `{% javascript %}`)

---

## Liquid Template Structure

### Section Schema

```liquid
{% schema %}
{
  "name": "Click Wheel",
  "settings": [
    {
      "type": "checkbox",
      "id": "show_cart_badge",
      "label": "Show Cart Badge",
      "default": true,
      "info": "Display cart item count on MENU button"
    },
    {
      "type": "checkbox",
      "id": "enable_touch_rotation",
      "label": "Enable Touch Wheel Rotation",
      "default": true,
      "info": "Allow circular rotation gesture to scroll carousel"
    },
    {
      "type": "range",
      "id": "rotation_sensitivity",
      "label": "Rotation Sensitivity",
      "min": 1,
      "max": 10,
      "step": 1,
      "default": 5,
      "info": "How fast carousel scrolls during rotation (1=slow, 10=fast)"
    }
  ],
  "presets": [
    {
      "name": "Click Wheel"
    }
  ]
}
{% endschema %}
```

### HTML Markup

```liquid
<div class="click-wheel" data-click-wheel aria-label="{{ 'ipod.click_wheel' | t }}">

  {%- comment -%} Outer Ring {%- endcomment -%}
  <div class="click-wheel__ring" data-wheel-ring>

    {%- comment -%} MENU Button (Top) {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--menu"
      data-action="menu"
      aria-label="{{ 'ipod.menu' | t }}"
      type="button"
    >
      <span class="click-wheel__label" data-menu-label>{{ 'ipod.menu' | t }}</span>
      <span class="click-wheel__close-icon" data-close-icon aria-hidden="true">✕</span>

      {%- if section.settings.show_cart_badge -%}
        <span
          class="click-wheel__badge {% if cart.item_count == 0 %}click-wheel__badge--hidden{% endif %}"
          data-cart-badge
          aria-label="{{ 'ipod.cart_count' | t: count: cart.item_count }}"
        >
          {{ cart.item_count | default: 0 }}
        </span>
      {%- endif -%}
    </button>

    {%- comment -%} PREV Button (Left) {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--prev"
      data-action="prev"
      aria-label="{{ 'ipod.previous' | t }}"
      type="button"
    >
      {% render 'icon', name: 'prev' %}
    </button>

    {%- comment -%} NEXT Button (Right) {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--next"
      data-action="next"
      aria-label="{{ 'ipod.next' | t }}"
      type="button"
    >
      {% render 'icon', name: 'next' %}
    </button>

    {%- comment -%} PLAY/PAUSE Button (Bottom) {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--play"
      data-action="music"
      aria-label="{{ 'ipod.play_music' | t }}"
      aria-pressed="false"
      type="button"
    >
      <span class="click-wheel__play-icon" data-play-icon>
        {% render 'icon', name: 'play' %}
      </span>
      <span class="click-wheel__pause-icon" data-pause-icon>
        {% render 'icon', name: 'pause' %}
      </span>
    </button>

    {%- comment -%} Touch Wheel Indicator {%- endcomment -%}
    {%- if section.settings.enable_touch_rotation -%}
      <div
        class="click-wheel__touch-indicator"
        data-touch-indicator
        aria-hidden="true"
      ></div>
    {%- endif -%}

  </div>

  {%- comment -%} Center Select Button {%- endcomment -%}
  <button
    class="click-wheel__center"
    data-action="select"
    aria-label="{{ 'ipod.select' | t }}"
    type="button"
  >
  </button>

</div>

{%- comment -%} Store settings for JavaScript {%- endcomment -%}
<script type="application/json" data-click-wheel-settings>
  {
    "enableTouchRotation": {{ section.settings.enable_touch_rotation | json }},
    "rotationSensitivity": {{ section.settings.rotation_sensitivity | json }}
  }
</script>
```

---

## CSS Implementation

### Base Styles

```liquid
{% stylesheet %}
/* Click Wheel Container */
.click-wheel {
  position: fixed;
  bottom: var(--wheel-margin, 20px);
  left: 50%;
  transform: translateX(-50%);
  z-index: var(--z-wheel, 300);
  width: var(--wheel-size, 232px);
  height: var(--wheel-size, 232px);
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

/* Outer Ring */
.click-wheel__ring {
  position: absolute;
  inset: 0;
  background: var(--color-primary, #E62727);
  border-radius: 50%;
  box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.2);
}

/* Center Button */
.click-wheel__center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: var(--wheel-inner-size, 80px);
  height: var(--wheel-inner-size, 80px);
  background: var(--color-surface, #F3F3F3);
  border: none;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
  transition: transform var(--duration-fast, 150ms) var(--ease-out);
  z-index: 3;
}

.click-wheel__center:hover {
  opacity: 0.95;
}

.click-wheel__center:active {
  transform: translate(-50%, -50%) scale(0.95);
}

.click-wheel__center:focus-visible {
  outline: 3px solid var(--color-primary, #E62727);
  outline-offset: 4px;
}

/* Button Base Styles */
.click-wheel__btn {
  position: absolute;
  background: transparent;
  border: none;
  color: var(--color-text-light, #F3F3F3);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity var(--duration-fast, 150ms) var(--ease-out);
  z-index: 2;
  padding: 8px;
  min-width: 44px;
  min-height: 44px;
}

.click-wheel__btn:hover {
  opacity: 0.8;
}

.click-wheel__btn:active {
  opacity: 0.6;
}

.click-wheel__btn:focus-visible {
  outline: 3px solid #FFFFFF;
  outline-offset: 4px;
}

/* Button Positioning */
.click-wheel__btn--menu {
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
}

.click-wheel__btn--prev {
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
}

.click-wheel__btn--next {
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
}

.click-wheel__btn--play {
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
}

/* MENU Button Label */
.click-wheel__label {
  font-family: var(--font-primary, 'Montserrat', sans-serif);
  font-size: 20px;
  font-weight: var(--weight-bold, 700);
  text-transform: uppercase;
  letter-spacing: 0;
  line-height: 24px;
}

/* Close Icon (X) - Hidden by default */
.click-wheel__close-icon {
  display: none;
  font-size: 24px;
  font-weight: 300;
  line-height: 1;
}

/* Modal Open State - Show X, Hide MENU */
body.modal-open .click-wheel__label {
  display: none;
}

body.modal-open .click-wheel__close-icon {
  display: block;
}

body.modal-open .click-wheel__badge {
  display: none;
}

/* Cart Badge */
.click-wheel__badge {
  position: absolute;
  top: -6px;
  right: -6px;
  width: 18px;
  height: 18px;
  background: #000000;
  color: var(--color-text-light, #F3F2EC);
  font-family: var(--font-primary, 'Montserrat', sans-serif);
  font-size: 10px;
  font-weight: var(--weight-bold, 700);
  line-height: 18px;
  text-align: center;
  border-radius: 50%;
  transition: transform var(--duration-normal, 300ms) var(--ease-out);
}

.click-wheel__badge--hidden {
  display: none;
}

/* Badge Pop Animation */
@keyframes badge-pop {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

.click-wheel__badge--animate {
  animation: badge-pop 300ms var(--ease-out);
}

/* Play/Pause Icons */
.click-wheel__play-icon,
.click-wheel__pause-icon {
  width: 26px;
  height: 26px;
}

.click-wheel__pause-icon {
  display: none;
}

/* Music Playing State */
body.music-playing .click-wheel__play-icon {
  display: none;
}

body.music-playing .click-wheel__pause-icon {
  display: block;
}

/* Button Icons */
.click-wheel__btn svg {
  width: 26px;
  height: 26px;
  fill: currentColor;
}

/* Touch Wheel Indicator */
.click-wheel__touch-indicator {
  position: absolute;
  width: 36px;
  height: 36px;
  background: rgba(243, 242, 236, 0.3);
  border-radius: 50%;
  pointer-events: none;
  opacity: 0;
  transition: opacity 150ms ease-out;
  transform: translate(-50%, -50%);
  z-index: 2;
}

.click-wheel__touch-indicator--active {
  opacity: 1;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .click-wheel__center,
  .click-wheel__btn,
  .click-wheel__badge,
  .click-wheel__touch-indicator {
    transition: none;
  }

  .click-wheel__badge--animate {
    animation: none;
  }
}

/* Tablet Breakpoint */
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

  .click-wheel__btn--menu {
    top: 14px;
  }

  .click-wheel__btn--prev {
    left: 14px;
  }

  .click-wheel__btn--next {
    right: 14px;
  }

  .click-wheel__btn--play {
    bottom: 14px;
  }

  .click-wheel__label {
    font-size: 26px;
    line-height: 32px;
  }

  .click-wheel__btn svg,
  .click-wheel__play-icon,
  .click-wheel__pause-icon {
    width: 34px;
    height: 34px;
  }

  .click-wheel__touch-indicator {
    width: 40px;
    height: 40px;
  }
}

/* Desktop Breakpoint */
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

  .click-wheel__btn--menu {
    top: 12px;
  }

  .click-wheel__btn--prev {
    left: 12px;
  }

  .click-wheel__btn--next {
    right: 12px;
  }

  .click-wheel__btn--play {
    bottom: 12px;
  }

  .click-wheel__label {
    font-size: 24px;
    line-height: 29px;
  }

  .click-wheel__btn svg,
  .click-wheel__play-icon,
  .click-wheel__pause-icon {
    width: 30px;
    height: 30px;
  }

  .click-wheel__touch-indicator {
    width: 48px;
    height: 48px;
  }
}
{% endstylesheet %}
```

---

## JavaScript Implementation

### Core Button Handlers

```liquid
{% javascript %}
(function() {
  const wheel = document.querySelector('[data-click-wheel]');
  const ring = document.querySelector('[data-wheel-ring]');
  const touchIndicator = document.querySelector('[data-touch-indicator]');
  const settingsEl = document.querySelector('[data-click-wheel-settings]');

  if (!wheel) return;

  // Parse settings
  const settings = settingsEl ? JSON.parse(settingsEl.textContent) : {
    enableTouchRotation: true,
    rotationSensitivity: 5
  };

  /**
   * Initialize click wheel
   */
  function init() {
    setupButtonHandlers();
    setupCartBadgeUpdates();

    if (settings.enableTouchRotation) {
      setupTouchWheelRotation();
    }

    setupKeyboardNavigation();
  }

  /**
   * Setup button click handlers
   */
  function setupButtonHandlers() {
    wheel.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-action]');
      if (!btn) return;

      const action = btn.dataset.action;
      handleAction(action);
    });
  }

  /**
   * Handle button actions
   */
  function handleAction(action) {
    if (!window.Bassface) {
      console.warn('[ClickWheel] Bassface state manager not found');
      return;
    }

    switch (action) {
      case 'menu':
        handleMenuAction();
        break;

      case 'prev':
        Bassface.emit('carousel:prev');
        break;

      case 'next':
        Bassface.emit('carousel:next');
        break;

      case 'select':
        handleSelectAction();
        break;

      case 'music':
        Bassface.toggleMusic();
        updatePlayButton();
        break;
    }
  }

  /**
   * Handle MENU button action
   */
  function handleMenuAction() {
    if (Bassface.state.modalOpen) {
      Bassface.closeModal();
    } else {
      Bassface.toggleMenu();
    }
  }

  /**
   * Handle CENTER button action
   */
  function handleSelectAction() {
    if (Bassface.state.currentProductHandle) {
      Bassface.openModal(Bassface.state.currentProductHandle);
    }
  }

  /**
   * Update play/pause button state
   */
  function updatePlayButton() {
    const playBtn = wheel.querySelector('[data-action="music"]');
    if (playBtn) {
      playBtn.setAttribute('aria-pressed', Bassface.state.musicPlaying);
    }

    if (Bassface.state.musicPlaying) {
      document.body.classList.add('music-playing');
    } else {
      document.body.classList.remove('music-playing');
    }
  }

  // Initialize
  init();

})();
{% endjavascript %}
```

---

### Cart Badge Updates

```javascript
/**
 * Setup cart badge real-time updates
 */
function setupCartBadgeUpdates() {
  const badge = wheel.querySelector('[data-cart-badge]');
  if (!badge) return;

  // Listen for cart updates from state manager
  if (window.Bassface) {
    Bassface.on('cart:updated', ({ count }) => {
      updateCartBadge(count);
    });
  }

  // Also listen for Shopify cart events
  document.addEventListener('cart:change', (e) => {
    if (e.detail && typeof e.detail.item_count !== 'undefined') {
      updateCartBadge(e.detail.item_count);
    }
  });
}

/**
 * Update cart badge display
 */
function updateCartBadge(count) {
  const badge = wheel.querySelector('[data-cart-badge]');
  if (!badge) return;

  // Update count display
  if (count > 99) {
    badge.textContent = '99+';
  } else {
    badge.textContent = count;
  }

  // Show/hide badge
  if (count > 0) {
    badge.classList.remove('click-wheel__badge--hidden');
  } else {
    badge.classList.add('click-wheel__badge--hidden');
  }

  // Trigger pop animation
  badge.classList.remove('click-wheel__badge--animate');
  void badge.offsetWidth; // Force reflow
  badge.classList.add('click-wheel__badge--animate');
}
```

---

### Touch Wheel Rotation

```javascript
/**
 * Setup touch wheel rotation for carousel scrolling
 */
function setupTouchWheelRotation() {
  if (!ring || !touchIndicator) return;

  let isRotating = false;
  let lastAngle = null;
  let wheelCenter = { x: 0, y: 0 };

  /**
   * Get wheel center coordinates
   */
  function updateWheelCenter() {
    const rect = wheel.getBoundingClientRect();
    wheelCenter = {
      x: rect.left + rect.width / 2,
      y: rect.top + rect.height / 2
    };
  }

  /**
   * Calculate angle from center to point
   */
  function getAngle(x, y) {
    return Math.atan2(y - wheelCenter.y, x - wheelCenter.x) * (180 / Math.PI);
  }

  /**
   * Check if point is on outer ring (not on center button)
   */
  function isOnOuterRing(x, y) {
    const distance = Math.sqrt(
      Math.pow(x - wheelCenter.x, 2) + Math.pow(y - wheelCenter.y, 2)
    );
    const wheelRadius = wheel.offsetWidth / 2;
    const innerRadius = wheel.querySelector('.click-wheel__center').offsetWidth / 2;

    return distance > innerRadius + 10 && distance < wheelRadius;
  }

  /**
   * Position touch indicator
   */
  function positionIndicator(x, y) {
    const angle = getAngle(x, y) * (Math.PI / 180);
    const wheelRadius = wheel.offsetWidth / 2;
    const indicatorRadius = touchIndicator.offsetWidth / 2;
    const distance = wheelRadius - indicatorRadius - 20;

    const indicatorX = wheelCenter.x + Math.cos(angle) * distance;
    const indicatorY = wheelCenter.y + Math.sin(angle) * distance;

    touchIndicator.style.left = `${indicatorX}px`;
    touchIndicator.style.top = `${indicatorY}px`;
  }

  /**
   * Handle rotation start
   */
  function handleRotationStart(x, y) {
    updateWheelCenter();

    if (!isOnOuterRing(x, y)) return;

    isRotating = true;
    lastAngle = getAngle(x, y);

    touchIndicator.classList.add('click-wheel__touch-indicator--active');
    positionIndicator(x, y);
  }

  /**
   * Handle rotation move
   */
  function handleRotationMove(x, y) {
    if (!isRotating) return;

    const currentAngle = getAngle(x, y);
    let angleDelta = currentAngle - lastAngle;

    // Handle angle wrap-around
    if (angleDelta > 180) angleDelta -= 360;
    if (angleDelta < -180) angleDelta += 360;

    // Calculate scroll amount based on sensitivity
    const scrollAmount = angleDelta * settings.rotationSensitivity;

    // Scroll carousel
    const track = document.querySelector('[data-carousel-track]');
    if (track) {
      track.scrollLeft += scrollAmount;
    }

    lastAngle = currentAngle;
    positionIndicator(x, y);
  }

  /**
   * Handle rotation end
   */
  function handleRotationEnd() {
    if (!isRotating) return;

    isRotating = false;
    lastAngle = null;
    touchIndicator.classList.remove('click-wheel__touch-indicator--active');
  }

  // Mouse events
  ring.addEventListener('mousedown', (e) => {
    if (e.target.closest('[data-action]')) return;
    handleRotationStart(e.clientX, e.clientY);
  });

  document.addEventListener('mousemove', (e) => {
    handleRotationMove(e.clientX, e.clientY);
  });

  document.addEventListener('mouseup', handleRotationEnd);

  // Touch events
  ring.addEventListener('touchstart', (e) => {
    if (e.target.closest('[data-action]')) return;
    const touch = e.touches[0];
    handleRotationStart(touch.clientX, touch.clientY);
  }, { passive: true });

  document.addEventListener('touchmove', (e) => {
    if (!isRotating) return;
    const touch = e.touches[0];
    handleRotationMove(touch.clientX, touch.clientY);
  }, { passive: true });

  document.addEventListener('touchend', handleRotationEnd);
  document.addEventListener('touchcancel', handleRotationEnd);
}
```

---

### Keyboard Navigation

```javascript
/**
 * Setup keyboard navigation
 */
function setupKeyboardNavigation() {
  wheel.addEventListener('keydown', (e) => {
    switch (e.key) {
      case 'ArrowLeft':
        e.preventDefault();
        handleAction('prev');
        break;

      case 'ArrowRight':
        e.preventDefault();
        handleAction('next');
        break;

      case 'Enter':
      case ' ':
        e.preventDefault();
        handleAction('select');
        break;

      case 'Escape':
        e.preventDefault();
        if (Bassface.state.modalOpen) {
          Bassface.closeModal();
        } else if (Bassface.state.menuOpen) {
          Bassface.toggleMenu();
        }
        break;

      case 'm':
      case 'M':
        e.preventDefault();
        handleAction('menu');
        break;

      case 'p':
      case 'P':
        e.preventDefault();
        handleAction('music');
        break;
    }
  });
}
```

---

## Integration with State Manager

### Event Flow

```
User clicks button
    ↓
handleAction(action) called
    ↓
Bassface.emit(event) or Bassface.method()
    ↓
State updated
    ↓
Other components react to state change
```

### Events Emitted

| Action | Event | Data |
|--------|-------|------|
| PREV | `carousel:prev` | None |
| NEXT | `carousel:next` | None |
| SELECT | `modal:opened` | `{ handle }` |
| MENU | `menu:toggled` | `{ open }` |
| MUSIC | `music:toggled` | `{ playing }` |

### Events Listened To

| Event | Handler |
|-------|---------|
| `cart:updated` | Update badge count |
| `modal:opened` | Update MENU button to X |
| `modal:closed` | Update MENU button to MENU |
| `music:toggled` | Update play/pause icon |

---

## Performance Optimizations

### 1. Event Delegation

Use single event listener on wheel container:

```javascript
wheel.addEventListener('click', (e) => {
  const btn = e.target.closest('[data-action]');
  if (!btn) return;
  handleAction(btn.dataset.action);
});
```

### 2. Touch Rotation Throttling

Use `requestAnimationFrame` for smooth rotation:

```javascript
let rafId = null;

function handleRotationMove(x, y) {
  if (rafId) return;

  rafId = requestAnimationFrame(() => {
    // Rotation logic here
    rafId = null;
  });
}
```

### 3. CSS Transforms

Use GPU-accelerated transforms for animations:

```css
.click-wheel__center:active {
  transform: translate(-50%, -50%) scale(0.95);
}
```

---

## Accessibility Implementation

### ARIA Attributes

```html
<div class="click-wheel" aria-label="Product navigation wheel">
  <button
    data-action="menu"
    aria-label="Open menu"
    type="button"
  >
    MENU
  </button>

  <button
    data-action="music"
    aria-label="Play music"
    aria-pressed="false"
    type="button"
  >
    <!-- Icon -->
  </button>
</div>
```

### Focus Management

```javascript
// Return focus to wheel after modal closes
Bassface.on('modal:closed', () => {
  const centerBtn = wheel.querySelector('[data-action="select"]');
  if (centerBtn) {
    centerBtn.focus();
  }
});
```

### Screen Reader Announcements

```javascript
function announceAction(message) {
  const announcement = document.createElement('div');
  announcement.setAttribute('role', 'status');
  announcement.setAttribute('aria-live', 'polite');
  announcement.className = 'sr-only';
  announcement.textContent = message;

  document.body.appendChild(announcement);

  setTimeout(() => {
    document.body.removeChild(announcement);
  }, 1000);
}
```

---

## Troubleshooting

### Issue: Buttons not responding

**Cause**: State manager not initialized.

**Solution**: Ensure `bassface-state.liquid` is loaded before click wheel:
```liquid
{% render 'bassface-state' %}
{% section 'click-wheel' %}
```

### Issue: Touch rotation not working

**Cause**: Touch events blocked or indicator not found.

**Solution**: Check that `enable_touch_rotation` is true and indicator element exists.

### Issue: Cart badge not updating

**Cause**: Cart events not being emitted.

**Solution**: Ensure cart operations emit `cart:updated` event:
```javascript
Bassface.updateCart(cart.item_count);
```

### Issue: MENU button not changing to X

**Cause**: `modal-open` class not being added to body.

**Solution**: Verify modal open/close updates body class:
```javascript
document.body.classList.add('modal-open');
```

---

## Testing Checklist

### Visual Testing
- [ ] Click wheel displays at bottom center
- [ ] All buttons visible and properly positioned
- [ ] Cart badge shows when cart has items
- [ ] Touch indicator appears on press and hold
- [ ] MENU button changes to X when modal open
- [ ] Play icon changes to pause when music playing

### Functional Testing
- [ ] MENU button opens/closes menu
- [ ] MENU button closes modal when modal is open
- [ ] PREV button emits `carousel:prev` event
- [ ] NEXT button emits `carousel:next` event
- [ ] CENTER button opens product modal
- [ ] PLAY button toggles music state
- [ ] Touch wheel rotation scrolls carousel
- [ ] Cart badge updates when cart changes
- [ ] Badge shows "99+" for counts over 99

### Responsive Testing
- [ ] Mobile (440px): 232px wheel, 20px bottom margin
- [ ] Tablet (834px): 264px wheel, 24px bottom margin
- [ ] Desktop (1440px): 232px wheel, 32px bottom margin

### Accessibility Testing
- [ ] Keyboard navigation works (arrows, enter, escape)
- [ ] Screen reader announces button labels
- [ ] Focus visible on all buttons
- [ ] Touch targets meet 44x44px minimum
- [ ] Reduced motion preferences respected

### Integration Testing
- [ ] Carousel responds to PREV/NEXT events
- [ ] Menu drawer opens/closes on MENU click
- [ ] Product modal opens on CENTER click
- [ ] Music player responds to PLAY click
- [ ] State manager updates correctly

---

## Implementation Checklist

### Setup
- [ ] Create `sections/click-wheel.liquid`
- [ ] Add schema with settings
- [ ] Add HTML markup with data attributes
- [ ] Add CSS styles (inline)
- [ ] Add JavaScript (inline)

### Core Functionality
- [ ] Button click handlers work
- [ ] State manager integration
- [ ] Event emission for carousel
- [ ] Modal open/close handling
- [ ] Music toggle handling

### Touch Wheel
- [ ] Rotation detection algorithm
- [ ] Touch indicator positioning
- [ ] Scroll amount calculation
- [ ] Mouse and touch event support
- [ ] Boundary detection (outer ring only)

### Cart Badge
- [ ] Real-time updates
- [ ] Pop animation on change
- [ ] Show/hide based on count
- [ ] Max display "99+"

### Accessibility
- [ ] ARIA labels on all buttons
- [ ] Keyboard navigation
- [ ] Focus styles
- [ ] Screen reader support
- [ ] Reduced motion support

---

## Success Criteria

The click wheel implementation is complete when:

- ✅ All 5 buttons work correctly (MENU, PREV, NEXT, PLAY, CENTER)
- ✅ Touch wheel rotation scrolls carousel smoothly
- ✅ Cart badge displays and updates in real-time
- ✅ MENU button changes to X when modal is open
- ✅ Play/pause icon toggles based on music state
- ✅ Touch indicator appears and follows touch point
- ✅ Responsive on all breakpoints
- ✅ Accessible via keyboard and screen reader
- ✅ Smooth performance (60fps)
- ✅ Integration with all components works
- ✅ All tests pass

---

## Dependencies

### Required Files
- `snippets/bassface-state.liquid` - State manager (must load first)
- `snippets/css-variables.liquid` - Design tokens
- `snippets/icon.liquid` - Button icons (prev, next, play, pause)

### Required Events
- `carousel:prev` - Listened by carousel
- `carousel:next` - Listened by carousel
- `cart:updated` - Emitted by cart operations

### Optional Dependencies
- `sections/product-carousel.liquid` - For navigation
- `sections/menu-overlay.liquid` - For menu toggle
- `sections/product-modal-shell.liquid` - For product modal
- `sections/youtube-player.liquid` - For music playback

---

## Example Usage in Template

Add to `templates/index.json`:

```json
{
  "sections": {
    "click-wheel": {
      "type": "click-wheel",
      "settings": {
        "show_cart_badge": true,
        "enable_touch_rotation": true,
        "rotation_sensitivity": 5
      }
    }
  },
  "order": ["ipod-header", "product-carousel", "click-wheel"]
}
```

---

## Notes for Developer

- **Load order matters**: State manager must load before click wheel
- **Test on real devices**: Touch rotation behaves differently on actual touch screens
- **Performance**: Use RAF for rotation to maintain 60fps
- **Accessibility**: Ensure all buttons have proper ARIA labels
- **Edge cases**: Handle scenarios where carousel has no products
- **Mobile Safari**: Test touch events thoroughly on iOS
- **Badge animation**: Use `void element.offsetWidth` to force reflow for animation restart
