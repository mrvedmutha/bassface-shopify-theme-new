# YouTube Player Section - Design Specifications

## Now Playing Bar

### Layout
```
┌─────────────────────────────────────────┐
│  [▶]  Now Playing: Track Title Here     │
└─────────────────────────────────────────┘
```

### Dimensions

| Breakpoint | Width | Height | Bottom Position |
|------------|-------|--------|-----------------|
| Mobile | auto | 36px | 272px |
| Tablet | auto | 40px | 312px |
| Desktop | auto | 40px | 288px |

---

## Colors

### Now Playing Bar
- **Background**: `#1A1A1A` (Dark)
- **Text**: `#F3F2EC` (Cream)
- **Icon**: `#F3F2EC` (Cream)
- **Border Radius**: 8px

---

## Typography

- **Font**: Montserrat
- **Weight**: 500
- **Size**: 12px (mobile), 14px (desktop)
- **"Now Playing:"**: Regular weight
- **Track Title**: Medium weight

---

## Animation

### Fade In
```css
@keyframes now-playing-in {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### Fade Out
```css
@keyframes now-playing-out {
  from { opacity: 1; }
  to { opacity: 0; }
}
```

- **Duration**: 300ms
- **Easing**: ease-out

---

## Z-Index

```css
.youtube-player {
  z-index: 200; /* Same as menu */
}
```

---

## Hidden Player

The YouTube iframe is visually hidden:
```css
#youtube-iframe {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
  pointer-events: none;
}
```

---

## Success Criteria

- ✅ Now Playing bar positioned correctly
- ✅ Smooth fade animations
- ✅ Typography matches specs
- ✅ YouTube player hidden
