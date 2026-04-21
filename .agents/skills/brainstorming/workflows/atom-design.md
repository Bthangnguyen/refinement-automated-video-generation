# Workflow: Thiết kế Atom mới

Quy trình brainstorming khi cần tạo một Composable Atom mới cho Dark Needle.

## Bước 1: Khám phá ý định
Hỏi từng câu một (KHÔNG hỏi nhiều câu cùng lúc):

1. "Atom này sẽ dùng để hiển thị gì?" (text, data, layout, decoration?)
2. "Nó thuộc layer nào?" (Layout / Connection / Content / Motion / Camera)
3. "Animation vào/ra như thế nào?" (fade, slide, scale, typewriter?)
4. "Có tương tác với atom khác không?" (standalone hay compose được?)

## Bước 2: Kiểm tra trùng lặp
- Đọc `design-tokens.json` → kiểm tra atom tương tự đã tồn tại chưa
- Nếu gần giống atom đã có → đề xuất extend thay vì tạo mới

## Bước 3: Đề xuất 2-3 Approaches

| Approach | Mô tả | Pros | Cons |
|----------|-------|------|------|
| A: Minimal | Chỉ text + fade | Nhanh, reusable | Ít ấn tượng |
| B: Animated | Text + glow + particle | Bắt mắt | Tốn render time |
| C: Composable | Shell atom + plugin slots | Linh hoạt nhất | Phức tạp hơn |

## Bước 4: Viết Design Spec

```markdown
# Atom: HologramText
- **Layer:** Content
- **Props:** text, color (DNA token), enterDuration, glowIntensity
- **Animation:** Fade in + horizontal scan line
- **DNA Compliance:** C.blue glow, ALL CAPS, letter-spacing 3px
- **Composable:** Có thể wrap bởi CenterNode hoặc dùng standalone
```

## Bước 5: Chờ approval → Chuyển sang `writing-plans`
