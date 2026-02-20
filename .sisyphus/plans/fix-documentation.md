# LLM Share Protocol - 文档修复计划

## TL;DR

> **Quick Summary**: 修复协议文档中的不存在网址、错误的 GitHub 组织地址，并降低对 0G Chain 的依赖权重。
> 
> **Deliverables**: 修复 15+ 个文件
> - 移除所有 `llm-share.network` 相关域名
> - 将 GitHub 组织从 `llm-share` 改为 `token-is-token`
> - 将 0G Chain 改为可选区块链选项
> 
> **Estimated Effort**: Medium
> **Parallel Execution**: YES - 4 waves
> **Critical Path**: Wave 1 → Wave 2 → Wave 3 → Wave 4

---

## Context

### 问题清单

用户发现以下问题需要修复：

1. **不存在的网址**（必须移除）:
   - `llm-share.network` - 所有子域名
   - `discord.gg/llm-share` - Discord 链接
   - `get.llm-share.network` - 安装脚本
   - `blog.llm-share.network` - 博客链接

2. **错误的 GitHub 组织地址**:
   - 错误: `github.com/llm-share/llm-share-protocol`
   - 正确: `github.com/token-is-token/protocol`

3. **降低 0G Chain 依赖权重**:
   - 将 0G Chain 从"必需"改为"可选"
   - 在技术栈中将其列为可选项之一
   - 强调协议核心功能不依赖特定区块链

---

## Work Objectives

### Core Objective
清理文档中的错误引用，使文档准确反映项目当前状态。

### Concrete Deliverables
- 修复后的 README.md
- 修复后的规范文档 (specs/v1.0/)
- 修复后的文档 (docs/)
- 修复后的 JSON Schema $id
- 修复后的 GitHub 配置

### Must Have
- 移除所有不存在的网址
- 修正所有 GitHub 组织地址
- 将 0G Chain 改为可选

### Must NOT Have
- 添加任何新的不存在链接
- 引入新的外部依赖

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (项目根文件 - 高优先级):
├── Task 1: README.md [quick]
├── Task 2: CONTRIBUTING.md [quick]
├── Task 3: SECURITY.md [quick]
├── Task 4: CODE_OF_CONDUCT.md [quick]
└── Task 5: CHANGELOG.md [quick]

Wave 2 (规范文件 - specs/v1.0/):
├── Task 6: specs/v1.0/README.md [quick]
├── Task 7: specs/v1.0/protocol-spec.md [quick]
├── Task 8: specs/v1.0/api-spec.md [quick]
├── Task 9: specs/v1.0/p2p-spec.md [quick]
├── Task 10: specs/v1.0/tokenomics-spec.md [quick]
└── Task 11: specs/v1.0/data-formats.md [quick]

Wave 3 (文档文件 - docs/):
├── Task 12: docs/architecture/overview.md [quick]
├── Task 13: docs/architecture/components.md [quick]
├── Task 14: docs/architecture/data-flow.md [quick]
├── Task 15: docs/faq.md [quick]
├── Task 16: docs/glossary.md [quick]
└── Task 17: docs/roadmap.md [quick]

Wave 4 (Schema 和其他):
├── Task 18: schemas/request.schema.json [quick]
├── Task 19: schemas/response.schema.json [quick]
├── Task 20: schemas/usage.schema.json [quick]
├── Task 21: schemas/provider.schema.json [quick]
└── Task 22: REVIEW_REPORT.md [quick]
```

---

## TODOs

### Wave 1: 项目根文件

- [x] 1. **README.md**

  **What to do**:
  - 移除 `0G Chain` 徽章
  - 修改项目简介，删除"基于 0G Chain"的表述
  - 修改技术栈表格，将区块链改为可选
  - 删除 `curl -fsSL https://get.llm-share.network | sh` 安装脚本
  - 删除社区部分的不存在链接（Discord, Twitter, Blog）
  - 添加正确的 GitHub 组织链接

  **修改内容**:
  ```
  移除: [![0G Chain](https://img.shields.io/badge/0G-Chain-green.svg)](https://0g.ai/)
  改为: 删除此行
  
  移除: 基于区块链 | 0G Chain (EVM 兼容)
  改为: 区块链（可选） | EVM 兼容链（如 0G Chain、Ethereum L2 等）
  
  移除: curl -fsSL https://get.llm-share.network | sh
  改为: # Provider Node 软件即将发布
  
  移除: Discord, Twitter, Blog 链接
  改为: GitHub 组织链接
  ```

- [x] 2. **CONTRIBUTING.md**

  **What to do**:
  - 移除 `discord.gg/llm-share` 链接
  - 移除 `contributors@llm-share.network` 邮箱
  - 改为使用 GitHub Issues 作为主要联系方式

- [x] 3. **SECURITY.md**

  **What to do**:
  - 移除 `security@llm-share.network` 邮箱
  - 移除 `llm-share.network/security.pub` PGP 密钥链接
  - 改为使用 GitHub Security Advisories

- [x] 4. **CODE_OF_CONDUCT.md**

  **What to do**:
  - 移除 `conduct@llm-share.network` 邮箱
  - 改为使用 GitHub Issues

- [x] 5. **CHANGELOG.md**

  **What to do**:
  - 修改 GitHub 链接从 `llm-share/llm-share-protocol` 到 `token-is-token/protocol`

---

### Wave 2: 规范文件

- [x] 6. **specs/v1.0/README.md**

  **What to do**:
  - 修改项目描述，删除"基于 0G Chain"
  - 修改 GitHub 链接

- [x] 7. **specs/v1.0/protocol-spec.md**

  **What to do**:
  - 修改架构图中的 0G Chain 为可选
  - 修改组件说明，将区块链改为可选组件
  - 移除 `docs.llm-share.network/errors/1001` 链接

- [x] 8. **specs/v1.0/api-spec.md**

  **What to do**:
  - 将 `api.llm-share.network` 改为示例占位符 `api.example.com`
  - 将 `api-test.llm-share.network` 改为示例占位符
  - 修改 SDK 示例中的包名和 URL
  - 修改 Go SDK 的 GitHub 路径

- [x] 9. **specs/v1.0/p2p-spec.md**

  **What to do**:
  - 将 `bootstrap*.llm-share.network` 改为示例占位符
  - 修改所有相关的 DNS 地址

- [x] 10. **specs/v1.0/tokenomics-spec.md**

  **What to do**:
  - 将区块链从必需改为可选
  - 修改"0G Chain (EVM 兼容)"为"EVM 兼容链（如 0G Chain）"
  - 移除 `0g.ai/docs` 外部链接

- [x] 11. **specs/v1.0/data-formats.md**

  **What to do**:
  - 将 `llm-share.network/schemas/` 改为相对路径
  - 修改示例中的域名

---

### Wave 3: 文档文件

- [x] 12. **docs/architecture/overview.md**

  **What to do**:
  - 将 0G Chain 从核心组件改为可选组件
  - 修改"为什么选择 0G Chain"部分为可选说明
  - 重新组织架构层次

- [x] 13. **docs/architecture/components.md**

  **What to do**:
  - 修改组件图中的 0G Chain 位置
  - 将 bootstrap 节点地址改为示例
  - 修改区块链组件说明

- [x] 14. **docs/architecture/data-flow.md**

  **What to do**:
  - 将流程图中的 0G Chain 标注为可选
  - 修改结算流程说明

- [x] 15. **docs/faq.md**

  **What to do**:
  - 移除 Discord 链接
  - 修改 API 端点示例
  - 移除不存在的邮箱地址

- [x] 16. **docs/glossary.md**

  **What to do**:
  - 修改 0G Chain 条目，添加"可选"说明
  - 添加"可选区块链"术语

- [x] 17. **docs/roadmap.md**

  **What to do**:
  - 移除 Discord 链接
  - 修改 GitHub Issues 链接

---

### Wave 4: Schema 和其他

- [x] 18-21. **schemas/*.schema.json**

  **What to do**:
  - 将 `$id` 从 `https://llm-share.network/schemas/` 改为相对路径或删除
  - 选项 1: `"$id": "schemas/request.schema.json"` (相对路径)
  - 选项 2: 完全删除 `$id` 字段

- [x] 22. **REVIEW_REPORT.md**

  **What to do**:
  - 更新审查报告中的链接检查结果
  - 移除对外部链接的验证

---

## 替换规则

### 全局替换

| 错误 | 正确 |
|------|------|
| `llm-share.network` | 移除或替换为示例 |
| `discord.gg/llm-share` | 移除 |
| `get.llm-share.network` | 移除 |
| `blog.llm-share.network` | 移除 |
| `github.com/llm-share/llm-share-protocol` | `github.com/token-is-token/protocol` |
| `github.com/llm-share` | `github.com/token-is-token` |
| `security@llm-share.network` | 使用 GitHub Security |
| `contributors@llm-share.network` | 使用 GitHub Issues |
| `conduct@llm-share.network` | 使用 GitHub Issues |

### 区块链相关

| 原文 | 修改为 |
|------|--------|
| "基于 0G Chain" | "去中心化" |
| "区块链: 0G Chain (EVM 兼容)" | "区块链（可选）: EVM 兼容链" |
| "0G Chain (EVM 兼容)" | "EVM 兼容链（如 0G Chain）" |

---

## Success Criteria

### Verification Commands
```bash
# 确认没有不存在的域名
grep -r "llm-share.network" --include="*.md" --include="*.json" . | grep -v prompts/ | grep -v .sisyphus/
grep -r "discord.gg/llm-share" --include="*.md" . | grep -v prompts/ | grep -v .sisyphus/

# 确认 GitHub 组织正确
grep -r "github.com/llm-share" --include="*.md" --include="*.json" . | grep -v prompts/ | grep -v .sisyphus/

# 确认 0G Chain 被标记为可选
grep -r "可选" specs/ docs/ README.md | head -5
```

### Final Checklist
- [x] 没有 `llm-share.network` 域名引用
- [x] 没有 `discord.gg/llm-share` 链接
- [x] 所有 GitHub 链接指向 `token-is-token`
- [x] 0G Chain 被标记为可选
- [x] JSON Schema 有效
