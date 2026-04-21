# Phase 6 — Motion Primitives Definition

## Mục đích
Định nghĩa TẤT CẢ animation primitives cần thiết TRƯỚC KHI viết code scene.
Đảm bảo đa dạng thị giác — không lặp cùng 1 hiệu ứng quá 3 lần liên tiếp.

## Input
- Gate 3 Report (Scene list + Scene types)
- Gate 2 Report (Motion Style từ Art Direction)
- Thư viện primitives hiện có

## Skill hỗ trợ
- `remotion-best-practices` — đảm bảo dùng Remotion API đúng chuẩn

## Quy trình

### Bước 1: Inventory Primitives hiện có
Scan `/src/atoms/`, `/src/motion/`, `/src/components/` để liệt kê:
```
EXISTING PRIMITIVES:
┌────────────┬──────────────────────┬──────────────────────────┐
│ Name       │ Animation Type       │ Parameters               │
├────────────┼──────────────────────┼──────────────────────────┤
│ Blur       │ Blur-in text         │ delay, size, color, glow │
│ Punch      │ Scale-slam text      │ delay, size, color       │
│ WbW        │ Word-by-word drop    │ delay, words, color      │
│ Badge      │ Slide-in label       │ delay, text, color       │
│ AnimLine   │ Draw line A→B        │ x1,y1,x2,y2, delay      │
│ LineNode   │ Node at position     │ type, x, y, delay        │
│ Camera     │ Pan/Zoom keyframes   │ keyframes[]              │
│ FilmGrain  │ Noise overlay        │ —                        │
│ Vignette   │ Edge darkening       │ —                        │
└────────────┴──────────────────────┴──────────────────────────┘
```

### Bước 2: Gap Analysis theo Scene Types
Đối chiếu Scene list (Phase 3) với Primitives hiện có:
```
SCENE → PRIMITIVE MAPPING:
S1 (OVERVIEW) → Blur + Badge + Overview flowchart ✅
S2 (TITLE)    → Blur ✅
S3 (DIAGRAM)  → Camera + AnimLine + LineNode ✅
S4 (SPLIT)    → ??? ❌ THIẾU split-screen primitive
S5 (LIST)     → Badge ✅
S6 (PUNCH)    → Punch ✅
S7 (DIAGRAM)  → Camera + AnimLine ✅ (nhưng lặp S3!)
```

### Bước 3: Diversity Check
Quy tắc bắt buộc:
```
DIVERSITY RULES:
- Không dùng cùng 1 primitive > 3 lần LIÊN TIẾP
- Mỗi Section (group of 3-5 scenes) phải dùng ít nhất 3 loại primitive khác nhau
- Scene cuối (Punch/Closing) PHẢI khác biệt rõ rệt với các scene trước
```

Nếu vi phạm → Thiết kế primitive mới hoặc biến thể mới.

### Bước 4: Design Primitives mới (nếu cần)
Với mỗi primitive cần tạo:
```
NEW PRIMITIVE: [Tên]
- What it animates: [Mô tả]
- Parameters: [Liệt kê]
- Remotion API: interpolate / spring / Easing.[type]
- Duration mặc định: [N frames]
- Use case: Scene [N] — [lý do]
- Code location: src/atoms/[Tên].tsx hoặc inline
```

### Bước 5: Motion Variety Map
Tạo bản đồ thị giác để đảm bảo diversity:
```
MOTION MAP (mỗi ký hiệu = 1 scene):
░ = Static/Simple   ▒ = Medium   ▓ = Complex

S1 ▒  S2 ░  S3 ▓  S4 ▒  S5 ░  S6 ▓  S7 ▒  S8 ░  S9 ▓

Đánh giá: ✅ Có sự luân phiên nhịp nhàng giữa đơn giản và phức tạp
```

## Output — GATE 6 REPORT
```
═══ GATE 6 PASSED ═══
Phase: Motion Primitives Definition
Deliverables:
- Existing primitives used: [N]
- New primitives created: [N]
- Total unique primitive types: [N]
- Max consecutive repetition: [N] (target: ≤ 3)
- Diversity check: ✅ Passed
Status: ✅ READY FOR PHASE 7
════════════════════════
```

## ⏭️ Next: Phase 7 — Component Architecture
