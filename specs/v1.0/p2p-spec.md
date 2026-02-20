# LLM Share Protocol - P2P 网络规范

**版本**: 1.0  
**状态**: Stable  
**最后更新**: 2025年2月

---

## 目录

1. [P2P 网络概述](#1-p2p-网络概述)
2. [网络架构](#2-网络架构)
3. [节点类型](#3-节点类型)
4. [节点身份](#4-节点身份)
5. [DHT (Kademlia)](#5-dht-kademlia)
6. [GossipSub 协议](#6-gossipsub-协议)
7. [请求路由](#7-请求路由)
8. [NAT 穿透](#8-nat-穿透)
9. [安全通信](#9-安全通信)
10. [网络发现](#10-网络发现)
11. [心跳机制](#11-心跳机制)
12. [故障处理](#12-故障处理)

---

## 1. P2P 网络概述

### 1.1 网络特性

| 属性 | 值 |
|------|-----|
| 网络类型 | 结构化 P2P 网络 |
| 底层协议 | libp2p |
| 拓扑结构 | 混合式 (DHT + Gossip) |
| 节点数量 | 无上限 |
| 加密通信 | Noise Protocol |

### 1.2 设计目标

1. **去中心化** - 无单点故障，无中心服务器
2. **可扩展** - 支持数万节点同时在线
3. **抗审查** - 无需信任第三方
4. **低延迟** - 优化的路由算法
5. **安全** - 端到端加密

### 1.3 技术栈

| 组件 | 技术选型 |
|------|----------|
| P2P 框架 | libp2p |
| DHT | Kademlia |
| 消息传播 | GossipSub |
| 加密 | Noise Protocol |
| 传输 | TCP, WebSocket, QUIC |

---

## 2. 网络架构

### 2.1 架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LLM Share P2P Network                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                           ┌─────────────────┐                               │
│                           │  Bootstrap      │                               │
│                           │  Nodes (5-10)   │                               │
│                           └────────┬────────┘                               │
│                                    │                                         │
│     ┌──────────────────────────────┼──────────────────────────────┐         │
│     │                              │                              │         │
│     │        ┌─────────────────────┴─────────────────────┐        │         │
│     │        │              DHT Layer (Kademlia)          │        │         │
│     │        │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ │        │         │
│     │        │  │ KB1 │ │ KB2 │ │ KB3 │ │ ... │ │ KBn │ │        │         │
│     │        │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ │        │         │
│     │        └───────────────────────────────────────────┘        │         │
│     │                              │                              │         │
│     │        ┌─────────────────────┴─────────────────────┐        │         │
│     │        │           GossipSub Layer                  │        │         │
│     │        │  ┌───────────────────────────────────────┐│        │         │
│     │        │  │ llm-share.providers  │llm-share.req   ││        │         │
│     │        │  │ llm-share.responses  │llm-share.heart ││        │         │
│     │        │  └───────────────────────────────────────┘│        │         │
│     │        └───────────────────────────────────────────┘        │         │
│     │                              │                              │         │
│     └──────────────────────────────┼──────────────────────────────┘         │
│                                    │                                         │
│     ┌──────────────────────────────┼──────────────────────────────┐         │
│     │                              │                              │         │
│     ▼                              ▼                              ▼         │
│ ┌────────────┐             ┌────────────┐             ┌────────────┐        │
│ │  Provider  │             │  Consumer  │             │   Relay    │        │
│ │   Nodes    │             │   Nodes    │             │   Nodes    │        │
│ └────────────┘             └────────────┘             └────────────┘        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 网络层次

| 层次 | 职责 | 协议 |
|------|------|------|
| 应用层 | API 请求/响应处理 | LLM Share Protocol |
| 路由层 | 消息传播、请求路由 | GossipSub |
| 发现层 | 节点发现、Provider 注册 | Kademlia DHT |
| 传输层 | 安全通信、NAT 穿透 | libp2p |
| 网络层 | 数据传输 | TCP/WebSocket/QUIC |

---

## 3. 节点类型

### 3.1 Bootstrap Node（引导节点）

#### 职责
- 帮助新节点加入网络
- 提供 DHT 引导信息
- 维护网络健康

#### 配置要求

| 参数 | 值 |
|------|-----|
| 数量 | 5-10 个 |
| 位置 | 全球多区域分布 |
| 网络 | 固定公网 IP |
| 可用性 | 99.9%+ |
| 带宽 | 100 Mbps+ |

#### 已知引导节点

```
/dns4/bootstrap1.example.com/tcp/443/wss/p2p/12D3KooW...
/dns4/bootstrap2.example.com/tcp/443/wss/p2p/12D3KooW...
/dns4/bootstrap3.example.com/tcp/443/wss/p2p/12D3KooW...
/dns4/bootstrap4.example.com/tcp/443/wss/p2p/12D3KooW...
/dns4/bootstrap5.example.com/tcp/443/wss/p2p/12D3KooW...
```

### 3.2 Provider Node（提供者节点）

#### 职责
- 提供 LLM API 服务
- 处理 API 请求
- 返回响应
- 参与结算

#### 状态

| 状态 | 描述 | 接收请求 |
|------|------|----------|
| active | 正常服务 | ✅ |
| busy | 高负载 (>80%) | ⚠️ 限流 |
| degraded | 服务降级 | ⚠️ 低优先级 |
| inactive | 离线 | ❌ |

#### 配置

```json
{
  "node_type": "provider",
  "listen_addresses": [
    "/ip4/0.0.0.0/tcp/8080",
    "/ip4/0.0.0.0/tcp/8081/ws"
  ],
  "supported_models": ["claude-3-opus", "gpt-4-turbo"],
  "capacity": {
    "max_requests_per_minute": 100,
    "max_tokens_per_minute": 100000
  }
}
```

### 3.3 Consumer Node（消费者节点）

#### 职责
- 发起 API 请求
- 接收响应
- 管理余额

#### 特点
- 轻量级
- 无需公网 IP
- 可作为浏览器节点

#### 配置

```json
{
  "node_type": "consumer",
  "bootstrap_peers": [
    "/dns4/bootstrap1.example.com/tcp/443/wss/p2p/12D3KooW..."
  ],
  "relay_enabled": true
}
```

### 3.4 Relay Node（中继节点）

#### 职责
- NAT 穿透中继
- 消息转发
- 连接稳定性

#### 要求

| 参数 | 最低要求 |
|------|----------|
| 公网 IP | 必须 |
| 带宽 | 50 Mbps+ |
| 延迟 | < 50ms |
| 可用性 | 99%+ |

---

## 4. 节点身份

### 4.1 Peer ID

#### 格式
libp2p Peer ID，基于 Ed25519 密钥对生成。

#### 生成算法

```
1. 生成 Ed25519 密钥对
2. 计算公钥的 protobuf 编码
3. 对编码后的公钥进行 SHA-256 哈希
4. 使用 multihash 格式编码
5. 使用 base58btc 编码为字符串
```

#### 示例

```
12D3KooWG8fbjYi5hCZw7oM9hvQnBdKzwKkL3f5gP7tQwRvXsYc
```

### 4.2 多地址 (Multiaddr)

#### 格式

```
/<protocol>/<value>/.../p2p/<peer-id>
```

#### 示例

```
# TCP
/ip4/192.168.1.1/tcp/8080/p2p/12D3KooWG8...

# WebSocket
/ip4/203.0.113.1/tcp/8080/ws/p2p/12D3KooWG8...

# WebSocket Secure
/dns4/bootstrap.example.com/tcp/443/wss/p2p/12D3KooWG8...

# QUIC
/ip4/203.0.113.1/udp/8080/quic/p2p/12D3KooWG8...

# Circuit Relay
/ip4/203.0.113.1/tcp/8080/p2p/12D3KooWRelay/p2p-circuit/p2p/12D3KooWTarget
```

### 4.3 地址广播

节点启动时向 DHT 广播自己的地址：

```json
{
  "peer_id": "12D3KooWG8...",
  "addresses": [
    "/ip4/192.168.1.1/tcp/8080/p2p/12D3KooWG8...",
    "/ip4/203.0.113.1/tcp/8080/p2p/12D3KooWG8..."
  ],
  "protocols": ["/llm-share/1.0.0"],
  "timestamp": 1708412400,
  "signature": "0x..."
}
```

---

## 5. DHT (Kademlia)

### 5.1 概述

LLM Share Network 使用 Kademlia DHT 进行：
- 节点发现
- Provider 注册
- 内容寻址

### 5.2 Kademlia 参数

| 参数 | 值 | 说明 |
|------|-----|------|
| K | 20 | 每个 k-bucket 的最大节点数 |
| α | 3 | 并行查找数 |
| 桶数 | 256 | 基于 SHA-256 (256位) |
| 超时 | 5s | DHT 请求超时 |
| 刷新间隔 | 10m | k-bucket 刷新间隔 |

### 5.3 DHT 记录类型

| 记录类型 | Key 格式 | Value | TTL |
|----------|----------|-------|-----|
| Provider | `/llm-share/provider/<model>` | ProviderRecord[] | 1h |
| Node | `/llm-share/node/<peer_id>` | NodeInfo | 24h |
| Routing | `/llm-share/routing/<request_id>` | RoutingInfo | 5m |

### 5.4 Provider 记录

#### 数据结构

```json
{
  "peer_id": "12D3KooWG8...",
  "supported_models": ["claude-3-opus", "gpt-4-turbo"],
  "capacity": {
    "max_requests_per_minute": 100,
    "max_tokens_per_minute": 100000,
    "current_load": 0.5
  },
  "pricing": {
    "markup": 1.1
  },
  "reputation": {
    "score": 98.5,
    "success_rate": 0.995,
    "avg_response_time": 1.2
  },
  "staking": {
    "tier": "verified",
    "amount": "10000.00"
  },
  "timestamp": 1708412400,
  "signature": "0x...",
  "ttl": 3600
}
```

#### 注册流程

```
Provider                                    DHT
   │                                          │
   │  1. Sign ProviderRecord                  │
   │                                          │
   │  2. PUT /llm-share/provider/<model>     │
   │─────────────────────────────────────────>│
   │                                          │
   │  3. ACK                                  │
   │<─────────────────────────────────────────│
   │                                          │
   │  4. Refresh (every 30 min)               │
   │─────────────────────────────────────────>│
```

### 5.5 DHT 查询

```bash
# 查询支持 claude-3-opus 的 Providers
GET /llm-share/provider/claude-3-opus

# 查询节点信息
GET /llm-share/node/12D3KooWG8...
```

---

## 6. GossipSub 协议

### 6.1 概述

GossipSub 用于高效的消息广播，支持：
- Provider 公告
- API 请求广播
- 响应返回
- 心跳消息

### 6.2 主题 (Topics)

| 主题 | 描述 | 订阅者 |
|------|------|--------|
| `llm-share.providers` | Provider 公告/更新 | 所有节点 |
| `llm-share.requests` | API 请求广播 | Providers |
| `llm-share.responses` | API 响应 | Consumers |
| `llm-share.heartbeat` | 心跳消息 | 所有节点 |
| `llm-share.model.<model_name>` | 特定模型请求 | 该模型 Providers |

### 6.3 消息格式

```json
{
  "type": "gossip_message",
  "topic": "llm-share.providers",
  "from": "12D3KooWG8...",
  "seqno": "MTIzNDU2Nzg=",
  "timestamp": 1708412400,
  "signature": "0x...",
  "key": "0x...",
  "data": {
    "event": "provider_announce",
    "provider": {...}
  }
}
```

### 6.4 消息类型

| 事件类型 | 主题 | 描述 |
|----------|------|------|
| `provider_announce` | providers | Provider 上线 |
| `provider_update` | providers | Provider 信息更新 |
| `provider_offline` | providers | Provider 离线 |
| `api_request` | requests | API 请求 |
| `api_response` | responses | API 响应 |
| `heartbeat` | heartbeat | 心跳 |

### 6.5 GossipSub 参数

| 参数 | 值 | 说明 |
|------|-----|------|
| D | 6 | 网格度数 (出) |
| D_low | 4 | 网格度数下限 |
| D_high | 12 | 网格度数上限 |
| D_lazy | 6 | 喷雾连接数 |
| fanout_ttl | 60s | Fanout 状态 TTL |
| gossip_interval | 1s | Gossip 消息间隔 |
| history_length | 5 | 历史记录长度 |
| history_gossip | 3 | Gossip 历史数 |

---

## 7. 请求路由

### 7.1 路由流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Request Routing Flow                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Consumer                         Network                        Provider   │
│     │                               │                               │        │
│     │  1. Build Request             │                               │        │
│     │                               │                               │        │
│     │  2. DHT Lookup: Providers     │                               │        │
│     │──────────────────────────────>│                               │        │
│     │                               │                               │        │
│     │  3. Provider List             │                               │        │
│     │<──────────────────────────────│                               │        │
│     │                               │                               │        │
│     │  4. Select Provider           │                               │        │
│     │     (by score/price/load)     │                               │        │
│     │                               │                               │        │
│     │  5. Direct Connection?        │                               │        │
│     │─────────────────────────────────────────────────────────────>│        │
│     │                               │                               │        │
│     │     If NAT issue:             │                               │        │
│     │  5a. Request via Relay        │                               │        │
│     │──────────────────────────────>│──────────────────────────────>│        │
│     │                               │                               │        │
│     │  6. Response                  │                               │        │
│     │<─────────────────────────────────────────────────────────────│        │
│     │                               │                               │        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Provider 选择策略

#### 权重计算

```
总分 = 响应时间权重 × 30% + 
       成功率权重 × 40% + 
       价格权重 × 20% + 
       信誉权重 × 10%
```

#### 各项权重计算

| 因素 | 计算方式 | 范围 |
|------|----------|------|
| 响应时间 | `1 - (response_time / max_response_time)` | 0-1 |
| 成功率 | `success_rate` | 0-1 |
| 价格 | `1 - (price / max_price)` | 0-1 |
| 信誉 | `reputation_score / 100` | 0-1 |

#### 质押等级加成

| 等级 | 权重倍数 |
|------|----------|
| Basic | 1.0x |
| Verified | 1.5x |
| Premium | 2.0x |
| Enterprise | 3.0x |

### 7.3 负载均衡

```json
{
  "strategy": "weighted_random",
  "filters": {
    "model": "claude-3-opus",
    "max_price": "0.001",
    "min_reputation": 90,
    "max_latency": 2000
  },
  "selection": {
    "method": "weighted_random",
    "weights": {
      "response_time": 0.3,
      "success_rate": 0.4,
      "price": 0.2,
      "reputation": 0.1
    }
  }
}
```

---

## 8. NAT 穿透

### 8.1 方法

| 方法 | 成功率 | 延迟 | 描述 |
|------|--------|------|------|
| 直连 | 高 | 低 | 公网 IP 直接连接 |
| STUN | 中 | 低 | 获取公网地址 |
| TURN | 高 | 中 | 通过中继服务器 |
| AutoNAT | 中 | 低 | 自动检测 NAT 类型 |

### 8.2 连接尝试顺序

```
1. 尝试直连 (使用已知地址)
   └── 成功 → 完成
   └── 失败 → 继续

2. 尝试 STUN 穿透
   └── 成功 → 完成
   └── 失败 → 继续

3. 使用 Circuit Relay
   └── 成功 → 完成
   └── 失败 → 报错

4. 报告连接失败
```

### 8.3 Circuit Relay

#### 协议

```
/libp2p/circuit/relay/0.2.0
```

#### 请求中继

```
Consumer ──[relay connection]──> Relay Node ──[direct connection]──> Provider
```

#### 中继地址格式

```
/p2p/<relay-peer-id>/p2p-circuit/p2p/<target-peer-id>
```

### 8.4 AutoNAT

自动检测节点是否在 NAT 后：

```json
{
  "protocol": "/libp2p/autonat/1.0.0",
  "request": {
    "dial_back": [
      "/ip4/203.0.113.1/tcp/8080"
    ]
  }
}
```

---

## 9. 安全通信

### 9.1 加密协议

| 协议 | 用途 |
|------|------|
| Noise XX | 握手认证 |
| ChaCha20-Poly1305 | 数据加密 |
| BLAKE2s | 哈希 |

### 9.2 Noise Protocol 配置

```
Noise_XX_25519_ChaChaPoly_BLAKE2s
```

### 9.3 握手流程

```
┌──────────────┐                    ┌──────────────┐
│   Initiator  │                    │   Responder  │
└──────┬───────┘                    └──────┬───────┘
       │                                   │
       │  1. e                             │
       │──────────────────────────────────>│
       │                                   │
       │  2. e, ee, s, es                  │
       │<──────────────────────────────────│
       │                                   │
       │  3. s, se                         │
       │──────────────────────────────────>│
       │                                   │
       │  === Encrypted Communication ===  │
       │<─────────────────────────────────>│
```

### 9.4 安全要求

| 要求 | 描述 |
|------|------|
| 前向保密 | 每个会话使用新的临时密钥 |
| 身份认证 | 基于 Peer ID 的双向认证 |
| 完整性 | 所有消息带 MAC |
| 重放保护 | 使用 nonce 和时间戳 |

---

## 10. 网络发现

### 10.1 Bootstrap 发现

通过预设的 Bootstrap 节点加入网络：

```json
{
  "bootstrap_peers": [
    "/dns4/bootstrap1.example.com/tcp/443/wss/p2p/12D3KooW...",
    "/dns4/bootstrap2.example.com/tcp/443/wss/p2p/12D3KooW..."
  ]
}
```

### 10.2 mDNS 发现（局域网）

在局域网内自动发现节点：

```
Service: _llm-share._tcp.local.
TXT Records:
  - peer_id=12D3KooW...
  - version=1.0
```

### 10.3 DHT 发现

通过 DHT 随机游走发现新节点：

```
1. 随机生成目标 ID
2. 执行 DHT 查找
3. 记录返回的节点
4. 重复 3-5 次
```

### 10.4 Peer Exchange

通过已知节点获取更多节点信息：

```json
{
  "type": "peer_exchange_request",
  "count": 50
}
```

**响应:**

```json
{
  "type": "peer_exchange_response",
  "peers": [
    {
      "peer_id": "12D3KooW...",
      "addresses": ["/ip4/..."]
    }
  ]
}
```

---

## 11. 心跳机制

### 11.1 心跳消息

```json
{
  "type": "heartbeat",
  "peer_id": "12D3KooWG8...",
  "node_type": "provider",
  "status": "active",
  "timestamp": 1708412400,
  "load": 0.5,
  "signature": "0x..."
}
```

### 11.2 心跳频率

| 节点状态 | 频率 |
|----------|------|
| Active | 30s |
| Idle | 60s |
| Busy | 30s |

### 11.3 超时处理

| 事件 | 超时 | 处理 |
|------|------|------|
| 首次超时 | 60s | 标记为可疑 |
| 持续超时 | 120s | 标记为离线 |
| 恢复 | 收到心跳 | 恢复在线状态 |

### 11.4 心跳存储

心跳信息存储在 DHT 中：

```
Key: /llm-share/heartbeat/<peer_id>
TTL: 5 分钟
```

---

## 12. 故障处理

### 12.1 故障类型

| 故障类型 | 检测方式 | 处理策略 |
|----------|----------|----------|
| 节点离线 | 心跳超时 | 从 DHT 移除 |
| 网络分区 | 连通性检测 | 使用 Relay |
| DHT 不一致 | 定期校验 | 刷新路由表 |
| 恶意节点 | 信誉系统 | 加入黑名单 |
| 消息丢失 | ACK 超时 | 重传 |

### 12.2 重试策略

| 操作 | 最大重试 | 退避 |
|------|----------|------|
| DHT 查询 | 3 | 指数 (1s, 2s, 4s) |
| 连接 | 3 | 指数 (1s, 2s, 4s) |
| 消息发送 | 2 | 线性 (5s) |

### 12.3 黑名单机制

```json
{
  "blacklist": {
    "12D3KooWEvil...": {
      "reason": "malicious_behavior",
      "timestamp": 1708412400,
      "expires": 1708498800,
      "score": -100
    }
  }
}
```

### 12.4 网络监控

| 指标 | 描述 | 警报阈值 |
|------|------|----------|
| 节点数 | 在线节点总数 | < 100 |
| Provider 数 | 活跃 Provider | < 10 |
| 平均延迟 | 网络平均延迟 | > 500ms |
| 消息丢失率 | GossipSub 丢失率 | > 5% |
| DHT 命中率 | DHT 查询成功率 | < 90% |

---

## 附录

### A. libp2p 协议列表

| 协议 | 用途 |
|------|------|
| `/ipfs/kad/1.0.0` | Kademlia DHT |
| `/meshsub/1.1.0` | GossipSub |
| `/libp2p/circuit/relay/0.2.0` | Circuit Relay |
| `/libp2p/autonat/1.0.0` | AutoNAT |
| `/libp2p/identify/1.0.0` | Peer Identify |
| `/libp2p/ping/1.0.0` | Ping |
| `/llm-share/1.0.0` | LLM Share Protocol |

### B. 参考文档

- [libp2p Specification](https://docs.libp2p.io/)
- [Kademlia DHT](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf)
- [GossipSub](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/README.md)
- [Noise Protocol](https://noiseprotocol.org/noise.html)

---

<div align="center">

**LLM Share Protocol v1.0 - P2P 网络规范**  
*去中心化、可扩展、安全*

</div>
