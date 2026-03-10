# Agent Skills 规范详解

本文档详细说明 Agent Skills 的技术规范，包括命名约束、目录结构和文件组织。

## 目录

1. [Name 约束](#name-约束)
2. [Description 约束](#description-约束)
3. [目录结构](#目录结构)
4. [文件组织策略](#文件组织策略)

---

## Name 约束

Skill 的名称是全局唯一标识符，必须遵循以下规则：

### 格式要求

| 规则 | 说明 | 示例 |
|------|------|------|
| 字符集 | 小写字母、数字、连字符 | `admin-dialog-standard` ✓ |
| 长度 | 1-64 字符 | 过长名称需缩写 |
| 开头 | 不能是连字符 | `-admin-dialog` ✗ |
| 结尾 | 不能是连字符 | `admin-dialog-` ✗ |
| 连续 | 不能有两个连续连字符 | `admin--dialog` ✗ |

### 命名建议

- **见名知意**：名称应反映 Skill 的核心功能
- **使用连字符**：`admin-dialog-standard` 优于 `adminDialogStandard`
- **避免过于宽泛**：`coding-standard` 过于宽泛，`vue-admin-dialog` 更具体

### 有效名称示例

```
✓ admin-dialog-standard
✓ api-error-handling
✓ react-component-test
✓ java-spring-dto
✓ git-commit-message
```

### 无效名称示例

```
✗ AdminDialogStandard    (含大写字母)
✗ admin_dialog_standard  (含下划线)
✗ -admin-dialog          (开头连字符)
✗ admin-dialog-          (结尾连字符)
✗ admin--dialog          (连续连字符)
✗ admin.dialog           (含点号)
```

---

## Description 约束

Description 是 Skill 的检索关键，决定 Agent 何时激活该 Skill。

### 格式要求

| 规则 | 说明 |
|------|------|
| 非空 | 必须包含有效内容 |
| 长度 | 最大 1024 字符（建议 200-400 字符） |
| 语义 | 必须包含「做什么」+「何时用」+「触发词」 |

### 内容结构

一个高质量的 description 应包含：

1. **功能描述**：这个 Skill 做什么
2. **适用场景**：何时应该使用（含具体关键词）
3. **典型参考**：可提及示例文件或页面
4. **排除项**：明确不适用的情况

### 示例对比

**❌ 过窄**（难以匹配）：
```yaml
description: 处理 user.vue 文件中的编辑用户弹窗
```
问题：只提到特定文件，无法匹配「给租户管理加弹窗」这类需求。

**❌ 过宽**（容易误触发）：
```yaml
description: 处理项目中的文档与表单
```
问题：过于宽泛，可能错误匹配非弹窗类表单需求。

**✅ 合适**：
```yaml
description: 定义 admin-system-base Vue3 前端的 Element Plus 弹窗规范，包括布局、props、底部按钮和表单用法。适用于创建或重构「新增/编辑表单、确认弹窗、详情编辑」等弹窗，与现有页面（如 user.vue）保持视觉与交互一致。不适用于非弹窗页面或非 Element Plus 项目。
```

### 触发词设计

在 description 中自然融入用户可能使用的词汇：

| 场景 | 触发词示例 |
|------|-----------|
| 弹窗规范 | 弹窗、dialog、modal、新增/编辑表单、确认框 |
| API规范 | API、接口、请求、响应、error handling、status code |
| 表单规范 | 表单、form、输入验证、字段布局 |
| 测试规范 | 测试、test、jest、单元测试、mock |

---

## 目录结构

### 项目级 Skill（推荐）

适用于特定项目的规范，随代码仓库管理：

```
<workspace>/
└── .roo/
    ├── skills/                    # 通用 Skills（所有模式可用）
    │   └── <skill-name>/
    │       ├── SKILL.md
    │       ├── references/
    │       └── scripts/
    │
    └── skills-<mode>/             # 模式特定 Skills
        └── <skill-name>/
            └── SKILL.md
```

### 全局 Skill

适用于跨项目的通用规范：

```
<home>/
└── .roo/
    ├── skills/                    # 全局通用 Skills
    │   └── <skill-name>/
    │       └── SKILL.md
    │
    └── skills-<mode>/             # 全局模式特定 Skills
        └── <skill-name>/
            └── SKILL.md
```

### 覆盖优先级

当同名 Skill 存在于多个位置时，优先级从高到低：

1. 项目模式特定：`./.roo/skills-<mode>/<skill-name>/`
2. 项目通用：`./.roo/skills/<skill-name>/`
3. 全局模式特定：`~/.roo/skills-<mode>/<skill-name>/`
4. 全局通用：`~/.roo/skills/<skill-name>/`

---

## 文件组织策略

### 渐进式披露原则

SKILL.md 是唯一的入口点，其他文件按需加载。

#### 单文件策略（默认）

当 Skill 逻辑简单、内容可控时（< 500 行）：

```
skill-name/
└── SKILL.md          # 包含所有内容
```

#### 多文件策略（扩展）

当内容过多或需要按需加载时：

```
skill-name/
├── SKILL.md          # 入口：流程概述 + 导航
├── references/
│   ├── api-details.md    # API 详细规范
│   ├── examples.md       # 代码示例
│   └── troubleshooting.md # 问题排查
└── scripts/
    └── validate.js       # 自动校验脚本
```

### 何时拆分文件

| 情况 | 建议 |
|------|------|
| SKILL.md > 500 行 | 拆分详细规范到 references/ |
| 有多个独立子主题 | 每个子主题一个 reference 文件 |
| 需要自动化校验 | 添加 scripts/ 目录 |
| 有模板/示例文件 | 添加 assets/ 目录 |

### 链接规范

1. **相对路径**：使用相对于 SKILL.md 的路径
2. **正斜杠**：统一使用 `/`，即使 Windows 也如此
3. **一级深度**：避免 `../../` 等多级跳转

示例：
```markdown
- [API 详细规范](references/api-details.md)
- [校验脚本](scripts/validate.js) - 执行以验证输出
```

### 各目录用途

| 目录 | 用途 | 示例 |
|------|------|------|
| `references/` | 详细规范、API 文档、检查清单 | `form-layout.md`, `color-palette.md` |
| `scripts/` | 自动化脚本（校验、生成等） | `validate.js`, `generate-template.sh` |
| `assets/` | 模板文件、示例代码、图片 | `dialog-template.vue`, `example.png` |

---

## SKILL.md 最小模板

```markdown
---
name: skill-name
description: 做什么、何时用、触发词、不适用场景
---

# 标题

## When to use
- 场景 1
- 场景 2

## When NOT to use
- 不适用场景 1
- 不适用场景 2

## Inputs required
1. 输入项 1
2. 输入项 2

## Workflow
1. 步骤一
2. 步骤二
3. 步骤三

## 规范/标准
- 规范项 1
- 规范项 2

## 检查清单
- [ ] 检查项 1
- [ ] 检查项 2
```

---

## 参考

- [Agent Skills 官方文档](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
