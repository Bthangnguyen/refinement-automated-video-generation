---
name: video-production-pipeline
description: >
  Quy trình sản xuất video Motion Graphics hoàn chỉnh từ Script → Render.
  Bắt buộc đi qua 9 Phases tuần tự, không được bỏ qua bất kỳ Phase nào.
  Kết hợp Creative Pipeline (9-Phase) với Engineering Pipeline (Skills hỗ trợ).
---

# Video Production Pipeline — 9-Phase Mandatory Workflow

## ⚡ TRIGGER PHRASES

Kích hoạt khi người dùng nói:
- "tạo video mới", "làm video từ script"
- "render video", "sản xuất video"
- "chuyển kịch bản thành video"
- "build video from scratch"
- "tạo composition mới từ nội dung này"

## 🚫 NEGATIVE BOUNDARIES — KHÔNG DÙNG CHO:

- Sửa lỗi render (→ dùng `systematic-debugging`)
- Chỉnh sửa nhỏ 1 scene đã có (→ dùng `remotion-best-practices`)
- Extract template từ video mẫu (→ dùng `extracting-video-templates`)
- Tạo/sửa skill (→ dùng `writing-skills`)
- Chỉ muốn lên ý tưởng chưa code (→ dùng `brainstorming`)

---

## 🔒 QUY TẮC VÀNG

> **KHÔNG ĐƯỢC BỎ QUA BẤT KỲ PHASE NÀO.**
> Mỗi Phase phải có output rõ ràng và được user xác nhận trước khi chuyển Phase tiếp theo.
> Nếu user nói "bỏ qua" hoặc "làm nhanh" → Trả lời:
> *"Bỏ qua Phase sáng tạo sẽ dẫn đến video generic. Tôi đề xuất ít nhất chạy Phase [N] ở chế độ rút gọn. Bạn đồng ý?"*

---

## 📋 9 PHASES — TỔNG QUAN

```
┌─────────────────────────────────────────────────────┐
│  CREATIVE PHASES (Quyết định video ĐẸP hay XẤU)    │
│                                                     │
│  Phase 1 → Role & Constraints                      │
│  Phase 2 → Art Direction & Visual System   ⭐ CRITICAL│
│  Phase 3 → Story & Timeline Structure              │
│  Phase 4 → Asset Inventory                 ⭐ CRITICAL│
│  Phase 5 → SVG Asset Generation                    │
│  Phase 6 → Motion Primitives Definition            │
├─────────────────────────────────────────────────────┤
│  ENGINEERING PHASES (Quyết định code ỔN hay LỖI)   │
│                                                     │
│  Phase 7 → Component Architecture                  │
│  Phase 8 → Code Generation                         │
│  Phase 9 → Scene Assembly + QA                     │
└─────────────────────────────────────────────────────┘
```

### GATE SYSTEM (Cổng kiểm soát)

Sau mỗi Phase, Agent PHẢI output một **GATE REPORT** với format:

```
═══ GATE [N] PASSED ═══
Phase: [Tên Phase]
Deliverables:
- [Liệt kê output]
Status: ✅ READY FOR PHASE [N+1]
════════════════════════
```

User phải xác nhận "OK" hoặc "tiếp" trước khi Agent chuyển Phase.

---

## 🔄 WORKFLOW ROUTING

| Phase | Workflow File | Skills hỗ trợ | Checkpoint |
|-------|--------------|----------------|------------|
| 1 | `workflows/phase-1-role-setup.md` | — | Gate 1: Role confirmed |
| 2 | `workflows/phase-2-art-direction.md` | `brainstorming` | Gate 2: Visual system approved |
| 3 | `workflows/phase-3-storyboard.md` | `writing-plans` | Gate 3: Timeline locked |
| 4 | `workflows/phase-4-asset-inventory.md` | — | Gate 4: Asset checklist complete |
| 5 | `workflows/phase-5-svg-generation.md` | — | Gate 5: Assets created/located |
| 6 | `workflows/phase-6-motion-primitives.md` | `remotion-best-practices` | Gate 6: Primitives defined |
| 7 | `workflows/phase-7-architecture.md` | `remotion-best-practices` | Gate 7: Component tree approved |
| 8 | `workflows/phase-8-code-generation.md` | `executing-plans` | Gate 8: Code compiles |
| 9 | `workflows/phase-9-assembly-qa.md` | `verification-before-completion` | Gate 9: Test frames passed |

---

## 📊 QA CHECKLIST — FINAL (Sau Phase 9)

Trước khi báo cáo "Video hoàn thành", Agent PHẢI kiểm tra:

| # | Tiêu chí | Cách kiểm tra | Bắt buộc? |
|---|---------|---------------|-----------|
| 1 | Art Direction được áp dụng đúng | So sánh output với Phase 2 specs | ✅ |
| 2 | Tất cả assets từ Phase 4 đã được sử dụng | Cross-check inventory vs code | ✅ |
| 3 | Motion Primitives từ Phase 6 đa dạng | Không lặp cùng 1 primitive > 3 lần liên tiếp | ✅ |
| 4 | Test frames render thành công | `npx remotion still` ở frame 0%, 25%, 50%, 75%, 95% | ✅ |
| 5 | DNA Overlays (FilmGrain + Vignette) | Kiểm tra zIndex 998-999 | ✅ |
| 6 | Timeline math chính xác | Tổng frames = sum(D array) | ✅ |
| 7 | Root.tsx đã register composition | Composition ID + durationInFrames đúng | ✅ |
| 8 | Không có hardcoded magic numbers | Tất cả delay/duration dùng T[] và D[] | ⚠️ Khuyến nghị |

### SCORING

| Điểm | Kết quả |
|------|---------|
| 8/8 | ✅ Ship — Render full video |
| 6-7/8 | ⚠️ Acceptable — Render nhưng ghi chú technical debt |
| < 6/8 | 🔴 Block — Không được render, quay lại sửa |

---

## 🔗 REFERENCES

- `references/build_guide_9phase.md` — Bản gốc 9-Phase Prompt System
- `references/dna-tokens-quick.md` — Quick reference cho Dark Needle DNA
- `references/quality-comparison.md` — So sánh output chất lượng

---

## 📐 QUALITY CRITERIA

| Dimension | Minimum | Target | Measured By |
|-----------|---------|--------|-------------|
| Visual Diversity | 3+ primitive types used | 5+ types | Phase 6 cross-check |
| Color Usage | DNA palette only | DNA + 2 accent colors per video | Phase 2 output |
| Asset Specificity | Generic icons OK | Custom SVGs per topic | Phase 4-5 output |
| Scene Variety | No 2 scenes identical layout | Each scene unique visual idea | Phase 3 storyboard |
| Motion Fluidity | No jumpy transitions | Easing on all interpolations | Code review |
