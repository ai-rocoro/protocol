# LLM Share Protocol - v1.0 规范

<div align="center">

**版本**: 1.0  
**状态**: Stable  
**发布日期**: 2025年2月

</div>

---

## 概述

本文档是 LLM Share Protocol v1.0 规范的索引页面，包含所有规范文档的链接和核心术语定义。

LLM Share Network 是一个去中心化的 LLM API 分享网络，核心理念是 **"Token（LLM）即 Token（ERC20）"** —— 按实际 LLM Token 消耗量动态铸造 ERC20 Token。

---

## 规范文档索引

| 文档 | 描述 | 状态 |
|------|------|------|
| [protocol-spec.md](./protocol-spec.md) | 核心协议规范 - 系统架构、角色定义、核心流程 | ✅ Stable |
| [api-spec.md](./api-spec.md) | API 规范 - RESTful API、WebSocket API | ✅ Stable |
| [p2p-spec.md](./p2p-spec.md) | P2P 网络规范 - libp2p、DHT、GossipSub | ✅ Stable |
| [tokenomics-spec.md](./tokenomics-spec.md) | 代币经济规范 - SHARE Token、发行机制 | ✅ Stable |
| [data-formats.md](./data-formats.md) | 数据格式规范 - JSON Schema 引用 | ✅ Stable |

---

## 核心术语表

> **注意**: 本术语表是 LLM Share Protocol 的单一术语定义来源。所有规范文档应引用此处的定义，避免重复定义。

### 角色与节点

| 术语 | 英文 | 定义 |
|------|------|------|
| **Provider** | Provider Node | LLM API 服务提供者节点，分享 API 配额并赚取 SHARE Token |
| **Consumer** | Consumer Client | LLM API 服务消费者，通过 SHARE Token 支付调用费用 |
| **Relay Node** | Relay Node | 网络中继节点，负责 NAT 穿透和消息转发 |
| **Bootstrap Node** | Bootstrap Node | 引导节点，帮助新节点加入 P2P 网络 |

### 网络与通信

| 术语 | 英文 | 定义 |
|------|------|------|
| **P2P Network** | Peer-to-Peer Network | 基于 libp2p 的去中心化点对点网络 |
| **DHT** | Distributed Hash Table | Kademlia 分布式哈希表，用于节点和 Provider 发现 |
| **GossipSub** | GossipSub Protocol | 消息传播协议，用于广播 Provider 公告和请求路由 |
| **Peer ID** | Peer ID | libp2p 节点唯一标识符，基于 Ed25519 密钥对生成 |

### 代币与经济

| 术语 | 英文 | 定义 |
|------|------|------|
| **SHARE** | SHARE Token | LLM Share Network 的原生 ERC20 代币 |
| **铸造系数** | Minting Coefficient | 每个 LLM 模型的 SHARE 铸造率，单位：SHARE/1K tokens |
| **动态发行** | Dynamic Minting | 按实际 LLM Token 消耗量铸造 SHARE 的机制 |
| **质押** | Staking | Provider 锁定 SHARE 以获得服务资格和权重加成 |

### 协议与流程

| 术语 | 英文 | 定义 |
|------|------|------|
| **API 请求** | API Request | Consumer 发起的 LLM API 调用请求 |
| **API 响应** | API Response | Provider 返回的 LLM API 响应 |
| **结算** | Settlement | 记录用量并铸造 SHARE Token 的过程 |
| **用量记录** | Usage Record | 单次 API 调用的详细记录，包含 tokens、费用、铸造量 |

### 数据与格式

| 术语 | 英文 | 定义 |
|------|------|------|
| **LLM Token** | LLM Token | 大语言模型的 token 单位（输入+输出） |
| **Request ID** | Request ID | API 请求的唯一标识符，UUID v4 格式 |
| **Message Type** | Message Type | 消息类型，如 `api_request`、`api_response`、`error` |

---

## 版本兼容性

### 当前版本

- **协议版本**: 1.0
- **API 版本**: v1
- **Schema 版本**: draft-07

### 兼容性策略

| 版本变更类型 | 兼容性 | 描述 |
|--------------|--------|------|
| **补丁版本** (1.0.x) | 向后兼容 | Bug 修复、文档更新 |
| **次版本** (1.x.0) | 向后兼容 | 新功能、可选字段添加 |
| **主版本** (x.0.0) | 不保证兼容 | 架构变更、破坏性修改 |

### 版本协商

客户端应在请求中包含版本号：

```json
{
  "version": "1.0",
  "message_type": "api_request",
  ...
}
```

服务端应验证版本兼容性，不兼容时返回错误码 `1005`。

---

## 规范范围

### v1.0 包含

- ✅ 协议规范文档
- ✅ JSON Schema 数据模式
- ✅ 架构设计文档
- ✅ API 规范（OpenAI 兼容）

### v1.0 不包含（未来版本）

- ❌ Protobuf 定义文件
- ❌ 智能合约实现代码
- ❌ SDK 参考实现
- ❌ Provider Node 参考实现
- ❌ Consumer Client 参考实现
- ❌ 链上验证计量证明
- ❌ 跨链功能
- ❌ 隐私推理功能

---

## 引用规范

### JSON Schema

所有 JSON Schema 文件位于 `/schemas/` 目录：

- [request.schema.json](../../schemas/request.schema.json)
- [response.schema.json](../../schemas/response.schema.json)
- [usage.schema.json](../../schemas/usage.schema.json)
- [provider.schema.json](../../schemas/provider.schema.json)

### 规范引用

在其他文档中引用本规范时，请使用以下格式：

```
LLM Share Protocol v1.0
https://github.com/token-is-token/protocol/tree/main/specs/v1.0/
```

---

## 变更日志

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2025-02-20 | 1.0.0 | 初始版本发布 |

---

## 联系与贡献

- **GitHub**: [github.com/token-is-token/protocol](https://github.com/token-is-token/protocol)
- **Issues**: 规范问题请提交 GitHub Issue
- **贡献**: 参见 [CONTRIBUTING.md](../../CONTRIBUTING.md)

---

<div align="center">

**LLM Share Protocol v1.0**  
*Token（LLM）即 Token（ERC20）*

</div>
