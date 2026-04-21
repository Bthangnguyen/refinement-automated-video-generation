# Dark Needle DNA — Quick Reference

## Colors
```
bg:     #0A0A0C   — Background (near black)
white:  #FFFFFF   — Primary text
yellow: #F5E500   — Active/Highlight  
red:    #CC0000   — Danger/Emphasis/Punch
green:  #22C55E   — Success/Completion
```

## Typography
```
Font Stack: 'Impact', 'Arial Black', 'Helvetica Neue', sans-serif
Headline:   60-100px, weight 900, letter-spacing 3-6px, UPPERCASE
Subtitle:   32-48px, weight 900, letter-spacing 2-4px, UPPERCASE
Label:      20-28px, weight 900, letter-spacing 2px, UPPERCASE
```

## Animation Standards
```
Easing:     Easing.out(Easing.cubic) — default organic
            Easing.in(Easing.cubic) — zoom push
            Easing.inOut(Easing.cubic) — camera pan
FadeIn:     8-12 frames (0.27-0.4s)
FadeOut:    5-8 frames (0.17-0.27s)
Blur-in:    12-18 frames blur, 8-12 opacity
Scale-slam: 8 frames from 3x to 1x
Camera drift: 1.0 → 1.04 scale over scene duration
```

## Overlays
```
FilmGrain:  opacity 0.05, zIndex 999, unique filter ID per composition
Vignette:   radial-gradient, transparent 30%, rgba(0,0,0,0.65) 100%, zIndex 998
```

## Scene Wrapper Pattern
```typescript
const Scene: React.FC<{children; start; dur}> = ({children, start, dur}) => {
  const frame = useCurrentFrame();
  if (frame < start || frame >= start + dur) return null;
  const local = frame - start;
  const zoom = interpolate(local, [0, dur], [1, 1.04], {extrapolateRight: 'clamp'});
  const fadeIn = interpolate(local, [0, 8], [0, 1], {extrapolateRight: 'clamp'});
  const fadeOut = interpolate(local, [dur-8, dur], [1, 0], {extrapolateRight: 'clamp'});
  return <AbsoluteFill style={{backgroundColor: C.bg, opacity: fadeIn*fadeOut, transform: `scale(${zoom})`}}>{children}</AbsoluteFill>;
};
```

## Timeline Pattern
```typescript
const D = [120, 90, 240, ...]; // Scene durations in frames
const T: number[] = [];
let acc = 0;
for (const d of D) { T.push(acc); acc += d; }
// T[n] = start frame of scene n
// D[n] = duration of scene n
```
