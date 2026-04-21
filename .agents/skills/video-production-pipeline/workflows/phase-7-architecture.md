# Phase 7 — Component Architecture

## Mục đích
Thiết kế cây component Remotion TRƯỚC KHI viết code.
Đảm bảo: "One responsibility per component. Scenes compose, don't animate."

## Input
- Gate 6 Report (Primitives list)
- Gate 3 Report (Scene list + Types)
- Gate 4 Report (Asset inventory)

## Skill hỗ trợ
- `remotion-best-practices` — DNA tokens, component patterns

## Quy trình

### Bước 1: Component Tree
```
src/
├── [VideoName]/
│   └── index.tsx              ← Main composition (ONLY composition logic)
├── atoms/                     ← Reusable animation primitives
│   ├── Blur.tsx
│   ├── Punch.tsx
│   ├── WbW.tsx
│   └── [NewPrimitive].tsx     ← Từ Phase 6
├── components/                ← Layout & structural components
│   ├── Scene.tsx              ← Scene wrapper (fadeIn/fadeOut/zoom)
│   ├── Overview.tsx           ← Flowchart overview
│   ├── Camera.tsx             ← Camera system
│   └── [NewComponent].tsx
├── motion/                    ← Motion utilities
│   ├── AnimLine.tsx
│   └── LineNode.tsx
└── Root.tsx                   ← Composition registration
```

### Bước 2: Responsibility Matrix
```
┌────────────────┬─────────────────────────────────────┐
│ Layer          │ Responsibility                      │
├────────────────┼─────────────────────────────────────┤
│ Root.tsx       │ Register composition, set fps/size  │
│ [Video]/index  │ Timeline sequencing (T[], D[])      │
│ Scene wrapper  │ FadeIn/FadeOut/Zoom (NO content)    │
│ atoms/*        │ Single animation effect             │
│ components/*   │ Layout + positioning (NO animation) │
│ motion/*       │ Line drawing + node positioning     │
└────────────────┴─────────────────────────────────────┘
```

### Bước 3: Props Interface Design
Với mỗi component mới, định nghĩa TypeScript interface:
```typescript
interface SceneProps {
  start: number;    // Frame bắt đầu (từ T[])
  dur: number;      // Duration (từ D[])
  children: React.ReactNode;
}
```

### Bước 4: File Creation Plan
```
FILES TO CREATE:
[ ] src/[VideoName]/index.tsx — [N] lines estimated
[ ] src/atoms/[New].tsx — nếu có primitive mới
[ ] src/components/[New].tsx — nếu có component mới
[ ] Update Root.tsx — register composition
```

## Output — GATE 7 REPORT
```
═══ GATE 7 PASSED ═══
Phase: Component Architecture
Deliverables:
- Component tree: [N] files
- New components: [N]
- Reused components: [N]
- File creation plan: ✅ Ready
Status: ✅ READY FOR PHASE 8
════════════════════════
```

## ⏭️ Next: Phase 8 — Code Generation
