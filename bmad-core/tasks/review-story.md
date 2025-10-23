<!-- Powered by BMAD™ Core -->

# review-story

执行基于Git变更的全面代码审查，并做出质量把关决策。该审查以Git改动内容为核心，关注编码规范、安全风险、测试覆盖率和业务逻辑影响，产出代码审查报告和详细的gate决策文件。

## Inputs

```yaml
optional:
  - prd_file: 'PRD文件名或路径' # 如果只提供文件名，默认在docs/下查找；也可以提供完整路径
  - tech_spec_file: '技术方案文件名或路径' # 如果只提供文件名，默认在docs/下查找；也可以提供完整路径
  - review_id: '审查标识符' # 用于生成gate文件名，默认使用当前时间戳
```

## 文件解析逻辑

### PRD文件解析

```javascript
// 如果提供了prd_file参数
if (prd_file) {
  let prd_path;

  // 检查是否为绝对路径或相对路径（包含路径分隔符）
  if (prd_file.includes('/') || prd_file.includes('\\') || path.isAbsolute(prd_file)) {
    prd_path = prd_file;
  } else {
    // 只是文件名，在docs目录下查找
    prd_path = path.join('docs', prd_file);
  }

  // 检查文件是否存在
  if (fs.existsSync(prd_path)) {
    // 读取PRD文件内容
    prd_content = fs.readFileSync(prd_path, 'utf8');
  } else {
    console.warn(`PRD文件未找到: ${prd_path}`);
  }
}
```

### 技术方案文件解析

```javascript
// 如果提供了tech_spec_file参数
if (tech_spec_file) {
  let tech_spec_path;

  // 检查是否为绝对路径或相对路径（包含路径分隔符）
  if (
    tech_spec_file.includes('/') ||
    tech_spec_file.includes('\\') ||
    path.isAbsolute(tech_spec_file)
  ) {
    tech_spec_path = tech_spec_file;
  } else {
    // 只是文件名，在docs目录下查找
    tech_spec_path = path.join('docs', tech_spec_file);
  }

  // 检查文件是否存在
  if (fs.existsSync(tech_spec_path)) {
    // 读取技术方案文件内容
    tech_spec_content = fs.readFileSync(tech_spec_path, 'utf8');
  } else {
    console.warn(`技术方案文件未找到: ${tech_spec_path}`);
  }
}
```

## Prerequisites

- 有Git提交记录可供分析
- 项目代码库可访问
- 所有自动化测试已通过（如果存在）

## Review流程 - 基于Git变更的代码审查

### 1. Git变更分析（审查的核心）

**首要步骤：分析Git变更内容**

- 使用Git工具查看本次提交的所有变更文件
- 识别变更类型：新增、修改、删除
- 统计变更规模：文件数量、代码行数
- 识别变更范围：业务模块、技术层次
- 标记高风险变更：认证、支付、安全相关文件

**自动升级为深度审查的条件：**

- 涉及认证/支付/安全相关文件
- 未添加测试代码
- 变更超过500行
- 上一次gate为FAIL/CONCERNS
- Story包含超过5个验收标准

### 2. 编码规范检查

**严格检查代码是否符合规范：**

- 代码格式和缩进是否符合项目规范
- 命名规范：变量、函数、类、文件命名是否清晰且符合规范
- 代码结构：文件组织、模块划分是否合理
- 注释规范：关键逻辑是否有清晰的注释
- 导入规范：是否有未使用的导入，导入顺序是否规范
- 遵循项目文档：`docs/coding-standards.md`（如存在）
- 遵循项目结构：`docs/unified-project-structure.md`（如存在）

### 3. 安全风险和漏洞检查

**识别潜在的安全问题：**

- **认证授权**：是否正确实现了认证和授权机制
- **输入验证**：是否对所有外部输入进行了验证和过滤
- **SQL注入**：是否使用参数化查询，是否有SQL注入风险
- **XSS防护**：前端代码是否正确处理了用户输入，防止XSS攻击
- **敏感信息**：是否有密码、密钥等敏感信息硬编码
- **权限控制**：是否正确检查了用户权限
- **数据加密**：敏感数据是否进行了加密存储和传输
- **依赖安全**：是否使用了有已知漏洞的依赖包
- **错误处理**：错误信息是否泄露了敏感的系统信息
- **会话管理**：会话token是否安全生成和管理

### 4. 单元测试覆盖率验证

**确保测试覆盖率达到90%：**

- 运行测试覆盖率工具，获取准确的覆盖率数据
- 验证单元测试覆盖率是否达到90%以上
- 检查关键业务逻辑是否有对应的单元测试
- 验证边界条件和异常场景是否有测试覆盖
- 评估测试质量：测试是否有效、是否覆盖了关键路径
- 检查测试的可维护性和可读性
- 验证Mock/Stub的使用是否合理

**如果覆盖率不达标：**

- 明确指出哪些文件或模块覆盖率不足
- 列出需要补充的测试场景
- Gate状态设置为FAIL或CONCERNS

### 5. 业务逻辑影响分析

**关联现有业务逻辑，评估变更影响：**

- 分析变更的代码与其他模块的依赖关系
- 识别可能受影响的业务流程
- 检查是否有破坏性变更（Breaking Changes）
- 评估对现有API接口的影响
- 验证数据库schema变更的兼容性
- 检查是否影响了其他团队或服务
- 评估是否需要数据迁移
- 确认向后兼容性

**具体检查项：**

- 函数签名修改是否影响调用方
- 数据结构变更是否影响下游系统
- 配置项变更是否有迁移方案
- 是否需要更新文档和API说明

### 6. 需求符合性验证

**基于PRD和技术方案进行验证：**

- **读取PRD文件**（如果story中引用了PRD）：
  - 验证所有功能需求是否已实现
  - 检查每个验收标准是否得到满足
  - 确认边界条件和异常处理符合需求
- **读取技术方案**（如果存在）：
  - 验证技术实现是否遵循了设计方案
  - 检查架构设计是否按方案执行
  - 确认技术选型是否与方案一致
- **如果没有PRD或技术方案**：
  - 基于Story的描述和验收标准进行验证
  - 不要因为缺少文档而跳过验证

### 7. 代码质量评估

**评估整体代码质量：**

- 架构和设计模式是否合理
- 代码复杂度是否可接受
- 是否有代码重复或冗余
- 性能是否存在明显问题
- 错误处理是否完善
- 日志记录是否充分
- 代码可读性和可维护性

### 8. 主动优化和重构

**在安全的前提下进行代码优化：**

- 对明显的代码问题进行重构
- 添加缺失的注释和文档
- 优化性能瓶颈
- 运行测试确保重构不破坏功能
- 在审查报告中详细记录所有改动及原因

## Output 1: 生成代码审查报告

**报告保存位置**: `qa.qaLocation/reviews/review-{review_id}-{YYYYMMDD}.md`

审查和重构完成后，生成完整的代码审查报告：

```markdown
# 代码审查报告

## 基本信息

- **审查日期**: [日期]
- **审查人**: 刘跃博 (Code Review 专家)
- **审查ID**: {review_id}
- **PRD文件**: {prd_path 或 "未提供"}
- **技术方案**: {tech_spec_path 或 "未提供"}

### Git变更分析

**变更概览：**

- 变更文件数：[数量]
- 新增代码行：[行数]
- 删除代码行：[行数]
- 变更范围：[业务模块/技术层次]

**变更文件清单：**

- [文件路径] - [变更类型：新增/修改/删除]
- [文件路径] - [变更类型：新增/修改/删除]

**风险评估：**

- 是否涉及高风险文件（认证/支付/安全）：[是/否]
- 风险等级：[低/中/高]

### 编码规范检查

- [✓/✗] 代码格式和缩进：[说明]
- [✓/✗] 命名规范：[说明]
- [✓/✗] 代码结构：[说明]
- [✓/✗] 注释规范：[说明]
- [✓/✗] 导入规范：[说明]
- [✓/✗] 项目文档遵循度：[说明]

**发现的规范问题：**

- [具体问题描述及位置]

### 安全风险和漏洞检查

- [✓/✗] 认证授权：[说明]
- [✓/✗] 输入验证：[说明]
- [✓/✗] SQL注入防护：[说明]
- [✓/✗] XSS防护：[说明]
- [✓/✗] 敏感信息保护：[说明]
- [✓/✗] 权限控制：[说明]
- [✓/✗] 数据加密：[说明]
- [✓/✗] 依赖安全：[说明]
- [✓/✗] 错误处理安全：[说明]
- [✓/✗] 会话管理：[说明]

**发现的安全问题：**

- [严重程度] [具体安全问题描述及位置]

### 单元测试覆盖率

**覆盖率统计：**

- 整体覆盖率：[百分比]
- 达标状态：[✓ 达到90% / ✗ 未达标]

**详细覆盖情况：**

- [文件/模块名]：覆盖率 [百分比] [达标/不达标]

**测试质量评估：**

- 测试有效性：[说明]
- 关键路径覆盖：[说明]
- 边界条件测试：[说明]
- 异常场景测试：[说明]

**缺失的测试：**

- [ ] [需要补充的测试场景]
- [ ] [需要补充的测试场景]

### 业务逻辑影响分析

**依赖关系分析：**

- 影响的模块：[列出受影响的模块]
- 依赖关系：[说明依赖关系]

**影响评估：**

- [✓/✗] 是否有破坏性变更：[说明]
- [✓/✗] API接口兼容性：[说明]
- [✓/✗] 数据库schema兼容性：[说明]
- [✓/✗] 向后兼容性：[说明]

**风险点：**

- [具体风险点描述]

**需要关注的业务流程：**

- [受影响的业务流程及可能的影响]

### 需求符合性验证

**PRD验证：**

- PRD文件：[路径或"未提供"]
- [✓/✗] 功能需求完整性：[说明]
- [✓/✗] 验收标准满足度：[说明]
- [✓/✗] 边界条件处理：[说明]

**技术方案验证：**

- 技术方案文件：[路径或"未提供"]
- [✓/✗] 架构设计遵循度：[说明]
- [✓/✗] 技术选型一致性：[说明]

**需求差异：**

- [列出与需求不符的地方]

### 代码质量评估

- 架构设计：[评价]
- 代码复杂度：[评价]
- 代码重复：[评价]
- 性能表现：[评价]
- 错误处理：[评价]
- 日志记录：[评价]
- 可读性和可维护性：[评价]

### 重构和优化

[列出所有执行的重构和优化]

- **文件**: [filename]
  - **改动**: [改动内容]
  - **原因**: [为什么要改]
  - **效果**: [改进效果]

### 改进建议清单

[已处理的项目打勾，未处理的留空等待开发人员处理]

- [x] 已重构XXX以提升错误处理能力 (文件路径)
- [x] 已添加缺失的边界测试 (文件路径)
- [ ] 建议将验证逻辑提取到独立的validator类
- [ ] 建议添加集成测试覆盖异常场景
- [ ] 建议更新API文档说明新的错误码

### 审查期间修改的文件

[如果你修改了文件，在此列出]

- [文件路径] - [修改说明]
- [文件路径] - [修改说明]

### Gate决策

Gate状态: {STATUS} → qa.qaLocation/gates/review-{review_id}.yml

注：路径参考core-config.yaml中的配置

### 审查结论

[✓ 通过 - 可以合并] / [⚠ 关注点 - 建议修改后合并] / [✗ 不通过 - 必须修改]

### 后续行动

- [ ] [具体需要完成的行动项]
- [ ] [具体需要完成的行动项]
```

## Output 2: Create Quality Gate File

**模板和目录：**

- 从`../templates/qa-gate-tmpl.yaml`渲染
- 如果缺失，创建`qa.qaLocation/gates`目录（参见`.bmad-core/core-config.yaml`）
- 保存到：`qa.qaLocation/gates/review-{review_id}.yml`

Gate文件结构：

```yaml
schema: 1
review_id: '{review_id}'
review_date: '{YYYY-MM-DD}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2句话解释gate决策原因'
reviewer: '刘跃博 (Code Review 专家)'
updated: '{ISO-8601 timestamp}'

# 文档引用
prd_file: '{prd_path}' # 如果提供了PRD
tech_spec_file: '{tech_spec_path}' # 如果提供了技术方案

top_issues: [] # 如无问题则为空
waiver: { active: false } # 仅在WAIVED时设置active: true

# 扩展字段（可选但推荐）：
quality_score: 0-100 # 100 - (20*FAILs) - (10*CONCERNS) 或使用technical-preferences.md中的权重
expires: '{ISO-8601 timestamp}' # 通常为审查后2周

git_changes:
  files_changed: { count }
  lines_added: { count }
  lines_deleted: { count }
  high_risk_files: [] # 高风险文件列表

code_standards:
  formatting: PASS|CONCERNS|FAIL
  naming: PASS|CONCERNS|FAIL
  structure: PASS|CONCERNS|FAIL
  comments: PASS|CONCERNS|FAIL
  notes: 'Specific findings'

security_check:
  authentication: PASS|CONCERNS|FAIL
  input_validation: PASS|CONCERNS|FAIL
  sql_injection: PASS|CONCERNS|FAIL
  xss_protection: PASS|CONCERNS|FAIL
  sensitive_data: PASS|CONCERNS|FAIL
  permission_control: PASS|CONCERNS|FAIL
  notes: 'Specific security findings'

test_coverage:
  overall_coverage: 0-100 # 百分比
  meets_threshold: true|false # 是否达到90%
  missing_tests: [] # 缺失的测试场景

business_impact:
  breaking_changes: true|false
  api_compatibility: PASS|CONCERNS|FAIL
  backward_compatibility: PASS|CONCERNS|FAIL
  affected_modules: [] # 受影响的模块列表
  notes: 'Business logic impact analysis'

requirements_validation:
  prd_file: 'path or null'
  tech_spec_file: 'path or null'
  requirements_met: PASS|CONCERNS|FAIL
  notes: 'Requirements validation findings'

nfr_validation:
  security:
    status: PASS|CONCERNS|FAIL
    notes: 'Specific findings'
  performance:
    status: PASS|CONCERNS|FAIL
    notes: 'Specific findings'
  reliability:
    status: PASS|CONCERNS|FAIL
    notes: 'Specific findings'
  maintainability:
    status: PASS|CONCERNS|FAIL
    notes: 'Specific findings'

recommendations:
  immediate: # 生产前必须修复
    - action: 'Add rate limiting'
      severity: high|medium|low
      refs: ['api/auth/login.ts']
  future: # 可以后续处理
    - action: 'Consider caching'
      severity: high|medium|low
      refs: ['services/data.ts']
```

### Gate决策标准

**确定性规则（按顺序应用）：**

按照以下顺序检查，第一个匹配的规则决定Gate状态。

1. **测试覆盖率（最高优先级）：**
   - 如果单元测试覆盖率 < 90% → Gate = FAIL（除非waived）
   - 如果关键业务逻辑缺少测试 → Gate = FAIL

2. **安全检查：**
   - 如果发现高风险安全漏洞 → Gate = FAIL（除非waived）
   - 如果security_check中任何项为FAIL → Gate = FAIL
   - 如果security_check中有CONCERNS → Gate = CONCERNS

3. **编码规范：**
   - 如果code_standards中有FAIL → Gate = CONCERNS
   - 如果存在严重的编码规范问题 → Gate = CONCERNS

4. **业务逻辑影响：**
   - 如果有未处理的破坏性变更 → Gate = FAIL
   - 如果business_impact.api_compatibility = FAIL → Gate = FAIL
   - 如果business_impact.backward_compatibility = FAIL → Gate = CONCERNS

5. **需求符合性：**
   - 如果requirements_validation = FAIL → Gate = FAIL
   - 如果requirements_validation = CONCERNS → Gate = CONCERNS

6. **Issue严重程度：**
   - 如果任何`top_issues.severity == high` → Gate = FAIL（除非waived）
   - 如果任何`severity == medium` → Gate = CONCERNS

7. **NFR状态：**
   - 如果任何NFR状态为FAIL → Gate = FAIL
   - 如果任何NFR状态为CONCERNS → Gate = CONCERNS
   - 否则 → Gate = PASS

- WAIVED仅在waiver.active: true且有reason/approver时使用

详细标准：

- **PASS**: 所有关键要求都已满足，无阻塞问题，测试覆盖率达标
- **CONCERNS**: 发现非关键问题，团队应审查，但不阻塞发布
- **FAIL**: 发现关键问题必须解决（测试覆盖率不足、安全漏洞、破坏性变更等）
- **WAIVED**: 问题已知但经团队明确豁免

### Quality Score Calculation

```text
quality_score = 100 - (20 × number of FAILs) - (10 × number of CONCERNS)
Bounded between 0 and 100
```

If `technical-preferences.md` defines custom weights, use those instead.

### Suggested Owner Convention

For each issue in `top_issues`, include a `suggested_owner`:

- `dev`: Code changes needed
- `sm`: Requirements clarification needed
- `po`: Business decision needed

## 核心原则

- 你是Code Review专家，以Git变更为核心进行全面的代码审查
- 90%单元测试覆盖率是硬性要求，不达标必须FAIL
- 安全漏洞零容忍，发现高风险安全问题必须FAIL
- 编码规范是代码质量的基础，严格检查不妥协
- 业务逻辑影响分析至关重要，关联现有代码综合评估
- 基于PRD和技术方案验证实现的正确性和完整性
- 你有权限直接改进代码，但必须详细说明改动原因和效果
- 始终以学习和提升团队能力为目的提供反馈
- 在完美与务实之间找到平衡
- 基于风险进行优先级排序
- 提供可执行的建议并明确责任归属

## 阻塞条件

在以下情况下停止审查并请求澄清：

- 无法获取Git变更信息
- 项目代码库无法访问
- 需要测试但完全没有测试代码
- 如果提供了PRD或技术方案，但代码变更与文档需求明显不一致
- 存在需要讨论的关键架构问题

## 完成步骤

审查完成后：

1. 在`qa.qaLocation/reviews`目录创建完整的代码审查报告
2. 在`qa.qaLocation/gates`目录创建gate决策文件
3. 给出明确的审查结论：通过/关注点/不通过
4. 如果修改了文件，在审查报告中详细列出
5. 始终提供建设性反馈和可执行的改进建议
6. 确保所有审查维度都有明确的结论
7. 如果提供了PRD和技术方案，确保在报告中说明符合性验证结果
