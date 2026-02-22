# LLM Share Protocol - 核心协议规范

**版本**: 1.0  
**状态**: Stable  
**最后更新**: 2025年2月

---

## 目录

1. [协议概述](#1-协议概述)
2. [系统架构](#2-系统架构)
3. [参与者角色](#3-参与者角色)
4. [核心流程](#4-核心流程)
5. [消息格式](#5-消息格式)
6. [状态机](#6-状态机)
7. [错误处理](#7-错误处理)
8. [版本兼容性](#8-版本兼容性)

---

## 1. 协议概述

### 1.1 协议名称

**LLM Share Protocol** - 去中心化 LLM API 分享网络协议

### 1.2 版本信息

| 属性 | 值 |
|------|-----|
| 协议版本 | 1.0 |
| API 版本 | v1 |
| Schema 版本 | draft-07 |

### 1.3 设计目标

1. **去中心化** - 无单点故障，抗审查
2. **开放性** - 任何人都可以成为 Provider 或 Consumer
3. **激励相容** - 通过 Token 激励促进资源共享
4. **兼容性** - 与 OpenAI API 完全兼容
5. **可扩展** - 支持多种 LLM 模型和服务商

### 1.4 设计原则

- **简洁性** - 协议设计尽量简单，易于实现
- **安全性** - 所有通信加密，经济激励防作恶
- **可靠性** - 心跳机制、故障转移、重试策略
- **透明性** - 所有交易和用量记录链上可查

### 1.5 协议层次结构

```
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│                    (OpenAI Compatible API)                   │
├─────────────────────────────────────────────────────────────┤
│                      Protocol Layer                          │
│           (Request/Response, Settlement, Staking)           │
├─────────────────────────────────────────────────────────────┤
│                      Network Layer                           │
│              (libp2p, DHT, GossipSub)                       │
├─────────────────────────────────────────────────────────────┤
│                      Blockchain Layer                        │
│             (Optional: 0G Chain, ERC20)                      │
└─────────────────────────────────────────────────────────────┘
```

### 1.6 核心概念

| 概念 | 定义 |
|------|------|
| **Provider** | 分享 LLM API 配额的节点 |
| **Consumer** | 使用 LLM API 服务的客户端 |
| **Relay Node** | 协助 NAT 穿透和消息路由的节点 |
| **SHARE Token** | 协议原生代币，用于支付和激励 |
| **铸造** | 根据用量生成 SHARE Token 的过程 |
| **质押** | Provider 锁定 Token 以获得服务资格 |

---

## 2. 系统架构

### 2.1 架构总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LLM Share Network                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│    ┌──────────────┐     ┌──────────────┐     ┌──────────────┐              │
│    │   Consumer   │     │   Consumer   │     │   Consumer   │              │
│    │   Client A   │     │   Client B   │     │   Client C   │              │
│    └──────┬───────┘     └──────┬───────┘     └──────┬───────┘              │
│           │                    │                    │                       │
│           └────────────────────┼────────────────────┘                       │
│                                │                                            │
│                                ▼                                            │
│    ┌───────────────────────────────────────────────────────────────┐       │
│    │                        P2P Network                              │       │
│    │                    (libp2p + DHT + GossipSub)                  │       │
│    │                                                                │       │
│    │    ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │       │
│    │    │ Bootstrap│  │  Relay   │  │  Relay   │  │  Relay   │   │       │
│    │    │   Node   │  │  Node 1  │  │  Node 2  │  │  Node 3  │   │       │
│    │    └──────────┘  └──────────┘  └──────────┘  └──────────┘   │       │
│    └───────────────────────────────────────────────────────────────┘       │
│                                │                                            │
│           ┌────────────────────┼────────────────────┐                       │
│           │                    │                    │                       │
│           ▼                    ▼                    ▼                       │
│    ┌──────────────┐     ┌──────────────┐     ┌──────────────┐              │
│    │   Provider   │     │   Provider   │     │   Provider   │              │
│    │   Node A     │     │   Node B     │     │   Node C     │              │
│    │ (Claude API) │     │  (GPT-4 API) │     │(Gemini API)  │              │
│    └──────┬───────┘     └──────┬───────┘     └──────┬───────┘              │
│           │                    │                    │                       │
│           ▼                    ▼                    ▼                       │
│    ┌──────────────┐     ┌──────────────┐     ┌──────────────┐              │
│    │   LLM API    │     │   LLM API    │     │   LLM API    │              │
│    │  (Anthropic) │     │   (OpenAI)   │     │   (Google)   │              │
│    └──────────────┘     └──────────────┘     └──────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Blockchain Layer (Optional)                          │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                    │
│  │ SHARE Token   │  │ Staking       │  │ Settlement    │                    │
│  │  (ERC20)      │  │ Contract      │  │ Contract      │                    │
│  └───────────────┘  └───────────────┘  └───────────────┘                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 组件说明

| 组件 | 职责 | 技术栈 |
|------|------|--------|
| **Consumer Client** | 发起 API 请求，支付 SHARE | 任意客户端 |
| **P2P Network** | 节点发现、消息路由、NAT 穿透 | libp2p |
| **Provider Node** | 处理 API 请求，赚取 SHARE | Go/Rust/Node.js |
| **Relay Node** | 中继消息，协助 NAT 穿透 | Go/Rust |
| **Bootstrap Node** | 引导新节点加入网络 | Go/Rust |
| **Blockchain Layer** | Token 发行、质押、结算（可选） | EVM |

### 2.3 数据流概览

```
Consumer ──(1) Request──> P2P Network ──(2) Route──> Provider
    │                                                     │
    │                                                     │
    │<────(5) Response───────────────────────────(3) LLM Call
    │                                                     │
    │<────(6) Minted SHARE ──────────────────(4) Settlement
```

---

## 3. 参与者角色

### 3.1 Provider（供给方）

#### 3.1.1 定义

Provider 是分享 LLM API 配额的网络节点，通过运行 Provider Node 软件参与网络。

#### 3.1.2 职责

- 持有有效的 LLM API 密钥（如 OpenAI、Anthropic）
- 处理来自 Consumer 的 API 请求
- 转发请求到 LLM 服务商
- 返回响应给 Consumer
- 维护服务质量和可用性

#### 3.1.3 加入流程

```
1. 下载并安装 Provider Node 软件
2. 生成或导入钱包私钥
3. 配置 LLM API 密钥
4. 设置服务参数（支持的模型、定价等）
5. 质押最低要求的 SHARE Token
6. 连接到 P2P 网络
7. 在 DHT 注册服务信息
8. 开始接收请求
```

#### 3.1.4 质押要求

| 等级 | 最低质押 | 权益 |
|------|----------|------|
| 基础 | 1,000 SHARE | 参与挖矿，基础权重 |
| 认证 | 10,000 SHARE | 1.5x 权重，认证标识 |
| 高级 | 100,000 SHARE | 2x 权重，优先推荐 |
| 企业 | 1,000,000 SHARE | 3x 权重，专属支持 |

#### 3.1.5 服务质量标准

| 指标 | 最低要求 | 推荐值 |
|------|----------|--------|
| 可用性 | 95% | 99.9% |
| 响应时间 | < 5s | < 2s |
| 成功率 | 90% | 99% |
| 心跳频率 | 每 60s | 每 30s |

### 3.2 Consumer（消费者）

#### 3.2.1 定义

Consumer 是使用 LLM API 服务的客户端，可以是个人用户、企业或应用。

#### 3.2.2 职责

- 持有足够的 SHARE Token 余额
- 构建符合规范的 API 请求
- 验证响应签名
- 处理错误和重试

#### 3.2.3 使用流程

```
1. 获取钱包和 SHARE Token
2. 选择 API 端点（直连或通过 Relay）
3. 构建请求并签名
4. 发送请求
5. 接收并验证响应
6. 确认用量和费用
```

#### 3.2.4 支付机制

- **预付费模式**: 余额充足时直接扣款
- **质押折扣**: 质押 SHARE 可获得折扣
- **批量结算**: 高频用户可申请批量结算

### 3.3 Relay Node（中继节点）

#### 3.3.1 定义

Relay Node 是协助网络通信的节点，主要用于 NAT 穿透和消息转发。

#### 3.3.2 职责

- 为 NAT 后的节点提供中继服务
- 转发 API 请求和响应
- 维护路由信息
- 收集中继费用（可选）

#### 3.3.3 要求

- 公网 IP 地址
- 高带宽连接
- 高可用性（99%+）
- 运行稳定的中继软件

---

## 4. 核心流程

### 4.1 Provider 注册流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Provider Registration Flow                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Provider Node                           Network                             │
│       │                                    │                                 │
│       │  1. Generate/Import Wallet         │                                 │
│       │─────────────────────────────────>  │                                 │
│       │                                    │                                 │
│       │  2. Configure API Keys             │                                 │
│       │─────────────────────────────────>  │                                 │
│       │                                    │                                 │
│       │  3. Stake SHARE Token              │                                 │
│       │───────────────────────────────────>│ Blockchain Layer                │
│       │<───────────────────────────────────│ (Optional: Confirm tx)          │
│       │                                    │                                 │
│       │  4. Connect to P2P Network         │                                 │
│       │───────────────────────────────────>│ Bootstrap Nodes                 │
│       │<───────────────────────────────────│ (Peer list)                     │
│       │                                    │                                 │
│       │  5. Register in DHT                │                                 │
│       │───────────────────────────────────>│ DHT                             │
│       │   (ProviderRecord)                 │                                 │
│       │                                    │                                 │
│       │  6. Announce via GossipSub         │                                 │
│       │───────────────────────────────────>│ llm-share.providers             │
│       │                                    │                                 │
│       │  7. Start Heartbeat                │                                 │
│       │───────────────────────────────────>│ llm-share.heartbeat             │
│       │                                    │                                 │
│       │                    ✅ Ready to serve requests                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 API 调用流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            API Request Flow                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Consumer          P2P Network         Provider           LLM Service       │
│     │                   │                  │                    │            │
│     │ 1. Build Request  │                  │                    │            │
│     │   + Sign          │                  │                    │            │
│     │                   │                  │                    │            │
│     │ 2. Publish        │                  │                    │            │
│     │──────────────────>│                  │                    │            │
│     │   (GossipSub)     │                  │                    │            │
│     │                   │                  │                    │            │
│     │                   │ 3. Route to      │                    │            │
│     │                   │   Provider       │                    │            │
│     │                   │─────────────────>│                    │            │
│     │                   │                  │                    │            │
│     │                   │                  │ 4. Call LLM API    │            │
│     │                   │                  │───────────────────>│            │
│     │                   │                  │                    │            │
│     │                   │                  │ 5. Response        │            │
│     │                   │                  │<───────────────────│            │
│     │                   │                  │                    │            │
│     │ 6. Response       │                  │                    │            │
│     │<──────────────────│<─────────────────│                    │            │
│     │   + Settlement    │                  │                    │            │
│     │                   │                  │                    │            │
│     │                   │                  │                    │            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.3 结算流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Settlement Flow                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Provider               Relay              Blockchain Layer                  │
│     │                    │                    (Optional)                        │
│     │ 1. Calculate Usage │                    │                               │
│     │    (tokens, cost)  │                    │                               │
│     │                    │                    │                               │
│     │ 2. Build Settlement│                    │                               │
│     │    Transaction     │                    │                               │
│     │                    │                    │                               │
│     │ 3. Submit to Chain │                    │                               │
│     │────────────────────────────────────────>│                               │
│     │                    │                    │                               │
│     │                    │                    │ 4. Mint SHARE                 │
│     │                    │                    │    (85% Provider)             │
│     │                    │                    │    (10% Treasury)             │
│     │                    │                    │    (5% Liquidity)             │
│     │                    │                    │                               │
│     │ 5. Confirm Tx      │                    │                               │
│     │<────────────────────────────────────────│                               │
│     │                    │                    │                               │
│     │                    │                    │                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.4 流程时序

| 阶段 | 操作 | 超时 | 重试 |
|------|------|------|------|
| 请求路由 | DHT 查找 → Provider 选择 | 5s | 3 次 |
| 请求处理 | Provider 接收 → LLM 调用 | 30s | 1 次 |
| 响应返回 | Provider → Consumer | 10s | 2 次 |
| 链上结算 | 提交交易 → 确认 | 60s | 3 次 |

---

## 5. 消息格式

### 5.1 请求消息

```json
{
  "version": "1.0",
  "message_type": "api_request",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1708412400,
  "consumer": {
    "address": "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
    "signature": "0x..."
  },
  "payload": {
    "model": "claude-3-opus",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello!"}
    ],
    "max_tokens": 100,
    "temperature": 0.7,
    "stream": false
  }
}
```

### 5.2 响应消息

```json
{
  "version": "1.0",
  "message_type": "api_response",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1708412405,
  "provider": {
    "address": "0x1234567890abcdef1234567890abcdef12345678",
    "node_id": "12D3KooWG8..."
  },
  "payload": {
    "id": "chatcmpl-xxx",
    "object": "chat.completion",
    "created": 1708412405,
    "model": "claude-3-opus",
    "choices": [{
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I help you today?"
      },
      "finish_reason": "stop"
    }],
    "usage": {
      "prompt_tokens": 20,
      "completion_tokens": 10,
      "total_tokens": 30
    }
  },
  "settlement": {
    "tx_hash": "0x...",
    "share_minted": "0.03"
  }
}
```

### 5.3 流式响应 (SSE)

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{"content":"Hello"},"index":0}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{"content":"!"},"index":0}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{},"finish_reason":"stop","index":0}]}

data: [DONE]
```

### 5.4 错误消息

```json
{
  "version": "1.0",
  "message_type": "error",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1708412405,
  "error": {
    "code": 1001,
    "message": "Invalid request format",
    "details": {
      "field": "payload.messages",
      "reason": "messages array is empty"
    }
  }
}
```

---

## 6. 状态机

### 6.1 Provider 状态机

```
                    ┌─────────────────┐
                    │     Offline     │
                    └────────┬────────┘
                             │ start()
                             ▼
                    ┌─────────────────┐
              ┌─────│    Starting     │─────┐
              │     └────────┬────────┘     │
         error│              │ ready        │stake_insufficient
              │              ▼              │
              │     ┌─────────────────┐     │
              └────>│     Active      │<────┘
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │    Busy     │ │  Degraded   │ │  Suspended  │
     │ (high load) │ │ (issues)    │ │ (penalty)   │
     └─────────────┘ └─────────────┘ └─────────────┘
              │              │              │
              └──────────────┼──────────────┘
                             │ stop()
                             ▼
                    ┌─────────────────┐
                    │     Offline     │
                    └─────────────────┘
```

#### 状态说明

| 状态 | 描述 | 触发条件 |
|------|------|----------|
| Offline | 节点未运行 | 初始状态 / 手动停止 |
| Starting | 启动中 | start() 调用 |
| Active | 正常服务 | 质押充足 + 网络连接 |
| Busy | 高负载 | 负载 > 80% |
| Degraded | 服务降级 | 错误率高 / 网络问题 |
| Suspended | 暂停服务 | 质押不足 / 惩罚 |

### 6.2 Consumer 状态机

```
         ┌─────────────────┐
         │   Disconnected  │
         └────────┬────────┘
                  │ connect()
                  ▼
         ┌─────────────────┐
   ┌────>│   Connected     │<────┐
   │     └────────┬────────┘     │
   │              │              │
   │     ┌────────┴────────┐     │
   │     │                 │     │
   │     ▼                 ▼     │
   │ ┌─────────────┐ ┌─────────────┐
   │ │   Idle      │ │   Active    │
   │ │             │ │ (requesting)│
   │ └─────────────┘ └─────────────┘
   │     │                 │       │
   │     │ timeout         │ done  │
   └─────┴─────────────────┴───────┘
```

---

## 7. 错误处理

### 7.1 错误码表

| 错误码 | 名称 | 描述 | HTTP 状态 | 处理方式 |
|--------|------|------|-----------|----------|
| **1xxx** | **请求错误** | 客户端发起的请求存在问题 | | |
| 1000 | REQUEST_GENERIC_ERROR | 通用请求错误 | 400 | 返回错误，不收费 |
| 1001 | INVALID_REQUEST | 无效请求格式 | 400 | 返回错误，不收费 |
| 1002 | INVALID_SIGNATURE | 签名验证失败 | 401 | 返回错误，不收费 |
| 1003 | INSUFFICIENT_BALANCE | 余额不足 | 402 | 提示充值 |
| 1004 | MODEL_NOT_FOUND | 模型不存在 | 404 | 返回可用模型列表 |
| 1005 | VERSION_MISMATCH | 版本不兼容 | 400 | 返回支持的版本 |
| **2xxx** | **Provider 错误** | Provider 节点在处理请求时发生错误 | | |
| 2000 | PROVIDER_GENERIC_ERROR | Provider 通用错误 | 500 | 重试其他 Provider |
| 2001 | PROVIDER_UNAVAILABLE | Provider 不可用 | 503 | 重试其他 Provider |
| 2002 | PROVIDER_BUSY | Provider 繁忙 | 503 | 重试其他 Provider |
| 2003 | PROVIDER_TIMEOUT | Provider 超时 | 504 | 重试，记录 Provider |
| 2004 | PROVIDER_ERROR | Provider 内部错误 | 500 | 重试其他 Provider |
| **3xxx** | **LLM 服务错误** | 后端 LLM 模型服务返回的错误 | | |
| 3000 | LLM_GENERIC_ERROR | LLM 服务通用错误 | 500 | 返回错误，不收费 |
| 3001 | LLM_API_ERROR | LLM API 调用失败 | 500 | 返回错误，不收费 |
| 3002 | LLM_RATE_LIMIT | LLM 速率限制 | 429 | 等待后重试 |
| 3003 | LLM_CONTENT_FILTER | 内容过滤触发 | 400 | 返回过滤原因 |
| **4xxx** | **结算错误** | 支付、质押或惩罚相关的结算错误 | | |
| 4000 | SETTLEMENT_GENERIC_ERROR | 结算通用错误 | 500 | 记录日志，稍后重试 |
| 4001 | SETTLEMENT_FAILED | 链上结算失败 | 500 | 记录日志，稍后重试 |
| 4002 | STAKING_INSUFFICIENT | 质押不足 | 403 | 提示增加质押 |
| 4003 | PENALTY_APPLIED | 已应用惩罚 | 403 | 返回惩罚详情 |
| **5xxx** | **网络错误** | P2P 网络或连接层面的错误 | | |
| 5000 | NETWORK_GENERIC_ERROR | 网络通用错误 | 503 | 重试连接 |
| 5001 | NETWORK_ERROR | 网络连接失败 | 503 | 重试连接 |
| 5002 | DHT_ERROR | DHT 查询失败 | 503 | 重试查询 |
| 5003 | RELAY_ERROR | Relay 连接失败 | 503 | 尝试直连或其他 Relay |

### 7.2 错误响应格式

```json
{
  "error": {
    "code": 1001,
    "name": "INVALID_REQUEST",
    "message": "The request format is invalid",
    "details": {
      "field": "payload.messages",
      "reason": "messages array cannot be empty"
    },
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": 1708412405,
    "retry_after": null,
    "documentation_url": null
  }
}
```

### 7.3 重试策略

| 错误类型 | 重试 | 最大重试 | 退避策略 |
|----------|------|----------|----------|
| 1xxx (请求错误) | 否 | 0 | - |
| 2xxx (Provider 错误) | 是 | 3 | 指数退避 (1s, 2s, 4s) |
| 3xxx (LLM 错误) | 视情况 | 2 | 线性退避 (5s) |
| 4xxx (结算错误) | 是 | 3 | 指数退避 (30s, 60s, 120s) |
| 5xxx (网络错误) | 是 | 5 | 指数退避 (1s, 2s, 4s, 8s, 16s) |

---

## 8. 版本兼容性

### 8.1 版本号格式

使用语义化版本号：`MAJOR.MINOR.PATCH`

- **MAJOR**: 不兼容的 API 变更
- **MINOR**: 向后兼容的功能新增
- **PATCH**: 向后兼容的问题修复

### 8.2 向后兼容策略

| 变更类型 | 兼容性 | 示例 |
|----------|--------|------|
| 添加可选字段 | ✅ 兼容 | 新增 `metadata` 字段 |
| 添加新端点 | ✅ 兼容 | 新增 `/v1/fine-tuning` |
| 添加新错误码 | ✅ 兼容 | 新增 1006 错误 |
| 修改必填字段 | ❌ 不兼容 | 删除 `model` 字段 |
| 修改响应格式 | ❌ 不兼容 | 重命名 `choices` |

### 8.3 版本协商

客户端在请求中指定版本：

```json
{
  "version": "1.0",
  ...
}
```

服务端响应中包含版本：

```json
{
  "version": "1.0",
  ...
}
```

### 8.4 弃用计划

| 功能 | 弃用版本 | 移除版本 | 替代方案 |
|------|----------|----------|----------|
| - | - | - | - |

（v1.0 无弃用计划）

---

## 附录

### A. 参考文档

- [API 规范](./api-spec.md)
- [P2P 网络规范](./p2p-spec.md)
- [代币经济规范](./tokenomics-spec.md)
- [数据格式规范](./data-formats.md)

### B. JSON Schema 引用

所有消息格式的 JSON Schema 定义在 `/schemas/` 目录：

- [request.schema.json](../../schemas/request.schema.json)
- [response.schema.json](../../schemas/response.schema.json)

### C. 变更历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0.0 | 2025-02 | 初始版本 |

---

<div align="center">

**LLM Share Protocol v1.0**  
*Token（LLM）即 Token（ERC20）*

</div>
