# LLM Share Protocol - API 规范

**版本**: 1.0  
**状态**: Stable  
**最后更新**: 2025年2月

---

## 目录

1. [API 概述](#1-api-概述)
2. [认证机制](#2-认证机制)
3. [错误响应格式](#3-错误响应格式)
4. [API 端点](#4-api-端点)
5. [WebSocket API](#5-websocket-api)
6. [速率限制](#6-速率限制)
7. [SDK 示例](#7-sdk-示例)

---

## 1. API 概述

### 1.1 基本信息

| 属性 | 值 |
|------|-----|
| API 版本 | v1 |
| 基础 URL | `https://api.example.com/v1` |
| 测试 URL | `https://api-test.example.com/v1` |
| 数据格式 | JSON |
| 编码 | UTF-8 |
| 兼容性 | OpenAI API 完全兼容 |

### 1.2 设计原则

- **OpenAI 兼容**: 所有核心端点与 OpenAI API 兼容
- **RESTful**: 遵循 REST 设计规范
- **一致性**: 统一的请求/响应格式
- **扩展性**: 支持自定义扩展字段

### 1.3 内容类型

| 场景 | Content-Type |
|------|--------------|
| 请求 | `application/json` |
| 响应 | `application/json` |
| 流式 | `text/event-stream` |

---

## 2. 认证机制

### 2.1 API Key 认证（推荐）

最简单的认证方式，适用于大多数场景。

```http
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
```

### 2.2 JWT 认证

用于需要更高安全性的场景。

**获取 Token:**

```http
POST /v1/auth/token
Content-Type: application/json

{
  "wallet_address": "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
  "signature": "0x...",
  "message": "Sign this message to authenticate",
  "timestamp": 1708412400
}
```

**响应:**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

**使用 Token:**

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### 2.3 请求签名（高级）

用于需要防篡改的场景。

```http
X-Signature: 0x304402200a...
X-Timestamp: 1708412400
X-Nonce: a1b2c3d4e5f6
```

**签名算法:**

```
signature = sign(keccak256(message + timestamp + nonce), privateKey)
```

### 2.4 认证头完整示例

```http
POST /v1/chat/completions HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
X-Signature: 0x304402200a...
X-Timestamp: 1708412400
X-Nonce: a1b2c3d4e5f6
X-Request-Id: 550e8400-e29b-41d4-a716-446655440000
```

---

## 3. 错误响应格式

### 3.1 标准错误格式

```json
{
  "error": {
    "code": "invalid_request_error",
    "message": "The request format is invalid",
    "type": "invalid_request",
    "param": "messages",
    "details": {
      "field": "messages[0].role",
      "reason": "Invalid role value"
    }
  }
}
```

### 3.2 错误类型

| 类型 | HTTP 状态 | 描述 |
|------|-----------|------|
| `invalid_request_error` | 400 | 请求格式错误 |
| `authentication_error` | 401 | 认证失败 |
| `permission_error` | 403 | 权限不足 |
| `not_found_error` | 404 | 资源不存在 |
| `rate_limit_error` | 429 | 速率限制 |
| `insufficient_quota_error` | 402 | 配额不足 |
| `server_error` | 500 | 服务器错误 |
| `service_unavailable_error` | 503 | 服务不可用 |

### 3.3 错误响应示例

**认证错误:**

```json
{
  "error": {
    "code": "authentication_error",
    "message": "Invalid API key provided",
    "type": "invalid_api_key"
  }
}
```

**配额错误:**

```json
{
  "error": {
    "code": "insufficient_quota_error",
    "message": "You have insufficient SHARE balance",
    "type": "insufficient_balance",
    "details": {
      "required": "0.05 SHARE",
      "available": "0.02 SHARE"
    }
  }
}
```

---

## 4. API 端点

### 4.1 Chat Completions（对话补全）

#### POST /v1/chat/completions

创建对话补全请求，完全兼容 OpenAI Chat API。

**请求:**

```json
{
  "model": "claude-3-opus",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is the capital of France?"}
  ],
  "max_tokens": 100,
  "temperature": 0.7,
  "top_p": 1,
  "n": 1,
  "stream": false,
  "stop": ["\n", "Human:"],
  "presence_penalty": 0,
  "frequency_penalty": 0,
  "user": "user-123"
}
```

**参数说明:**

| 参数 | 类型 | 必需 | 默认值 | 描述 |
|------|------|------|--------|------|
| `model` | string | ✅ | - | 模型名称 |
| `messages` | array | ✅ | - | 消息列表 |
| `max_tokens` | integer | ❌ | 4096 | 最大生成 tokens |
| `temperature` | number | ❌ | 1.0 | 采样温度 (0-2) |
| `top_p` | number | ❌ | 1.0 | 核采样参数 |
| `n` | integer | ❌ | 1 | 生成数量 |
| `stream` | boolean | ❌ | false | 是否流式 |
| `stop` | array/string | ❌ | null | 停止词 |
| `presence_penalty` | number | ❌ | 0 | 存在惩罚 (-2 to 2) |
| `frequency_penalty` | number | ❌ | 0 | 频率惩罚 (-2 to 2) |
| `user` | string | ❌ | null | 用户标识 |

**响应:**

```json
{
  "id": "chatcmpl-a1b2c3d4e5f6",
  "object": "chat.completion",
  "created": 1708412400,
  "model": "claude-3-opus",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The capital of France is Paris."
      },
      "logprobs": null,
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 8,
    "total_tokens": 33
  },
  "share_minted": "0.033",
  "provider": {
    "address": "0x1234...5678",
    "node_id": "12D3KooW..."
  }
}
```

### 4.2 Completions（文本补全）

#### POST /v1/completions

创建文本补全请求（旧版 API，推荐使用 Chat Completions）。

**请求:**

```json
{
  "model": "gpt-3.5-turbo-instruct",
  "prompt": "Write a poem about AI",
  "max_tokens": 100,
  "temperature": 0.7
}
```

**响应:**

```json
{
  "id": "cmpl-a1b2c3d4e5f6",
  "object": "text_completion",
  "created": 1708412400,
  "model": "gpt-3.5-turbo-instruct",
  "choices": [
    {
      "index": 0,
      "text": "\n\nSilicon dreams in digital streams...",
      "logprobs": null,
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 5,
    "completion_tokens": 20,
    "total_tokens": 25
  }
}
```

### 4.3 Embeddings（向量嵌入）

#### POST /v1/embeddings

生成文本的向量嵌入表示。

**请求:**

```json
{
  "model": "text-embedding-3-small",
  "input": "The quick brown fox jumps over the lazy dog",
  "encoding_format": "float",
  "dimensions": 1536
}
```

**参数说明:**

| 参数 | 类型 | 必需 | 描述 |
|------|------|------|------|
| `model` | string | ✅ | 嵌入模型名称 |
| `input` | string/array | ✅ | 输入文本 |
| `encoding_format` | string | ❌ | 编码格式: `float`/`base64` |
| `dimensions` | integer | ❌ | 输出维度（部分模型支持） |

**响应:**

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [0.0023, -0.0091, 0.0152, ...]
    }
  ],
  "model": "text-embedding-3-small",
  "usage": {
    "prompt_tokens": 10,
    "total_tokens": 10
  }
}
```

### 4.4 Models（模型列表）

#### GET /v1/models

获取可用模型列表。

**请求:**

```http
GET /v1/models HTTP/1.1
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
```

**响应:**

```json
{
  "object": "list",
  "data": [
    {
      "id": "claude-3-opus",
      "object": "model",
      "created": 1708412400,
      "owned_by": "anthropic",
      "permission": [],
      "root": "claude-3-opus",
      "parent": null,
      "pricing": {
        "input": 15.0,
        "output": 75.0,
        "unit": "per_1m_tokens"
      },
      "minting_rate": 0.001,
      "availability": {
        "providers": 42,
        "avg_latency": 1.2
      }
    },
    {
      "id": "gpt-4-turbo",
      "object": "model",
      "created": 1708412400,
      "owned_by": "openai",
      "pricing": {
        "input": 10.0,
        "output": 30.0,
        "unit": "per_1m_tokens"
      },
      "minting_rate": 0.0008
    }
  ]
}
```

#### GET /v1/models/{model}

获取单个模型详情。

**响应:**

```json
{
  "id": "claude-3-opus",
  "object": "model",
  "created": 1708412400,
  "owned_by": "anthropic",
  "pricing": {
    "input": 15.0,
    "output": 75.0,
    "unit": "per_1m_tokens"
  },
  "minting_rate": 0.001,
  "context_window": 200000,
  "max_output_tokens": 4096,
  "capabilities": ["chat", "vision", "code"]
}
```

### 4.5 Token 余额 API

#### GET /v1/user/balance

获取用户的 SHARE Token 余额。

**请求:**

```http
GET /v1/user/balance HTTP/1.1
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
```

**响应:**

```json
{
  "address": "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
  "balance": "1000.50",
  "staked": "500.00",
  "available": "500.50",
  "rewards": "50.25",
  "pending_rewards": "5.00",
  "currency": "SHARE",
  "updated_at": "2025-02-20T12:00:00Z"
}
```

### 4.6 用量统计 API

#### GET /v1/user/usage

获取用户的用量统计。

**请求:**

```http
GET /v1/user/usage?start_date=2025-01-01&end_date=2025-01-31&model=claude-3-opus HTTP/1.1
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
```

**参数:**

| 参数 | 类型 | 必需 | 描述 |
|------|------|------|------|
| `start_date` | string | ❌ | 开始日期 (ISO 8601) |
| `end_date` | string | ❌ | 结束日期 (ISO 8601) |
| `model` | string | ❌ | 过滤模型 |

**响应:**

```json
{
  "period": {
    "start": "2025-01-01",
    "end": "2025-01-31"
  },
  "summary": {
    "total_requests": 1000,
    "total_tokens": 50000,
    "total_cost": "50.00",
    "total_share_minted": "50.00"
  },
  "by_model": [
    {
      "model": "claude-3-opus",
      "requests": 500,
      "prompt_tokens": 20000,
      "completion_tokens": 10000,
      "total_tokens": 30000,
      "cost": "30.00",
      "share_minted": "30.00"
    },
    {
      "model": "gpt-4-turbo",
      "requests": 500,
      "prompt_tokens": 15000,
      "completion_tokens": 5000,
      "total_tokens": 20000,
      "cost": "20.00",
      "share_minted": "16.00"
    }
  ],
  "daily_usage": [
    {
      "date": "2025-01-01",
      "requests": 32,
      "tokens": 1600,
      "cost": "1.60"
    }
  ]
}
```

### 4.7 Provider 管理 API

#### POST /v1/provider/register

注册为 Provider。

**请求:**

```json
{
  "node_id": "12D3KooWG8...",
  "supported_models": ["claude-3-opus", "gpt-4-turbo"],
  "capacity": {
    "max_requests_per_minute": 100,
    "max_tokens_per_minute": 100000
  },
  "pricing": {
    "markup": 1.1
  },
  "endpoint": "https://my-provider.example.com",
  "metadata": {
    "region": "us-west-2",
    "description": "High-performance provider"
  }
}
```

**响应:**

```json
{
  "status": "registered",
  "provider_id": "0x1234567890abcdef...",
  "staking_required": "1000.00",
  "message": "Please stake at least 1000 SHARE to activate"
}
```

#### GET /v1/provider/status

获取 Provider 状态。

**响应:**

```json
{
  "node_id": "12D3KooWG8...",
  "address": "0x1234567890abcdef...",
  "status": "active",
  "tier": "verified",
  "uptime": 99.9,
  "current_load": 0.45,
  "statistics": {
    "total_requests": 10000,
    "successful_requests": 9950,
    "failed_requests": 50,
    "success_rate": 0.995,
    "avg_response_time": 1.2
  },
  "earnings": {
    "total": "500.00",
    "pending": "25.00",
    "withdrawn": "475.00"
  },
  "staking": {
    "amount": "10000.00",
    "tier": "verified",
    "weight_multiplier": 1.5
  },
  "reputation": {
    "score": 98.5,
    "rank": 42
  }
}
```

#### PUT /v1/provider/config

更新 Provider 配置。

**请求:**

```json
{
  "supported_models": ["claude-3-opus", "gpt-4-turbo", "gemini-pro"],
  "capacity": {
    "max_requests_per_minute": 200
  },
  "pricing": {
    "markup": 1.05
  }
}
```

---

## 5. WebSocket API

### 5.1 连接

```
wss://api.example.com/v1/ws
```

### 5.2 认证

```json
{
  "type": "auth",
  "token": "sk-xxxxxxxxxxxxxxxx"
}
```

**响应:**

```json
{
  "type": "auth_success",
  "user_id": "user-123",
  "expires_at": 1708416000
}
```

### 5.3 消息类型

| 类型 | 方向 | 描述 |
|------|------|------|
| `auth` | C→S | 认证请求 |
| `auth_success` | S→C | 认证成功 |
| `auth_error` | S→C | 认证失败 |
| `ping` | 双向 | 心跳 |
| `pong` | 双向 | 心跳响应 |
| `request` | C→S | API 请求 |
| `response` | S→C | API 响应 |
| `stream` | S→C | 流式数据块 |
| `error` | S→C | 错误消息 |
| `subscribe` | C→S | 订阅事件 |
| `notification` | S→C | 事件通知 |

### 5.4 发送请求

```json
{
  "type": "request",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "payload": {
    "model": "claude-3-opus",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ],
    "stream": true
  }
}
```

### 5.5 接收流式响应

```json
{"type": "stream", "request_id": "550e8400...", "delta": {"content": "Hello"}}
{"type": "stream", "request_id": "550e8400...", "delta": {"content": "!"}}
{"type": "stream", "request_id": "550e8400...", "delta": {}, "finish_reason": "stop"}
{"type": "response", "request_id": "550e8400...", "usage": {...}}
```

### 5.6 心跳

```json
// 客户端发送
{"type": "ping", "timestamp": 1708412400}

// 服务端响应
{"type": "pong", "timestamp": 1708412401}
```

---

## 6. 速率限制

### 6.1 限制策略

| 端点 | 限制 | 窗口 | 基于用户等级 |
|------|------|------|-------------|
| `/v1/chat/completions` | 60 | 1 分钟 | 是 |
| `/v1/completions` | 60 | 1 分钟 | 是 |
| `/v1/embeddings` | 100 | 1 分钟 | 是 |
| `/v1/models` | 10 | 1 分钟 | 否 |
| `/v1/user/*` | 30 | 1 分钟 | 否 |
| `/v1/provider/*` | 10 | 1 分钟 | 否 |

### 6.2 响应头

```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1708412460
```

### 6.3 超限响应

```json
{
  "error": {
    "code": "rate_limit_error",
    "message": "Rate limit exceeded",
    "type": "rate_limit_exceeded",
    "retry_after": 30
  }
}
```

### 6.4 用户等级

| 等级 | 质押要求 | 速率倍数 |
|------|----------|----------|
| Free | 0 | 1x |
| Basic | 1,000 SHARE | 2x |
| Premium | 10,000 SHARE | 5x |
| Enterprise | 100,000 SHARE | 20x |

---

## 7. SDK 示例

### 7.1 cURL

```bash
# Chat Completions
curl https://api.example.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LLM_SHARE_API_KEY" \
  -d '{
    "model": "claude-3-opus",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

# Streaming
curl https://api.example.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LLM_SHARE_API_KEY" \
  -d '{
    "model": "claude-3-opus",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }' \
  --no-buffer
```

### 7.2 JavaScript/TypeScript

```typescript
import LLMShare from '@llm-share/sdk';

const client = new LLMShare({
  apiKey: process.env.LLM_SHARE_API_KEY,
});

// Chat Completions
const response = await client.chat.completions.create({
  model: 'claude-3-opus',
  messages: [
    { role: 'user', content: 'Hello!' }
  ],
});

console.log(response.choices[0].message.content);

// Streaming
const stream = await client.chat.completions.create({
  model: 'claude-3-opus',
  messages: [{ role: 'user', content: 'Tell me a story' }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}

// Embeddings
const embedding = await client.embeddings.create({
  model: 'text-embedding-3-small',
  input: 'The quick brown fox',
});

console.log(embedding.data[0].embedding);
```

### 7.3 Python

```python
from llm_share import Client

client = Client(api_key="sk-xxxxxxxxxxxxxxxx")

# Chat Completions
response = client.chat.completions.create(
    model="claude-3-opus",
    messages=[
        {"role": "user", "content": "Hello!"}
    ]
)

print(response.choices[0].message.content)

# Streaming
stream = client.chat.completions.create(
    model="claude-3-opus",
    messages=[{"role": "user", "content": "Tell me a story"}],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")

# Embeddings
embedding = client.embeddings.create(
    model="text-embedding-3-small",
    input="The quick brown fox"
)

print(embedding.data[0].embedding)

# Async support
import asyncio

async def main():
    response = await client.chat.completions.create(
        model="claude-3-opus",
        messages=[{"role": "user", "content": "Hello!"}]
    )
    print(response.choices[0].message.content)

asyncio.run(main())
```

### 7.4 Go

```go
package main

import (
    "context"
    "fmt"
    "github.com/token-is-token/go-sdk"
)

func main() {
    client := llmshare.NewClient(llmshare.Config{
        APIKey: "sk-xxxxxxxxxxxxxxxx",
    })

    // Chat Completions
    resp, err := client.Chat.Completions.Create(context.Background(), &llmshare.ChatCompletionRequest{
        Model: "claude-3-opus",
        Messages: []llmshare.Message{
            {Role: "user", Content: "Hello!"},
        },
    })
    if err != nil {
        panic(err)
    }

    fmt.Println(resp.Choices[0].Message.Content)

    // Streaming
    stream, err := client.Chat.Completions.CreateStream(context.Background(), &llmshare.ChatCompletionRequest{
        Model: "claude-3-opus",
        Messages: []llmshare.Message{
            {Role: "user", Content: "Tell me a story"},
        },
        Stream: true,
    })
    if err != nil {
        panic(err)
    }
    defer stream.Close()

    for stream.Next() {
        chunk := stream.Current()
        if len(chunk.Choices) > 0 && chunk.Choices[0].Delta.Content != "" {
            fmt.Print(chunk.Choices[0].Delta.Content)
        }
    }
}
```

### 7.5 Rust

```rust
use llm_share::{Client, ChatCompletionRequest};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new("sk-xxxxxxxxxxxxxxxx")?;

    // Chat Completions
    let request = ChatCompletionRequest {
        model: "claude-3-opus".to_string(),
        messages: vec![
            Message {
                role: "user".to_string(),
                content: "Hello!".to_string(),
            },
        ],
        ..Default::default()
    };

    let response = client.chat().completions().create(request).await?;
    println!("{}", response.choices[0].message.content);

    // Streaming
    let mut stream = client.chat().completions().create_stream(request).await?;
    
    while let Some(chunk) = stream.next().await {
        if let Some(content) = chunk.choices[0].delta.content.as_ref() {
            print!("{}", content);
        }
    }

    Ok(())
}
```

---

## 附录

### A. 支持的模型列表

| 模型 | 类型 | 上下文窗口 | 输出限制 |
|------|------|-----------|----------|
| claude-3-opus | Chat | 200K | 4K |
| claude-3-sonnet | Chat | 200K | 4K |
| claude-3-haiku | Chat | 200K | 4K |
| gpt-4-turbo | Chat | 128K | 4K |
| gpt-4 | Chat | 8K | 4K |
| gpt-3.5-turbo | Chat | 16K | 4K |
| gemini-pro | Chat | 32K | 2K |
| text-embedding-3-small | Embedding | 8K | - |
| text-embedding-3-large | Embedding | 8K | - |

### B. 参考文档

- [核心协议规范](./protocol-spec.md)
- [数据格式规范](./data-formats.md)
- [JSON Schema](../../schemas/)

---

<div align="center">

**LLM Share Protocol v1.0 - API 规范**  
*OpenAI 兼容*

</div>
