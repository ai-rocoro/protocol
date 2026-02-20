# 常见问题 (FAQ)

本文档回答关于 LLM Share Network 的常见问题。

---

## 通用问题

### Q: 什么是 LLM Share Network？

LLM Share Network 是一个去中心化的 LLM API 分享网络。它允许用户分享闲置的 LLM API 配额赚取 SHARE Token，同时让其他用户以更低成本访问 LLM 服务。

### Q: "Token（LLM）即 Token（ERC20）" 是什么意思？

这是我们的核心理念：每次 LLM API 调用消耗的 Token 数量直接决定 ERC20 Token 的产量。SHARE Token 的发行与实际服务价值挂钩，而非预挖或算力竞争。

### Q: LLM Share Network 与 OpenAI/Anthropic 有什么关系？

LLM Share Network 与 OpenAI、Anthropic 等公司没有直接关系。我们是一个开放的协议层，允许任何持有这些服务 API 密钥的用户分享其配额。

---

## Provider 相关

### Q: 如何成为 Provider？

1. 下载并安装 Provider Node 软件
2. 配置你的 LLM API 密钥（如 OpenAI、Anthropic）
3. 质押最低 1,000 SHARE Token
4. 连接到 P2P 网络
5. 开始接收请求并赚取 SHARE

### Q: 成为 Provider 需要什么条件？

- 至少 1,000 SHARE Token 用于质押
- 有效的 LLM API 密钥
- 稳定的网络连接
- 推荐有公网 IP（否则需要使用 Relay）

### Q: Provider 可以赚多少钱？

收益取决于：
- 服务量（处理的请求数和 token 数）
- 质押等级（更高质押 = 更高权重）
- 服务质量（成功率、响应时间）

示例估算（仅供参考）：
- 基础等级，日均 1M tokens：~1 SHARE/天
- 认证等级，日均 10M tokens：~15 SHARE/天

### Q: 如果我的服务不可用会怎样？

如果服务不可用超过阈值：
- 心跳超时 120s：标记为离线
- 错误率 > 10%：扣除 10% 质押
- 恶意行为：扣除 100% 质押

---

## Consumer 相关

### Q: 如何使用 LLM Share Network？

1. 获取 SHARE Token
2. 使用我们的 SDK 或 OpenAI 兼容的客户端
3. 将 API 端点替换为 LLM Share Network 端点
4. 开始调用

### Q: 支持哪些模型？

我们支持主流 LLM 模型：
- Anthropic: Claude 3 系列
- OpenAI: GPT-4、GPT-3.5 系列
- Google: Gemini 系列
- 其他: Grok、Kimi、Qwen、DeepSeek 等

### Q: 价格比官方 API 便宜吗？

通常是的。价格由市场供需决定：
- Provider 可以设置加成（通常 0-20%）
- 质押用户可获得折扣
- 市场供需会影响系数

### Q: 如何保证服务质量？

- Provider 质押机制
- 信誉评分系统
- 自动重试和故障转移
- 多 Provider 备选

---

## Token 相关

### Q: SHARE Token 有总量上限吗？

没有。SHARE 采用动态发行机制，产量与网络实际使用量挂钩。

### Q: SHARE Token 如何获得？

1. **作为 Provider**: 提供服务赚取 85% 新铸造的 SHARE
2. **流动性激励**: 提供 DEX 流动性获得 5% 奖励
3. **市场购买**: 从 DEX 或 CEX 购买

### Q: SHARE Token 有什么用途？

- **支付**: 使用 LLM API 服务
- **质押**: 成为 Provider 或获得折扣
- **治理**: 参与协议决策投票

### Q: 为什么采用动态发行？

传统代币的发行往往与现实价值脱节。动态发行确保：
- 每枚 SHARE 都代表真实的 LLM 服务价值
- 公平分配给实际贡献者
- 长期价值与网络发展同步

---

## 技术问题

### Q: 需要公网 IP 吗？

不强制要求：
- 有公网 IP：直连，更低延迟
- 无公网 IP：通过 Relay 中继

### Q: 支持哪些编程语言？

我们提供以下语言的 SDK：
- JavaScript/TypeScript
- Python
- Go
- Rust

任何支持 HTTP 的语言都可以直接使用 REST API。

### Q: 与 OpenAI SDK 兼容吗？

是的！只需更改 API 端点：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.example.com/v1",
    api_key="your-llm-share-api-key"
)
```

### Q: 数据隐私如何保障？

- 所有 P2P 通信使用 Noise Protocol 加密
- Provider 不会存储请求内容
- 用量记录仅包含 token 数量，不含内容

---

## 治理问题

### Q: 谁控制 LLM Share Network？

LLM Share Network 采用去中心化治理：
- SHARE 持有者可以投票
- 关键参数由 DAO 决定
- 没有单一控制实体

### Q: 铸造系数如何调整？

铸造系数由 DAO 治理：
- 提案：持有 > 1M SHARE 可发起
- 投票：7 天投票期，> 50% 支持率通过
- 执行：2 天时间锁后生效

### Q: Treasury 资金如何使用？

Treasury（10% 铸造量）用于：
- 生态发展基金（40%）
- 运营成本（25%）
- 市场推广（20%）
- 开发激励（10%）
- 应急储备（5%）

使用计划由 DAO 投票决定。

---

## 其他问题

### Q: 如何报告 Bug 或提出建议？

- **Bug**: 在 [GitHub Issues](../../issues) 提交
- **功能建议**: 使用功能请求模板

### Q: 如何参与社区？

- **Twitter**: [@LLMShareNetwork](https://twitter.com/LLMShareNetwork)
- **GitHub**: [github.com/token-is-token](https://github.com/token-is-token)
- **Issues**: 通过 GitHub Issues 进行讨论和反馈

### Q: 有文档中文版本吗？

是的，我们的文档支持中文和英文。

---

没有找到你的问题？[提交新问题](../../issues/new)。

---

<div align="center">

**LLM Share Network FAQ v1.0**

</div>
