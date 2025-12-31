# Product Modal Section - Design Specifications

## Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    BLURRED BACKDROP                         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  PRODUCT TITLE                           [BADGE]      │  │
│  │                                                       │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │                                                 │  │  │
│  │  │              PRODUCT IMAGE                      │  │  │
│  │  │                                                 │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                       │  │
│  │  ▼ More Info                                          │  │
│  │                                                       │  │
│  │  SIZE:  [S] [M] [L] [XL]                             │  │
│  │                                                       │  │
│  │  [        ADD TO CART - $XX.XX        ]              │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│                    [ CLICK WHEEL ]                          │
└─────────────────────────────────────────────────────────────┘
```

---

## Dimensions

### Desktop (1440px)

| Element | Width | Height |
|---------|-------|--------|
| Modal Container | 100vw | 100vh |
| Content Card | 500px | auto (max 80vh) |
| Product Image | 100% | auto |
| Add to Cart Button | 100% | 56px |

### Tablet (834px)

| Element | Width | Height |
|---------|-------|--------|
| Content Card | 500px | auto (max 75vh) |
| Add to Cart Button | 100% | 52px |

### Mobile (440px)

| Element | Width | Height |
|---------|-------|--------|
| Content Card | calc(100% - 32px) | auto (max 70vh) |
| Add to Cart Button | 100% | 48px |

---

## Colors

### Backdrop
- **Background**: Product image, blurred
- **Overlay**: `rgba(0, 0, 0, 0.4)`
- **Blur**: 30px

### Content Card
- **Background**: `#FFFFFF` or `#F3F3F3`
- **Border Radius**: 16px
- **Shadow**: `0 10px 40px rgba(0, 0, 0, 0.2)`

### Add to Cart Button
- **Background**: `#000000`
- **Text**: `#FFFFFF`
- **Hover**: `#333333`
- **Disabled**: `#CCCCCC`

---

## Typography

### Product Title
- Font: Montserrat
- Weight: 600
- Size: 24px (desktop), 20px (mobile)

### Price
- Font: Montserrat
- Weight: 700
- Size: 18px

### Description
- Font: Montserrat
- Weight: 400
- Size: 14px
- Color: `#666666`

---

## Spacing

### Content Card Padding
- Desktop: 32px
- Tablet: 28px
- Mobile: 24px

### Element Gaps
- Title to image: 24px
- Image to description: 20px
- Description to variants: 24px
- Variants to button: 24px

---

## Z-Index Layers

```css
--z-modal-backdrop: 400;
--z-modal-content: 500;
```

---

## Animations

### Open
```css
.modal--open {
  animation: modal-fade-in 300ms ease-out;
}
```

### Close
```css
.modal--closing {
  animation: modal-fade-out 300ms ease-out;
}
```

---

## Success Criteria

- ✅ Backdrop blur effect works
- ✅ Card centered and sized correctly
- ✅ Typography matches specs
- ✅ Responsive at all breakpoints
- ✅ Animations smooth
