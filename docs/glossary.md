# 术语表

本文档定义 LLM Share Protocol 中使用的所有术语。这是协议的**单一术语定义来源**。

---

## A

### API Key
用于认证的密钥，允许 Consumer 访问 LLM Share Network 服务。

### AutoNAT
libp2p 协议，用于自动检测节点是否在 NAT 后面。

---

## B

### Basic Tier
最低的 Provider 质押等级，需要 1,000 SHARE 质押。

### Bootstrap Node
引导节点，帮助新节点加入 P2P 网络，提供初始节点列表。

### Busy
Provider 状态之一，表示当前负载超过 80%。

---

## C

### Chat Completion
对话补全 API，与 OpenAI Chat API 兼容，用于多轮对话场景。

### Circuit Relay
libp2p 的 NAT 穿透机制，允许 NAT 后的节点通过中继节点通信。

### Consumer
消费者，使用 LLM API 服务的客户端，通过支付 SHARE Token 获取服务。

### Consumer Client
消费者客户端，Consumer 使用的软件，用于发起 API 请求。

---

## D

### DHT (Distributed Hash Table)
分布式哈希表，用于节点发现和 Provider 注册。LLM Share Network 使用 Kademlia DHT。

### Dynamic Minting
动态发行，按实际 LLM Token 消耗量铸造 SHARE Token 的机制。

---

## E

### Embedding
向量嵌入 API，将文本转换为向量表示。

### Enterprise Tier
最高的 Provider 质押等级，需要 1,000,000 SHARE 质押，享受 3x 权重。

---

## F

### Finish Reason
完成原因，表示 API 响应为何结束（如 `stop`、`length`、`content_filter`）。

---

## G

### GossipSub
libp2p 的消息传播协议，用于广播 Provider 公告、API 请求等消息。

### Governance
治理，SHARE 持有者参与协议决策的机制。

---

## H

### Heartbeat
心跳，节点定期发送的状态消息，用于表明节点在线。

---

## I

### Inactive
Provider 状态之一，表示节点离线或未提供服务。

---

## K

### Kademlia
DHT 算法，LLM Share Network 用于节点发现和 Provider 注册。

---

## L

### Liquidity
流动性激励，5% 的铸造量用于激励 DEX 流动性提供者。

### LLM (Large Language Model)
大语言模型，如 Claude、GPT、Gemini 等。

### LLM Token
LLM 处理的文本单位，包括输入 tokens 和输出 tokens。

---

## M

### Market Coefficient
市场系数，根据供需动态调整 API 价格的参数（0.8-1.5）。

### Message Type
消息类型，如 `api_request`、`api_response`、`error`、`heartbeat`。

### Minting Coefficient
铸造系数，每个 LLM 模型的 SHARE 产出率，单位为 SHARE/1K tokens。

---

## N

### NAT (Network Address Translation)
网络地址转换，导致节点无法直接被外部访问的技术。

### NAT Traversal
NAT 穿透，允许 NAT 后的节点与其他节点通信的技术。

### Noise Protocol
加密协议，用于 libp2p 节点之间的安全通信。

---

## O

### 0G Chain
LLM Share Network 使用的底层区块链实现之一（可选），EVM 兼容，高性能低成本。

### 可选区块链层
协议设计的抽象层，允许协议在不同的区块链（如 0G Chain、Ethereum L2 等）上运行，或者在完全无链的环境下运行。区块链层主要用于处理质押、结算和治理，但不是协议核心 P2P 通信的必需组件。

---

## P

### P2P (Peer-to-Peer)
点对点网络，LLM Share Network 的核心网络架构。

### Peer ID
libp2p 节点的唯一标识符，基于 Ed25519 密钥对生成。

### Premium Tier
高级 Provider 质押等级，需要 100,000 SHARE 质押，享受 2x 权重。

### Provider
提供者，分享 LLM API 配额的节点，通过服务赚取 SHARE Token。

### Provider Node
提供者节点，Provider 运行的软件，用于处理 API 请求。

### Provider Record
Provider 记录，存储在 DHT 中的 Provider 信息，包括支持的模型、容量、信誉等。

---

## R

### Relay Node
中继节点，为 NAT 后的节点提供消息中继服务。

### Request ID
请求 ID，UUID v4 格式的唯一标识符，用于追踪请求。

### Reputation Score
信誉评分，基于 Provider 服务质量计算的评分（0-100）。

---

## S

### Settlement
结算，记录用量并铸造/分配 SHARE Token 的过程。

### SHARE Token
LLM Share Network 的原生 ERC20 代币，用于支付、质押和治理。

### Staking
质押，锁定 SHARE Token 以获得 Provider 资格或折扣。

### SSE (Server-Sent Events)
服务器推送事件，用于流式 API 响应的数据格式。

### Stream Chunk
流式数据块，流式响应中的单个数据单元。

---

## T

### Tier
质押等级，包括 Basic、Verified、Premium、Enterprise 四个等级。

### Tokenomics
代币经济学，SHARE Token 的发行、分配和激励机制。

### Treasury
协议国库，10% 的铸造量用于生态发展、运营、市场等。

---

## U

### Usage Record
用量记录，单次 API 调用的详细记录，包含 tokens、费用、铸造量等。

---

## V

### Verified Tier
认证 Provider 质押等级，需要 10,000 SHARE 质押，享受 1.5x 权重。

### Version
协议版本，当前为 1.0。

---

## W

### WebSocket
双向通信协议，支持实时 API 交互。

### Weight Multiplier
权重倍数，根据质押等级决定 Provider 收益倍数（1x-3x）。

---

## 缩写对照表

| 缩写 | 全称 |
|------|------|
| API | Application Programming Interface |
| DHT | Distributed Hash Table |
| EVM | Ethereum Virtual Machine |
| JSON | JavaScript Object Notation |
| LLM | Large Language Model |
| NAT | Network Address Translation |
| P2P | Peer-to-Peer |
| SDK | Software Development Kit |
| SSE | Server-Sent Events |
| UUID | Universally Unique Identifier |

---

<div align="center">

**LLM Share Protocol - 术语表 v1.0**

</div>
