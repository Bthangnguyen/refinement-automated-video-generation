# Phase 3 — Story & Timeline Structure

## Mục đích
Chuyển đổi kịch bản text thành storyboard có cấu trúc với timeline chính xác đến từng frame.

## Input
- Script/Kịch bản nội dung
- Gate 2 Report (Visual System đã approved)
- Duration target từ Gate 1

## Skill hỗ trợ
- `writing-plans` — để cấu trúc timeline logic

## Quy trình

### Bước 1: Phân đoạn Kịch bản
Chia script thành các đơn vị nhỏ nhất:
- **Section**: Một ý lớn (ví dụ: "Trends Are Not The Truth")
- **Scene**: Một khoảnh khắc thị giác (ví dụ: Title card, Flowchart, Punch line)
- **Beat**: Một hành động animation đơn lẻ (ví dụ: chữ xuất hiện, line vẽ)

### Bước 2: Scene List
Output format BẮT BUỘC:

```
SCENE LIST:
┌────┬──────────────────┬─────────────────────┬──────────┬────────────────────────┐
│ #  │ Scene Name       │ Visual Idea         │ Duration │ On-screen Text         │
├────┼──────────────────┼─────────────────────┼──────────┼────────────────────────┤
│ S1 │ Overview Map     │ Flowchart 3 boxes   │ 4s/120f  │ "3 THINGS TO REDEFINE" │
│ S2 │ Topic 1 Title    │ Blur-in center text │ 3s/90f   │ "TRENDS ≠ TRUTH"       │
│ S3 │ Topic 1 Body     │ Camera sweep nodes  │ 8s/240f  │ Multiple nodes         │
│ ...│ ...              │ ...                 │ ...      │ ...                    │
└────┴──────────────────┴─────────────────────┴──────────┴────────────────────────┘
```

### Bước 3: Visual Escalation Check
Kiểm tra quy tắc: "Visuals should escalate in complexity"
- Scene đầu: đơn giản (text only)
- Scene giữa: trung bình (icons + lines)
- Scene cuối: phức tạp (full flowchart + camera motion)

Nếu không thỏa mãn → sắp xếp lại.

### Bước 4: Timeline Math
```javascript
// Tính toán D array (duration mỗi scene)
const D = [120, 90, 240, ...]; // frames

// Tính toán T array (frame bắt đầu mỗi scene)  
const T = [];
let accumulator = 0;
for (const d of D) { T.push(accumulator); accumulator += d; }

// Verify tổng
const TOTAL = D.reduce((a, b) => a + b, 0);
console.log(`Total: ${TOTAL} frames = ${TOTAL / 30} seconds`);
```

### Bước 5: Parts Decision
Nếu video > 90 giây:
- Chia thành 2+ Parts
- Mỗi Part là 1 Composition độc lập
- Xác định điểm cắt tự nhiên (break point) giữa các phần
- Thiết kế scene chuyển tiếp (Transition Bridge)

### Bước 6: Scene Type Classification
Phân loại mỗi scene vào 1 trong các kiểu:
- `TITLE` — Chữ lớn ở giữa (Blur/Punch)
- `OVERVIEW` — Flowchart tổng quan với highlight + zoom-push
- `DIAGRAM` — Camera sweep qua nodes/lines
- `SPLIT` — Chia đôi màn hình so sánh
- `LIST` — Badges/items xuất hiện tuần tự
- `PUNCH` — Câu kết luận dập mạnh
- `TRANSITION` — Cầu nối giữa các phần

## Output — GATE 3 REPORT
```
═══ GATE 3 PASSED ═══
Phase: Story & Timeline Structure
Deliverables:
- Total Scenes: [N]
- Total Frames: [N] = [N] seconds
- Parts: [N] compositions
- D Array: [...]
- Scene Types: [Breakdown by type]
- Visual Escalation: ✅ Verified
Status: ✅ READY FOR PHASE 4
════════════════════════
```

## ⏭️ Next: Phase 4 — Asset Inventory
