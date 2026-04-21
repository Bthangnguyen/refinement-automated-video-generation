# Workflow: Component Isolation Testing

Khi một scene phức tạp bị lỗi và không rõ component nào gây ra.

## Nguyên tắc
Tháo từng lớp một, KHÔNG tháo nhiều lớp cùng lúc.

## Quy trình

### 1. Liệt kê tất cả component trong scene
```
Scene5.tsx
├── CenterNode (layout)
├── LineConnector (connection)  
├── TextReveal (content)
├── CameraSweep (motion)
├── FilmGrain (overlay)
└── Vignette (overlay)
```

### 2. Tháo từ ngoài vào trong
1. Comment `FilmGrain` + `Vignette` → render → còn lỗi?
2. Comment `CameraSweep` → render → còn lỗi?
3. Comment `LineConnector` → render → còn lỗi?
4. Khi lỗi biến mất → component vừa tháo chính là thủ phạm

### 3. Ghi nhận kết quả
```markdown
| Component | Trạng thái khi tháo | Kết luận |
|-----------|---------------------|----------|
| FilmGrain | Vẫn lỗi | Không phải nguyên nhân |
| CameraSweep | Vẫn lỗi | Không phải nguyên nhân |
| LineConnector | Hết lỗi! | → THỦ PHẠM |
```

### 4. Deep-dive vào component thủ phạm
- Kiểm tra props
- Kiểm tra interpolate values tại frame lỗi
- Kiểm tra edge cases (empty arrays, null values)
