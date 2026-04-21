# Workflow: Dispatch & Review cho Atom Creation

Quy trình dispatch sub-agents để tạo nhiều Atoms song song, với review gate.

## Bước 1: Phân tích Dependencies
```
DataGrid      → independent ✅
WaveformBar   → independent ✅  
ParticleField → cần DataGrid? → KHÔNG → independent ✅
```

Nếu tất cả independent → dispatch parallel.
Nếu có dependency → xác định order, dispatch theo wave.

## Bước 2: Chuẩn bị Prompt cho mỗi Sub-agent

Mỗi sub-agent prompt PHẢI bao gồm:
1. **Atom spec:** Tên, props, layer, behavior
2. **DNA rules:** Color tokens, typography, animation constraints
3. **Output path:** `src/atoms/<AtomName>.tsx`
4. **Test requirement:** Phải có `__tests__/<AtomName>.test.tsx`

Template:
```
Tạo atom {AtomName} theo spec sau:
- Layer: {layer}
- Props: {props list}  
- Animation: Dùng Remotion interpolate + Easing, KHÔNG dùng CSS keyframes
- Colors: Chỉ dùng DNA tokens (C.bg, C.yellow, C.blue, C.white, C.red)
- Typography: ALL CAPS, letter-spacing >= 2px
- Output: src/atoms/{AtomName}.tsx
- Test: __tests__/atoms/{AtomName}.test.tsx
```

## Bước 3: Dispatch
- Dispatch N sub-agents song song
- Mỗi agent nhận prompt riêng biệt

## Bước 4: Review Gate (MANDATORY)
Khi sub-agents hoàn thành, Agent chính PHẢI:
1. Đọc code từng file output
2. Kiểm tra DNA compliance:
   - [ ] Chỉ dùng DNA color tokens?
   - [ ] Typography ALL CAPS?
   - [ ] Dùng interpolate, không CSS keyframes?
   - [ ] Có FilmGrain/Vignette nếu là full scene?
3. Kiểm tra TypeScript types đầy đủ
4. Chạy test: `npm test -- <AtomName>`

## Bước 5: Reject hoặc Accept
- Nếu PASS → merge vào codebase
- Nếu FAIL → re-dispatch với feedback cụ thể
