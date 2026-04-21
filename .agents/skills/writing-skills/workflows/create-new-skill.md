# Workflow: Tạo Skill Mới (TDD Approach)

Quy trình tạo một skill mới cho hệ thống Dark Needle theo phương pháp TDD.

## RED Phase: Viết Test Trước

### 1. Xác định loại skill
- Discipline-enforcing? (rules/requirements)
- Technique? (how-to)
- Pattern? (mental model)
- Reference? (docs/API)

### 2. Viết Pressure Scenarios
```json
// evals/evals.json
[
  {
    "id": "new-skill-eval-001",
    "scenario": "Mô tả tình huống áp lực cao...",
    "input": "Yêu cầu của user...",
    "expected_behavior": "Agent phải làm gì...",
    "failure_indicators": ["Dấu hiệu thất bại"],
    "pass_criteria": "Tiêu chí đạt"
  }
]
```

### 3. Chạy Baseline (KHÔNG có skill)
- Ghi nhận: Agent làm gì? Rationalize gì?
- Document verbatim behavior

## GREEN Phase: Viết Skill

### 4. Tạo cấu trúc 4-level
```
skills/new-skill-name/
├── SKILL.md              # Master routing
├── workflows/            # Quy trình mô-đun
│   └── main-workflow.md
├── references/           # Tài liệu tra cứu
│   └── patterns.md
└── evals/                # Test cases
    └── evals.json
```

### 5. Viết SKILL.md
- YAML frontmatter: name + description (Use when...)
- Triggers + Negative Boundaries
- Workflow Routing Table
- QA Checklist

### 6. Chạy lại test VỚI skill → verify compliance

## REFACTOR Phase: Bulletproof

### 7. Tìm loopholes
- Agent tìm cách bypass rule mới?
- Thêm explicit counters vào rationalization table
- Re-test cho đến khi bulletproof
