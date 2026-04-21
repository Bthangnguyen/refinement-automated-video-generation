# Phase 4 — Asset Inventory ⭐ CRITICAL

## Mục đích
Liệt kê TOÀN BỘ tài nguyên thị giác cần thiết cho video TRƯỚC KHI viết code.

## ⚠️ CẢNH BÁO
> **Phase 4 bị bỏ = Dùng icons generic = Video trông nghiệp dư.**
> Đây là nguyên nhân #2 gây sụt chất lượng. PHẢI hoàn thành trước khi code.

## Input
- Gate 3 Report (Scene list + Visual ideas)
- Gate 2 Report (Icon style, shape language)

## Quy trình

### Bước 1: Scan từng Scene
Đọc lại scene list từ Phase 3. Với MỖI scene, liệt kê:
- Text elements cần hiển thị
- Icons/Pictograms cần dùng
- Shape/Container cần vẽ
- Các đường nối (Lines/Arrows)
- Background elements đặc biệt

### Bước 2: Asset Checklist
Output format BẮT BUỘC:

```
ASSET INVENTORY:
═══════════════════════════════════════════
CATEGORY 1: SVG ICONS
─────────────────────────────────────────
[ ] icon-hammer.svg — Scene S3 (hammer metaphor)
[ ] icon-brain.svg  — Scene S5 (mindset)
[ ] icon-chain.svg  — Scene S7 (leverage chain)
[✓] icon-person.svg — Đã có trong /public/icons/

CATEGORY 2: TEXT COMPONENTS  
─────────────────────────────────────────
[ ] Headline text (Blur type) — 8 instances
[ ] Punch text (Slam type) — 3 instances
[ ] Label text (Badge type) — 12 instances
[ ] Word-by-word text — 2 instances

CATEGORY 3: SHAPES & CONTAINERS
─────────────────────────────────────────
[ ] Overview flowchart box — 3/5 items
[ ] Node connector (AnimLine) — ~15 instances
[ ] Split screen divider — 2 instances

CATEGORY 4: BACKGROUNDS
─────────────────────────────────────────
[✓] FilmGrain overlay — DNA standard
[✓] Vignette overlay — DNA standard
[ ] Subtle grid pattern — Scene S4 only

CATEGORY 5: AUDIO (nếu có)
─────────────────────────────────────────
[ ] Background music track
[ ] SFX: whoosh, impact, transition
═══════════════════════════════════════════
SUMMARY:
- Total assets needed: [N]
- Already available: [N] (from existing library)
- Need to create: [N]
- Need to generate (AI): [N]
```

### Bước 3: Availability Check
Scan thư mục `/public/icons/` và `/src/atoms/` để kiểm tra:
- Asset nào đã tồn tại? → Đánh dấu `[✓]`
- Asset nào cần tạo mới? → Đánh dấu `[ ]` + ghi chú "CREATE in Phase 5"
- Asset nào có thể thay thế bằng cái khác? → Ghi chú alternative

### Bước 4: Gap Analysis
```
GAP REPORT:
- Missing icons: [N] → Cần tạo trong Phase 5
- Missing primitives: [N] → Cần tạo trong Phase 6
- Reusable from library: [N] ([%])
- Custom for this video: [N] ([%])
```

## Output — GATE 4 REPORT
```
═══ GATE 4 PASSED ═══
Phase: Asset Inventory
Deliverables:
- Total assets catalogued: [N]
- Available from library: [N]
- Need creation: [N]
- Gap ratio: [N]%
Status: ✅ READY FOR PHASE 5
════════════════════════
```

## ⏭️ Next: Phase 5 — SVG Asset Generation
