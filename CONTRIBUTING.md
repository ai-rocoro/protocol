# 贡献指南

感谢您对 LLM Share Protocol 的关注！本文档将指导您如何为项目做出贡献。

---

## 目录

- [行为准则](#行为准则)
- [如何贡献](#如何贡献)
- [开发流程](#开发流程)
- [提交规范](#提交规范)
- [代码审查流程](#代码审查流程)
- [文档贡献](#文档贡献)

---

## 行为准则

本项目采用贡献者公约作为行为准则。参与本项目即表示您同意遵守其条款。请阅读 [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) 了解详情。

---

## 如何贡献

### 报告 Bug

如果您发现了 Bug，请通过 [GitHub Issues](../../issues) 提交报告。提交前请：

1. 搜索现有 Issues，确认该 Bug 尚未被报告
2. 使用 Bug 报告模板填写详细信息
3. 包含复现步骤、预期行为和实际行为

### 提出新功能

1. 通过 Issues 讨论您的想法
2. 获得维护者认可后再开始开发
3. 使用功能请求模板提交

### 改进文档

文档改进是最简单也最有价值的贡献方式：

- 修复拼写错误
- 改进表述清晰度
- 补充缺失的文档
- 添加更多示例

---

## 开发流程

### 1. Fork 并克隆仓库

```bash
git clone https://github.com/YOUR_USERNAME/llm-share-protocol.git
cd llm-share-protocol
```

### 2. 创建分支

```bash
git checkout -b feature/your-feature-name
# 或
git checkout -b fix/your-bug-fix
```

### 3. 进行修改

- 遵循现有的代码风格
- 添加必要的测试
- 更新相关文档

### 4. 提交更改

```bash
git add .
git commit -m "feat: add new feature"
```

### 5. 推送并创建 PR

```bash
git push origin feature/your-feature-name
```

然后在 GitHub 上创建 Pull Request。

---

## 提交规范

我们使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

### 提交消息格式

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Type 类型

| 类型 | 描述 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响功能） |
| `refactor` | 代码重构 |
| `test` | 添加或修改测试 |
| `chore` | 构建过程或辅助工具的变动 |

### 示例

```
feat(api): add streaming support for chat completions

- Add SSE endpoint for /v1/chat/completions
- Update API documentation
- Add streaming examples

Closes #123
```

---

## 代码审查流程

1. **自动化检查**: CI 会自动运行测试和代码检查
2. **代码审查**: 至少需要一位维护者的审核
3. **讨论**: 在 PR 中讨论必要的修改
4. **合并**: 审核通过后由维护者合并

### 审查标准

- 代码质量和可读性
- 测试覆盖率
- 文档完整性
- 与现有代码的一致性

---

## 文档贡献

### 文档结构

```
docs/
├── architecture/     # 架构文档
│   ├── overview.md
│   ├── components.md
│   └── data-flow.md
├── faq.md           # 常见问题
├── glossary.md      # 术语表
└── roadmap.md       # 路线图
```

### 文档规范

- 使用 Markdown 格式
- 保持简洁清晰
- 包含代码示例
- 添加必要的图表

---

## 联系方式

如有疑问，可以通过以下方式联系：

- **GitHub Issues**: 通过 GitHub Issues 进行讨论和反馈
- **GitHub**: [github.com/token-is-token](https://github.com/token-is-token)

---

再次感谢您的贡献！ 🎉
