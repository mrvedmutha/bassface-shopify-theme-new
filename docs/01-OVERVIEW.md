# Bassface Theme - Project Overview

## Project Vision

Bassface is a Shopify theme inspired by the Apple iPod Touch, creating an immersive music-focused shopping experience. The theme features a signature click wheel navigation, smooth scroll animations, and a unique product browsing experience.

**Reference Site:** [damso.com](https://damso.com)

---

## Brand Identity

| Element | Value |
|---------|-------|
| **Brand Name** | BASSFACE |
| **Logo** | Black burst icon + "BASSFACE" text |
| **Primary Color** | `#E62727` (Red - Click Wheel) |
| **Background** | `#F3F2EC` (Warm Off-White/Cream) |
| **Text Color** | `#000000` (Black) |
| **Accent** | `#F3F3F3` (Light Cream) |

---

## Core Features

### 1. iPod Click Wheel Navigation
- Fixed at bottom of viewport
- **MENU** (top) - Opens navigation drawer
- **Previous** (left) - Scroll to previous product
- **Next** (right) - Scroll to next product
- **Play/Pause** (bottom) - YouTube background music
- **Center Button** - Opens product modal

### 2. Product Carousel
- Horizontal scrolling with smooth animations (GSAP/Lenis)
- Center product highlighted (larger)
- Adjacent products visible but smaller
- Transparent WebP product images on cream background

### 3. Menu Drawer
- Black bar appears above click wheel
- **SHOP** (active state with cream background)
- **ABOUT**
- **CONTACT**
- Search icon
- Cart icon with badge

### 4. Product Modal (AppShell Pattern)
- Opens without page reload (hash-based routing)
- Product image as blurred background
- Details overlay: title, description, size selector, add to cart

### 5. YouTube Background Player
- "Play Boss" button triggers playback
- Loops playlist in background
- "Now Playing" bar shows current track

---

## Page Structure

### Homepage
```
+------------------------------------------+
|  LOGO                    [BADGE] PRODUCT  |  <- Header
+------------------------------------------+
|                                          |
|    [prev]    [PRODUCT]    [next]        |  <- Carousel
|                                          |
+------------------------------------------+
|            [ CLICK WHEEL ]               |  <- Fixed
+------------------------------------------+
```

### With Menu Open
```
+------------------------------------------+
|  LOGO                    [BADGE] PRODUCT  |
+------------------------------------------+
|                                          |
|    [prev]    [PRODUCT]    [next]        |
|                                          |
+------------------------------------------+
| [SHOP] ABOUT CONTACT    [Search] [Cart] |  <- Menu Bar
+------------------------------------------+
|            [ CLICK WHEEL ]               |
+------------------------------------------+
```

### With Product Modal
```
+------------------------------------------+
|  LOGO                    [BADGE] PRODUCT  |
+------------------------------------------+
| +--------------------------------------+ |
| |      PRODUCT TITLE    [BADGE]        | |
| |                                      | |
| |  +--------------------------------+  | |
| |  |    PRODUCT IMAGE              |  | |
| |  +--------------------------------+  | |
| |                                      | |
| |  Description text here...            | |
| |                                      | |
| |  SIZE: [S] [M] [L] [XL]             | |
| |                                      | |
| |  [    ADD TO CART - $XX    ]        | |
| +--------------------------------------+ |
+------------------------------------------+
|      [ << ]    [ X ]    [ >> ]          |  <- Simplified
+------------------------------------------+
```

---

## Responsive Breakpoints

| Breakpoint | Width | Click Wheel Size |
|------------|-------|------------------|
| Mobile | 440px | 232px |
| Tablet | 834px | 264px |
| Desktop | 1440px | 232px |

---

## Technology Stack

### Frontend
- **Shopify Liquid** - Templating
- **Vanilla JavaScript** - Interactions
- **GSAP** - Smooth scroll animations
- **Lenis** - Smooth scrolling library (alternative)
- **CSS Custom Properties** - Design tokens

### Shopify Features
- Section Rendering API (for AppShell modal)
- AJAX Cart API
- Product metafields (for additional data)

---

## File Structure (New Files)

```
bassface-theme-mew/
├── docs/                           # Documentation (ignored by Shopify)
│   ├── 01-OVERVIEW.md             # This file
│   ├── 02-DESIGN-TOKENS.md        # Design system values
│   └── 03-IMPLEMENTATION.md       # Technical implementation
│
├── sections/
│   ├── ipod-header.liquid          # Logo + product info header
│   ├── product-carousel.liquid     # Horizontal product scroll
│   ├── click-wheel.liquid          # iPod navigation wheel
│   ├── menu-overlay.liquid         # Navigation drawer
│   ├── product-modal-shell.liquid  # AppShell container
│   ├── product-modal-content.liquid# Fetched product content
│   └── youtube-player.liquid       # Background music
│
├── snippets/
│   ├── bassface-state.liquid       # JavaScript state manager
│   ├── icon.liquid                 # SVG icon renderer
│   └── cart-count.liquid           # Cart badge
│
├── assets/
│   └── icons.svg                   # SVG sprite
│
└── shopify-components-folder/      # Design reference (ignored)
```

---

## Implementation Phases

### Phase 1: Foundation
- [ ] Create docs folder + documentation
- [ ] Set up CSS design tokens
- [ ] Create icon sprite
- [ ] Set up JavaScript state manager

### Phase 2: Homepage Core
- [ ] iPod Header section
- [ ] Click Wheel section
- [ ] Product Carousel section
- [ ] Menu Overlay section

### Phase 3: Product Experience
- [ ] Product Modal Shell
- [ ] Product Modal Content
- [ ] AJAX Add to Cart
- [ ] Size/Variant selector

### Phase 4: Music Player
- [ ] YouTube Player section
- [ ] Now Playing bar
- [ ] Play/Pause state management

### Phase 5: Polish
- [ ] Smooth scroll animations (GSAP/Lenis)
- [ ] Responsive testing
- [ ] Performance optimization
- [ ] Accessibility audit

---

## Key Decisions

### 1. No 3D Rotation (for now)
- Use static product images (first/main image)
- Transparent WebP files from Shopify product media
- Can add image sequences later

### 2. Hash-Based Routing
- Product modal uses `/#product-handle` URLs
- No page reload when opening/closing
- Section Rendering API fetches content

### 3. Animation Library
- **GSAP** for scroll-triggered animations
- **Lenis** for smooth page scrolling
- Both are lightweight and performant

### 4. Simplified Button on Other Pages
- Homepage: Full click wheel
- Other pages: Pill-shaped bar with prev/close/next

---

## References

- [Shopify Liquid Reference](https://shopify.dev/docs/api/liquid)
- [GSAP ScrollTrigger](https://greensock.com/scrolltrigger/)
- [Lenis Smooth Scroll](https://github.com/studio-freight/lenis)
- [damso.com](https://damso.com) - Design inspiration
