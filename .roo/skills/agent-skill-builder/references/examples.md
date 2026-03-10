# Skill 示例参考

本文档提供典型 Skill 的完整示例，供构建时参考。

## 目录

1. [admin-dialog-standard（弹窗规范）](#admin-dialog-standard)
2. [api-error-handling（API 错误处理）](#api-error-handling)
3. [form-validation（表单验证）](#form-validation)

---

## admin-dialog-standard

**场景**：统一管理后台弹窗的样式与交互

### SKILL.md

```markdown
---
name: admin-dialog-standard
description: 定义 admin-system Vue3 前端的 Element Plus 弹窗规范，包括布局、props、底部按钮和表单用法。适用于创建或重构「新增/编辑表单、确认弹窗、详情编辑」等弹窗，与现有页面（如 user.vue）保持视觉与交互一致。不适用于非弹窗页面或非 Element Plus 项目。
---

# 管理后台弹窗规范

## When to use

- 新增/编辑表单弹窗
- 确认操作弹窗
- 详情展示弹窗
- 重构现有弹窗以统一风格

## When NOT to use

- 非弹窗页面（如独立表单页）
- 非 Element Plus 项目
- 完全自定义 UI 的特殊弹窗

## Workflow

1. **判断弹窗类型**
   - 表单类（字段 < 10）→ 使用 ComForm
   - 大文本/JSON 编辑 → 使用 descriptions + textarea
   - 纯展示 → 使用 el-descriptions

2. **套用基础结构**
   - 使用 el-dialog 组件
   - 配置标准 props

3. **配置内容区**
   - 表单类：ComForm + 标准字段布局
   - 文本类：descriptions 展示 + textarea 编辑

4. **配置 Footer**
   - 标准按钮顺序和样式

5. **自检**
   - 按检查清单逐项核对

## Dialog 基础结构规范

### 标准 Props

```vue
<el-dialog
  v-model="visible"
  :title="dialogTitle"
  width="600px"
  :append-to-body="true"
  :destroy-on-close="true"
  align-center
  center
>
```

### 宽度规范

| 场景 | 宽度 |
|------|------|
| 简单表单（< 5 字段） | 500px |
| 标准表单（5-10 字段） | 600px |
| 复杂表单（> 10 字段） | 800px |
| 大文本/JSON 编辑 | 800px |

## 表单布局规范

### 使用 ComForm

```vue
<ComForm
  :inline="false"
  label-width="100px"
  :model="formData"
>
  <el-form-item label="用户名" prop="username">
    <el-input v-model="formData.username" />
  </el-form-item>
</ComForm>
```

### 字段布局规则

- 标签左对齐
- 每行一个字段（默认）
- 关联字段可同行（如姓/名）
- 必填项标记红色星号

## Footer 规范

### 标准结构

```vue
<template #footer>
  <div class="dialog-footer">
    <el-button @click="handleCancel">取消</el-button>
    <el-button type="primary" @click="handleSave">保存</el-button>
  </div>
</template>
```

### 按钮顺序

1. 取消（左侧，default 样式）
2. 确定/保存（右侧，primary 样式）

## 大文本/JSON 编辑规范

### 结构

```vue
<el-descriptions :column="2" border>
  <el-descriptions-item label="ID">{{ detail.id }}</el-descriptions-item>
  <el-descriptions-item label="名称">{{ detail.name }}</el-descriptions-item>
</el-descriptions>

<el-input
  v-model="jsonContent"
  type="textarea"
  :rows="10"
/>
```

## 检查清单

- [ ] width 是否为 600px/800px（非 500/700 等自定义值）？
- [ ] 是否包含 destroy-on-close="true"？
- [ ] ComForm 的 label-width 是否为 100px？
- [ ] 标签是否左对齐、每行是否对齐？
- [ ] footer 按钮顺序是否为「取消 → 确定」？
- [ ] 是否只使用 Element Plus 设计变量？
- [ ] 详情展示是否无深色表格线、是否有浅色行间线？
```

---

## api-error-handling

**场景**：统一 API 错误处理和用户提示

### SKILL.md

```markdown
---
name: api-error-handling
description: 定义项目 API 错误处理规范，包括 HTTP 状态码处理、错误消息展示、重试逻辑和日志记录。适用于所有前端 API 调用场景，确保错误处理风格一致。不适用于 WebSocket 或 SSE 场景。
---

# API 错误处理规范

## When to use

- 封装 HTTP 请求库
- 添加 API 调用错误处理
- 统一错误提示风格
- 实现请求重试逻辑

## When NOT to use

- WebSocket 连接处理
- Server-Sent Events
- 纯前端逻辑错误（如表单验证）

## Workflow

1. 识别错误类型（网络/业务/服务器）
2. 选择处理方式（提示/重试/跳转）
3. 记录错误日志
4. 执行用户反馈

## 错误分类

| 类型 | HTTP 状态码 | 处理方式 |
|------|-------------|----------|
| 网络错误 | 无响应 | 自动重试 3 次，后提示网络异常 |
| 业务错误 | 400 | 显示服务端返回的错误消息 |
| 认证错误 | 401 | 跳转登录页 |
| 权限错误 | 403 | 提示权限不足 |
| 服务器错误 | 500+ | 提示系统繁忙，记录日志 |

## 检查清单

- [ ] 是否实现了自动重试机制？
- [ ] 错误提示是否用户友好（非技术性描述）？
- [ ] 401 是否自动跳转登录？
- [ ] 是否记录了错误日志（含请求 ID）？
```

---

## form-validation

**场景**：统一表单验证规则和提示风格

### SKILL.md

```markdown
---
name: form-validation
description: 定义表单验证规范，包括必填项、格式验证、自定义规则和错误提示。适用于所有 Element Plus 表单场景，确保验证逻辑和提示风格一致。
---

# 表单验证规范

## 常用验证规则

| 字段类型 | 规则 | 错误提示 |
|----------|------|----------|
| 必填 | required: true | 请输入{字段名} |
| 邮箱 | type: 'email' | 请输入正确的邮箱地址 |
| 手机号 | pattern: /^1[3-9]\d{9}$/ | 请输入正确的手机号 |
| 长度 | min/max | {字段名}长度为{min}-{max}个字符 |

## 错误提示规范

- 统一使用「请...」句式
- 字段名与 label 一致
- 避免技术性描述（如「不符合正则」）

## 检查清单

- [ ] 必填项是否有红色星号？
- [ ] 错误提示是否使用中文「请...」句式？
- [ ] 验证规则是否与后端一致？
```

---

## 设计要点总结

| 要素 | 设计建议 |
|------|----------|
| name | 见名知意，小写连字符 |
| description | 功能 + 场景 + 触发词 + 排除项 |
| Workflow | 3-7 个步骤，有分支判断 |
| 规范 | 表格化呈现，量化标准 |
| 检查清单 | 可勾选，可验证 |

---

## 从代码抽取 Skill 的方法

1. 收集 2-3 个认可的代码实现
2. 提取共同模式（组件、props、顺序）
3. 识别变量部分（业务字段、标题）
4. 按「流程 + 规范 + 检查清单」组织
5. 补全 name/description
6. 测试触发和输出一致性
