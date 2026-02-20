# LLM Share Protocol - 数据格式规范

**版本**: 1.0  
**状态**: Stable  
**最后更新**: 2025年2月

---

## 目录

1. [概述](#1-概述)
2. [JSON 编码规则](#2-json-编码规则)
3. [时间戳格式](#3-时间戳格式)
4. [ID 格式](#4-id-格式)
5. [错误格式](#5-错误格式)
6. [Stream Chunk 约定](#6-stream-chunk-约定)
7. [JSON Schema 引用](#7-json-schema-引用)

---

## 1. 概述

本文档定义了 LLM Share Protocol 中使用的所有数据格式规范。所有数据格式使用 JSON 编码，并通过 JSON Schema 进行验证。

### 1.1 设计原则

- **一致性**: 所有消息使用统一的结构
- **可扩展性**: 支持未来版本扩展
- **兼容性**: 与 OpenAI API 格式兼容
- **验证性**: 使用 JSON Schema 进行严格验证

### 1.2 Schema 版本

所有 JSON Schema 使用 **Draft-07** 版本。

---

## 2. JSON 编码规则

### 2.1 基本规则

| 规则 | 描述 |
|------|------|
| 字符编码 | UTF-8 |
| 数字格式 | IEEE 754 双精度浮点数 |
| 布尔值 | `true` / `false` (小写) |
| 空值 | `null` |
| 对象键 | 使用 `snake_case` |

### 2.2 大整数处理

对于超过 53 位精度的整数（如区块链地址、区块号），使用**字符串格式**：

```json
{
  "block_number": "12345678901234567890",
  "amount": "1000000000000000000"
}
```

### 2.3 枚举值

枚举值使用 `snake_case` 字符串：

```json
{
  "status": "active",
  "finish_reason": "stop",
  "tier": "verified"
}
```

---

## 3. 时间戳格式

### 3.1 Unix 时间戳

用于消息和记录中的时间戳字段：

```json
{
  "timestamp": 1708412400
}
```

- **类型**: 整数
- **单位**: 秒
- **时区**: UTC
- **范围**: 32 位有符号整数范围

### 3.2 ISO 8601 格式

用于用户可读的时间表示：

```json
{
  "created_at": "2025-02-20T12:00:00Z",
  "expires_at": "2025-02-27T12:00:00Z"
}
```

### 3.3 时间范围

用于查询参数：

```json
{
  "period": {
    "start": "2025-01-01",
    "end": "2025-01-31"
  }
}
```

---

## 4. ID 格式

### 4.1 Request ID

- **格式**: UUID v4
- **示例**: `550e8400-e29b-41d4-a716-446655440000`

### 4.2 Peer ID

- **格式**: libp2p Peer ID (base58btc 编码)
- **示例**: `12D3KooWG8fbjYi5hCZw7oM9hvQnBdKzwKkL3f5gP7tQwRvXsYc`

### 4.3 钱包地址

- **格式**: 以太坊地址 (0x 前缀 + 40 位十六进制)
- **正则**: `^0x[a-fA-F0-9]{40}$`
- **示例**: `0x742d35Cc6634C0532925a3b844Bc454e4438f44e`

### 4.4 交易哈希

- **格式**: 0x 前缀 + 64 位十六进制
- **正则**: `^0x[a-fA-F0-9]{64}$`
- **示例**: `0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef`

### 4.5 签名

- **格式**: 0x 前缀 + 十六进制 (长度可变，通常 130 字符)
- **正则**: `^0x[a-fA-F0-9]+$`
- **示例**: `0x304402200a...`

---

## 5. 错误格式

### 5.1 标准错误结构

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
    },
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": 1708412400
  }
}
```

### 5.2 错误码类型

| 前缀 | 类型 | HTTP 范围 |
|------|------|-----------|
| `1xxx` | 请求错误 | 400-499 |
| `2xxx` | Provider 错误 | 500-504 |
| `3xxx` | LLM 服务错误 | 500-429 |
| `4xxx` | 结算错误 | 500-403 |
| `5xxx` | 网络错误 | 503 |

---

## 6. Stream Chunk 约定

### 6.1 SSE 格式

流式响应使用 Server-Sent Events (SSE) 格式：

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{"content":"Hello"},"index":0}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{"content":"!"},"index":0}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"delta":{},"finish_reason":"stop","index":0}]}

data: [DONE]
```

### 6.2 Chunk 结构

```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion.chunk",
  "created": 1708412400,
  "model": "claude-3-opus",
  "choices": [
    {
      "index": 0,
      "delta": {
        "role": "assistant",
        "content": "Hello"
      },
      "finish_reason": null
    }
  ]
}
```

### 6.3 结束标记

- **正常结束**: `finish_reason: "stop"`
- **长度限制**: `finish_reason: "length"`
- **内容过滤**: `finish_reason: "content_filter"`
- **流结束**: `data: [DONE]`

---

## 7. JSON Schema 引用

### 7.1 Schema 文件列表

| Schema 文件 | 描述 | 引用场景 |
|-------------|------|----------|
| [request.schema.json](../../schemas/request.schema.json) | API 请求格式 | 请求验证 |
| [response.schema.json](../../schemas/response.schema.json) | API 响应格式 | 响应验证 |
| [usage.schema.json](../../schemas/usage.schema.json) | 用量记录格式 | 结算记录 |
| [provider.schema.json](../../schemas/provider.schema.json) | Provider 信息格式 | Provider 注册/查询 |

### 7.2 Schema 引用方式

在 JSON 文档中引用 Schema：

```json
{
  "$schema": "./schemas/request.schema.json",
  "version": "1.0",
  ...
}
```

### 7.3 Schema 验证

使用 ajv 或其他 JSON Schema 验证器：

```javascript
const Ajv = require('ajv');
const ajv = new Ajv();

const requestSchema = require('./schemas/request.schema.json');
const validate = ajv.compile(requestSchema);

const valid = validate(requestData);
if (!valid) {
  console.error(validate.errors);
}
```

### 7.4 版本控制

Schema 文件包含版本信息：

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "./schemas/request.schema.json",
  "title": "API Request",
  "description": "LLM Share Network API 请求格式 v1.0",
  ...
}
```

---

## 附录

### A. 示例数据

#### 完整请求示例

```json
{
  "$schema": "./schemas/request.schema.json",
  "version": "1.0",
  "message_type": "api_request",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1708412400,
  "consumer": {
    "address": "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
    "signature": "0x304402200a..."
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

#### 完整响应示例

```json
{
  "$schema": "./schemas/response.schema.json",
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

### B. 参考文档

- [JSON Schema Draft-07](https://json-schema.org/specification-links.html#draft-7)
- [JSON Schema 验证](https://ajv.js.org/)
- [核心协议规范](./protocol-spec.md)
- [API 规范](./api-spec.md)

---

<div align="center">

**LLM Share Protocol v1.0 - 数据格式规范**

</div>
