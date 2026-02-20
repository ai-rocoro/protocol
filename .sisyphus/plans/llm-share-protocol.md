# LLM Share Protocol - 工作计划

## TL;DR

> **Quick Summary**: 创建完整的 llm-share-protocol 仓库，包含所有协议规范文档、JSON Schema 数据模式、架构文档和 GitHub 配置文件。基于 0G Chain 的去中心化 LLM API 分享网络，核心口号 "Token（LLM）即 Token（ERC20）"。
> 
> **Deliverables**: 30+ 文件
> - 6 个核心规范文档 (specs/v1.0/)
> - 4 个 JSON Schema 文件 (schemas/)
> - 6 个项目基础文件 (README, LICENSE, etc.)
> - 7 个架构文档 (docs/)
> - 5 个 GitHub 模板文件 (.github/)
> - 1 个集成审查报告
> 
> **Estimated Effort**: Large
> **Parallel Execution**: YES - 7 waves
> **Critical Path**: Wave 1 → Wave 2 → Wave 3-5 (parallel) → Wave 6 → Wave 7 → Final Verification

---

## Context

### Original Request
按照 `prompts/` 目录中的提示词系统，在当前目录开发 LLM Share Protocol 项目。

### Interview Summary
**Key Discussions**:
- **项目类型**: 去中心化 LLM API 分享网络协议规范
- **技术栈**: 0G Chain, libp2p, WebSocket/gRPC, JSON
- **核心特性**: 动态 Token 铸造，按 LLM Token 消耗量发行 ERC20
- **规范边界**: 仅文档 + JSON Schema，不含 Protobuf
- **结算模型**: 后端中转请求时计算用量并铸造
- **API兼容**: 全面兼容 OpenAI API（chat, completions, embeddings 等）

**User's Decisions**:
- 开发范围: 完整仓库（30+ 文件）
- 执行方式: 顺序执行
- 审查验证: 进行完整集成审查

### Metis Review
**Identified Risks** (需在规范中明确):
1. **一致性风险**: 术语/版本号/字段命名需统一
2. **经济模型风险**: 需定义惩罚机制和抵押规则
3. **P2P与API耦合**: 需明确控制面和数据面分离
4. **Schema版本**: 统一使用 JSON Schema Draft-07（与 prompts 保持一致）

**Guardrails Applied**:
- 术语表作为单一事实来源 (specs/v1.0/README.md)
- Schema 为数据格式真源，API 文档引用 Schema
- 明确 v1.0 的非目标（不含合约代码、SDK、参考实现）

---

## Work Objectives

### Core Objective
创建一个完整的、开发者友好的协议规范仓库，使第三方开发者能够基于此规范实现 Provider Node、Consumer Client 或其他生态工具。

### Concrete Deliverables
- **Wave 1**: 项目基础设施（README, LICENSE, CHANGELOG 等 6 文件）
- **Wave 2**: 核心协议规范 (specs/v1.0/protocol-spec.md)
- **Wave 3**: API 规范 (specs/v1.0/api-spec.md) - 全面 OpenAI 兼容
- **Wave 4**: P2P 网络规范 (specs/v1.0/p2p-spec.md)
- **Wave 5**: 代币经济规范 (specs/v1.0/tokenomics-spec.md)
- **Wave 6**: 数据模式定义（4 个 JSON Schema 文件）
- **Wave 7**: 集成审查报告

### Definition of Done
- [ ] 所有 30+ 文件已创建
- [ ] JSON Schema 通过 ajv 验证
- [ ] 文档内部链接无死链
- [ ] 版本号一致性（全部 v1.0）
- [ ] 术语使用一致
- [ ] 审查报告通过

### Must Have
- 完整的项目 README 和贡献指南
- 6 个核心规范文档（protocol, api, p2p, tokenomics, data-formats, v1.0-readme）
- 4 个有效的 JSON Schema 文件
- 架构概述文档
- 集成审查报告

### Must NOT Have (Guardrails)
- ❌ Protobuf 定义文件
- ❌ 参考实现代码
- ❌ SDK 代码
- ❌ 智能合约代码
- ❌ 链上验证计量证明
- ❌ 跨链功能
- ❌ 隐私推理功能

---

## Verification Strategy

### Test Decision
- **Infrastructure exists**: NO (纯文档项目)
- **Automated tests**: NO
- **Framework**: N/A
- **Agent-Executed QA**: YES (文件存在性检查、JSON Schema 验证、链接检查)

### QA Policy
每个任务 MUST 包含 agent-executed QA 场景：
- **文档**: 使用 Read 工具验证文件存在和内容完整性
- **JSON Schema**: 使用 ajv-cli 验证 Schema 有效性
- **链接**: 使用脚本检查 Markdown 内部链接

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Start Immediately — 项目基础):
├── Task 1: README.md [quick]
├── Task 2: LICENSE [quick]
├── Task 3: CONTRIBUTING.md [quick]
├── Task 4: CODE_OF_CONDUCT.md [quick]
├── Task 5: SECURITY.md [quick]
└── Task 6: CHANGELOG.md [quick]

Wave 2 (After Wave 1 — 核心协议):
├── Task 7: specs/v1.0/README.md (版本索引+术语表) [quick]
└── Task 8: specs/v1.0/protocol-spec.md (核心协议规范) [writing]

Wave 3 (After Wave 2 — API规范):
└── Task 9: specs/v1.0/api-spec.md (全面OpenAI兼容) [writing]

Wave 4 (After Wave 2 — P2P规范):
└── Task 10: specs/v1.0/p2p-spec.md (P2P网络规范) [writing]

Wave 5 (After Wave 2 — 代币经济):
└── Task 11: specs/v1.0/tokenomics-spec.md (代币经济规范) [writing]

Wave 6 (After Wave 3-5 — 数据模式):
├── Task 12: specs/v1.0/data-formats.md [quick]
├── Task 13: schemas/request.schema.json [quick]
├── Task 14: schemas/response.schema.json [quick]
├── Task 15: schemas/usage.schema.json [quick]
└── Task 16: schemas/provider.schema.json [quick]

Wave 7 (After Wave 6 — 架构文档):
├── Task 17: docs/architecture/overview.md [quick]
├── Task 18: docs/architecture/components.md [quick]
├── Task 19: docs/architecture/data-flow.md [quick]
├── Task 20: docs/faq.md [quick]
├── Task 21: docs/glossary.md [quick]
└── Task 22: docs/roadmap.md [quick]

Wave 8 (After Wave 7 — GitHub配置):
├── Task 23: .github/ISSUE_TEMPLATE/bug_report.md [quick]
├── Task 24: .github/ISSUE_TEMPLATE/feature_request.md [quick]
├── Task 25: .github/ISSUE_TEMPLATE/spec_proposal.md [quick]
├── Task 26: .github/PULL_REQUEST_TEMPLATE.md [quick]
└── Task 27: .github/workflows/ci.yml [quick]

Wave 9 (After Wave 8 — 集成审查):
└── Task 28: Integration Review Report [writing]

Critical Path: W1 → W2 → W3/W4/W5 (parallel) → W6 → W7 → W8 → W9 → Final
Parallel Speedup: ~40% faster than sequential
```

### Dependency Matrix

| Wave | Depends On | Blocks |
|------|------------|--------|
| 1 | None | 2 |
| 2 | 1 | 3, 4, 5 |
| 3 | 2 | 6 |
| 4 | 2 | 6 |
| 5 | 2 | 6 |
| 6 | 3, 4, 5 | 7 |
| 7 | 6 | 8 |
| 8 | 7 | 9 |
| 9 | 8 | Final |

### Agent Dispatch Summary
- **Wave 1**: 6 × `quick`
- **Wave 2**: 1 × `quick` + 1 × `writing`
- **Wave 3**: 1 × `writing`
- **Wave 4**: 1 × `writing`
- **Wave 5**: 1 × `writing`
- **Wave 6**: 5 × `quick`
- **Wave 7**: 6 × `quick`
- **Wave 8**: 5 × `quick`
- **Wave 9**: 1 × `writing`

---

## TODOs

> 按顺序执行，每个 Wave 完成后进入下一个 Wave。

### Wave 0: 环境准备

- [ ] 0. Git 仓库初始化

  **What to do**:
  - 初始化 Git 仓库（`git init`）
  - 配置 .gitignore 文件（排除 .DS_Store, node_modules 等）

  **Must NOT do**:
  - ❌ 配置远程仓库（用户自行决定）

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: NO (必须第一个完成)
  - **Parallel Group**: Wave 0 (sequential)
  - **Blocks**: Wave 1
  - **Blocked By**: None

  **References**:
  - 当前目录状态检查

  **Acceptance Criteria**:
  - [ ] .git 目录存在
  - [ ] .gitignore 文件存在

  **QA Scenarios**:
  ```
  Scenario: Git 初始化验证
    Tool: Bash
    Steps:
      1. test -d .git
      2. test -f .gitignore
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-00-git-init.md
  ```

  **Commit**: NO (仓库刚初始化)

---

### Wave 1: 项目基础文件

- [ ] 1. README.md

  **What to do**:
  - 创建项目主页 README，包含项目标题、简介、核心口号
  - 添加快速开始链接、文档导航、贡献指南链接
  - 添加徽章（License, Build Status 等）
  - 包含技术栈概览和核心特性说明

  **Must NOT do**:
  - ❌ 添加过时的联系方式
  - ❌ 包含未实现的功能描述

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2-6)
  - **Blocks**: Wave 2
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:59-64` - README 内容要求

  **Acceptance Criteria**:
  - [ ] 文件存在于项目根目录
  - [ ] 包含核心口号 "Token（LLM）即 Token（ERC20）"
  - [ ] 包含文档导航链接

  **QA Scenarios**:
  ```
  Scenario: README 文件验证
    Tool: Bash
    Steps:
      1. test -f README.md
      2. grep -q "Token（LLM）即 Token（ERC20）" README.md
      3. grep -q "## 快速开始" README.md || grep -q "## Quick Start" README.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-01-readme.md
  ```

  **Commit**: NO (groups with Wave 1)

- [ ] 2. LICENSE

  **What to do**:
  - 创建 MIT 许可证全文
  - 包含版权声明和许可条款

  **Must NOT do**:
  - ❌ 使用非 MIT 许可证

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3-6)
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:67-68` - LICENSE 要求

  **Acceptance Criteria**:
  - [ ] 文件存在于项目根目录
  - [ ] 包含完整 MIT 许可证文本

  **QA Scenarios**:
  ```
  Scenario: LICENSE 文件验证
    Tool: Bash
    Steps:
      1. test -f LICENSE
      2. grep -q "MIT License" LICENSE
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-02-license.md
  ```

  **Commit**: NO (groups with Wave 1)

- [ ] 3. CONTRIBUTING.md

  **What to do**:
  - 创建贡献指南
  - 包含如何贡献、开发流程、提交规范、代码审查流程

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:69-74` - CONTRIBUTING 要求

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含贡献流程说明

  **QA Scenarios**:
  ```
  Scenario: CONTRIBUTING 文件验证
    Tool: Bash
    Steps:
      1. test -f CONTRIBUTING.md
      2. grep -q "贡献" CONTRIBUTING.md || grep -q "Contributing" CONTRIBUTING.md
    Expected Result: Exit code 0
    Evidence: .sisyphus/evidence/task-03-contributing.md
  ```

  **Commit**: NO (groups with Wave 1)

- [ ] 4. CODE_OF_CONDUCT.md

  **What to do**:
  - 创建社区行为准则
  - 包含不可接受行为和执行机制

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:75-79` - CODE_OF_CONDUCT 要求

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含行为准则条款

  **Commit**: NO (groups with Wave 1)

- [ ] 5. SECURITY.md

  **What to do**:
  - 创建安全政策
  - 包含漏洞报告流程和响应时间承诺

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:80-84` - SECURITY 要求

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含漏洞报告流程

  **Commit**: NO (groups with Wave 1)

- [ ] 6. CHANGELOG.md

  **What to do**:
  - 创建更新日志
  - 包含版本历史格式和变更记录模板

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  - `prompts/01-init-repository.md:85-88` - CHANGELOG 要求

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含版本历史模板

  **Commit**: NO (groups with Wave 1)

---

### Wave 2: 核心协议规范

- [ ] 7. specs/v1.0/README.md (版本索引 + 术语表)

  **What to do**:
  - 创建 v1.0 规范索引页面
  - 定义核心术语表（作为单一事实来源）
  - 包含版本兼容性说明
  - 列出所有规范文档链接

  **Must NOT do**:
  - ❌ 在其他文档中重复定义术语

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Task 8)
  - **Blocks**: Wave 3, 4, 5
  - **Blocked By**: Wave 1

  **References**:
  - `prompts/02-protocol-spec.md:9-14` - 核心概念定义

  **Acceptance Criteria**:
  - [ ] 文件存在于 specs/v1.0/ 目录
  - [ ] 包含术语表定义
  - [ ] 包含版本号 v1.0

  **QA Scenarios**:
  ```
  Scenario: v1.0 README 验证
    Tool: Bash
    Steps:
      1. test -f specs/v1.0/README.md
      2. grep -q "术语" specs/v1.0/README.md || grep -q "Glossary" specs/v1.0/README.md
    Expected Result: Exit code 0
    Evidence: .sisyphus/evidence/task-07-specs-readme.md
  ```

  **Commit**: NO (groups with Wave 2)

- [ ] 8. specs/v1.0/protocol-spec.md (核心协议规范)

  **What to do**:
  - 编写完整的核心协议规范
  - 包含：协议概述、系统架构图、参与者角色（Provider/Consumer/Relay）
  - 包含：核心流程（注册、调用、结算）、消息格式、状态机、错误处理
  - 使用 ASCII 图表展示架构

  **Must NOT do**:
  - ❌ 包含智能合约代码
  - ❌ 包含链上验证细节

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Task 7)
  - **Blocks**: Wave 3, 4, 5
  - **Blocked By**: Wave 1

  **References**:
  - `prompts/02-protocol-spec.md` - 完整规范要求
  - `prompts/02-protocol-spec.md:18-32` - 系统架构图
  - `prompts/02-protocol-spec.md:35-79` - 参与者角色和核心流程
  - `prompts/02-protocol-spec.md:83-126` - 消息格式

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含系统架构图
  - [ ] 包含 Provider 注册流程
  - [ ] 包含 API 调用流程
  - [ ] 包含结算流程
  - [ ] 包含错误码表

  **QA Scenarios**:
  ```
  Scenario: 协议规范完整性验证
    Tool: Bash
    Steps:
      1. test -f specs/v1.0/protocol-spec.md
      2. grep -q "系统架构" specs/v1.0/protocol-spec.md || grep -q "Architecture" specs/v1.0/protocol-spec.md
      3. grep -q "Provider" specs/v1.0/protocol-spec.md
      4. grep -q "Consumer" specs/v1.0/protocol-spec.md
      5. grep -q "错误码" specs/v1.0/protocol-spec.md || grep -q "Error" specs/v1.0/protocol-spec.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-08-protocol-spec.md
  ```

  **Commit**: NO (groups with Wave 2)

---

### Wave 3: API 规范 (OpenAI 全面兼容)

- [ ] 9. specs/v1.0/api-spec.md

  **What to do**:
  - 编写完整的 API 规范，全面兼容 OpenAI API
  - 包含：API 概述、认证机制（JWT + 签名）、错误响应格式
  - 包含：所有 OpenAI 端点
    - POST /v1/chat/completions
    - POST /v1/completions
    - POST /v1/embeddings
    - GET /v1/models
    - 流式响应 (SSE)
  - 包含：Token 余额 API、用量统计 API、Provider 管理 API
  - 包含：WebSocket API、速率限制、SDK 示例（cURL, JS, Python, Go, Rust）

  **Must NOT do**:
  - ❌ 省略任何 OpenAI 核心端点
  - ❌ 添加与 OpenAI 不兼容的自定义字段（除非明确标注）

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: NO (sequential with Wave 4, 5)
  - **Parallel Group**: Wave 3
  - **Blocks**: Wave 6
  - **Blocked By**: Wave 2

  **References**:
  - `prompts/03-api-spec.md` - 完整 API 规范要求
  - `prompts/03-api-spec.md:45-97` - 对话 API 和流式响应
  - `prompts/03-api-spec.md:98-166` - 模型列表、余额、用量、Provider API
  - `prompts/03-api-spec.md:201-219` - WebSocket API

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含 /v1/chat/completions 端点
  - [ ] 包含 /v1/completions 端点
  - [ ] 包含 /v1/embeddings 端点
  - [ ] 包含 /v1/models 端点
  - [ ] 包含流式响应 (SSE) 说明
  - [ ] 包含至少 3 种语言的 SDK 示例

  **QA Scenarios**:
  ```
  Scenario: API 规范完整性验证
    Tool: Bash
    Steps:
      1. test -f specs/v1.0/api-spec.md
      2. grep -q "/v1/chat/completions" specs/v1.0/api-spec.md
      3. grep -q "/v1/completions" specs/v1.0/api-spec.md
      4. grep -q "/v1/embeddings" specs/v1.0/api-spec.md
      5. grep -q "/v1/models" specs/v1.0/api-spec.md
      6. grep -q "stream" specs/v1.0/api-spec.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-09-api-spec.md
  ```

  **Commit**: NO (groups with later waves)

---

### Wave 4: P2P 网络规范

- [ ] 10. specs/v1.0/p2p-spec.md

  **What to do**:
  - 编写完整的 P2P 网络规范
  - 包含：P2P 网络概述（libp2p、混合拓扑）、网络架构图
  - 包含：节点类型（Bootstrap, Provider, Consumer, Relay）、节点身份
  - 包含：DHT (Kademlia) 参数和记录类型
  - 包含：GossipSub 协议（主题、消息格式）
  - 包含：请求路由算法、Provider 选择策略
  - 包含：NAT 穿透（STUN/TURN/ICE）、安全通信（Noise Protocol）
  - 包含：网络发现、心跳机制、故障处理

  **Must NOT do**:
  - ❌ 包含实际节点实现代码
  - ❌ 省略安全通信部分

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: NO (sequential with Wave 3, 5)
  - **Parallel Group**: Wave 4
  - **Blocks**: Wave 6
  - **Blocked By**: Wave 2

  **References**:
  - `prompts/04-p2p-spec.md` - 完整 P2P 规范要求
  - `prompts/04-p2p-spec.md:69-98` - DHT 和 Provider 注册
  - `prompts/04-p2p-spec.md:99-140` - GossipSub 和请求路由
  - `prompts/04-p2p-spec.md:141-216` - NAT 穿透、安全、发现、心跳

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含 libp2p 相关说明
  - [ ] 包含 DHT (Kademlia) 参数
  - [ ] 包含 NAT 穿透方案
  - [ ] 包含安全通信协议
  - [ ] 包含心跳机制

  **QA Scenarios**:
  ```
  Scenario: P2P 规范完整性验证
    Tool: Bash
    Steps:
      1. test -f specs/v1.0/p2p-spec.md
      2. grep -q "libp2p" specs/v1.0/p2p-spec.md
      3. grep -q "Kademlia\|DHT" specs/v1.0/p2p-spec.md
      4. grep -q "NAT" specs/v1.0/p2p-spec.md
      5. grep -q "Noise\|加密" specs/v1.0/p2p-spec.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-10-p2p-spec.md
  ```

  **Commit**: NO (groups with later waves)

---

### Wave 5: 代币经济规范

- [ ] 11. specs/v1.0/tokenomics-spec.md

  **What to do**:
  - 编写完整的代币经济规范
  - 包含：代币概述（SHARE, ERC20, 0G Chain）
  - 包含：核心口号 "Token（LLM）即 Token（ERC20）"
  - 包含：动态发行机制（公式、铸造系数表）
  - 包含：铸造分配比例（85% Provider, 10% Treasury, 5% Liquidity）
  - 包含：5 年供应量预测表
  - 包含：质押机制（等级、惩罚）
  - 包含：代币用途（支付、质押、治理）
  - 包含：价格机制、经济模型、智能合约接口、治理参数

  **Must NOT do**:
  - ❌ 包含实际智能合约代码
  - ❌ 省略惩罚机制

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: NO (sequential with Wave 3, 4)
  - **Parallel Group**: Wave 5
  - **Blocks**: Wave 6
  - **Blocked By**: Wave 2

  **References**:
  - `prompts/05-tokenomics-spec.md` - 完整代币经济规范要求
  - `prompts/05-tokenomics-spec.md:29-76` - 动态发行机制和铸造系数
  - `prompts/05-tokenomics-spec.md:77-127` - 分配比例和供应量预测
  - `prompts/05-tokenomics-spec.md:128-233` - 质押、用途、价格、合约接口

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 包含核心口号
  - [ ] 包含铸造系数表（至少 5 个模型）
  - [ ] 包含分配比例说明
  - [ ] 包含质押等级和惩罚
  - [ ] 包含智能合约接口定义

  **QA Scenarios**:
  ```
  Scenario: 代币经济规范完整性验证
    Tool: Bash
    Steps:
      1. test -f specs/v1.0/tokenomics-spec.md
      2. grep -q "Token（LLM）即 Token（ERC20）" specs/v1.0/tokenomics-spec.md
      3. grep -q "铸造系数" specs/v1.0/tokenomics-spec.md
      4. grep -q "85%\|85 %" specs/v1.0/tokenomics-spec.md
      5. grep -q "质押" specs/v1.0/tokenomics-spec.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-11-tokenomics-spec.md
  ```

  **Commit**: NO (groups with later waves)

---

### Wave 6: 数据模式定义

- [ ] 12. specs/v1.0/data-formats.md

  **What to do**:
  - 创建数据格式规范文档
  - 定义 JSON 编码规则、时间戳格式、ID 格式
  - 定义错误格式、stream chunk 约定
  - 引用 schemas/ 目录中的 JSON Schema

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 6 (with Tasks 13-16)
  - **Blocks**: Wave 7
  - **Blocked By**: Wave 3, 4, 5

  **References**:
  - `prompts/06-data-schemas.md` - 数据模式要求

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 引用 schemas/ 中的文件

  **Commit**: NO (groups with Wave 6)

- [ ] 13. schemas/request.schema.json

  **What to do**:
  - 创建 API 请求的 JSON Schema
  - 使用 JSON Schema Draft-07（与 prompts 保持一致）
  - 包含：version, message_type, request_id, timestamp, consumer, payload
  - 包含完整的类型验证和格式约束

  **Must NOT do**:
  - ❌ 使用不一致的 JSON Schema draft 版本（必须使用 Draft-07）

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 6
  - **Blocks**: Wave 7
  - **Blocked By**: Wave 3

  **References**:
  - `prompts/06-data-schemas.md:14-109` - request schema 完整定义

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 有效的 JSON Schema 格式
  - [ ] 包含 $schema 和 $id 字段

  **QA Scenarios**:
  ```
  Scenario: Request Schema 验证
    Tool: Bash
    Steps:
      1. test -f schemas/request.schema.json
      2. cat schemas/request.schema.json | python3 -m json.tool > /dev/null
      3. grep -q '"$schema"' schemas/request.schema.json
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-13-request-schema.md
  ```

  **Commit**: NO (groups with Wave 6)

- [ ] 14. schemas/response.schema.json

  **What to do**:
  - 创建 API 响应的 JSON Schema
  - 包含：version, message_type, request_id, provider, payload, settlement
  - 包含 usage 定义

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 6
  - **Blocks**: Wave 7
  - **Blocked By**: Wave 3

  **References**:
  - `prompts/06-data-schemas.md:111-203` - response schema 完整定义

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 有效的 JSON Schema 格式

  **Commit**: NO (groups with Wave 6)

- [ ] 15. schemas/usage.schema.json

  **What to do**:
  - 创建用量记录的 JSON Schema
  - 包含：record_id, timestamp, consumer, provider, model, usage, cost, settlement

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 6
  - **Blocks**: Wave 7
  - **Blocked By**: Wave 3

  **References**:
  - `prompts/06-data-schemas.md:205-261` - usage schema 完整定义

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 有效的 JSON Schema 格式

  **Commit**: NO (groups with Wave 6)

- [ ] 16. schemas/provider.schema.json

  **What to do**:
  - 创建提供者信息的 JSON Schema
  - 包含：address, node_id, supported_models, capacity, pricing, status, reputation, staking

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 6
  - **Blocks**: Wave 7
  - **Blocked By**: Wave 3

  **References**:
  - `prompts/06-data-schemas.md:263-332` - provider schema 完整定义

  **Acceptance Criteria**:
  - [ ] 文件存在
  - [ ] 有效的 JSON Schema 格式

  **Commit**: NO (groups with Wave 6)

---

### Wave 7: 架构文档

- [ ] 17. docs/architecture/overview.md

  **What to do**:
  - 创建架构概述文档
  - 包含高层系统设计说明
  - 包含组件关系图

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7 (with Tasks 18-22)
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **References**:
  - `prompts/01-init-repository.md:38-41` - 架构文档目录结构

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

- [ ] 18. docs/architecture/components.md

  **What to do**:
  - 创建组件详细说明文档
  - 描述各组件职责和接口

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

- [ ] 19. docs/architecture/data-flow.md

  **What to do**:
  - 创建数据流说明文档
  - 描述请求/响应/结算的数据流

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

- [ ] 20. docs/faq.md

  **What to do**:
  - 创建常见问题文档
  - 包含项目相关的 FAQ

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

- [ ] 21. docs/glossary.md

  **What to do**:
  - 创建术语表文档
  - 补充 specs/v1.0/README.md 中的术语定义

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

- [ ] 22. docs/roadmap.md

  **What to do**:
  - 创建项目路线图
  - 包含 v1.0 和未来版本规划

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 7
  - **Blocks**: Wave 8
  - **Blocked By**: Wave 6

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 7)

---

### Wave 8: GitHub 配置

- [ ] 23. .github/ISSUE_TEMPLATE/bug_report.md

  **What to do**:
  - 创建 Bug 报告模板
  - 包含环境、复现步骤、预期行为等字段

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 8 (with Tasks 24-27)
  - **Blocks**: Wave 9
  - **Blocked By**: Wave 7

  **Acceptance Criteria**:
  - [ ] 文件存在

  **Commit**: NO (groups with Wave 8)

- [ ] 24. .github/ISSUE_TEMPLATE/feature_request.md

  **What to do**:
  - 创建功能请求模板

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 8
  - **Blocks**: Wave 9
  - **Blocked By**: Wave 7

  **Commit**: NO (groups with Wave 8)

- [ ] 25. .github/ISSUE_TEMPLATE/spec_proposal.md

  **What to do**:
  - 创建规范提案模板

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 8
  - **Blocks**: Wave 9
  - **Blocked By**: Wave 7

  **Commit**: NO (groups with Wave 8)

- [ ] 26. .github/PULL_REQUEST_TEMPLATE.md

  **What to do**:
  - 创建 PR 模板

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 8
  - **Blocks**: Wave 9
  - **Blocked By**: Wave 7

  **Commit**: NO (groups with Wave 8)

- [ ] 27. .github/workflows/ci.yml

  **What to do**:
  - 创建 CI 工作流
  - 包含 JSON Schema 验证、Markdown lint 等

  **Recommended Agent Profile**:
  - **Category**: `quick`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 8
  - **Blocks**: Wave 9
  - **Blocked By**: Wave 7

  **Commit**: NO (groups with Wave 8)

---

### Wave 9: 集成审查

- [ ] 28. Integration Review Report

  **What to do**:
  - 生成完整的集成审查报告
  - 检查一致性（版本号、术语、格式）
  - 检查完整性（所有必需章节、表格、示例）
  - 检查正确性（技术参数、公式、代码）
  - 检查文档质量（语言、格式、导航）

  **Must NOT do**:
  - ❌ 跳过任何检查项

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: None required

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 9 (sequential)
  - **Blocks**: Final Verification
  - **Blocked By**: Wave 8

  **References**:
  - `prompts/07-integration-review.md` - 完整审查清单

  **Acceptance Criteria**:
  - [ ] 审查报告文件存在
  - [ ] 包含一致性检查结果
  - [ ] 包含完整性检查结果
  - [ ] 包含正确性检查结果
  - [ ] 包含文档质量检查结果

  **QA Scenarios**:
  ```
  Scenario: 审查报告验证
    Tool: Bash
    Steps:
      1. test -f REVIEW_REPORT.md
      2. grep -q "一致性" REVIEW_REPORT.md
      3. grep -q "完整性" REVIEW_REPORT.md
      4. grep -q "正确性" REVIEW_REPORT.md
    Expected Result: Exit code 0 for all commands
    Evidence: .sisyphus/evidence/task-28-review-report.md
  ```

  **Commit**: YES (final commit)
  - Message: `feat: initialize llm-share-protocol v1.0 specification`
  - Files: All generated files

---

## Final Verification Wave

> 4 review agents run in PARALLEL. ALL must APPROVE.

- [ ] F1. **Plan Compliance Audit** — `oracle`
  Verify all "Must Have" deliverables exist, all "Must NOT Have" items absent.

- [ ] F2. **File Quality Review** — `unspecified-high`
  Check JSON Schema validity (ajv), Markdown formatting, link integrity.

- [ ] F3. **Consistency Review** — `unspecified-high`
  Verify version consistency, terminology consistency, cross-reference integrity.

- [ ] F4. **Completeness Review** — `deep`
  Verify all files from prompts/01-07 are generated, no missing sections.

---

## Commit Strategy

**Single Commit** (after all files generated):
- Message: `feat: initialize llm-share-protocol v1.0 specification`
- Files: All generated files
- Pre-commit: Verify JSON Schema validity

---

## Success Criteria

### Verification Commands
```bash
# 验证所有文件存在
ls -la README.md LICENSE CONTRIBUTING.md CODE_OF_CONDUCT.md SECURITY.md CHANGELOG.md
ls -la specs/v1.0/*.md
ls -la schemas/*.json
ls -la docs/architecture/*.md docs/*.md
ls -la .github/ISSUE_TEMPLATE/*.md .github/PULL_REQUEST_TEMPLATE.md .github/workflows/ci.yml

# 验证 JSON Schema 格式有效性（仅验证 schema 自身，不依赖示例数据）
for schema in schemas/*.schema.json; do
  python3 -c "import json; json.load(open('$schema'))" && echo "$schema: valid JSON"
done

# 验证版本一致性
grep -r "v1.0" specs/v1.0/ --include="*.md" | wc -l

# 验证 Git 仓库已初始化
test -d .git && echo "Git repo initialized"
```

### Final Checklist
- [ ] 所有 "Must Have" 文件存在
- [ ] 所有 "Must NOT Have" 内容不存在
- [ ] 4 个 JSON Schema 文件通过验证
- [ ] 版本号全部为 v1.0
- [ ] 术语使用一致
- [ ] 集成审查报告完成
