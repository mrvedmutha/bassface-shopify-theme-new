# Product Modal Section - Implementation Guide

## File Structure

Two files needed:
```
sections/product-modal-shell.liquid  - Modal container (always present)
sections/product-modal-content.liquid - Product content (fetched via AJAX)
```

---

## Modal Shell - Liquid Markup

```liquid
{% schema %}
{
  "name": "Product Modal Shell",
  "settings": []
}
{% endschema %}

<div class="modal" data-modal-shell aria-hidden="true" role="dialog" aria-modal="true">
  <div class="modal__backdrop" data-modal-backdrop></div>
  <div class="modal__container">
    <div class="modal__content" data-modal-content>
      <div class="modal__loading" data-modal-loading>
        <div class="modal__spinner"></div>
      </div>
    </div>
  </div>
</div>
```

---

## Modal Shell - CSS

```liquid
{% stylesheet %}
.modal {
  position: fixed;
  inset: 0;
  z-index: var(--z-modal-backdrop, 400);
  opacity: 0;
  visibility: hidden;
  transition: opacity 300ms, visibility 300ms;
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
}

.modal__backdrop::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
}

.modal__container {
  position: relative;
  z-index: var(--z-modal, 500);
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 80px 16px 300px;
}

.modal__content {
  background: #FFFFFF;
  border-radius: 16px;
  width: 100%;
  max-width: 500px;
  max-height: 70vh;
  overflow-y: auto;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.modal__loading {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 300px;
}

.modal__spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #E0E0E0;
  border-top-color: #E62727;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

@media (min-width: 834px) {
  .modal__content { max-height: 75vh; }
}

@media (min-width: 1440px) {
  .modal__container { padding: 100px 40px 320px; }
  .modal__content { max-height: 80vh; }
}
{% endstylesheet %}
```

---

## Modal Shell - JavaScript

```liquid
{% javascript %}
(function() {
  const shell = document.querySelector('[data-modal-shell]');
  const content = document.querySelector('[data-modal-content]');
  const backdrop = document.querySelector('[data-modal-backdrop]');

  if (!shell) return;

  Bassface.on('modal:opened', async ({ handle }) => {
    shell.classList.add('modal--open');
    shell.setAttribute('aria-hidden', 'false');
    document.body.classList.add('modal-open');

    try {
      const response = await fetch(`/products/${handle}?section_id=product-modal-content`);
      const html = await response.text();
      content.innerHTML = html;

      const img = content.querySelector('[data-product-image]');
      if (img) backdrop.style.backgroundImage = `url(${img.src})`;

      initProductForm();
    } catch (error) {
      console.error('Failed to load product:', error);
      Bassface.closeModal();
    }
  });

  Bassface.on('modal:closed', () => {
    shell.classList.remove('modal--open');
    shell.setAttribute('aria-hidden', 'true');
    document.body.classList.remove('modal-open');
    content.innerHTML = '<div class="modal__loading"><div class="modal__spinner"></div></div>';
    backdrop.style.backgroundImage = '';
  });

  backdrop.addEventListener('click', () => Bassface.closeModal());

  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && Bassface.state.modalOpen) {
      Bassface.closeModal();
    }
  });

  function initProductForm() {
    const form = content.querySelector('[data-product-form]');
    if (!form) return;

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      const formData = new FormData(form);

      const response = await fetch('/cart/add.js', {
        method: 'POST',
        body: formData
      });

      const cart = await fetch('/cart.js').then(r => r.json());
      Bassface.updateCart(cart.item_count);
      Bassface.emit('cart:added');
    });
  }
})();
{% endjavascript %}
```

---

## Product Modal Content

```liquid
{%- comment -%} sections/product-modal-content.liquid {%- endcomment -%}

<div class="product-modal" data-product="{{ product.handle }}">
  <div class="product-modal__header">
    <h2 class="product-modal__title">{{ product.title }}</h2>
    <span class="product-modal__badge">{{ product.type | default: 'Merch' }}</span>
  </div>

  <div class="product-modal__image">
    {{ product.featured_image | image_url: width: 800 | image_tag:
      data-product-image: true,
      class: 'product-modal__img'
    }}
  </div>

  <details class="product-modal__details">
    <summary>{{ 'modal.more_info' | t }}</summary>
    <div class="product-modal__description">{{ product.description }}</div>
  </details>

  {%- form 'product', product, data-product-form: true -%}
    <input type="hidden" name="id" value="{{ product.selected_or_first_available_variant.id }}">

    {%- if product.has_only_default_variant == false -%}
      {%- for option in product.options_with_values -%}
        <div class="product-modal__option">
          <label>{{ option.name }}</label>
          <div class="product-modal__option-values">
            {%- for value in option.values -%}
              <button type="button" class="product-modal__option-btn" data-option-value="{{ value }}">
                {{ value }}
              </button>
            {%- endfor -%}
          </div>
        </div>
      {%- endfor -%}
    {%- endif -%}

    <button type="submit" class="product-modal__submit" {% unless product.available %}disabled{% endunless %}>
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

## Testing Checklist

- [ ] Modal opens on CENTER click
- [ ] Hash URL updates correctly
- [ ] Product content loads via AJAX
- [ ] Backdrop shows blurred image
- [ ] Add to cart works
- [ ] Modal closes via X, backdrop, Escape
- [ ] Responsive at all breakpoints

---

## Success Criteria

- ✅ AppShell pattern works
- ✅ Hash-based routing functional
- ✅ Product loads without page reload
- ✅ Add to cart updates badge
- ✅ Accessible and responsive
