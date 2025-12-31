# CSS Development Best Practices

## File Naming Convention

CSS files in `assets/` must match their corresponding Liquid component name.

| Liquid File | CSS File |
|-------------|----------|
| `section-hero-image.liquid` | `section-hero-image.css` |
| `block-product-card.liquid` | `block-product-card.css` |
| `snippet-price-display.liquid` | `snippet-price-display.css` |

---

## BEM Methodology

All classes must follow **Block Element Modifier** naming convention.

### Structure

```
.block {}
.block__element {}
.block--modifier {}
.block__element--modifier {}
```

### Examples

```css
/* Block */
.hero {}

/* Elements */
.hero__image {}
.hero__content {}
.hero__title {}
.hero__button {}

/* Modifiers */
.hero--full-width {}
.hero--dark {}
.hero__button--primary {}
.hero__button--secondary {}
```

### In Liquid Templates

Write BEM classes directly when creating the HTML structure:

```liquid
<section class="hero hero--{{ section.settings.layout }}">
  <div class="hero__image">
    {{ section.settings.image | image_url: width: 1920 | image_tag }}
  </div>
  <div class="hero__content">
    <h1 class="hero__title">{{ section.settings.heading }}</h1>
    <a href="{{ section.settings.button_url }}" class="hero__button hero__button--primary">
      {{ section.settings.button_text }}
    </a>
  </div>
</section>
```

---

## CSS Custom Properties

### Naming Convention

```
--{block}-{property}: value;
```

### Examples

```css
.hero {
  --hero-padding: 60px;
  --hero-gap: 24px;
  --hero-text-color: #333;
  --hero-bg-color: #fff;

  padding: var(--hero-padding);
  gap: var(--hero-gap);
  color: var(--hero-text-color);
  background-color: var(--hero-bg-color);
}
```

### For Dynamic Settings

Use inline styles with CSS custom properties for schema settings:

```liquid
<section
  class="hero"
  style="
    --hero-padding: {{ section.settings.padding }}px;
    --hero-text-color: {{ section.settings.text_color }};
  "
>
```

```css
.hero {
  padding: var(--hero-padding, 60px);
  color: var(--hero-text-color, #333);
}
```

---

## When to Use External CSS vs `{% stylesheet %}`

### Use `{% stylesheet %}` Tag

For component-specific styles that are:
- Critical for initial render
- Less than 50 lines
- Used only by this component

```liquid
{% stylesheet %}
  .hero {
    position: relative;
    overflow: hidden;
  }
  .hero__image {
    width: 100%;
    height: auto;
  }
{% endstylesheet %}
```

### Use External CSS File in `assets/`

For styles that are:
- Extensive (more than 50 lines)
- Potentially shared across components
- Non-critical for initial render
- Benefit from browser caching

**Link in Liquid file:**
```liquid
{{ 'section-hero-image.css' | asset_url | stylesheet_tag }}
```

---

## Critical vs Non-Critical CSS

### Critical CSS (inline or `{% stylesheet %}`)
- Above-the-fold content
- Layout structure
- Typography basics
- First paint elements

### Non-Critical CSS (external files)
- Below-the-fold content
- Hover states
- Animations
- Secondary UI elements

---

## Responsive Design

### Mobile-First Approach

```css
/* Base styles (mobile) */
.hero {
  padding: 20px;
  flex-direction: column;
}

/* Tablet and up */
@media (min-width: 750px) {
  .hero {
    padding: 40px;
    flex-direction: row;
  }
}

/* Desktop and up */
@media (min-width: 990px) {
  .hero {
    padding: 60px;
  }
}
```

### Shopify Breakpoints Reference

| Breakpoint | Width | Use Case |
|------------|-------|----------|
| Small | < 750px | Mobile phones |
| Medium | 750px - 989px | Tablets |
| Large | >= 990px | Desktops |

---

## Avoiding Common Mistakes

### Don't Use Inline Styles

```liquid
<!-- Bad -->
<div style="padding: 20px; color: red;">

<!-- Good -->
<div class="hero__content">
```

### Don't Use Generic Class Names

```css
/* Bad */
.container {}
.title {}
.button {}

/* Good */
.hero__container {}
.hero__title {}
.hero__button {}
```

### Don't Nest Too Deep

```css
/* Bad - too specific */
.hero .hero__content .hero__title span {}

/* Good - flat structure */
.hero__title-highlight {}
```

### Don't Use `!important`

If you need `!important`, the specificity structure is wrong. Refactor instead.
