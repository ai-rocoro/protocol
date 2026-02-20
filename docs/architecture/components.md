# 组件说明

本文档详细描述 LLM Share Network 的各个组件及其职责。

---

## 组件总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LLM Share Network 组件                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        客户端层 (Client Layer)                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │  Web App    │  │  CLI Tool   │  │  SDK        │  │  Mobile App │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        节点层 (Node Layer)                           │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │  Provider   │  │  Consumer   │  │   Relay     │  │  Bootstrap  │ │   │
│  │  │    Node     │  │    Node     │  │    Node     │  │    Node     │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        网络层 (Network Layer)                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │   libp2p    │  │ Kademlia    │  │  GossipSub  │  │  AutoNAT    │ │   │
│  │  │   Stack     │  │    DHT      │  │  Protocol   │  │  Protocol   │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        区块链层 (Blockchain Layer - 可选)            │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │ SHARE Token │  │   Staking   │  │ Settlement  │  │ Governance  │ │   │
│  │  │  Contract   │  │  Contract   │  │  Contract   │  │  Contract   │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Provider Node

### 职责
- 持有 LLM API 密钥
- 处理来自 Consumer 的 API 请求
- 转发请求到 LLM 服务商
- 返回响应给 Consumer
- 记录用量并触发结算

### 接口

| 接口 | 类型 | 描述 |
|------|------|------|
| `/llm-share/1.0.0` | libp2p | P2P 协议接口 |
| `POST /v1/chat/completions` | HTTP | API 端点 |
| `POST /v1/completions` | HTTP | API 端点 |
| `POST /v1/embeddings` | HTTP | API 端点 |

### 配置

```yaml
provider:
  wallet:
    private_key: "..." # 或通过环境变量
  api_keys:
    openai: "sk-..."
    anthropic: "sk-ant-..."
  supported_models:
    - claude-3-opus
    - gpt-4-turbo
  capacity:
    max_requests_per_minute: 100
    max_tokens_per_minute: 100000
  pricing:
    markup: 1.1
  staking:
    minimum_tier: basic
```

---

## 2. Consumer Client

### 职责
- 构建和签名 API 请求
- 发送请求到 Provider
- 接收和验证响应
- 管理本地余额

### 接口

| 接口 | 类型 | 描述 |
|------|------|------|
| SDK | Library | 编程接口 |
| CLI | Command Line | 命令行工具 |
| WebSocket | Network | 实时通信 |

### SDK 使用示例

```python
from llm_share import Client

client = Client(api_key="sk-...")
response = client.chat.completions.create(
    model="claude-3-opus",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

---

## 3. Relay Node

### 职责
- 为 NAT 后的节点提供中继服务
- 转发 P2P 消息
- 维护连接状态

### 配置

```yaml
relay:
  listen_addresses:
    - "/ip4/0.0.0.0/tcp/4001"
    - "/ip4/0.0.0.0/tcp/4002/ws"
  max_circuits: 100
  max_circuit_duration: "2m"
  max_circuit_bytes: 1048576
```

---

## 4. Bootstrap Node

### 职责
- 帮助新节点加入网络
- 提供 DHT 引导信息
- 维护网络健康

### 配置

```yaml
bootstrap:
  identity:
    peer_id: "12D3KooW..."
    private_key: "..."
  listen_addresses:
    - "/ip4/0.0.0.0/tcp/4001"
    - "/dns4/bootstrap.example.com/tcp/443/wss"
```

---

## 5. 智能合约 (可选)

### 5.1 SHARE Token Contract

| 方法 | 描述 |
|------|------|
| `mintByUsage()` | 按用量铸造 |
| `transfer()` | 转账 |
| `approve()` | 授权 |

### 5.2 Staking Contract

| 方法 | 描述 |
|------|------|
| `stake()` | 质押 |
| `unstake()` | 解除质押 |
| `claimRewards()` | 领取奖励 |
| `applyPenalty()` | 应用惩罚 |

### 5.3 Settlement Contract

| 方法 | 描述 |
|------|------|
| `recordUsage()` | 记录用量 |
| `distributeRewards()` | 分配奖励 |
| `getPendingRewards()` | 查询待领取奖励 |

---

## 6. 网络组件

### 6.1 libp2p Stack

| 组件 | 用途 |
|------|------|
| TCP Transport | 基础传输 |
| WebSocket Transport | 浏览器支持 |
| Noise Protocol | 加密通信 |
| Yamux/Mplex | 多路复用 |
| AutoNAT | NAT 检测 |
| Circuit Relay | NAT 穿透 |

### 6.2 DHT (Kademlia)

| 功能 | 描述 |
|------|------|
| Provider 注册 | 存储服务信息 |
| Provider 发现 | 查找服务提供者 |
| 节点发现 | 发现新节点 |
| 内容路由 | 路由消息 |

### 6.3 GossipSub

| 主题 | 用途 |
|------|------|
| `llm-share.providers` | Provider 公告 |
| `llm-share.requests` | API 请求 |
| `llm-share.responses` | API 响应 |
| `llm-share.heartbeat` | 心跳 |

---

## 组件交互

```
Consumer                P2P Network              Provider              0G Chain
    │                       │                       │                      │
    │  1. API Request       │                       │                      │
    │──────────────────────>│                       │                      │
    │                       │                       │                      │
    │                       │  2. Route Request     │                      │
    │                       │──────────────────────>│                      │
    │                       │                       │                      │
    │                       │                       │  3. Call LLM API     │
    │                       │                       │─────────────────────>│
    │                       │                       │     (External)       │
    │                       │                       │                      │
    │                       │                       │  4. Response         │
    │                       │                       │<─────────────────────│
    │                       │                       │                      │
    │                       │  5. API Response      │                      │
    │                       │<──────────────────────│                      │
    │                       │                       │                      │
    │  6. Response          │                       │                      │
    │<──────────────────────│                       │                      │
    │                       │                       │                      │
    │                       │                       │  7. Settlement       │
    │                       │                       │─────────────────────>│
    │                       │                       │                      │
```

---

<div align="center">

**LLM Share Network - 组件说明 v1.0**

</div>
