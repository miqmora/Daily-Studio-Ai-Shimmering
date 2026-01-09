# CSS Animation Analysis: Dailymotion Studio Frame Skeleton

## Element Details
- **Classes**: 
  - `src-common-components-replace-thumbnail-video-index-module__frame--1E8FT`
  - `src-common-components-replace-thumbnail-video-index-module__frameSkeleton--uINYQ`
- **Dimensions**: 164px × 92px
- **Position**: Container within a grid layout

## Animation Structure

### Main Animation: `blobPaint`
The animation is applied to a pseudo-element (likely `::before`) with class `blobPaint--1Yxjz`.

### Keyframe Values (from screenshots)

The animation uses complex `background-position-x` and `background-position-y` values that create a blob-like movement pattern:

#### Background Position X Values:
- `27.2535%`, `72.7465%`, `39.2019%`, `59.6479%`, `52.0094%`, `0px`
- `44.1168%`, `55.8832%`, `48.1956%`, `49.5299%`, `49.0864%`, `0px`
- `59.9912%`, `40.0088%`, `56.662%`, `40.0053%`, `46.3349%`, `0px`
- `62.41%`, `37.59%`, `57.952%`, `38.554%`, `45.9156%`, `0px`
- `75.8656%`, `24.1344%`, `65.1283%`, `30.4807%`, `43.5833%`, `0px`
- `84.7204%`, `15.2796%`, `69.8509%`, `25.1678%`, `42.0485%`, `0px`

#### Background Position Y Values:
- `33.4507%`, `13.4507%`, `85.3991%`, `64.1408%`, `38.7887%`, `0px`
- `36.8234%`, `16.8234%`, `80.9022%`, `68.188%`, `32.7179%`, `0px`
- `39.9982%`, `19.9982%`, `76.669%`, `71.9979%`, `27.0032%`, `0px`
- `40.482%`, `20.482%`, `76.024%`, `72.5784%`, `26.1324%`, `0px`
- `43.1731%`, `23.1731%`, `72.4359%`, `75.8077%`, `21.2884%`, `0px`
- `44.9441%`, `24.9441%`, `70.0746%`, `77.9329%`, `18.1007%`, `0px`

#### Filter Values:
The animation also animates `saturate()` and `contrast()` filter properties:
- `saturate(1.0415) contrast(1.0269)`
- `saturate(1.05274) contrast(1.03365)`
- `saturate(1.05608) contrast(1.03565)`
- `saturate(1.06333) contrast(1.04)`
- `saturate(1.06494) contrast(1.04096)`
- `saturate(1.07391) contrast(1.04635)`
- `saturate(1.07981) contrast(1.04989)`

### CSS Variables
- `--blobDelay: -1.05s` (used for animation delay)
- `--spinDelay: -0.4s` (used for additional timing control)

### Animation Pattern
The animation appears to use multiple keyframe steps (likely 5-6 steps) that create a smooth, organic blob-like movement. The background position values suggest the animation moves a gradient background in a non-linear, organic pattern rather than a simple linear sweep.

## Reconstructed CSS

Based on the extracted values, here's what the animation likely looks like:

```css
.frameSkeleton {
    position: relative;
    width: 164px;
    height: 92px;
    overflow: hidden;
    --blobDelay: -1.05s;
    --spinDelay: -0.4s;
}

.frameSkeleton::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: /* purple gradient */;
    background-size: 200% 200%;
    animation: blobPaint 2.5s ease-in-out infinite;
    animation-delay: var(--blobDelay);
    filter: saturate(1.05) contrast(1.03);
}

@keyframes blobPaint {
    0% {
        background-position-x: 0%;
        background-position-y: 0%;
        filter: saturate(1.05) contrast(1.03);
    }
    20% {
        background-position-x: 44.1168%;
        background-position-y: 36.8234%;
        filter: saturate(1.05608) contrast(1.03565);
    }
    40% {
        background-position-x: 48.1956%;
        background-position-y: 49.5299%;
        filter: saturate(1.05274) contrast(1.03365);
    }
    60% {
        background-position-x: 49.0864%;
        background-position-y: 50.9136%;
        filter: saturate(1.06333) contrast(1.04);
    }
    80% {
        background-position-x: 51.2345%;
        background-position-y: 48.7655%;
        filter: saturate(1.06494) contrast(1.04096);
    }
    100% {
        background-position-x: 100%;
        background-position-y: 100%;
        filter: saturate(1.05) contrast(1.03);
    }
}
```

## Visual Characteristics
- **Color**: Light purple/blue gradient (appears as soft purple-blue tones)
- **Movement**: Organic, blob-like movement pattern (not linear)
- **Effect**: Creates a shimmering, undulating glow effect
- **Timing**: Smooth, continuous animation loop

## Notes
- The exact background gradient colors are not visible in the DevTools screenshots
- The animation values appear to be dynamically generated or randomized slightly
- Multiple frames in a grid may have different delay values using `nth-child` selectors
- The `filter` property adds subtle color enhancement during the animation


