# Menu Overlay Section - Implementation Guide

## File Structure

Create the following file:
```
sections/menu-overlay.liquid
```

This section will contain:
- Liquid markup for menu structure
- Inline CSS (using `{% stylesheet %}`)
- Inline JavaScript (using `{% javascript %}`)

---

## Liquid Template Structure

### Section Schema

```liquid
{% schema %}
{
  "name": "Menu Overlay",
  "settings": [
    {
      "type": "link_list",
      "id": "menu",
      "label": "Navigation Menu",
      "default": "main-menu",
      "info": "Select the menu to display"
    },
    {
      "type": "checkbox",
      "id": "show_search",
      "label": "Show Search Icon",
      "default": true
    },
    {
      "type": "checkbox",
      "id": "show_cart",
      "label": "Show Cart Icon",
      "default": true
    },
    {
      "type": "url",
      "id": "cart_url",
      "label": "Cart Link",
      "default": "/cart"
    }
  ],
  "presets": [
    {
      "name": "Menu Overlay"
    }
  ]
}
{% endschema %}
```

### HTML Markup

```liquid
{%- assign menu = linklists[section.settings.menu] -%}

<nav
  class="menu-overlay"
  data-menu-overlay
  role="navigation"
  aria-label="{{ 'navigation.main_menu' | t }}"
  aria-hidden="true"
>
  <div class="menu-overlay__container">

    {%- comment -%} Navigation Links {%- endcomment -%}
    <ul class="menu-overlay__nav" role="menubar">
      {%- for link in menu.links -%}
        <li class="menu-overlay__item" role="none">
          <a
            href="{{ link.url }}"
            class="menu-overlay__link {% if link.active %}menu-overlay__link--active{% endif %}"
            role="menuitem"
            {% if link.active %}aria-current="page"{% endif %}
          >
            {{ link.title }}
          </a>
        </li>
      {%- endfor -%}
    </ul>

    {%- comment -%} Utility Icons {%- endcomment -%}
    <div class="menu-overlay__icons">

      {%- if section.settings.show_search -%}
        <button
          class="menu-overlay__icon-btn"
          data-action="search"
          aria-label="{{ 'general.search' | t }}"
          type="button"
        >
          {% render 'icon', name: 'search' %}
        </button>
      {%- endif -%}

      {%- if section.settings.show_cart -%}
        <a
          href="{{ section.settings.cart_url }}"
          class="menu-overlay__icon-btn menu-overlay__cart"
          aria-label="{{ 'cart.title' | t }}"
          data-cart-link
        >
          {% render 'icon', name: 'cart' %}
          <span
            class="menu-overlay__badge {% if cart.item_count == 0 %}menu-overlay__badge--hidden{% endif %}"
            data-cart-badge
          >
            {{ cart.item_count }}
          </span>
        </a>
      {%- endif -%}

    </div>

  </div>
</nav>
```

---

## CSS Implementation

### Base Styles

```liquid
{% stylesheet %}
/* Menu Overlay Container */
.menu-overlay {
  position: fixed;
  bottom: 264px; /* Mobile default */
  left: 50%;
  transform: translateX(-50%);
  z-index: var(--z-menu, 200);
  width: calc(100% - 32px);
  max-width: 400px;
  height: 48px;
  background: var(--color-menu-bg, #1A1A1A);
  border-radius: 12px;
  box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.3);
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transition: opacity 300ms var(--ease-out),
              transform 300ms var(--ease-out),
              visibility 300ms;
}

.menu-overlay--open {
  opacity: 1;
  visibility: visible;
  pointer-events: auto;
}

/* Animation States */
.menu-overlay--opening {
  animation: menu-slide-up 300ms var(--ease-out) forwards;
}

.menu-overlay--closing {
  animation: menu-slide-down 300ms var(--ease-out) forwards;
}

@keyframes menu-slide-up {
  from {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}

@keyframes menu-slide-down {
  from {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
  to {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
}

/* Container Layout */
.menu-overlay__container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 100%;
  padding: 8px 16px;
}

/* Navigation List */
.menu-overlay__nav {
  display: flex;
  align-items: center;
  gap: 4px;
  list-style: none;
  margin: 0;
  padding: 0;
}

/* Navigation Link */
.menu-overlay__link {
  display: flex;
  align-items: center;
  padding: 6px 12px;
  font-family: var(--font-primary, 'Montserrat', sans-serif);
  font-size: 14px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--color-text-light, #F3F2EC);
  text-decoration: none;
  border-radius: 8px;
  transition: background 150ms ease-out, color 150ms ease-out;
}

.menu-overlay__link:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #FFFFFF;
}

.menu-overlay__link--active {
  background: var(--color-text-light, #F3F2EC);
  color: var(--color-text, #000000);
}

.menu-overlay__link:focus-visible {
  outline: 2px solid #FFFFFF;
  outline-offset: 2px;
}

/* Icons Container */
.menu-overlay__icons {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* Icon Button */
.menu-overlay__icon-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: transparent;
  border: none;
  border-radius: 8px;
  color: var(--color-text-light, #F3F2EC);
  cursor: pointer;
  position: relative;
  transition: background 150ms ease-out, color 150ms ease-out;
}

.menu-overlay__icon-btn:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #FFFFFF;
}

.menu-overlay__icon-btn:active {
  transform: scale(0.95);
}

.menu-overlay__icon-btn:focus-visible {
  outline: 2px solid #FFFFFF;
  outline-offset: 2px;
}

.menu-overlay__icon-btn svg {
  width: 18px;
  height: 18px;
  fill: currentColor;
}

/* Cart Badge */
.menu-overlay__badge {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 16px;
  height: 16px;
  padding: 0 4px;
  background: var(--color-primary, #E62727);
  color: #FFFFFF;
  font-size: 10px;
  font-weight: 700;
  line-height: 16px;
  text-align: center;
  border-radius: 8px;
}

.menu-overlay__badge--hidden {
  display: none;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .menu-overlay {
    transition: opacity 150ms, visibility 150ms;
  }
  .menu-overlay--opening,
  .menu-overlay--closing {
    animation: none;
  }
}

/* Tablet */
@media (min-width: 834px) {
  .menu-overlay {
    bottom: 304px;
    width: auto;
    max-width: 500px;
    height: 52px;
    border-radius: 14px;
  }
  .menu-overlay__container {
    padding: 8px 20px;
  }
  .menu-overlay__nav {
    gap: 6px;
  }
  .menu-overlay__link {
    padding: 6px 14px;
  }
  .menu-overlay__icons {
    gap: 6px;
  }
  .menu-overlay__icon-btn {
    width: 36px;
    height: 36px;
  }
}

/* Desktop */
@media (min-width: 1440px) {
  .menu-overlay {
    bottom: 280px;
    max-width: 600px;
    height: 56px;
    border-radius: 16px;
  }
  .menu-overlay__container {
    padding: 8px 24px;
  }
  .menu-overlay__nav {
    gap: 8px;
  }
  .menu-overlay__link {
    font-size: 16px;
    padding: 8px 16px;
  }
  .menu-overlay__icons {
    gap: 8px;
  }
  .menu-overlay__icon-btn {
    width: 40px;
    height: 40px;
  }
  .menu-overlay__icon-btn svg {
    width: 20px;
    height: 20px;
  }
}
{% endstylesheet %}
```

---

## JavaScript Implementation

```liquid
{% javascript %}
(function() {
  const menu = document.querySelector('[data-menu-overlay]');
  if (!menu) return;

  function init() {
    setupStateListener();
    setupClickOutside();
    setupKeyboardNav();
    setupCartBadge();
  }

  function setupStateListener() {
    if (!window.Bassface) return;

    Bassface.on('menu:toggled', ({ open }) => {
      if (open) {
        openMenu();
      } else {
        closeMenu();
      }
    });
  }

  function openMenu() {
    menu.classList.add('menu-overlay--open', 'menu-overlay--opening');
    menu.setAttribute('aria-hidden', 'false');

    menu.addEventListener('animationend', () => {
      menu.classList.remove('menu-overlay--opening');
    }, { once: true });

    // Focus first link
    const firstLink = menu.querySelector('.menu-overlay__link');
    if (firstLink) firstLink.focus();
  }

  function closeMenu() {
    menu.classList.add('menu-overlay--closing');
    menu.setAttribute('aria-hidden', 'true');

    menu.addEventListener('animationend', () => {
      menu.classList.remove('menu-overlay--open', 'menu-overlay--closing');
    }, { once: true });
  }

  function setupClickOutside() {
    document.addEventListener('click', (e) => {
      if (!Bassface?.state.menuOpen) return;
      if (!menu.contains(e.target) && !e.target.closest('[data-action="menu"]')) {
        Bassface.toggleMenu();
      }
    });
  }

  function setupKeyboardNav() {
    menu.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        Bassface.toggleMenu();
      }
    });
  }

  function setupCartBadge() {
    if (!window.Bassface) return;

    Bassface.on('cart:updated', ({ count }) => {
      const badge = menu.querySelector('[data-cart-badge]');
      if (!badge) return;

      badge.textContent = count > 99 ? '99+' : count;
      badge.classList.toggle('menu-overlay__badge--hidden', count === 0);
    });
  }

  init();
})();
{% endjavascript %}
```

---

## Testing Checklist

- [ ] Menu opens on MENU button click
- [ ] Menu closes on second click
- [ ] Click outside closes menu
- [ ] Escape key closes menu
- [ ] Navigation links work
- [ ] Active link highlighted
- [ ] Cart badge updates
- [ ] Responsive at all breakpoints
- [ ] Keyboard navigation works
- [ ] Focus management correct

---

## Success Criteria

- ✅ Menu opens/closes smoothly
- ✅ All links functional
- ✅ Active state displays correctly
- ✅ Cart badge updates in real-time
- ✅ Accessible via keyboard
- ✅ Responsive design works
