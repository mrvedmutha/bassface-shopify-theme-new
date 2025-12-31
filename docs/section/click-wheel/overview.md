# Click Wheel Section - Overview

## Purpose

The click wheel is the signature navigation element of the Bassface theme, inspired by the iconic iPod click wheel. It provides intuitive, touch-friendly navigation for browsing products, controlling music playback, and accessing the menu.

---

## Visual Design

The click wheel consists of:

### 1. Outer Red Ring
- **Color**: `#E62727` (Primary red)
- **Shape**: Perfect circle
- **Function**: Contains directional buttons and touch rotation area

### 2. Four Directional Buttons
- **MENU** (Top): Opens/closes menu drawer, or closes modal when modal is open
- **PREV** (Left): Navigate to previous product
- **NEXT** (Right): Navigate to next product
- **PLAY/PAUSE** (Bottom): Control YouTube background music

### 3. Center Button
- **Color**: `#F3F3F3` (Light cream)
- **Shape**: Circular button in the center
- **Function**: Select/open current product modal

### 4. Touch Wheel Indicator (Semi-transparent Circle)
- **Appearance**: Small semi-transparent circle on the outer ring
- **Trigger**: Appears when user presses and holds on outer ring
- **Function**: Visual feedback for touch wheel rotation

---

## Positioning

### Fixed Position
- **Location**: Bottom center of viewport
- **Behavior**: Always visible, fixed position (does not scroll)
- **Z-Index**: 300 (highest layer, above all other content)

### Responsive Sizing

| Breakpoint | Wheel Size | Inner Button Size | Bottom Margin |
|------------|------------|-------------------|---------------|
| Mobile (440px) | 232px | 80px | 20px |
| Tablet (834px) | 264px | 92px | 24px |
| Desktop (1440px) | 232px | 80px | 32px |

---

## Interactions

### 1. MENU Button (Top)

**Default State**:
- **Label**: "MENU" text
- **Action**: Opens menu drawer
- **Badge**: Shows cart count if items in cart

**Modal Open State**:
- **Label**: "✕" (X symbol)
- **Action**: Closes product modal
- **Badge**: Hidden when modal is open

### 2. PREV Button (Left)

- **Icon**: Previous/back arrow (double chevron left)
- **Action**: Scroll carousel to previous product
- **Event**: Emits `carousel:prev` event
- **Boundary**: Disabled when at first product (optional visual feedback)

### 3. NEXT Button (Right)

- **Icon**: Next/forward arrow (double chevron right)
- **Action**: Scroll carousel to next product
- **Event**: Emits `carousel:next` event
- **Boundary**: Disabled when at last product (optional visual feedback)

### 4. PLAY/PAUSE Button (Bottom)

- **Icon**: Play or Pause symbol
- **Action**: Toggle YouTube background music
- **Event**: Emits `music:toggled` event
- **State**: Icon changes based on playback state

### 5. Center Button

- **Action**: Open product modal for currently centered product
- **Event**: Emits `carousel:select` event
- **Visual Feedback**: Scale down on press (0.95x)
- **Requirement**: A product must be centered in carousel

### 6. Touch Wheel Rotation

**Activation**:
- User presses and holds on the outer red ring
- Semi-transparent circle indicator appears at touch point
- User rotates finger/mouse in circular motion around the wheel

**Behavior**:
- **Clockwise rotation**: Scrolls carousel left to right
- **Counter-clockwise rotation**: Scrolls carousel right to left
- **Speed**: Based on rotation velocity (fast rotation = fast scroll)
- **Visual Feedback**: Indicator circle follows touch point

**Deactivation**:
- User releases touch/mouse
- Indicator circle fades out
- Carousel snaps to nearest product

---

## Cart Badge

### Display Conditions
- **Show**: When cart has 1 or more items
- **Hide**: When cart is empty

### Visual Design
- **Position**: Top-right of MENU button
- **Shape**: Small circle (18px diameter)
- **Background**: `#000000` (Black)
- **Text**: Cart count (white text)
- **Font**: Montserrat Bold, 10px

### Behavior
- **Updates**: Real-time when items added/removed from cart
- **Max Display**: "9+" for 10 or more items
- **Animation**: Subtle scale animation when count changes

---

## State Changes

### Default State (Homepage)
- MENU button shows "MENU" text
- All buttons active and functional
- Touch wheel rotation enabled

### Modal Open State
- MENU button shows "✕" (X symbol)
- MENU button closes modal instead of opening menu
- PREV/NEXT buttons still navigate products within modal
- CENTER button disabled (already in modal)
- Touch wheel rotation still works for navigation

### Menu Open State
- MENU button shows "MENU" text (to close menu)
- All other buttons remain functional
- Menu drawer appears above carousel, below click wheel

### Music Playing State
- PLAY button icon changes to PAUSE
- "Now Playing" bar appears above click wheel
- Shows current track title

---

## Integration Points

### With Product Carousel
- **PREV/NEXT buttons**: Emit events that carousel listens to
- **Touch wheel rotation**: Directly scrolls carousel track
- **CENTER button**: Opens modal for current centered product

### With Menu Drawer
- **MENU button**: Toggles menu drawer visibility
- **State**: Updates `Bassface.state.menuOpen`

### With Product Modal
- **MENU button**: Closes modal when modal is open
- **CENTER button**: Opens modal for current product
- **State**: Updates `Bassface.state.modalOpen`

### With YouTube Player
- **PLAY/PAUSE button**: Controls playback
- **State**: Updates `Bassface.state.musicPlaying`
- **Feedback**: "Now Playing" bar shows current track

### With State Manager
- **Reads**: Current product, menu state, modal state, music state
- **Writes**: Updates state on button clicks
- **Emits**: Events for other components to listen to

---

## Touch Wheel Rotation Details

### How It Works

1. **Press and Hold**: User presses and holds on outer red ring
2. **Indicator Appears**: Semi-transparent circle shows at touch point
3. **Rotation Detection**: Calculate angle of touch point relative to wheel center
4. **Scroll Calculation**: Convert angle change to scroll amount
5. **Carousel Scrolls**: Carousel scrolls based on rotation speed and direction
6. **Release**: User releases, indicator fades, carousel snaps to product

### Rotation Algorithm

```
1. Get wheel center point (centerX, centerY)
2. Get touch point (touchX, touchY)
3. Calculate angle: atan2(touchY - centerY, touchX - centerX)
4. Calculate angle delta: currentAngle - previousAngle
5. Determine direction:
   - Positive delta = clockwise = scroll right
   - Negative delta = counter-clockwise = scroll left
6. Calculate scroll amount: angleDelta × sensitivity
7. Apply scroll to carousel
```

### Sensitivity

- **Default**: 5px scroll per degree of rotation
- **Adjustable**: Can be tuned based on user feedback
- **Speed-based**: Faster rotation = more scroll per frame

### Visual Feedback

- **Indicator Circle**: 48px diameter (desktop), 40px (tablet), 36px (mobile)
- **Color**: `rgba(243, 242, 236, 0.3)` (30% opacity cream)
- **Position**: Dynamically positioned at touch point on outer ring
- **Animation**: Fade in (150ms) on press, fade out (150ms) on release

---

## Accessibility

### Keyboard Navigation
- **Tab**: Focus on click wheel
- **Arrow Keys**: Navigate products (left/right)
- **Enter/Space**: Select product (open modal)
- **Escape**: Close modal or menu

### Screen Reader
- **ARIA Labels**: Each button has descriptive label
- **Role**: `role="button"` on all interactive elements
- **State**: `aria-pressed` for toggle buttons (play/pause)
- **Live Region**: Announce state changes

### Touch Targets
- **Minimum Size**: 44×44px (WCAG AAA)
- **Spacing**: Adequate spacing between buttons
- **Visual Feedback**: Clear hover/active states

---

## Performance Considerations

### Touch Wheel Rotation
- **Event Throttling**: Limit rotation calculations to 60fps
- **RequestAnimationFrame**: Use RAF for smooth scrolling
- **Debouncing**: Debounce snap-to-center after rotation ends

### Button Interactions
- **Instant Feedback**: Visual feedback within 100ms
- **Smooth Animations**: Use CSS transforms for button press
- **No Jank**: Ensure 60fps during interactions

---

## Edge Cases

### No Products in Carousel
- **PREV/NEXT**: Disabled (visual feedback)
- **CENTER**: Disabled (no product to select)
- **Touch Wheel**: Disabled (nothing to scroll)

### First/Last Product
- **PREV at First**: No action (or show feedback)
- **NEXT at Last**: No action (or show feedback)
- **Touch Wheel**: Hard stop at boundaries

### Cart Empty
- **Badge**: Hidden
- **MENU Button**: Still functional (opens menu)

### Music Not Loaded
- **PLAY Button**: Disabled or shows loading state
- **Fallback**: Show error message if YouTube fails

---

## Future Enhancements

### 1. Haptic Feedback
- Vibration on button press (mobile devices)
- Different patterns for different actions

### 2. Gesture Shortcuts
- Double-tap center: Quick add to cart
- Long-press MENU: Open search
- Swipe on wheel: Quick navigation

### 3. Customizable Actions
- Allow users to customize button actions
- Theme settings for button behavior

### 4. Visual Themes
- Different color schemes for click wheel
- Seasonal themes (holiday colors)

---

## Files to Create

- `sections/click-wheel.liquid` - Main click wheel section
- `snippets/touch-wheel-indicator.liquid` - Touch indicator component (optional)
- `assets/click-wheel.css` - Styles (or inline in section)
- `assets/click-wheel.js` - Interactions (or inline in section)

---

## Dependencies

### Required
- `snippets/bassface-state.liquid` - State management
- `snippets/icon.liquid` - Button icons (prev, next, play, pause)
- `snippets/css-variables.liquid` - Design tokens
- `sections/product-carousel.liquid` - For navigation integration

### Optional
- `sections/menu-overlay.liquid` - Menu drawer
- `sections/product-modal-shell.liquid` - Product modal
- `sections/youtube-player.liquid` - Music player

---

## Testing Checklist

### Visual
- [ ] Click wheel displays at bottom center
- [ ] All buttons visible and properly positioned
- [ ] Cart badge shows when cart has items
- [ ] Touch indicator appears on press and hold
- [ ] MENU button changes to X when modal open

### Functional
- [ ] MENU button opens/closes menu
- [ ] PREV button navigates to previous product
- [ ] NEXT button navigates to next product
- [ ] PLAY button toggles music
- [ ] CENTER button opens product modal
- [ ] Touch wheel rotation scrolls carousel
- [ ] Cart badge updates when cart changes

### Responsive
- [ ] Mobile (440px): 232px wheel, correct positioning
- [ ] Tablet (834px): 264px wheel, correct positioning
- [ ] Desktop (1440px): 232px wheel, correct positioning

### Interactions
- [ ] Buttons have hover states
- [ ] Buttons have active/pressed states
- [ ] Touch wheel indicator follows touch point
- [ ] Rotation direction correct (clockwise/counter-clockwise)
- [ ] Rotation speed affects scroll speed

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader announces buttons
- [ ] Touch targets meet WCAG AAA (44×44px)
- [ ] Focus visible on all buttons

### Integration
- [ ] Carousel responds to PREV/NEXT
- [ ] Menu drawer opens/closes
- [ ] Product modal opens/closes
- [ ] Music player starts/stops
- [ ] State manager updates correctly

---

## Success Criteria

The click wheel is complete when:

- ✅ All 5 buttons work correctly
- ✅ Touch wheel rotation scrolls carousel
- ✅ Cart badge displays and updates
- ✅ MENU button changes to X in modal
- ✅ Visual feedback on all interactions
- ✅ Responsive on all breakpoints
- ✅ Accessible via keyboard and screen reader
- ✅ Smooth performance (60fps)
- ✅ Integration with all components works
- ✅ All tests pass
