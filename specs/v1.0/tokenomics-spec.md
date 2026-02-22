# LLM Share Protocol - 代币经济规范

**版本**: 1.0  
**状态**: Stable  
**最后更新**: 2025年2月

---

## 目录

1. [代币概述](#1-代币概述)
2. [核心口号](#2-核心口号)
3. [动态发行机制](#3-动态发行机制)
4. [铸造分配](#4-铸造分配)
5. [供应量预测](#5-供应量预测)
6. [质押机制](#6-质押机制)
7. [代币用途](#7-代币用途)
8. [价格机制](#8-价格机制)
9. [经济模型](#9-经济模型)
10. [智能合约接口](#10-智能合约接口)
11. [治理参数](#11-治理参数)

---

## 1. 代币概述

### 1.1 基本信息

| 属性 | 值 |
|------|-----|
| **代币名称** | ShareToken |
| **代币符号** | SHARE |
| **代币标准** | ERC20 |
| **区块链** | EVM 兼容链（如 0G Chain）- 可选 |
| **精度** | 18 decimals |
| **总供应量** | 无上限（动态发行） |
| **发行机制** | 按 LLM Token 消耗量铸造 |
| **减半机制** | 无 |

### 1.2 代币特点

| 特点 | 描述 |
|------|------|
| **动态发行** | 产量由网络实际使用量驱动，非预挖 |
| **无上限** | 总供应量无硬性上限，与网络发展同步增长 |
| **无减半** | 无比特币式的减半机制，避免产出骤降 |
| **公平分配** | 85% 分配给实际服务提供者 |
| **价值锚定** | 与 LLM Token 消耗量直接挂钩 |
| **可选区块链层** | 协议核心功能可在无区块链环境下运行，区块链层为可选组件 |

### 1.3 合约地址 (示例)

| 网络 | 地址 |
|------|------|
| 0G Mainnet | `0x...` (待部署) |
| 0G Testnet | `0x...` (测试网) |

---

## 2. 核心口号

# **Token（LLM）即 Token（ERC20）**

> 每一次大模型 API 调用消耗的 Token 数量，直接决定 ERC20 Token 的产量。
> 没有人为设定的上限，没有减半机制，产量完全由网络实际使用量驱动。

### 2.1 设计理念

传统加密货币的发行机制往往与现实价值脱节：
- **PoW** - 算力竞争，能源浪费
- **PoS** - 资本锁定，富者愈富
- **预挖** - 团队早期占有大部分份额

LLM Share Network 的 SHARE Token 采用**实用价值锚定**的发行机制：
- 每一枚 SHARE 的诞生都代表真实的 LLM 服务价值
- 产量与网络使用量线性相关
- 长期价值由网络生态决定

### 2.2 价值等式

```
1 SHARE ≈ X LLM Tokens 的服务价值

其中 X 由市场供需动态决定
```

---

## 3. 动态发行机制

### 3.1 发行公式

```
每次 API 调用铸造量 = LLM Token 消耗量 × 铸造系数

其中:
- LLM Token 消耗量 = 输入 tokens + 输出 tokens
- 铸造系数 = 每个模型独立的参数 (SHARE / 1K tokens)
```

### 3.2 铸造系数表


> **单位说明**: 铸造系数的基础单位为 **wei** (10^-18 SHARE)
> - 1 SHARE = 10^18 wei
> - 0.001 SHARE = 10^15 wei (1e15)
> - 智能合约中的 rate 值以 wei 为单位存储

| 模型 | 铸造系数 (每 1K tokens) | 相对权重 | 说明 |
|------|-------------------------|----------|------|
| **Anthropic** ||||
| claude-3-opus | 0.0010 SHARE | 1.0x | 高端模型 |
| claude-3-sonnet | 0.0005 SHARE | 0.5x | 中端模型 |
| claude-3-haiku | 0.00025 SHARE | 0.25x | 轻量模型 |
| claude-3.5-sonnet | 0.0006 SHARE | 0.6x | 新一代中端 |
| **OpenAI** ||||
| gpt-4 | 0.0010 SHARE | 1.0x | 旗舰模型 |
| gpt-4-turbo | 0.0008 SHARE | 0.8x | 高端模型 |
| gpt-4o | 0.0006 SHARE | 0.6x | 多模态模型 |
| gpt-3.5-turbo | 0.0001 SHARE | 0.1x | 轻量模型 |
| **Google** ||||
| gemini-pro | 0.0006 SHARE | 0.6x | 中端模型 |
| gemini-ultra | 0.0012 SHARE | 1.2x | 高端模型 |
| gemini-1.5-pro | 0.0008 SHARE | 0.8x | 长上下文模型 |
| **其他** ||||
| grok | 0.0005 SHARE | 0.5x | xAI 模型 |
| kimi | 0.0004 SHARE | 0.4x | Moonshot |
| qwen | 0.0004 SHARE | 0.4x | 阿里通义 |
| deepseek | 0.0003 SHARE | 0.3x | DeepSeek |
| llama-3-70b | 0.0002 SHARE | 0.2x | 开源模型 |
| **多模态** ||||
| seedance-2.0 | 0.01 SHARE/秒 | - | 视频生成 |
| dall-e-3 | 0.02 SHARE/图 | - | 图像生成 |
| whisper | 0.0001 SHARE/秒 | - | 语音识别 |

### 3.3 铸造系数设置原则

| 原则 | 描述 |
|------|------|
| **成本反映** | 高成本模型高系数 |
| **市场定价** | 参考官方 API 价格 |
| **竞争均衡** | 同类模型系数相近 |
| **动态调整** | 根据市场情况 DAO 调整 |

### 3.4 铸造示例

#### 示例 1: Claude 3 Opus 调用

```
输入: 5,000 tokens
输出: 2,000 tokens
总计: 7,000 tokens

铸造量 = 7 × 0.001 = 0.007 SHARE

分配:
- Provider: 0.007 × 85% = 0.00595 SHARE
- Treasury: 0.007 × 10% = 0.00070 SHARE
- Liquidity: 0.007 × 5% = 0.00035 SHARE
```

#### 示例 2: GPT-3.5 批量调用

```
输入: 100,000 tokens
输出: 50,000 tokens
总计: 150,000 tokens

铸造量 = 150 × 0.0001 = 0.015 SHARE

分配:
- Provider: 0.015 × 85% = 0.01275 SHARE
- Treasury: 0.015 × 10% = 0.00150 SHARE
- Liquidity: 0.015 × 5% = 0.00075 SHARE
```

#### 示例 3: Seedance 视频生成

```
时长: 10 秒

铸造量 = 10 × 0.01 = 0.1 SHARE

分配:
- Provider: 0.1 × 85% = 0.085 SHARE
- Treasury: 0.1 × 10% = 0.010 SHARE
- Liquidity: 0.1 × 5% = 0.005 SHARE
```

---

## 4. 铸造分配

### 4.1 分配比例

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SHARE Token 铸造分配                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   总铸造量: 100%                                                             │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ ████████████████████████████████████████████████████████████ 85%   │   │
│   │ 供给方 (Provider)                                                   │   │
│   │ 分享 API 配额的用户                                                 │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ┌──────────────────────┐   ┌──────────────┐                              │
│   │ ██████████████ 10%  │   │ █████ 5%     │                              │
│   │ 协议国库 (Treasury) │   │ 流动性激励   │                              │
│   │ 生态发展、运营      │   │ LP 奖励      │                              │
│   └──────────────────────┘   └──────────────┘                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 分配详情

| 分配方 | 比例 | 用途 | 释放方式 |
|--------|------|------|----------|
| **Provider** | 85% | 奖励服务提供者 | 实时铸造 |
| **Treasury** | 10% | 生态发展、运营、市场 | 实时铸造 |
| **Liquidity** | 5% | DEX 流动性激励 | 实时铸造 |

### 4.3 Provider 分配规则

Provider 的 85% 分配根据以下因素：

| 因素 | 权重 | 说明 |
|------|------|------|
| 服务量 | 60% | 实际处理的请求数和 token 数 |
| 质押等级 | 25% | 质押越多，分配越多 |
| 信誉评分 | 15% | 服务质量评分 |

### 4.4 Treasury 使用

Treasury 资金用于：

| 用途 | 预算占比 |
|------|----------|
| 生态发展基金 | 40% |
| 运营成本 | 25% |
| 市场推广 | 20% |
| 开发激励 | 10% |
| 应急储备 | 5% |

### 4.5 Liquidity 激励

流动性激励用于：

| 用途 | 描述 |
|------|------|
| DEX LP 挖矿 | 提供 SHARE 流动性的奖励 |
| 借贷市场 | 支持借贷协议的激励 |
| 衍生品市场 | 支持衍生品交易的激励 |

---

## 5. 供应量预测

### 5.1 基于使用量的预测

| 年份 | 月 API 调用量 | 月 Token 消耗 | 年铸造量 | 累计供应量 |
|------|---------------|---------------|----------|------------|
| Year 1 | 10M | 5B | 5M | 5M |
| Year 2 | 150M | 75B | 75M | 80M |
| Year 3 | 800M | 400B | 400M | 480M |
| Year 4 | 2B | 1T | 1B | 1.48B |
| Year 5 | 6B | 3T | 3B | 4.48B |

### 5.2 供应量增长曲线

```
供应量增长模型:

Year 1: 缓慢增长 (市场教育期)
   └── 累计: 5M SHARE
   └── 日均铸造: ~13,700 SHARE
   └── 主要用户: 早期采用者、开发者
   
Year 2: 快速增长 (早期采用期)
   └── 累计: 80M SHARE
   └── 日均铸造: ~205,000 SHARE
   └── 主要用户: 中小企业、专业用户
   
Year 3: 指数增长 (主流采用期)
   └── 累计: 480M SHARE
   └── 日均铸造: ~1,095,000 SHARE
   └── 主要用户: 大型企业、平台集成
   
Year 4+: 稳定增长 (成熟期)
   └── 累计: 1B+ SHARE
   └── 增长率: 30-50%/年
   └── 主要用户: 全场景覆盖
```

### 5.3 供应量图表

```
供应量 (SHARE)
    │
4.5B├─────────────────────────────────────────────●
    │                                         ╱
3.5B├                                     ╱
    │                                  ╱
2.5B├                              ╱
    │                           ╱
1.5B├───────────────────────●
    │                    ╱
0.8B├────────────────●
    │             ╱
 5M├────●
    │
    └────────┬────────┬────────┬────────┬────────
          Year 1   Year 2   Year 3   Year 4   Year 5
```

### 5.4 通胀率预测

| 年份 | 年初供应量 | 年铸造量 | 年通胀率 |
|------|------------|----------|----------|
| Year 1 | 0 | 5M | N/A |
| Year 2 | 5M | 75M | 1500% |
| Year 3 | 80M | 400M | 500% |
| Year 4 | 480M | 1B | 208% |
| Year 5 | 1.48B | 3B | 202% |

> 注：高通胀率是动态发行机制的特点，通胀与实际使用量挂钩，而非通胀即稀释。

---

## 6. 质押机制

### 6.1 Provider 质押等级

| 等级 | 最低质押 | 权重倍数 | 权益 |
|------|----------|----------|------|
| **Basic** | 1,000 SHARE | 1.0x | 参与挖矿，基础权重 |
| **Verified** | 10,000 SHARE | 1.5x | 认证标识，优先推荐 |
| **Premium** | 100,000 SHARE | 2.0x | 高优先级，专属支持 |
| **Enterprise** | 1,000,000 SHARE | 3.0x | 最高优先级，专属对接 |

### 6.2 质押收益

| 等级 | 基础收益 | 权重收益 | 总收益 |
|------|----------|----------|--------|
| Basic | 85% | × 1.0 | 85% |
| Verified | 85% | × 1.5 | 127.5% |
| Premium | 85% | × 2.0 | 170% |
| Enterprise | 85% | × 3.0 | 255% |

### 6.3 质押惩罚

| 违规行为 | 惩罚 | 描述 |
|----------|------|------|
| 响应超时 | 扣除 1% 质押 | 单次超时 > 30s |
| 服务不可用 | 扣除 5% 质押 | 连续 3 次心跳失败 |
| 错误率高 | 扣除 10% 质押 | 错误率 > 10% |
| 虚假报告 | 扣除 50% 质押 | 故意报告错误用量 |
| 恶意行为 | 扣除 100% 质押 | 欺诈、攻击等 |

### 6.4 质押流程

```
1. Provider 准备质押资金
   │
2. 调用 stake() 合约方法
   │
3. 锁定 SHARE Token
   │
4. 获得对应等级权限
   │
5. 开始提供服务
   │
6. 定期领取收益
   │
7. 如需退出，调用 unstake()
   │
8. 等待解锁期 (7 天)
   │
9. 取回质押 (如有惩罚则扣除)
```

### 6.5 解锁期

| 情况 | 解锁期 |
|------|--------|
| 正常退出 | 7 天 |
| 被惩罚后 | 14 天 |
| 恶意行为 | 永久锁定 |

---

## 7. 代币用途

### 7.1 支付媒介

| 用途 | 描述 |
|------|------|
| API 调用支付 | Consumer 使用 SHARE 支付 LLM API 费用 |
| 优先队列 | 支付额外费用获得优先处理 |
| SLA 保障 | 支付费用获得服务等级保障 |

### 7.2 质押

| 用途 | 描述 |
|------|------|
| Provider 质押 | 成为 Provider 必须质押 |
| 用户质押 | 质押可获得费用折扣 |
| 流动性质押 | 参与 DeFi 质押获取收益 |

### 7.3 治理

| 治理项 | 描述 |
|--------|------|
| 铸造系数调整 | 投票决定模型铸造系数 |
| 分配比例调整 | 投票决定分配比例变化 |
| 协议升级 | 投票决定协议升级方案 |
| 资金使用 | 投票决定 Treasury 资金使用 |

### 7.4 费用折扣

| 质押量 | 折扣 |
|--------|------|
| 0 SHARE | 0% |
| 1,000 SHARE | 5% |
| 10,000 SHARE | 10% |
| 100,000 SHARE | 20% |
| 1,000,000 SHARE | 30% |

---

## 8. 价格机制

### 8.1 定价模型

```
实际价格 = 基础价格 × 市场系数 × 质押折扣

其中:
- 基础价格: LLM 服务商官方定价
- 市场系数: 供需调节 (0.8 - 1.5)
- 质押折扣: 根据质押等级 (0.7 - 1.0)
```

### 8.2 市场系数

| 供需状态 | 市场系数 |
|----------|----------|
| 供过于求 (> 200% 容量) | 0.8 |
| 供略大于求 (120-200%) | 0.9 |
| 供需平衡 (80-120%) | 1.0 |
| 供略小于求 (50-80%) | 1.2 |
| 供不应求 (< 50% 容量) | 1.5 |

### 8.3 铸造系数调整机制

| 触发条件 | 调整方向 | 调整幅度 | 冷却期 |
|----------|----------|----------|--------|
| SHARE 价格 > $1.00 | 降低 | -10% | 7 天 |
| SHARE 价格 < $0.10 | 提高 | +10% | 7 天 |
| 使用量增长 > 50%/月 | 降低 | -5% | 14 天 |
| 使用量下降 > 30%/月 | 提高 | +5% | 14 天 |
| Provider 数量 > 1000 | 降低 | -3% | 30 天 |
| Provider 数量 < 100 | 提高 | +3% | 30 天 |

### 8.4 价格稳定机制

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           价格稳定机制                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   价格上涨时:                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ SHARE ↑ → 降低铸造系数 → 减少新币供应 → 缓解上涨压力                 │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   价格下跌时:                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ SHARE ↓ → 提高铸造系数 → 增加 Provider 收益 → 吸引更多服务           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. 经济模型

### 9.1 价值流

```
Consumer 支付 SHARE
        │
        ├── 85% ──> Provider (服务提供者)
        │              │
        │              ├── 运营成本 (LLM API 费用)
        │              └── 利润
        │
        ├── 10% ──> Treasury (协议发展)
        │               │
        │               ├── 生态基金
        │               ├── 运营成本
        │               └── 市场推广
        │
        └── 5% ──> Liquidity Pool (流动性激励)
                         │
                         └── LP 提供者奖励
```

### 9.2 通胀/通缩机制

| 机制 | 类型 | 描述 |
|------|------|------|
| 动态发行 | 通胀 | 按使用量铸造新币 |
| 质押锁定 | 通缩 | 减少流通供应量 |
| 可选销毁 | 通缩 | DAO 可决定销毁部分收益 |

### 9.3 经济循环

```
         ┌─────────────────────────────────────────────────────┐
         │                                                     │
         ▼                                                     │
    Consumer                                            Provider
        │                                                     │
        │  支付 SHARE                                          │
        │─────────────────────────────────────────────────────>│
        │                                                     │
        │  LLM API 服务                                        │
        │<─────────────────────────────────────────────────────│
        │                                                     │
        │                                    新铸造 SHARE       │
        │                               (85% 给 Provider)      │
        │                                                     │
        └─────────────────────────────────────────────────────┘
                              ↑
                              │
                         使用量增长
                              │
                         更多 SHARE 铸造
```

### 9.4 可持续性分析

| 指标 | 分析 |
|------|------|
| **收入来源** | API 服务费用差价 |
| **成本** | LLM API 成本、网络运营成本 |
| **利润** | 差价 + 铸造收益 |
| **增长驱动** | LLM 市场增长、网络效应 |

---

## 10. 智能合约接口

### 10.1 SHARE Token 合约

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";

contract ShareToken is ERC20, AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant GOVERNOR_ROLE = keccak256("GOVERNOR_ROLE");
    
    // 铸造系数映射
    mapping(string => uint256) public mintingCoefficients;
    
    constructor() ERC20("ShareToken", "SHARE") {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(MINTER_ROLE, msg.sender);
        _grantRole(GOVERNOR_ROLE, msg.sender);
    }
    
    /**
     * @notice 按用量铸造 SHARE
     * @param model 模型名称
     * @param tokenConsumed 消耗的 token 数量
     * @param provider Provider 地址
     */
    function mintByUsage(
        string memory model,
        uint256 tokenConsumed,
        address provider
    ) external onlyRole(MINTER_ROLE) {
        uint256 coefficient = mintingCoefficients[model];
        require(coefficient > 0, "Model not supported");
        
        uint256 amount = (tokenConsumed * coefficient) / 1000;
        
        // 分配: 85% Provider, 10% Treasury, 5% Liquidity
        _mint(provider, (amount * 85) / 100);
        _mint(treasury, (amount * 10) / 100);
        _mint(liquidityPool, (amount * 5) / 100);
    }
    
    /**
     * @notice 更新铸造系数
     */
    function updateCoefficient(
        string memory model,
        uint256 newCoefficient
    ) external onlyRole(GOVERNOR_ROLE) {
        mintingCoefficients[model] = newCoefficient;
        emit CoefficientUpdated(model, newCoefficient);
    }
    
    event CoefficientUpdated(string model, uint256 coefficient);
}
```

### 10.2 质押合约

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract StakingContract is ReentrancyGuard {
    IERC20 public shareToken;
    
    // 质押等级
    enum Tier { Basic, Verified, Premium, Enterprise }
    
    // 质押信息
    struct StakeInfo {
        uint256 amount;
        uint256 startTime;
        Tier tier;
        uint256 rewardsDebt;
    }
    
    mapping(address => StakeInfo) public stakes;
    
    // 等级要求
    mapping(Tier => uint256) public tierRequirements;
    
    // 惩罚记录
    mapping(address => uint256) public penalties;
    
    event Staked(address indexed user, uint256 amount, Tier tier);
    event Unstaked(address indexed user, uint256 amount);
    event PenaltyApplied(address indexed user, uint256 amount);
    
    constructor(address _shareToken) {
        shareToken = IERC20(_shareToken);
        
        tierRequirements[Tier.Basic] = 1000 * 10**18;
        tierRequirements[Tier.Verified] = 10000 * 10**18;
        tierRequirements[Tier.Premium] = 100000 * 10**18;
        tierRequirements[Tier.Enterprise] = 1000000 * 10**18;
    }
    
    /**
     * @notice 质押 SHARE
     */
    function stake(uint256 amount) external nonReentrant {
        require(amount > 0, "Amount must be > 0");
        
        shareToken.transferFrom(msg.sender, address(this), amount);
        
        uint256 newAmount = stakes[msg.sender].amount + amount;
        Tier tier = _calculateTier(newAmount);
        
        stakes[msg.sender] = StakeInfo({
            amount: newAmount,
            startTime: block.timestamp,
            tier: tier,
            rewardsDebt: 0
        });
        
        emit Staked(msg.sender, amount, tier);
    }
    
    /**
     * @notice 解除质押
     */
    function unstake(uint256 amount) external nonReentrant {
        require(stakes[msg.sender].amount >= amount, "Insufficient stake");
        
        // 应用惩罚
        uint256 penalty = penalties[msg.sender];
        uint256 actualAmount = amount;
        
        if (penalty > 0) {
            actualAmount = amount > penalty ? amount - penalty : 0;
            penalties[msg.sender] = amount > penalty ? penalty - amount : 0;
        }
        
        stakes[msg.sender].amount -= amount;
        stakes[msg.sender].tier = _calculateTier(stakes[msg.sender].amount);
        
        shareToken.transfer(msg.sender, actualAmount);
        
        emit Unstaked(msg.sender, actualAmount);
    }
    
    /**
     * @notice 应用惩罚
     */
    function applyPenalty(address user, uint256 amount) external {
        // 只有授权的合约可以调用
        require(hasRole(PENALTY_ROLE, msg.sender), "Not authorized");
        
        uint256 maxPenalty = stakes[user].amount;
        uint256 actualPenalty = amount > maxPenalty ? maxPenalty : amount;
        
        penalties[user] += actualPenalty;
        
        emit PenaltyApplied(user, actualPenalty);
    }
    
    /**
     * @notice 计算等级
     */
    function _calculateTier(uint256 amount) internal view returns (Tier) {
        if (amount >= tierRequirements[Tier.Enterprise]) return Tier.Enterprise;
        if (amount >= tierRequirements[Tier.Premium]) return Tier.Premium;
        if (amount >= tierRequirements[Tier.Verified]) return Tier.Verified;
        return Tier.Basic;
    }
    
    /**
     * @notice 获取权重倍数
     */
    function getWeightMultiplier(Tier tier) public pure returns (uint256) {
        if (tier == Tier.Enterprise) return 3;
        if (tier == Tier.Premium) return 2;
        if (tier == Tier.Verified) return 15; // 1.5x, scaled
        return 10; // 1x, scaled
    }
}
```

---

## 11. 治理参数

### 11.1 可调参数

| 参数 | 当前值 | 可调范围 | 调整方式 | 冷却期 |
|------|--------|----------|----------|--------|
| 铸造系数 | 见 3.2 节 | ±20% | DAO 投票 | 7 天 |
| 分配比例 | 85/10/5 | ±5% | DAO 投票 | 14 天 |
| 质押要求 | 1K-1M | 可变 | DAO 投票 | 30 天 |
| 惩罚比例 | 1-100% | 可变 | DAO 投票 | 7 天 |
| 市场系数范围 | 0.8-1.5 | 可变 | DAO 投票 | 7 天 |

### 11.2 治理流程

```
1. 提案
   └── 持有 > 1M SHARE 可发起提案
   
2. 讨论
   └── 7 天讨论期
   
3. 投票
   └── 7 天投票期
   └── 需 > 10% 参与率
   └── 需 > 50% 支持率
   
4. 执行
   └── 2 天时间锁后执行
```

### 11.3 紧急情况

| 情况 | 处理方式 |
|------|----------|
| 合约漏洞 | 安全委员会可暂停 |
| 市场异常 | 临时调整系数 |
| 攻击事件 | 紧急冻结 |

---

## 附录

### A. 术语表

| 术语 | 定义 |
|------|------|
| SHARE | LLM Share Network 的原生代币 |
| 铸造 | 根据用量生成新 SHARE 的过程 |
| 铸造系数 | 每个 LLM 模型的 SHARE 产出率 |
| 质押 | 锁定 SHARE 以获得服务资格 |
| 惩罚 | 违规行为导致的质押扣除 |

### B. 参考文档

- [核心协议规范](./protocol-spec.md)
- [API 规范](./api-spec.md)
- [0G Chain 文档](https://docs.0g.ai/)

---

**注**: 区块链层为可选组件，协议核心功能可在无区块链环境下运行。

---

<div align="center">

**LLM Share Protocol v1.0 - 代币经济规范**  
*Token（LLM）即 Token（ERC20）*

</div>
