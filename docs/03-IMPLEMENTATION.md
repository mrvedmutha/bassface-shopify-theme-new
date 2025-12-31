# Bassface Theme - Implementation Guide

This document provides the technical implementation details for building the Bassface Shopify theme.

---

## Table of Contents

1. [Architecture](#architecture)
2. [JavaScript State Management](#javascript-state-management)
3. [Smooth Scrolling Setup](#smooth-scrolling-setup)
4. [Component Implementation](#component-implementation)
5. [Product Image Strategy](#product-image-strategy)
6. [AppShell Modal Pattern](#appshell-modal-pattern)
7. [YouTube Player Integration](#youtube-player-integration)
8. [AJAX Cart](#ajax-cart)
9. [File-by-File Implementation](#file-by-file-implementation)

---

## Architecture

### Layer System

```
+--------------------------------------------------+
|  Z-600: Toast/Notifications                       |
+--------------------------------------------------+
|  Z-500: Product Modal Content                     |
+--------------------------------------------------+
|  Z-400: Modal Backdrop (blur)                     |
+--------------------------------------------------+
|  Z-300: Click Wheel (always on top)              |
+--------------------------------------------------+
|  Z-200: Menu Overlay                             |
+--------------------------------------------------+
|  Z-100: Header                                   |
+--------------------------------------------------+
|  Z-10:  Product Carousel                         |
+--------------------------------------------------+
|  Z-1:   Background                               |
+--------------------------------------------------+
```

### Event Flow

```
User Action → Click Wheel → Event Dispatch → State Update → UI React
                                ↓
                        Hash Change (for modal)
                                ↓
                        Fetch Product Section
                                ↓
                        Inject into Modal Shell
```

---

## JavaScript State Management

### Central State Manager (`snippets/bassface-state.liquid`)

```javascript
window.Bassface = {
  // Application State
  state: {
    menuOpen: false,
    modalOpen: false,
    musicPlaying: false,
    currentProductIndex: 0,
    currentProductHandle: null,
    products: [],
    cartCount: 0
  },

  // Event Bus
  events: new EventTarget(),

  // Emit custom event
  emit(eventName, detail = {}) {
    this.events.dispatchEvent(new CustomEvent(eventName, { detail }));
    console.log(`[Bassface] ${eventName}`, detail);
  },

  // Subscribe to event
  on(eventName, callback) {
    this.events.addEventListener(eventName, (e) => callback(e.detail));
  },

  // State Mutations
  toggleMenu() {
    this.state.menuOpen = !this.state.menuOpen;
    document.body.classList.toggle('menu-open', this.state.menuOpen);
    this.emit('menu:toggled', { open: this.state.menuOpen });
  },

  openModal(productHandle) {
    this.state.modalOpen = true;
    this.state.currentProductHandle = productHandle;
    document.body.classList.add('modal-open');
    window.location.hash = productHandle;
    this.emit('modal:opened', { handle: productHandle });
  },

  closeModal() {
    this.state.modalOpen = false;
    document.body.classList.remove('modal-open');
    window.location.hash = '';
    this.emit('modal:closed');
  },

  setCurrentProduct(index, handle) {
    this.state.currentProductIndex = index;
    this.state.currentProductHandle = handle;
    this.emit('product:changed', { index, handle });
  },

  toggleMusic() {
    this.state.musicPlaying = !this.state.musicPlaying;
    this.emit('music:toggled', { playing: this.state.musicPlaying });
  },

  updateCart(count) {
    this.state.cartCount = count;
    this.emit('cart:updated', { count });
  }
};

// Initialize on DOM ready
document.addEventListener('DOMContentLoaded', () => {
  // Check for hash on page load
  if (window.location.hash) {
    const handle = window.location.hash.slice(1);
    if (handle && handle !== '') {
      Bassface.openModal(handle);
    }
  }

  // Listen for hash changes
  window.addEventListener('hashchange', () => {
    const hash = window.location.hash.slice(1);
    if (hash) {
      Bassface.openModal(hash);
    } else {
      Bassface.closeModal();
    }
  });
});
```

---

## Smooth Scrolling Setup

### Option 1: Lenis (Recommended)

```html
<!-- In layout/theme.liquid <head> -->
<script src="https://unpkg.com/@studio-freight/lenis@1.0.42/dist/lenis.min.js"></script>
```

```javascript
// Initialize Lenis
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  direction: 'vertical',
  gestureDirection: 'vertical',
  smooth: true,
  mouseMultiplier: 1,
  smoothTouch: false,
  touchMultiplier: 2,
  infinite: false,
});

function raf(time) {
  lenis.raf(time);
  requestAnimationFrame(raf);
}

requestAnimationFrame(raf);
```

### Option 2: GSAP ScrollTrigger

```html
<!-- In layout/theme.liquid <head> -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
```

```javascript
// Initialize GSAP
gsap.registerPlugin(ScrollTrigger);

// Smooth horizontal scroll for carousel
gsap.to('.product-carousel__track', {
  xPercent: -100,
  ease: 'none',
  scrollTrigger: {
    trigger: '.product-carousel',
    start: 'top top',
    end: '+=3000',
    scrub: 1,
    pin: true,
  }
});
```

### Horizontal Carousel Scroll (Without Library)

```javascript
// Native smooth scroll for carousel
const carousel = document.querySelector('.product-carousel__track');
const cards = carousel.querySelectorAll('.product-card');
let currentIndex = 0;

function scrollToProduct(index) {
  const card = cards[index];
  if (!card) return;

  card.scrollIntoView({
    behavior: 'smooth',
    inline: 'center',
    block: 'nearest'
  });

  currentIndex = index;
  Bassface.setCurrentProduct(index, card.dataset.handle);
}

// Listen for wheel navigation
Bassface.on('carousel:next', () => {
  scrollToProduct(Math.min(currentIndex + 1, cards.length - 1));
});

Bassface.on('carousel:prev', () => {
  scrollToProduct(Math.max(currentIndex - 1, 0));
});
```

---

## Component Implementation

### Click Wheel Structure

```liquid
{%- comment -%}sections/click-wheel.liquid{%- endcomment -%}

<div class="click-wheel" data-click-wheel>
  {%- comment -%} Outer ring with buttons {%- endcomment -%}
  <div class="click-wheel__ring">

    {%- comment -%} MENU / Close button {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--menu"
      data-action="menu"
      aria-label="{{ 'ipod.menu' | t }}"
    >
      <span class="click-wheel__label">{{ 'ipod.menu' | t }}</span>
      {%- if cart.item_count > 0 -%}
        <span class="click-wheel__badge">{{ cart.item_count }}</span>
      {%- endif -%}
    </button>

    {%- comment -%} Previous button {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--prev"
      data-action="prev"
      aria-label="{{ 'ipod.previous' | t }}"
    >
      {% render 'icon', name: 'prev' %}
    </button>

    {%- comment -%} Next button {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--next"
      data-action="next"
      aria-label="{{ 'ipod.next' | t }}"
    >
      {% render 'icon', name: 'next' %}
    </button>

    {%- comment -%} Play/Pause button {%- endcomment -%}
    <button
      class="click-wheel__btn click-wheel__btn--play"
      data-action="music"
      aria-label="{{ 'ipod.play_music' | t }}"
    >
      {% render 'icon', name: 'play' %}
    </button>

  </div>

  {%- comment -%} Center select button {%- endcomment -%}
  <button
    class="click-wheel__center"
    data-action="select"
    aria-label="{{ 'ipod.select' | t }}"
  >
  </button>
</div>

{% stylesheet %}
.click-wheel {
  position: fixed;
  bottom: var(--wheel-margin, 20px);
  left: 50%;
  transform: translateX(-50%);
  z-index: var(--z-wheel);
  width: var(--wheel-size);
  height: var(--wheel-size);
}

.click-wheel__ring {
  position: absolute;
  inset: 0;
  background: var(--color-primary);
  border-radius: 50%;
  box-shadow: var(--shadow-wheel);
}

.click-wheel__center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: var(--wheel-inner-size);
  height: var(--wheel-inner-size);
  background: var(--color-surface);
  border: none;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: var(--shadow-md);
  transition: transform var(--duration-fast) var(--ease-out);
}

.click-wheel__center:active {
  transform: translate(-50%, -50%) scale(0.95);
}

.click-wheel__btn {
  position: absolute;
  background: transparent;
  border: none;
  color: var(--color-text-light);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity var(--duration-fast);
}

.click-wheel__btn:hover {
  opacity: 0.8;
}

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

.click-wheel__label {
  font-family: var(--font-wheel);
  font-size: var(--text-wheel);
  font-weight: var(--weight-bold);
  text-transform: uppercase;
}

.click-wheel__badge {
  position: absolute;
  top: -4px;
  right: -4px;
  width: 18px;
  height: 18px;
  background: var(--color-text);
  color: var(--color-text-light);
  font-size: 10px;
  font-weight: var(--weight-bold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Modal open state - show X instead of MENU */
body.modal-open .click-wheel__btn--menu .click-wheel__label {
  display: none;
}

body.modal-open .click-wheel__btn--menu::after {
  content: '✕';
  font-size: 20px;
}
{% endstylesheet %}

{% javascript %}
(function() {
  const wheel = document.querySelector('[data-click-wheel]');
  if (!wheel) return;

  wheel.addEventListener('click', (e) => {
    const btn = e.target.closest('[data-action]');
    if (!btn) return;

    const action = btn.dataset.action;

    switch (action) {
      case 'menu':
        if (Bassface.state.modalOpen) {
          Bassface.closeModal();
        } else {
          Bassface.toggleMenu();
        }
        break;
      case 'prev':
        Bassface.emit('carousel:prev');
        break;
      case 'next':
        Bassface.emit('carousel:next');
        break;
      case 'select':
        if (Bassface.state.currentProductHandle) {
          Bassface.openModal(Bassface.state.currentProductHandle);
        }
        break;
      case 'music':
        Bassface.toggleMusic();
        break;
    }
  });
})();
{% endjavascript %}
```

---

## Product Image Strategy

### Using Shopify Product Images

Products will use transparent WebP images uploaded to Shopify's product media.

```liquid
{%- comment -%} In product-card block or carousel {%- endcomment -%}

{%- assign product_image = product.featured_image -%}

<div class="product-card" data-handle="{{ product.handle }}">
  <div class="product-card__image">
    {{ product_image | image_url: width: 800 | image_tag:
      loading: 'lazy',
      class: 'product-card__img',
      widths: '400, 600, 800, 1000',
      sizes: '(min-width: 1440px) 320px, (min-width: 834px) 280px, 200px'
    }}
  </div>
</div>
```

### CSS for Transparent Images

```css
.product-card__image {
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.product-card__img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  /* No background - transparent */
}
```

### Image Requirements for Upload

| Requirement | Value |
|-------------|-------|
| Format | WebP (preferred) or PNG |
| Background | Transparent |
| Size | 1000x1000px minimum |
| Aspect Ratio | 1:1 (square) |
| File Size | < 500KB |

---

## AppShell Modal Pattern

### Modal Shell (`sections/product-modal-shell.liquid`)

```liquid
<div class="modal" data-modal-shell aria-hidden="true">
  {%- comment -%} Blurred background {%- endcomment -%}
  <div class="modal__backdrop" data-modal-backdrop></div>

  {%- comment -%} Content container {%- endcomment -%}
  <div class="modal__container">
    <div class="modal__content" data-modal-content>
      {%- comment -%} Content injected via JavaScript {%- endcomment -%}
    </div>
  </div>
</div>

{% javascript %}
(function() {
  const shell = document.querySelector('[data-modal-shell]');
  const content = document.querySelector('[data-modal-content]');
  const backdrop = document.querySelector('[data-modal-backdrop]');

  if (!shell) return;

  // Listen for modal open
  Bassface.on('modal:opened', async ({ handle }) => {
    shell.setAttribute('aria-hidden', 'false');
    shell.classList.add('modal--open');

    try {
      // Fetch product section
      const response = await fetch(
        `/products/${handle}?section_id=product-modal-content`
      );

      if (!response.ok) throw new Error('Product not found');

      const html = await response.text();
      content.innerHTML = html;

      // Set backdrop image
      const img = content.querySelector('[data-product-image]');
      if (img) {
        backdrop.style.backgroundImage = `url(${img.src})`;
      }

      // Initialize form handlers
      initializeProductForm();

    } catch (error) {
      console.error('Failed to load product:', error);
      Bassface.closeModal();
    }
  });

  // Listen for modal close
  Bassface.on('modal:closed', () => {
    shell.setAttribute('aria-hidden', 'true');
    shell.classList.remove('modal--open');
    content.innerHTML = '';
    backdrop.style.backgroundImage = '';
  });

  // Close on backdrop click
  backdrop.addEventListener('click', () => {
    Bassface.closeModal();
  });

  // Close on Escape key
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && Bassface.state.modalOpen) {
      Bassface.closeModal();
    }
  });

  function initializeProductForm() {
    const form = content.querySelector('[data-product-form]');
    if (!form) return;

    form.addEventListener('submit', async (e) => {
      e.preventDefault();

      const formData = new FormData(form);

      try {
        const response = await fetch('/cart/add.js', {
          method: 'POST',
          body: formData
        });

        const data = await response.json();

        // Update cart count
        const cartResponse = await fetch('/cart.js');
        const cart = await cartResponse.json();
        Bassface.updateCart(cart.item_count);

        // Show success feedback
        Bassface.emit('cart:added', { item: data });

      } catch (error) {
        console.error('Add to cart failed:', error);
      }
    });
  }
})();
{% endjavascript %}

{% stylesheet %}
.modal {
  position: fixed;
  inset: 0;
  z-index: var(--z-modal-backdrop);
  opacity: 0;
  visibility: hidden;
  transition: opacity var(--duration-normal), visibility var(--duration-normal);
}

.modal--open {
  opacity: 1;
  visibility: visible;
}

.modal__backdrop {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  filter: blur(30px);
  transform: scale(1.1);
  opacity: 0.5;
}

.modal__backdrop::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
}

.modal__container {
  position: relative;
  z-index: var(--z-modal);
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: var(--header-height) var(--page-margin) calc(var(--wheel-size) + var(--wheel-margin) + 20px);
}

.modal__content {
  flex: 1;
  overflow-y: auto;
  background: var(--color-surface);
  border-radius: 16px;
  max-width: 500px;
  margin: 0 auto;
  width: 100%;
}
{% endstylesheet %}
```

### Modal Content (`sections/product-modal-content.liquid`)

```liquid
{%- comment -%}
  This section is fetched via JavaScript and injected into the modal.
  It is never rendered directly on a page.
{%- endcomment -%}

<div class="product-modal" data-product="{{ product.handle }}">
  {%- comment -%} Header {%- endcomment -%}
  <div class="product-modal__header">
    <h2 class="product-modal__title">{{ product.title }}</h2>
    <span class="product-modal__badge">{{ product.type | default: 'Merch' }}</span>
  </div>

  {%- comment -%} Image {%- endcomment -%}
  <div class="product-modal__image">
    {{ product.featured_image | image_url: width: 800 | image_tag:
      data-product-image: true,
      class: 'product-modal__img'
    }}
  </div>

  {%- comment -%} Description (collapsible) {%- endcomment -%}
  <details class="product-modal__details">
    <summary>{{ 'modal.more_info' | t }}</summary>
    <div class="product-modal__description">
      {{ product.description }}
    </div>
  </details>

  {%- comment -%} Add to Cart Form {%- endcomment -%}
  {%- form 'product', product, data-product-form: true -%}
    <input type="hidden" name="id" value="{{ product.selected_or_first_available_variant.id }}">

    {%- comment -%} Size Selector {%- endcomment -%}
    {%- if product.has_only_default_variant == false -%}
      {%- for option in product.options_with_values -%}
        <div class="product-modal__option">
          <label class="product-modal__option-label">{{ option.name }}</label>
          <div class="product-modal__option-values">
            {%- for value in option.values -%}
              <button
                type="button"
                class="product-modal__option-btn {% if option.selected_value == value %}is-selected{% endif %}"
                data-option-value="{{ value }}"
              >
                {{ value }}
              </button>
            {%- endfor -%}
          </div>
        </div>
      {%- endfor -%}
    {%- endif -%}

    {%- comment -%} Add to Cart Button {%- endcomment -%}
    <button
      type="submit"
      class="product-modal__submit"
      {% if product.available == false %}disabled{% endif %}
    >
      {%- if product.available -%}
        {{ 'modal.add_to_cart' | t }} - {{ product.price | money }}
      {%- else -%}
        {{ 'modal.sold_out' | t }}
      {%- endif -%}
    </button>
  {%- endform -%}
</div>
```

---

## YouTube Player Integration

### YouTube Section (`sections/youtube-player.liquid`)

```liquid
<div class="youtube-player" data-youtube-player>
  {%- comment -%} Hidden iframe {%- endcomment -%}
  <div id="youtube-iframe" data-playlist-id="{{ section.settings.playlist_id }}"></div>

  {%- comment -%} Now Playing Bar (shown when playing) {%- endcomment -%}
  <div class="youtube-player__now-playing" data-now-playing>
    <div class="youtube-player__icon">
      {% render 'icon', name: 'play' %}
    </div>
    <span class="youtube-player__text">
      {{ 'ipod.now_playing' | t }}: <span data-track-title></span>
    </span>
  </div>
</div>

{% schema %}
{
  "name": "YouTube player",
  "settings": [
    {
      "type": "text",
      "id": "playlist_id",
      "label": "YouTube playlist ID",
      "info": "The playlist ID from YouTube URL (e.g., PLxxxxxx)"
    }
  ]
}
{% endschema %}

{% javascript %}
// Load YouTube IFrame API
const tag = document.createElement('script');
tag.src = 'https://www.youtube.com/iframe_api';
document.head.appendChild(tag);

let player;

window.onYouTubeIframeAPIReady = function() {
  const container = document.querySelector('[data-youtube-player]');
  const playlistId = document.getElementById('youtube-iframe').dataset.playlistId;

  if (!playlistId) return;

  player = new YT.Player('youtube-iframe', {
    height: '0',
    width: '0',
    playerVars: {
      listType: 'playlist',
      list: playlistId,
      autoplay: 0,
      loop: 1,
      controls: 0
    },
    events: {
      onReady: onPlayerReady,
      onStateChange: onPlayerStateChange
    }
  });
};

function onPlayerReady(event) {
  // Listen for music toggle
  Bassface.on('music:toggled', ({ playing }) => {
    if (playing) {
      player.playVideo();
    } else {
      player.pauseVideo();
    }
  });
}

function onPlayerStateChange(event) {
  const nowPlaying = document.querySelector('[data-now-playing]');
  const trackTitle = document.querySelector('[data-track-title]');

  if (event.data === YT.PlayerState.PLAYING) {
    nowPlaying.classList.add('is-visible');
    const videoData = player.getVideoData();
    trackTitle.textContent = videoData.title;
  } else {
    nowPlaying.classList.remove('is-visible');
  }
}
{% endjavascript %}

{% stylesheet %}
.youtube-player {
  position: fixed;
  bottom: calc(var(--wheel-size) + var(--wheel-margin) + 60px);
  left: 50%;
  transform: translateX(-50%);
  z-index: var(--z-menu);
}

.youtube-player__now-playing {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--color-menu-bg);
  color: var(--color-text-light);
  padding: 8px 16px;
  border-radius: 8px;
  font-size: var(--text-sm);
  opacity: 0;
  transform: translateY(10px);
  transition: opacity var(--duration-normal), transform var(--duration-normal);
}

.youtube-player__now-playing.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.youtube-player__icon {
  width: 20px;
  height: 20px;
}

#youtube-iframe {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
  pointer-events: none;
}
{% endstylesheet %}
```

---

## AJAX Cart

### Cart Operations

```javascript
// Add to cart
async function addToCart(variantId, quantity = 1) {
  const response = await fetch('/cart/add.js', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      id: variantId,
      quantity: quantity
    })
  });
  return response.json();
}

// Get cart
async function getCart() {
  const response = await fetch('/cart.js');
  return response.json();
}

// Update cart
async function updateCart(updates) {
  const response = await fetch('/cart/update.js', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ updates })
  });
  return response.json();
}

// Remove from cart
async function removeFromCart(lineItemKey) {
  const response = await fetch('/cart/change.js', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      id: lineItemKey,
      quantity: 0
    })
  });
  return response.json();
}
```

---

## File-by-File Implementation

### Implementation Order

1. **Foundation**
   - `docs/` folder (this documentation)
   - Update `.shopifyignore` to include `docs/*`
   - `snippets/bassface-state.liquid` - State manager
   - `snippets/icon.liquid` - Icon renderer
   - Update `snippets/css-variables.liquid` - Design tokens

2. **Layout**
   - Update `layout/theme.liquid` - Include state manager, fonts, section groups

3. **Homepage Sections**
   - `sections/ipod-header.liquid` - Logo + product info
   - `sections/product-carousel.liquid` - Product grid
   - `sections/click-wheel.liquid` - iPod navigation
   - `sections/menu-overlay.liquid` - Navigation drawer

4. **Modal System**
   - `sections/product-modal-shell.liquid` - Modal container
   - `sections/product-modal-content.liquid` - Fetched content

5. **Music Player**
   - `sections/youtube-player.liquid` - Background music

6. **Templates**
   - Update `templates/index.json` - Configure homepage

7. **Assets**
   - `assets/icons.svg` - SVG sprite
   - Update `assets/critical.css` - Global styles

8. **Locales**
   - Update `locales/en.default.json` - Translations
   - Update `locales/en.default.schema.json` - Schema translations

---

## Testing Checklist

### Functionality
- [ ] Click wheel buttons work (menu, prev, next, play, select)
- [ ] Carousel scrolls smoothly
- [ ] Product modal opens/closes
- [ ] Hash routing works (back/forward buttons)
- [ ] Add to cart works
- [ ] Cart count updates
- [ ] YouTube playback works
- [ ] Menu overlay opens/closes

### Responsive
- [ ] Mobile (440px) - wheel 232px
- [ ] Tablet (834px) - wheel 264px
- [ ] Desktop (1440px) - wheel 232px

### Performance
- [ ] Images lazy load
- [ ] Fonts preloaded
- [ ] JS bundle size < 50KB
- [ ] First contentful paint < 2s

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader labels present
- [ ] Focus states visible
- [ ] Color contrast passes WCAG AA
