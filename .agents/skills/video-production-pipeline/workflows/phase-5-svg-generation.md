# Phase 5 — SVG Asset Generation

## Mục đích
Tạo hoặc xác nhận tất cả SVG assets đã liệt kê trong Phase 4.

## Input
- Gate 4 Report (Asset checklist với gap analysis)
- Gate 2 Report (Icon style rules)

## Quy trình

### Bước 1: Phân loại Assets cần tạo
Từ Gap Report (Phase 4), chia assets thành:
- **Tier 1 — Code SVG**: Tạo trực tiếp bằng React/JSX inline SVG
- **Tier 2 — Generate SVG**: Dùng AI image generation rồi trace thành SVG
- **Tier 3 — Find & Adapt**: Tìm trong thư viện icon có sẵn, điều chỉnh style

### Bước 2: SVG Design Specs
Với mỗi asset cần tạo:
```
ASSET: [tên]
- Type: [Tier 1/2/3]
- Style: Flat design, no gradients (trừ subtle)
- Layers: [Liệt kê parts có thể animate độc lập]
- Colors: [Từ Phase 2 palette]
- Size target: [width x height px]
- Naming: [component-name].svg hoặc inline JSX
```

### Bước 3: Quy tắc SVG cho Remotion
```
SVG RULES:
✅ DO:
- Layered để từng phần animate được
- viewBox chuẩn (không dùng fixed width/height)
- Dùng currentColor cho fill/stroke (dễ theme)
- Optimize paths (không có điểm thừa)
- Naming conventions: kebab-case cho files

❌ DON'T:
- Không dùng gradient nặng
- Không dùng filter phức tạp trong SVG (dùng CSS filter thay thế)
- Không embed raster image trong SVG
- Không dùng text element (dùng React text component thay thế)
```

### Bước 4: Tạo Assets
Với mỗi asset:
1. Viết code SVG hoặc React component
2. Đặt vào đúng thư mục: `/public/icons/` hoặc `/src/atoms/`
3. Kiểm tra render bằng Remotion Studio
4. Đánh dấu `[✓]` trong Asset Checklist

### Bước 5: Verify All Assets
```bash
# Liệt kê tất cả assets vừa tạo
ls public/icons/
ls src/atoms/

# Test render 1 frame có chứa asset mới
npx remotion still [CompositionId] --frame=[N] --output=test-asset.png
```

## Output — GATE 5 REPORT
```
═══ GATE 5 PASSED ═══
Phase: SVG Asset Generation
Deliverables:
- Assets created: [N]
- Assets reused: [N]
- All items in Phase 4 checklist: ✅ Completed
- Test render: ✅ Passed
Status: ✅ READY FOR PHASE 6
════════════════════════
```

## ⏭️ Next: Phase 6 — Motion Primitives Definition
