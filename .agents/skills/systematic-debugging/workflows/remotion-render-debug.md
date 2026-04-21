# Workflow: Debug Remotion Render Errors

Áp dụng khi lệnh `npx remotion render` thất bại hoặc output không đúng kỳ vọng.

## Bước 1: Đọc Error Log
```bash
npx remotion render <CompositionId> --log=verbose 2>&1 | tail -50
```
- Ghi lại: error message, line number, frame number, component name
- KHÔNG bỏ qua warnings

## Bước 2: Xác định Frame lỗi
- Nếu log cho biết frame cụ thể → render riêng frame đó:
```bash
npx remotion still <CompositionId> --frame=<N> --output=debug-frame.png
```
- Nếu không rõ frame → dùng binary search: render frame 50%, rồi 25%/75%

## Bước 3: Cô lập Component
- Comment out từng component trong Composition cho đến khi tìm được component gây lỗi
- Render lại sau mỗi lần comment → xác nhận component nào là thủ phạm

## Bước 4: Trace Data Flow
- Kiểm tra props được truyền vào component lỗi
- Log giá trị `useCurrentFrame()` và `interpolate()` tại điểm lỗi
- Xem `inputProps` có đúng format không

## Bước 5: Fix và Verify
- Sửa DUY NHẤT 1 thứ
- Render lại frame lỗi → xác nhận fix
- Render full video → xác nhận không break gì khác
