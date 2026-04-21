# Phase 8 — Code Generation

## Mục đích
Viết code Remotion dựa trên toàn bộ specs từ Phase 1-7.
Rule: Output code only. Không giải thích trừ khi user hỏi.

## Input
- Gate 7 Report (Component tree + File plan)
- Gate 6 Report (Primitives)
- Gate 4 Report (Assets)
- Gate 2 Report (Visual System — colors, typography, motion style)

## Skill hỗ trợ
- `executing-plans` — thực thi theo plan
- `remotion-best-practices` — DNA coding rules

## Quy trình

### Bước 1: DNA Tokens Block
MỌI file composition PHẢI bắt đầu bằng:
```typescript
// ═══════════════════════════════════════════════════════════════════
// DNA TOKENS — từ Phase 2 Art Direction
// ═══════════════════════════════════════════════════════════════════
const C = {
  bg: '#0A0A0C',
  white: '#FFF',
  // ... từ Phase 2 palette
};
```

### Bước 2: Code Order
Viết code theo thứ tự nghiêm ngặt:
1. **DNA Tokens** (colors, constants)
2. **Overlay components** (FilmGrain, Vignette)
3. **Scene wrappers** (Scene, OVScene)
4. **Text primitives** (Blur, Punch, WbW, Badge)
5. **Motion primitives** (AnimLine, LineNode, Camera)
6. **New primitives** (từ Phase 6)
7. **Layout components** (Overview, Split)
8. **Timeline constants** (D array, T array)
9. **Individual scenes** (S1, S2, S3...)
10. **Main export** (composition gốc)

### Bước 3: Coding Rules
```
REMOTION RULES:
✅ DO:
- useCurrentFrame() cho mọi animation
- interpolate() với extrapolateLeft/Right: 'clamp'
- Easing.out(Easing.cubic) cho organic motion
- AbsoluteFill cho mọi scene root
- Inline styles (không dùng external CSS)
- T[] và D[] cho timeline — KHÔNG hardcode frame numbers

❌ DON'T:
- KHÔNG dùng CSS keyframes / transition / animation
- KHÔNG dùng setTimeout / setInterval
- KHÔNG dùng useEffect cho animation
- KHÔNG dùng magic numbers — mọi delay phải từ T[]
- KHÔNG dùng external animation libraries
```

### Bước 4: Cross-reference Check
Trước khi output code, kiểm tra:
- [ ] Tất cả colors từ Phase 2 được sử dụng đúng
- [ ] Tất cả assets từ Phase 4 được import
- [ ] Tất cả primitives từ Phase 6 được implement
- [ ] Scene types match Phase 3 classification
- [ ] Timeline math khớp Phase 3 D array

### Bước 5: Register in Root.tsx
```typescript
<Composition
  id="[VideoName]"
  component={[VideoComponent]}
  durationInFrames={TOTAL_FRAMES}
  fps={30}
  width={1920}
  height={1080}
/>
```

## Output — GATE 8 REPORT
```
═══ GATE 8 PASSED ═══
Phase: Code Generation
Deliverables:
- Files created: [N]
- Total lines of code: [N]
- Composition registered: ✅
- Cross-reference check: ✅ All Phase 2-6 specs implemented
Status: ✅ READY FOR PHASE 9
════════════════════════
```

## ⏭️ Next: Phase 9 — Scene Assembly + QA
