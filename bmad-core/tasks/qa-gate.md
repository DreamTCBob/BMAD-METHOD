<!-- Powered by BMAD™ Core -->

# qa-gate

创建或更新质量门禁决策文件，基于代码审查结果。

## Purpose

生成独立的质量门禁文件，提供明确的通过/失败决策和可执行的反馈。该门禁作为团队理解代码质量状态的检查点。

## Prerequisites

- 代码已经通过审查（手动或通过review-story任务）
- 审查结果可用
- 理解需求和实现情况

## Gate File Location

**始终**检查`.bmad-core/core-config.yaml`中的`qa.qaLocation/gates`配置

文件命名规则：

- review_id: 审查标识符（默认使用时间戳）
- 格式：`review-{review_id}.yml`

## Minimal Required Schema

```yaml
schema: 1
review_id: '{review_id}'
review_date: '{YYYY-MM-DD}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2句话解释gate决策原因'
reviewer: '刘跃博 (Code Review 专家)'
updated: '{ISO-8601 timestamp}'
prd_file: '{path or null}' # PRD文件路径（如果提供）
tech_spec_file: '{path or null}' # 技术方案文件路径（如果提供）
top_issues: [] # 如无问题则为空
waiver: { active: false } # 仅在WAIVED时设置active: true
```

## Schema with Issues

```yaml
schema: 1
review_id: 'review-20250121-143000'
review_date: '2025-01-21'
gate: CONCERNS
status_reason: '认证端点缺少限流机制存在安全风险。'
reviewer: '刘跃博 (Code Review 专家)'
updated: '2025-01-21T14:30:00Z'
prd_file: 'docs/product-requirements.md'
tech_spec_file: 'docs/technical-design.md'
top_issues:
  - id: 'SEC-001'
    severity: high # ONLY: low|medium|high
    finding: '登录端点没有限流保护'
    suggested_action: '生产环境部署前添加限流中间件'
  - id: 'TEST-001'
    severity: medium
    finding: '认证流程缺少集成测试'
    suggested_action: '添加集成测试覆盖'
waiver: { active: false }
```

## Schema when Waived

```yaml
schema: 1
review_id: 'review-20250121-150000'
review_date: '2025-01-21'
gate: WAIVED
status_reason: 'MVP发布接受的已知问题。'
reviewer: '刘跃博 (Code Review 专家)'
updated: '2025-01-21T15:00:00Z'
prd_file: null
tech_spec_file: null
top_issues:
  - id: 'PERF-001'
    severity: low
    finding: '仪表板在1000+项目时加载缓慢'
    suggested_action: '下一个迭代实现分页'
waiver:
  active: true
  reason: 'MVP发布 - 性能优化延后'
  approved_by: 'Product Owner'
```

## Gate Decision Criteria

### PASS

- 所有关键要求都已满足
- 无高严重性问题
- 测试覆盖率达到项目标准（90%）
- 编码规范检查通过
- 无安全漏洞
- 如果提供了PRD/技术方案，实现与需求一致

### CONCERNS

- 存在非阻塞性问题
- 应跟踪并安排修复
- 可以在意识到问题的情况下继续

### FAIL

- 测试覆盖率不达标（<90%）
- 存在高严重性问题（安全漏洞、破坏性变更等）
- 编码规范严重违反
- 如果提供了PRD/技术方案，实现与需求不符
- 建议暂停合并，修复后再审查

### WAIVED

- 问题已明确接受
- 需要批准和理由
- 尽管有已知问题仍继续

## Severity Scale

**FIXED VALUES - NO VARIATIONS:**

- `low`: Minor issues, cosmetic problems
- `medium`: Should fix soon, not blocking
- `high`: Critical issues, should block release

## Issue ID Prefixes

- `SEC-`: Security issues
- `PERF-`: Performance issues
- `REL-`: Reliability issues
- `TEST-`: Testing gaps
- `MNT-`: Maintainability concerns
- `ARCH-`: Architecture issues
- `DOC-`: Documentation gaps
- `REQ-`: Requirements issues

## Output Requirements

1. **始终**在以下位置创建gate文件：`qa.qaLocation/gates`（从`.bmad-core/core-config.yaml`获取）
2. 文件命名格式：`review-{review_id}.yml`
3. status_reason保持在1-2句话内
4. 严格使用严重性值：`low`、`medium`或`high`
5. 如果提供了PRD或技术方案，在gate文件中记录路径

## 与审查报告的集成

创建gate文件后，在代码审查报告中引用：

```markdown
### Gate决策

Gate状态: CONCERNS → qa.qaLocation/gates/review-{review_id}.yml

注：路径参考core-config.yaml中的配置
```

## Key Principles

- Keep it minimal and predictable
- Fixed severity scale (low/medium/high)
- Always write to standard path
- Always update story with gate reference
- Clear, actionable findings
