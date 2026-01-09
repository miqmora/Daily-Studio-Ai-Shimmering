# Shimmer Animation Color Palette

Complete color reference for the thumbnail skeleton shimmer effect.

## Primary Colors

### Purple (Primary)
- **Hex**: `#8057FF`
- **RGB**: `rgb(128, 87, 255)`
- **RGBA**: `rgba(128, 87, 255, 1.0)`
- **Usage**: Main gradient color, primary blob color

### Pink/Magenta (Secondary)
- **Hex**: `#D84E76`
- **RGB**: `rgb(216, 78, 118)`
- **RGBA**: `rgba(216, 78, 118, 1.0)`
- **Usage**: Secondary gradient color, accent blob color

## Background Gradient Colors

### Base Container Gradient
The container uses a repeating gradient pattern:
```css
background: linear-gradient(
    135deg,
    #8057FF 0%,      /* Purple */
    #D84E76 25%,     /* Pink */
    #8057FF 50%,     /* Purple */
    #D84E76 75%,     /* Pink */
    #8057FF 100%     /* Purple */
);
```

### Background with Opacity Variations
- `rgba(128, 87, 255, 0.5)` - Purple at 50% opacity
- `rgba(216, 78, 118, 0.5)` - Pink at 50% opacity

## Shimmer Overlay Colors

The pseudo-element uses white overlay gradients with varying opacity:

### White Overlay Gradient Stops
- `rgba(255, 255, 255, 0.15)` - 0% and 100% (subtle edges)
- `rgba(255, 255, 255, 0.35)` - 20% and 80% (medium intensity)
- `rgba(255, 255, 255, 0.55)` - 40% and 60% (high intensity)
- `rgba(255, 255, 255, 0.65)` - 50% (peak intensity)

### Complete Overlay Gradient
```css
background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.15) 0%,
    rgba(255, 255, 255, 0.35) 20%,
    rgba(255, 255, 255, 0.55) 40%,
    rgba(255, 255, 255, 0.65) 50%,
    rgba(255, 255, 255, 0.55) 60%,
    rgba(255, 255, 255, 0.35) 80%,
    rgba(255, 255, 255, 0.15) 100%
);
```

## Radial Gradient Variations (Alternative Styles)

### Purple Radial Gradients
Used in blob-style animations with varying opacity stops:

- `rgba(128, 87, 255, 0.95)` - 20% stop (very high opacity)
- `rgba(128, 87, 255, 0.85)` - 25% stop
- `rgba(128, 87, 255, 0.8)` - 25% stop
- `rgba(128, 87, 255, 0.75)` - 0% stop (high opacity)
- `rgba(128, 87, 255, 0.7)` - 35% stop
- `rgba(128, 87, 255, 0.6)` - 25% stop
- `rgba(128, 87, 255, 0.5)` - 45% stop
- `rgba(128, 87, 255, 0.4)` - 50% stop
- `rgba(128, 87, 255, 0.375)` - 45% stop
- `rgba(128, 87, 255, 0.3)` - 60% stop
- `rgba(128, 87, 255, 0.225)` - 60% stop
- `rgba(128, 87, 255, 0.2)` - 75% stop
- `rgba(128, 87, 255, 0.15)` - 75% stop
- `rgba(128, 87, 255, 0.1)` - 85% stop

### Pink Radial Gradients
Used in blob-style animations with varying opacity stops:

- `rgba(216, 78, 118, 0.95)` - 20% stop (very high opacity)
- `rgba(216, 78, 118, 0.85)` - 25% stop
- `rgba(216, 78, 118, 0.8)` - 25% stop
- `rgba(216, 78, 118, 0.75)` - 0% stop (high opacity)
- `rgba(216, 78, 118, 0.7)` - 35% stop
- `rgba(216, 78, 118, 0.6)` - 45% stop
- `rgba(216, 78, 118, 0.5)` - 50% stop
- `rgba(216, 78, 118, 0.4)` - 50% stop
- `rgba(216, 78, 118, 0.3)` - 60% stop
- `rgba(216, 78, 118, 0.225)` - 60% stop
- `rgba(216, 78, 118, 0.2)` - 75% stop
- `rgba(216, 78, 118, 0.15)` - 75% stop
- `rgba(216, 78, 118, 0.1)` - 85% stop

## Filter Values

The animation uses CSS filters to enhance colors during animation:

### Saturate Values
- Base: `1.05`
- Range: `1.0415` to `1.07981`
- Peak values during animation:
  - `1.05274` (40% keyframe)
  - `1.05608` (20% keyframe)
  - `1.06333` (60% keyframe)
  - `1.06494` (80% keyframe)

### Contrast Values
- Base: `1.03`
- Range: `1.0269` to `1.04989`
- Peak values during animation:
  - `1.03365` (20% and 40% keyframes)
  - `1.03565` (20% keyframe)
  - `1.04` (60% keyframe)
  - `1.04096` (80% keyframe)

### Filter Animation Pattern
```css
/* 0% and 100% */
filter: saturate(1.05) contrast(1.03);

/* 20% */
filter: saturate(1.05608) contrast(1.03565);

/* 40% */
filter: saturate(1.05274) contrast(1.03365);

/* 60% */
filter: saturate(1.06333) contrast(1.04);

/* 80% */
filter: saturate(1.06494) contrast(1.04096);
```

## Color Usage Summary

1. **Container Background**: Purple-pink gradient (`#8057FF` ↔ `#D84E76`)
2. **Shimmer Overlay**: White gradient with opacity 0.15-0.65
3. **Filter Enhancement**: Saturate (1.05-1.065) and Contrast (1.03-1.04)
4. **Animation**: Background position creates organic blob movement
5. **Effect**: Creates a shimmering, undulating glow effect

## Color Accessibility

- **Purple** (`#8057FF`): High contrast, vibrant
- **Pink** (`#D84E76`): High contrast, vibrant
- **White Overlay**: Low opacity ensures base colors remain visible
- **Filters**: Subtle enhancement maintains readability
