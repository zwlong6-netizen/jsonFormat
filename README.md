# JSON 格式化工具

一个简单、快速、无状态的在线 JSON 格式化工具。

## 功能特性

- ✅ JSON 语法验证
- ✅ 格式化 JSON (2 空格缩进)
- ✅ 清晰的错误提示
- ✅ 复制结果到剪贴板
- ✅ 文件上传支持
- ✅ 拖拽文件支持
- ✅ 键盘快捷键 (Ctrl+Enter / Cmd+Enter)
- ✅ 响应式设计，支持移动设备
- ✅ 无需后端，纯前端实现

## 使用方式

### 方式 1: 直接打开 HTML 文件

```bash
# 直接在浏览器中打开
open src/index.html
```

### 方式 2: 本地服务器

```bash
# 使用 Python
python3 -m http.server 8000

# 使用 Node.js http-server
npx http-server src -p 8000

# 使用 VS Code Live Server 扩展
# 右键点击 index.html -> Open with Live Server
```

然后在浏览器中访问 `http://localhost:8000`

### 方式 3: 部署到静态托管

- **GitHub Pages**: 推送到仓库，启用 GitHub Pages
- **Netlify**: 拖拽 `src` 文件夹到 Netlify
- **Vercel**: 导入仓库，自动部署

## 使用说明

1. 在输入框中输入或粘贴 JSON
2. 点击"格式化"按钮（或按 Ctrl+Enter）
3. 查看格式化结果或错误提示
4. 可选择复制结果或清空内容

## 示例

### 输入

```json
{"name":"John","age":30,"city":"New York"}
```

### 输出

```json
{
  "name": "John",
  "age": 30,
  "city": "New York"
}
```

## 项目结构

```
jsonFormat/
├── src/
│   └── index.html          # 主应用文件
├── tests/
│   ├── examples/
│   │   ├── valid/          # 有效 JSON 测试用例
│   │   └── invalid/        # 无效 JSON 测试用例
│   └── manual-test.md      # 手动测试文档
├── specs/                  # 功能规范文档
└── README.md
```

## 技术栈

- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **JSON 处理**: 浏览器原生 JSON API
- **样式**: 纯 CSS
- **部署**: 静态文件托管

## 浏览器兼容性

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ 所有现代浏览器

## 文件大小限制

- 最大输入大小: 10MB
- 超过限制将显示错误提示

## 开发

本项目遵循规范驱动开发流程。详细的功能规范、实施计划、数据模型等文档位于 `specs/` 目录。

### 快速开始开发

1. 编辑 `src/index.html`
2. 在浏览器中打开文件进行测试
3. 使用 `tests/examples/` 中的测试用例进行验证

### 运行测试

```bash
# 手动测试
open src/index.html
```

参考 `tests/manual-test.md` 中的测试用例。

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！