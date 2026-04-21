# Workflow: Thiết kế Composition mới (Video Part)

Quy trình brainstorming khi cần thiết kế một Part/Episode mới cho series Dark Needle.

## Bước 1: Thu thập yêu cầu
Hỏi từng câu:
1. "Chủ đề chính của Part này là gì?"
2. "Bao nhiêu scene? Thời lượng target?"
3. "Phong cách storytelling: giải thích, điều tra, hay tường thuật?"
4. "Có yêu cầu đặc biệt về visual không?" (3D, data visualization, v.v.)

## Bước 2: Phân tích Atom Inventory
- Đọc `design-tokens.json` → liệt kê atoms đã có
- Xác định atoms nào cần tạo mới cho Part này
- Đánh giá effort: atoms mới cần bao lâu?

## Bước 3: Storyboard cấp cao

| Scene | Thời lượng | Atoms | Nội dung | Transition |
|-------|-----------|-------|----------|------------|
| 1 - Hook | 5s (150f) | CenterNode, TextReveal | Câu hỏi gây tò mò | Cut |
| 2 - Context | 8s (240f) | DualPanel, LineConnector | Giới thiệu bối cảnh | Fade |
| ... | ... | ... | ... | ... |

## Bước 4: Đề xuất Approaches

- **A: Linear narrative** — Kể chuyện tuần tự, dễ follow
- **B: Non-linear** — Nhảy qua nhảy lại, tạo suspense
- **C: Data-driven** — Heavy visualization, ít text

## Bước 5: Viết Design Spec → Chờ approval → `writing-plans`
