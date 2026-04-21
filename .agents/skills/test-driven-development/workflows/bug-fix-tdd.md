# Workflow: Bug Fix TDD

Chu trình TDD khi sửa bug trong hệ thống Dark Needle.

## Bước 1: Reproduce Bug bằng Test

```typescript
test('TextReveal does not crash with empty text', () => {
  // Bug report: TextReveal crash khi text prop rỗng  
  expect(() => {
    renderFrameAtTime(<TextReveal text="" />, 0);
  }).not.toThrow();
});
```

**Chạy:** `npm test` → Phải thấy RED (bug được reproduce)

## Bước 2: Verify RED là đúng lý do

- Test phải FAIL vì bug đang tồn tại
- KHÔNG phải fail vì typo hay import sai
- Error message phải khớp với bug report

## Bước 3: Fix Minimal

```typescript
// Thêm guard clause nhỏ nhất có thể
const TextReveal: React.FC<Props> = ({ text }) => {
  if (!text?.trim()) return null; // minimal fix
  // ... existing code
};
```

**Chạy:** `npm test` → Phải thấy GREEN

## Bước 4: Verify Toàn Bộ

```bash
npm test           # Tất cả test phải pass
npx remotion still # Render frame test
```

## Bước 5: Commit

```bash
git add -A
git commit -m "fix: TextReveal crash on empty text prop"
```
