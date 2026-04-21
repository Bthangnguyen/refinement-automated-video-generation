# Phase 9 — Scene Assembly + Quality Assurance

## Mục đích
Lắp ráp tất cả scenes vào composition chính, chạy QA, render test frames.
Đây là Phase cuối cùng trước khi render full video.

## Input
- Gate 8 Report (Code files)
- Toàn bộ Gate 1-7 Reports (reference)

## Skill hỗ trợ
- `verification-before-completion` — bắt buộc test trước khi báo hoàn thành
- `systematic-debugging` — nếu có lỗi render

## Quy trình

### Bước 1: Composition Assembly
Nếu video có nhiều Parts:
```typescript
// FullScript composition ghép các parts
<AbsoluteFill>
  <Sequence from={0} durationInFrames={PART1_DUR}>
    <Part1 />
  </Sequence>
  <Sequence from={PART1_DUR} durationInFrames={TRANSITION_DUR}>
    <TransitionBridge />
  </Sequence>
  <Sequence from={PART1_DUR + TRANSITION_DUR} durationInFrames={PART2_DUR}>
    <Part2 />
  </Sequence>
  <FilmGrain />
  <Vignette />
</AbsoluteFill>
```

### Bước 2: Compile Check
```bash
# Kiểm tra TypeScript compile
npx tsc --noEmit 2>&1

# Kiểm tra Remotion bundle
npx remotion compositions 2>&1
```
Nếu có lỗi → sửa ngay, KHÔNG chuyển sang bước tiếp.

### Bước 3: Test Frame Rendering (BẮT BUỘC)
Render 5 test frames ở các điểm quan trọng:
```bash
# Frame 0% — Opening / Fade in
npx remotion still [CompositionId] --frame=0 --output=qa-0pct.png

# Frame 25% — Giữa phần đầu
npx remotion still [CompositionId] --frame=[25% frame] --output=qa-25pct.png

# Frame 50% — Giữa video (hoặc transition point)
npx remotion still [CompositionId] --frame=[50% frame] --output=qa-50pct.png

# Frame 75% — Giữa phần cuối
npx remotion still [CompositionId] --frame=[75% frame] --output=qa-75pct.png

# Frame 95% — Gần kết thúc (trước fade out)
npx remotion still [CompositionId] --frame=[95% frame] --output=qa-95pct.png
```

### Bước 4: Visual QA Checklist
Xem xét MỖI test frame:

```
VISUAL QA:
┌────┬────────────────────────────────┬────────┐
│ #  │ Kiểm tra                       │ Status │
├────┼────────────────────────────────┼────────┤
│ V1 │ Màu sắc khớp Phase 2 palette  │ [ ]    │
│ V2 │ Text đọc được, không bị cắt   │ [ ]    │
│ V3 │ Icons/Assets render đúng      │ [ ]    │
│ V4 │ Không có khoảng trống đen bất │ [ ]    │
│    │ thường giữa các scenes        │        │
│ V5 │ FilmGrain + Vignette hiện     │ [ ]    │
│ V6 │ Animation không bị giật       │ [ ]    │
│ V7 │ Mỗi frame có nội dung (không  │ [ ]    │
│    │ có frame đen đơn thuần)        │        │
│ V8 │ Transition giữa Parts mượt mà │ [ ]    │
└────┴────────────────────────────────┴────────┘
```

### Bước 5: Technical QA Checklist
```
TECHNICAL QA:
┌────┬────────────────────────────────┬────────┐
│ #  │ Kiểm tra                       │ Status │
├────┼────────────────────────────────┼────────┤
│ T1 │ TypeScript compile clean       │ [ ]    │
│ T2 │ No console warnings/errors     │ [ ]    │
│ T3 │ Root.tsx registered đúng       │ [ ]    │
│ T4 │ durationInFrames = sum(D[])    │ [ ]    │
│ T5 │ FPS = 30 (hoặc target)        │ [ ]    │
│ T6 │ Resolution = 1920x1080        │ [ ]    │
│ T7 │ Không hardcoded frame numbers  │ [ ]    │
│ T8 │ Art Direction specs matched    │ [ ]    │
└────┴────────────────────────────────┴────────┘
```

### Bước 6: Scoring
```
SCORING:
- Visual QA: [N]/8
- Technical QA: [N]/8
- Total: [N]/16

VERDICT:
- 14-16/16: ✅ SHIP — Render full video now
- 11-13/16: ⚠️ ACCEPTABLE — Render with noted issues
- < 11/16:  🔴 BLOCK — Fix issues first, re-run QA
```

### Bước 7: Render (nếu PASS)
```bash
# Render full video
npx remotion render [CompositionId] --output=output/[VideoName].mp4 --codec=h264

# Verify output
ls -la output/[VideoName].mp4
```

### Bước 8: Cleanup
```bash
# Xóa test frames
rm qa-*.png
```

## Output — GATE 9 REPORT (FINAL)
```
═══════════════════════════════════
    GATE 9 PASSED — FINAL
═══════════════════════════════════
Phase: Scene Assembly + QA

Video: [Tên]
Duration: [N] seconds ([N] frames @ [N]fps)
Resolution: [W]x[H]
File: output/[VideoName].mp4
Size: [N] MB

QA Score: [N]/16
- Visual: [N]/8
- Technical: [N]/8

Phases Completed:
✅ Phase 1 — Role & Constraints
✅ Phase 2 — Art Direction
✅ Phase 3 — Storyboard
✅ Phase 4 — Asset Inventory
✅ Phase 5 — SVG Generation
✅ Phase 6 — Motion Primitives
✅ Phase 7 — Architecture
✅ Phase 8 — Code Generation
✅ Phase 9 — Assembly + QA

Status: ✅ VIDEO COMPLETE
═══════════════════════════════════
```

## 🎬 END OF PIPELINE
