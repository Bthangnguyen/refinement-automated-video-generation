# Workflow: RED-GREEN-REFACTOR cho Remotion Components

Chu trình TDD chuẩn áp dụng cho việc tạo Atom/Component trong Dark Needle.

## RED: Viết Test Trước

```typescript
// __tests__/atoms/DataGrid.test.tsx
import { renderFrameAtTime } from '../test-utils';
import { DataGrid } from '../../src/atoms/DataGrid';

describe('DataGrid Atom', () => {
  test('renders correct number of cells for 6 items', () => {
    const result = renderFrameAtTime(<DataGrid items={6} columns={3} />, 0);
    expect(result.querySelectorAll('.grid-cell')).toHaveLength(6);
  });

  test('applies DNA color tokens', () => {
    const result = renderFrameAtTime(<DataGrid items={4} />, 0);
    const cell = result.querySelector('.grid-cell');
    // DNA rule: chỉ dùng C.yellow, C.blue, C.white, C.bg
    expect(cell.style.borderColor).toMatch(/var\(--dna-/);
  });

  test('animation completes within specified duration', () => {
    const duration = 30; // frames
    const atStart = renderFrameAtTime(<DataGrid items={4} enterDuration={duration} />, 0);
    const atEnd = renderFrameAtTime(<DataGrid items={4} enterDuration={duration} />, duration);
    expect(getComputedOpacity(atStart)).toBe(0);
    expect(getComputedOpacity(atEnd)).toBe(1);
  });
});
```

**Chạy:** `npm test -- DataGrid` → Phải thấy RED (component chưa tồn tại)

## GREEN: Code Minimal

Viết `src/atoms/DataGrid.tsx` với logic TỐI THIỂU để 3 test trên pass.
- KHÔNG thêm animations fancy chưa được test
- KHÔNG thêm props chưa có test case

**Chạy:** `npm test -- DataGrid` → Phải thấy GREEN

## REFACTOR: Polish

- Extract helper functions
- Cải thiện naming
- Đảm bảo code tuân thủ DNA rules
- Chạy lại test → vẫn GREEN
