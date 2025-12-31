# Liquid Development Best Practices

## File Naming Convention

Use a **3-word, hyphenated naming convention** that is human-readable and descriptive.

### Format
```
{type}-{category}-{descriptor}.liquid
```

### Examples

| Component | File Name |
|-----------|-----------|
| Hero section with image | `section-hero-image.liquid` |
| Product card block | `block-product-card.liquid` |
| Featured collection section | `section-featured-collection.liquid` |
| Newsletter signup section | `section-newsletter-signup.liquid` |
| Price display snippet | `snippet-price-display.liquid` |
| Icon render snippet | `snippet-icon-render.liquid` |

### Rules
- Maximum 3 words (excluding type prefix)
- Use hyphens, not underscores
- Lowercase only
- Be specific but concise

---

## Component Type Decision Guide

### Use a Section when:
- Content spans full page width
- Merchant needs to add/remove it from pages via theme editor
- It contains multiple configurable blocks
- Examples: hero banners, product grids, testimonials

### Use a Block when:
- Content is reusable and nestable within sections
- Merchant needs to customize it in theme editor
- It can be added/removed/reordered within a parent
- Examples: individual testimonial, carousel slide, feature item

### Use a Snippet when:
- Logic is reused across multiple files
- Merchant does NOT need to edit it directly
- It accepts parameters for dynamic behavior
- Examples: buttons, icons, meta tags, form elements

---

## Schema Best Practices

### Always Use Translation Keys

```liquid
{% schema %}
{
  "name": "t:sections.hero.name",
  "settings": [
    {
      "type": "text",
      "id": "heading",
      "label": "t:sections.hero.settings.heading.label",
      "default": "t:sections.hero.settings.heading.default"
    }
  ]
}
{% endschema %}
```

### Setting Types Reference

| Use Case | Setting Type |
|----------|--------------|
| Short text | `text` |
| Long text | `textarea` |
| Rich text with formatting | `richtext` |
| On/off toggle | `checkbox` |
| Multiple choice | `select` |
| Numeric range | `range` |
| Color picker | `color` |
| Image selection | `image_picker` |
| Product reference | `product` |
| Collection reference | `collection` |
| URL input | `url` |

### Conditional Visibility

Use `visible_if` for settings that depend on other settings:

```liquid
{% schema %}
{
  "settings": [
    {
      "type": "checkbox",
      "id": "show_button",
      "label": "t:labels.show_button",
      "default": false
    },
    {
      "visible_if": "{{ section.settings.show_button }}",
      "type": "text",
      "id": "button_text",
      "label": "t:labels.button_text"
    }
  ]
}
{% endschema %}
```

---

## LiquidDoc Header

**Required for:** Snippets and statically rendered blocks

```liquid
{% doc %}
  Brief description of what this component renders.

  @param {type} name - Description of required parameter
  @param {type} [optional_name] - Description of optional parameter

  @example
  {% render 'snippet-name', param: value %}
{% enddoc %}
```

### Parameter Types
- `{string}` - Text value
- `{number}` - Numeric value
- `{boolean}` - True/false
- `{image}` - Image object
- `{product}` - Product object
- `{collection}` - Collection object
- `{array}` - Array of items
- `{object}` - Generic object

---

## Stylesheet Tag vs External CSS

### Use `{% stylesheet %}` when:
- Styles are critical for initial render
- Styles are specific to one component only
- Component is used on every page
- Styles are minimal (< 50 lines)

### Use External CSS file when:
- Styles are extensive (> 50 lines)
- Styles might be shared across components
- Component is not on every page
- Performance optimization is needed (caching)

---

## Common Liquid Patterns

### Safe Object Access

```liquid
{% if product.featured_image %}
  {{ product.featured_image | image_url: width: 800 | image_tag }}
{% endif %}
```

### Default Values

```liquid
{% assign button_text = section.settings.button_text | default: 'Learn More' %}
```

### Conditional Classes

```liquid
<div class="hero{% if section.settings.full_width %} hero--full-width{% endif %}">
```

### Loop with Index

```liquid
{% for product in collection.products %}
  <div class="product" data-index="{{ forloop.index }}">
    {{ product.title }}
  </div>
{% endfor %}
```
