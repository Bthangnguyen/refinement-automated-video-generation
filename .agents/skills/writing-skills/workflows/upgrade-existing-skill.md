# Workflow: Nâng cấp Skill Đã Có

Quy trình upgrade một skill hiện tại lên chuẩn 4-level hoặc thêm nội dung mới.

## Bước 1: Audit hiện trạng
Kiểm tra skill đã có những gì:
- [ ] SKILL.md tồn tại?
- [ ] Có workflows/ directory?
- [ ] Có references/ directory?
- [ ] Có evals/ directory?
- [ ] Có file phụ rải rác cần tổ chức?

## Bước 2: Viết test cho thay đổi mới
- Nếu thêm workflow → viết scenario test workflow đó
- Nếu thêm rule → viết pressure scenario
- KHÔNG edit skill trước khi có test

## Bước 3: Tái cấu trúc thư mục
```bash
# Di chuyển file phụ vào đúng vị trí
mkdir -p workflows/ references/ evals/
mv supporting-doc.md references/
mv process-guide.md workflows/
```

## Bước 4: Cập nhật SKILL.md
- Thêm Workflow Routing Table (nếu thiếu)
- Thêm Negative Boundaries (nếu thiếu)
- Cập nhật đường dẫn file references (đã di chuyển)

## Bước 5: Verify
- Chạy test scenarios → tất cả phải PASS
- Kiểm tra cross-references giữa files không bị broken
- Commit thay đổi
