# LLM Share Protocol

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Spec Version](https://img.shields.io/badge/spec-v1.0-blue.svg)](./specs/v1.0/)

**去中心化 LLM API 分享网络协议规范**

</div>

---

## 核心理念

# Token（LLM）即 Token（ERC20）

> 每一次大模型 API 调用消耗的 Token 数量，直接决定 ERC20 Token 的产量。
> 没有人为设定的上限，没有减半机制，产量完全由网络实际使用量驱动。

---

## 项目简介

LLM Share Network 是一个去中心化 LLM API 分享网络。它允许用户通过分享闲置的 LLM API 配额来赚取 SHARE Token，同时为其他用户提供低成本的 LLM 服务访问。

### 核心特性

- **🔄 动态发行机制** - 按实际 LLM Token 消耗量铸造 ERC20 Token
- **🌐 P2P 网络** - 基于 libp2p 的去中心化网络架构
- **🔗 OpenAI 兼容** - 完全兼容 OpenAI API 规范
- **💰 激励分享** - Provider 通过分享 API 配额获得收益
- **🔒 安全可靠** - 质押机制和信誉系统保障服务质量

### 技术栈

| 组件 | 技术选型 |
|------|----------|
| 区块链（可选） | EVM 兼容链（如 0G Chain、Ethereum L2 等） |
| P2P 网络 | libp2p |
| 通信协议 | WebSocket, gRPC |
| 数据格式 | JSON |

> **注**: 区块链层为可选组件，协议核心功能可在无区块链环境下运行。

---

## 快速开始

目前项目处于 **协议规范阶段**。SDK 和 Provider 节点软件正在开发中，即将发布。

您可以阅读以下文档了解协议详情：

- [协议概述](./specs/v1.0/README.md)
- [核心协议规范](./specs/v1.0/protocol-spec.md)
- [API 规范](./specs/v1.0/api-spec.md)

---

## 文档导航

### 协议规范 (v1.0)

| 文档 | 描述 |
|------|------|
| [协议概述](./specs/v1.0/README.md) | v1.0 规范索引和术语表 |
| [核心协议规范](./specs/v1.0/protocol-spec.md) | 系统架构、角色定义、核心流程 |
| [API 规范](./specs/v1.0/api-spec.md) | RESTful API 和 WebSocket API |
| [P2P 网络规范](./specs/v1.0/p2p-spec.md) | libp2p 网络、DHT、GossipSub |
| [代币经济规范](./specs/v1.0/tokenomics-spec.md) | SHARE Token 发行和分配机制 |
| [数据格式规范](./specs/v1.0/data-formats.md) | JSON Schema 定义 |

### JSON Schemas

| Schema | 描述 |
|--------|------|
| [request.schema.json](./schemas/request.schema.json) | API 请求格式 |
| [response.schema.json](./schemas/response.schema.json) | API 响应格式 |
| [usage.schema.json](./schemas/usage.schema.json) | 用量记录格式 |
| [provider.schema.json](./schemas/provider.schema.json) | Provider 信息格式 |

### 架构文档

- [架构概述](./docs/architecture/overview.md)
- [组件说明](./docs/architecture/components.md)
- [数据流](./docs/architecture/data-flow.md)

### 其他文档

- [常见问题](./docs/faq.md)
- [术语表](./docs/glossary.md)
- [路线图](./docs/roadmap.md)

---

## 参与贡献

我们欢迎所有形式的贡献！请阅读 [贡献指南](./CONTRIBUTING.md) 了解如何参与。

### 贡献方式

- 📝 改进文档
- 🐛 报告 Bug
- 💡 提出新功能建议
- 🔧 提交代码修复

---

## 社区

- **GitHub**: [github.com/token-is-token](https://github.com/token-is-token)
- **Issues**: 通过 GitHub Issues 进行讨论和反馈

---

## 许可证

本项目采用 [MIT 许可证](./LICENSE)。

---

## 安全政策

如果您发现安全漏洞，请参阅 [SECURITY.md](./SECURITY.md) 了解报告流程。

---

<div align="center">

**Built with ❤️ for the decentralized AI future**

</div>
