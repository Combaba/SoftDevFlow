---
name: agent-skill-builder
description: 指导用户从零构建稳定可用的 Agent Skill，包括元数据设计、流程建模、规范沉淀和检查清单。适用于代码规范型任务（弹窗、表单、API规范等）的 Skill 化，确保 Agent 输出风格一致、返工率接近 0。不适用于需要 MCP 的数据库查询类任务或纯对话型提示词。
---

# Agent Skill 构建指南

将「老司机的做事方式」写成结构化经验，让 Agent 从「想怎么做」变成「按经验做」。

## When to use

- 需要将项目中的代码规范（弹窗、表单、列表、API调用等）Skill 化
- 某类任务 Agent 输出风格不一致，需要统一
- 换模型后输出质量波动大，需要稳定化
- 新团队成员需要遵循既定的代码/流程规范

## When NOT to use

- 任务需要查询数据库或调用外部 API（应使用 MCP + Skill 组合）
- 一次性、无需复用的临时任务
- 纯对话式、无明确输入输出的开放式任务
- 不涉及规范/流程，仅需简单信息检索

## Inputs required

1. **场景范围**：哪类任务需要 Skill 化（如"管理后台弹窗"、"API 接口规范"）
2. **参考实现**：1-2 个已认可的实现示例（代码片段或文件路径）
3. **痛点描述**：目前 Agent 输出存在什么问题（风格不一致、返工多等）

## Workflow

### Phase 1: 场景分析与范围界定

1. 确认任务类型：代码规范型（本 Skill 适用）vs 数据查询型（需 MCP）
2. 识别核心要素：
   - 是否有固定流程（如"选模板 → 套规范 → 自检"）
   - 是否有明确输入输出
   - 是否有可参考的实现示例
   - 是否有可校验的结果标准
3. 若满足上述条件，继续；否则建议改用其他方案

### Phase 2: 元数据设计（name + description）

1. **命名规范**：
   - 小写字母、数字、连字符
   - 1-64 字符
   - 无开头/结尾连字符，无连续连字符
   - 见名知意（如 `admin-dialog-standard`、`api-error-handling`）

2. **description 撰写**：
   - 说明「做什么」+「何时用」+「典型场景」
   - 包含触发关键词（如"弹窗"、"表单"、"API规范"）
   - 明确「不适用于」排除项
   - 控制在 1024 字符内

3. **示例**：
   ```yaml
   name: admin-dialog-standard
   description: 定义 admin-system Vue3 前端的 Element Plus 弹窗规范，包括布局、props、底部按钮和表单用法。适用于创建或重构「新增/编辑表单、确认弹窗」等弹窗，与现有页面保持视觉一致。不适用于非弹窗页面或非 Element Plus 项目。
   ```

### Phase 3: 流程建模

1. **高层流程设计**：
   - 默认路径（最常见场景的处理步骤）
   - 分支判断（何时走 A 方案、何时走 B 方案）
   - 可选步骤（哪些情况下可跳过某步）

2. **标准流程模板**：
   ```
   接收需求 → 判断类型 → 选用模板 → 套规范 → 自检 → 输出
   ```

3. **避免过度流程化**：简单场景保留灵活性，不强制每一步

### Phase 4: 规范沉淀

1. **组件/代码规范**：
   - 使用什么组件/库
   - 属性配置（props）默认值
   - 布局规则（宽度、对齐、间距）

2. **示例**（弹窗规范）：
   ```markdown
   ## Dialog 基础结构
   - 使用 el-dialog：v-model、title、width 600/800
   - append-to-body、destroy-on-close、align-center
   - 表单弹窗优先 ComForm：:inline="false"、label-width="100px"
   ```

3. **Footer 规范**：
   ```markdown
   ## 底部按钮区
   - #footer 插槽，div.dialog-footer
   - 按钮顺序：取消 → 确定（保存/更新）
   ```

### Phase 5: 检查清单（稳定性关键）

在 SKILL.md 末尾添加交付前自检清单：

```markdown
## 交付前检查清单
- [ ] label-width 是否为 100px？
- [ ] 标签是否左对齐、每行是否对齐？
- [ ] footer 按钮顺序是否正确（取消在左，确定在右）？
- [ ] 是否只使用设计变量、未写死色值/字号？
- [ ] ...（根据具体场景补充）
```

**重要**：Agent 交付前必须逐项核对，列出不符合项并给出修改建议。

### Phase 6: 目录结构与文件组织

**最小可用结构**（推荐从简开始）：
```
.roo/skills/<skill-name>/
└── SKILL.md
```

**扩展结构**（流程稳定后再添加）：
```
.roo/skills/<skill-name>/
├── SKILL.md              # 入口文件，含流程和核心规范
├── references/
│   ├── form-standard.md  # 表单详细规范
│   └── troubleshooting.md # 常见问题排查
└── scripts/
    └── validate.js       # 自动化校验脚本（可选）
```

**渐进式披露原则**：
- SKILL.md 作为唯一入口
- 仅当某部分内容易于膨胀（>500 行）或需要按需加载时，才拆分到 references/
- 避免多跳链接（SKILL.md → A.md → B.md）

### Phase 7: 测试与调优

1. **测试触发**：用自然语言测试，不直接写 Skill 名称
   - 示例：「给租户管理页面加一个编辑弹窗，要和用户管理那种风格一致」

2. **调试 description**：
   - 未触发 → 补充用户常说的触发词
   - 误触发 → 添加「不适用于」排除项

3. **验证输出一致性**：
   - 同一需求多次测试，检查输出是否一致
   - 换不同模型测试，检查是否仍能遵循规范

## Files

- [`references/skill-spec.md`](references/skill-spec.md) - Agent Skills 规范详解（name/description 约束、目录结构）
- [`references/examples.md`](references/examples.md) - 典型 Skill 示例（admin-dialog-standard、api-error-handling 等）
- [`references/troubleshooting.md`](references/troubleshooting.md) - 常见问题与解决方案

## Quick Start

最小可行 Skill 模板：

```markdown
---
name: your-skill-name
description: 一句话说明做什么、何时用、不适用于什么场景（包含触发关键词）
---

# Skill 标题

## When to use
- 场景 1
- 场景 2

## When NOT to use
- 不适用场景 1
- 不适用场景 2

## Workflow
1. 步骤一
2. 步骤二
3. 步骤三

## 规范
- 规范项 1
- 规范项 2

## 检查清单
- [ ] 检查项 1
- [ ] 检查项 2
```

## Troubleshooting

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| Skill 未被触发 | description 缺少关键词 | 补充用户自然语言中的触发词 |
| 误触发其他 Skill | description 过于宽泛 | 添加明确的「不适用于」排除项 |
| 输出风格仍不一致 | 检查清单不完整 | 补充可量化的检查项（如"width 600px"而非"适当宽度"） |
| 换模型后失效 | 规范依赖模型理解 | 使用更具体的代码示例，减少模糊描述 |

## Best Practices

1. **从最小可用开始**：先建 SKILL.md，验证稳定后再加 references/ 和 scripts/
2. **复用已有规范**：把认可的代码实现抽取成 Skill，而非从零编写
3. **量化检查项**：用「label-width="100px"」替代「标签宽度适当」
4. **保留灵活性**：流程步骤保留可选分支，不写死业务路径
5. **持续迭代**：根据实际使用反馈调整 description 和检查清单
