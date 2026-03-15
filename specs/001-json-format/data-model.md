# 数据模型: JSON 格式化 Web 工具

## 实体定义

### UserInput
- **描述**: 用户在网页中输入的原始文本内容
- **属性**:
  - content: string (用户在文本区域输入的内容)
  - timestamp: Date (输入时间)
- **验证规则**:
  - 可以是任意字符串(包括空字符串)
  - 前端限制大小 < 10MB
- **状态**: 待验证

### JSONInput
- **描述**: 经过初步验证的有效 JSON 输入
- **属性**:
  - rawContent: string (原始 JSON 字符串)
  - parsedData: object (通过 JSON.parse() 解析后的对象)
  - size: number (输入大小,字节)
- **验证规则**:
  - 必须通过 JSON.parse() 验证
  - 大小小于 10MB
- **状态**: 已验证 -> 待格式化

### JSONOutput
- **描述**: 经过格式化的 JSON 显示结果
- **属性**:
  - formattedContent: string (格式化后的 JSON 字符串,2 空格缩进)
  - isPretty: boolean (是否格式化,固定为 true)
  - keyOrderPreserved: boolean (保持原有键顺序)
- **验证规则**:
  - 必须是有效的 JSON 格式
  - 格式化后保持数据完整性(与原始数据等价)
- **状态**: 已格式化 -> 已显示

### ValidationError
- **描述**: 输入验证失败时的错误信息
- **属性**:
  - message: string (错误消息文本)
  - position: object { line: number, column: number } (错误位置,如果可用)
  - reason: string (错误原因描述)
  - inputSnippet: string (错误位置附近的输入片段)
  - severity: string ('error') (严重程度,固定为 error)
- **验证规则**:
  - message 不能为空
  - reason 必须明确描述问题
- **状态**: 已检测 -> 已显示

### AppState
- **描述**: 应用的全局状态
- **属性**:
  - input: string (当前输入内容)
  - output: string | null (格式化结果或 null)
  - error: ValidationError | null (当前错误或 null)
  - isLoading: boolean (是否正在处理)
- **验证规则**: 无
- **状态**: 动态变化

## 状态流转

```
用户输入 (UserInput)
    ↓
[JSON.parse() 验证]
    ↓
┌─────────────────┐
│ 验证成功        │    验证失败
│ (JSONInput)     │ ────→ (ValidationError)
└─────────────────┘          ↓
    ↓                    显示错误
[JSON.stringify() 格式化]     ↓
    ↓                    更新 UI
┌─────────────────┐
│ 格式化成功      │
│ (JSONOutput)    │
└─────────────────┘
    ↓
显示结果
    ↓
更新 UI
```

## 关系

- UserInput 通过 JSON.parse() 验证后生成 JSONInput 或 ValidationError
- JSONInput 通过 JSON.stringify() 生成 JSONOutput
- JSONOutput 与原始 UserInput 在数据上保持等价性(仅格式不同)
- ValidationError 提供有关用户输入为何无效的详细信息
- AppState 管理整个应用的状态流

## 前端数据流

1. **输入阶段**: 用户在 `<textarea>` 中输入文本 → 更新 AppState.input
2. **验证阶段**: 点击"格式化"按钮 → 执行 JSON.parse() → 成功生成 JSONInput / 失败生成 ValidationError
3. **格式化阶段**: 对 JSONInput 执行 JSON.stringify(null, 2) → 生成 JSONOutput
4. **显示阶段**: 更新 AppState → 更新 UI 显示结果或错误

## 边界情况处理

- **空输入**: 被接受,验证失败,显示错误提示
- **仅空白字符**: 被接受,验证失败,显示错误提示
- **超大输入** (>10MB): 前端拦截,显示大小限制错误
- **特殊字符**: 浏览器 JSON API 自动处理
- **键顺序**: 浏览器原生实现保持原有顺序
