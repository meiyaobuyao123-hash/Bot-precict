# 预测市场 Bot 盈利策略深度调研报告

> 调研时间：2026-03-25
> 调研范围：Polymarket、Kalshi、Manifold 等主流预测市场平台的 Bot 盈利模式

---

## 目录

1. [预测市场概览](#1-预测市场概览)
2. [主流预测市场平台对比](#2-主流预测市场平台对比)
3. [Bot 盈利核心策略](#3-bot-盈利核心策略)
4. [知名盈利 Bot / 交易者案例](#4-知名盈利-bot--交易者案例)
5. [技术架构与实现](#5-技术架构与实现)
6. [风险管理体系](#6-风险管理体系)
7. [Agent-Trading 项目分析](#7-agent-trading-项目分析)
8. [市场趋势与前沿动态](#8-市场趋势与前沿动态)
9. [Bot 开发入门路线图](#9-bot-开发入门路线图)
10. [总结与建议](#10-总结与建议)

---

## 1. 预测市场概览

预测市场（Prediction Market）是一种让参与者通过买卖事件合约来表达对未来事件概率判断的市场。每个合约在事件发生时支付 $1.00，未发生时支付 $0.00。合约价格即反映市场对事件发生概率的共识。

**核心特征：**
- 二元结果合约（YES/NO），价格范围 $0.00-$1.00
- 做市商和交易者通过价差、信息优势、套利获利
- 87% 的 Polymarket 交易者亏损，仅 7-8% 的钱包持续盈利
- Bot 平均利润 $206,000（85%+ 胜率），远超人类交易者的 $100,000

---

## 2. 主流预测市场平台对比

### 2.1 加密/去中心化平台

| 平台 | 链 | 特点 | Bot 友好度 |
|------|------|------|---------|
| **Polymarket** | Polygon | 最大交易量，混合CLOB（链下撮合+链上结算），ERC-1155条件代币 | ⭐⭐⭐⭐⭐ |
| **Augur** | Ethereum | 完全去中心化，REP代币预言机 | ⭐⭐⭐ |
| **Predict.fun** | - | 新兴平台 | ⭐⭐⭐ |
| **Limitless** | - | 新兴平台 | ⭐⭐⭐ |

### 2.2 受监管/中心化平台

| 平台 | 监管 | 特点 | Bot 友好度 |
|------|------|------|---------|
| **Kalshi** | CFTC | 美国合规交易所，REST API | ⭐⭐⭐⭐ |
| **Robinhood** | SEC/FINRA | 新增预测市场合约 | ⭐⭐ |

### 2.3 研究/模拟平台

| 平台 | 类型 | 特点 |
|------|------|------|
| **Manifold Markets** | 模拟币 | 开放API，活跃Bot生态，Bot可达钻石排名 |
| **Metaculus** | 预测 | 侧重校准度评估，MetaculusBot可跨平台套利 |

### 2.4 Polymarket 技术架构

Polymarket 采用混合架构，是目前最重要的预测市场：

```
┌──────────────────────────────────────────────────┐
│                  交易者 / Bot                      │
├──────────────────────────────────────────────────┤
│        EIP-712 签名订单（钱包认证）                  │
├──────────────────────────────────────────────────┤
│  链下撮合引擎（CLOB）     │   链上结算（Polygon）    │
│  - REST API              │   - ERC-1155 条件代币   │
│  - WebSocket 实时数据     │   - 非托管（用户持有私钥）│
│  - 零 Maker 费用         │   - 透明可审计           │
├──────────────────────────────────────────────────┤
│              Maker费用 = 0 | Taker费用 = 动态       │
└──────────────────────────────────────────────────┘
```

---

## 3. Bot 盈利核心策略

### 3.1 延迟套利（Latency Arbitrage）——最暴利

**原理：** 预测市场中的短期加密货币合约（如"BTC 15分钟内是否突破 $X？"）存在价格滞后。Bot 监控 Binance/Coinbase 的现货价格，当现货已确认方向但预测市场尚未调整时，立即买入几乎确定的结果。

**典型收益：**
- 某 Bot 用 **$313 本金在一个月内赚到 $438,000**，胜率 98%
- 每笔下注 $4,000-$5,000，利用 BTC 15分钟市场的价格馈送延迟

**关键指标：**
- 机会窗口：2024年平均 12.3秒 → 2026年平均 2.7秒（竞争加剧）
- 73% 的利润被延迟 < 100ms 的 Bot 捕获
- Polymarket 已对15分钟加密市场引入动态 Taker 费用作为应对

```
现货交易所价格确认方向
       │
       ▼ (~100ms)
Bot 检测到价格差异
       │
       ▼ (~50ms)
Bot 在预测市场下单买入
       │
       ▼ (2-15秒后)
预测市场价格跟上 → Bot 获利
```

### 3.2 结构性套利（Dutch Book / Sum-to-One）——最稳定

**原理：** 同一事件的 YES + NO 价格理论上应为 $1.00。当两者之和低于 $1.00 时，同时买入双方即可锁定无风险利润。

**数据：**
- 2024年4月至2025年4月，套利交易者从 Polymarket 提取约 **$4,000万** 利润
- 机会虽小但频繁，适合高频自动化

**示例：**
```
市场状态：
  YES 价格 = $0.47
  NO  价格 = $0.51
  合计 = $0.98 (< $1.00)

Bot 操作：
  买入 YES @ $0.47
  买入 NO  @ $0.51
  总成本 = $0.98

无论结果如何，收回 $1.00
利润 = $0.02 / 轮 (2.04% 无风险回报)
```

### 3.3 跨平台套利（Cross-Platform Arbitrage）——新蓝海

**原理：** 不同平台对同一事件的定价可能不同。同时在低价平台买入、高价平台卖出。

**常见套利对：**
- Polymarket vs Kalshi
- Polymarket vs Robinhood
- Polymarket vs Manifold

**工具：**
- Eventarb（价格监控）
- `kalshi-poly-arb`（GitHub 开源套利 Bot）

**示例：**
```
同一事件"2026年美国GDP增长 > 3%"：
  Polymarket YES = $0.42
  Kalshi     NO  = $0.55

操作：
  Polymarket 买 YES @ $0.42
  Kalshi     买 NO  @ $0.55
  总成本 = $0.97

无论结果：收回 $1.00
利润 = $0.03 (3.09% 无风险)
```

### 3.4 做市（Market Making）——持续现金流

**原理：** 持续在 YES 和 NO 两侧挂单，捕获买卖价差。Polymarket 对 Maker 零手续费，使做市策略可行。

**关键挑战：**
- 逆向选择（Adverse Selection）：知情交易者系统性地与朴素做市商对手交易
- 库存风险：预测合约最终结算为 0 或 1，持有亏损方意味着全部损失

**盈利做市 Bot 的特征：**
- 动态价差调整（波动加大时扩大价差）
- 逆向选择模型（检测知情交易信号时撤单）
- 库存管理（限制单边敞口）

```
做市示例：
  挂买单 YES @ $0.48
  挂卖单 YES @ $0.52
  价差 = $0.04

  每完成一组买卖循环 → 利润 $0.04/合约
  日成交 1000 组 → 日利润 $40
```

### 3.5 AI/LLM 预测优势（AI Forecasting Edge）——未来趋势

**原理：** 利用大语言模型（GPT-4.5、Claude、Gemini）对事件概率进行估计。当模型集成概率与市场价格存在显著差异时下注。

**当前水平：**
- GPT-4.5 Brier Score = 0.101（超级预测者 = 0.081，差距在缩小）
- 预计 2026年11月前 LLM 将达到超级预测者水平
- 多模型集成（3+ LLM）效果优于单一模型

**实践案例：**
- Manifold 上的 LLM Bot 实现 10倍回报，排名联赛第4
- 多模型一致性信号比单模型更可靠

```
AI预测流水线：
  ┌─────────┐  ┌─────────┐  ┌─────────┐
  │ GPT-4.5 │  │  Claude  │  │ Gemini  │
  └────┬────┘  └────┬────┘  └────┬────┘
       │            │            │
       └────────┬───┘────────────┘
                ▼
        集成概率估计 (加权平均)
                │
                ▼
        与市场价格比较
                │
        ┌───────┴───────┐
        ▼               ▼
  差异 > 阈值      差异 < 阈值
   → 下注           → 不交易
```

### 3.6 跟单交易（Copy Trading / Whale Following）

**原理：** 追踪链上高胜率钱包（"鲸鱼"），按比例复制其交易。

**工具：** Polywhaler 等链上追踪工具
**案例：** 有经验的跟单交易者在数月内净赚 $35,000

### 3.7 情绪与新闻分析（Sentiment & News Analysis）

**原理：** 实时抓取新闻、社交媒体和链上数据，在信息被市场定价前做出反应。

**速度优势：** Bot 可在毫秒级别反应，而人类需要数分钟。

---

## 4. 知名盈利 Bot / 交易者案例

| 交易者/Bot | 利润 | 策略 | 详情 |
|-----------|------|------|------|
| **Theo (Fredi9999)** | **$8,500万+** | 方向性押注（特朗普大选） | 法国交易者，Chainalysis 识别出 11+ 账户，法国政府已调查 |
| **0x8dxd Bot** | **$438,000**（起始$313） | 延迟套利（BTC 15分钟市场） | 胜率 98%，每笔 $4-5K，2025年12月 |
| **匿名套利Bot群体** | **$4,000万**（累计） | 结构性+延迟套利 | 2024年4月-2025年4月期间 |
| **Igor Mikerin 分析的Bot** | **$220万** | 套利 | 两个月运营期 |
| **OpenClaw Bot** | **$115,000** | 自动化交易 | 在 Polymarket 上单周收益 |
| **"Fish"** | **~$250,000** | 套利+剥头皮 | 知名 Polymarket 交易者 |
| **伊朗局势交易者** | **~$100万** | 地缘政治方向性押注 | 93% 胜率，2026年3月 |

### 关键数据

- **87%** 的 Polymarket 交易者亏损
- 仅 **7-8%** 的钱包持续盈利
- Top 100 钱包仅占总净盈利账户的 **12.7%**
- Bot 平均利润 **$206,000**（胜率 85%+），远超人类交易者

---

## 5. 技术架构与实现

### 5.1 技术栈总览

| 层级 | 推荐技术 | 说明 |
|------|---------|------|
| **核心语言** | Python / TypeScript / Rust | Python 快速原型，Rust 追求低延迟 |
| **AI 模型** | GPT-4.5 + Claude + Gemini | 多模型集成提高预测准确度 |
| **数据源** | Binance/Coinbase WebSocket, 新闻API, Twitter | 实时价格+舆情 |
| **交易框架** | NautilusTrader, 自建 | 回测+实盘一体化 |
| **基础设施** | 低延迟VPS（QuantVPS等） | 靠近交易所服务器 |

### 5.2 关键开源项目

| 项目 | 地址 | 描述 |
|------|------|------|
| **Polymarket/agents** | github.com/Polymarket/agents | 官方 AI Agent 框架 |
| **py-clob-client** | github.com/Polymarket/py-clob-client | 官方 Python CLOB 客户端 |
| **Polymarket-Trading-Bot** | github.com/dylanpersonguy/Polymarket-Trading-Bot | 7种策略，53K+行 TypeScript |
| **OctoBot-Prediction-Market** | github.com/Drakkar-Software/OctoBot-Prediction-Market | 跟单+套利，带GUI |
| **PredictOS** | github.com/PredictionXBT/PredictOS | 统一跨平台框架 |
| **poly-maker** | github.com/warproxxx/poly-maker | 做市Bot，Google Sheets配置 |
| **kalshi-poly-arb** | github.com/kalshi-poly-arb | 跨平台套利Bot |

### 5.3 典型 Bot 架构

```
┌─────────────────────────────────────────────────────────┐
│                      数据采集层                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ 价格Feed │  │ 新闻API  │  │ 社交媒体  │  │ 链上数据  │ │
│  │(Binance) │  │(NewsAPI) │  │(Twitter) │  │(区块链)  │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
│       └──────────────┴──────────────┴──────────────┘     │
│                         │                                │
├─────────────────────────▼────────────────────────────────┤
│                      信号生成层                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │ 延迟套利检测 │  │ 结构套利检测 │  │ AI概率估计引擎  │  │
│  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘  │
│         └────────────────┴──────────────────┘            │
│                         │                                │
├─────────────────────────▼────────────────────────────────┤
│                      决策引擎层                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │ Kelly仓位计算│  │ 风险管理过滤 │  │ 信号置信度评估  │  │
│  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘  │
│         └────────────────┴──────────────────┘            │
│                         │                                │
├─────────────────────────▼────────────────────────────────┤
│                      执行层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │ Polymarket   │  │ Kalshi API   │  │ 订单管理&记录  │  │
│  │ CLOB API     │  │              │  │                │  │
│  └──────────────┘  └──────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 5.4 Polymarket API 接入要点

```python
# Python 示例 — 连接 Polymarket CLOB
from py_clob_client.client import ClobClient

client = ClobClient(
    host="https://clob.polymarket.com",
    key=API_KEY,
    chain_id=137,  # Polygon
    signature_type=2,  # EIP-712
    funder=WALLET_ADDRESS
)

# 获取市场信息
markets = client.get_markets()

# 下单
order = client.create_order(
    token_id="TOKEN_ID",
    price=0.45,
    size=100,
    side="BUY"
)
client.post_order(order)
```

---

## 6. 风险管理体系

### 6.1 仓位管理

| 规则 | 参数 | 说明 |
|------|------|------|
| **Kelly 准则** | f* = (bp - q) / b | 修正 Kelly（取半Kelly或1/4 Kelly）限制风险 |
| **单笔上限** | 1-2% 总资金 | 单次交易不超过总资金的2% |
| **信号强度缩放** | 高信心 → 大仓位 | 根据信号置信度线性调整 |
| **波动率调整** | 高波动 → 减仓 | 市场剧烈波动时缩小仓位 |

### 6.2 组合控制

- 最大单市场仓位限额
- 总组合敞口上限
- 相关性敞口限制（相关市场合并计算）
- 价格过滤（避免在接近 0 或 1 时交易，利润空间过小）
- 止损阈值（单笔和总体）

### 6.3 预测市场特有风险

| 风险类型 | 描述 | 应对措施 |
|---------|------|---------|
| **库存风险** | 合约结算为 0 或 1，持有亏损方=全损 | 严格仓位上限+及时止损 |
| **逆向选择** | 知情交易者与做市商反向交易 | 检测知情交易信号时自动撤单 |
| **结算风险** | 不同平台可能对事件结果定义不同 | 仔细阅读合约条款 |
| **流动性风险** | 大单会移动价格 | 拆单执行+滑点控制 |
| **平台风险** | 规则变更、费用调整、服务中断 | 多平台分散+持续监控 |

### 6.4 资金部署策略

1. **渐进部署**：初始仅投入计划资金的 10-20%
2. **验证阶段**：完成 30-50 笔交易后评估策略有效性
3. **逐步放量**：策略验证后逐步增加资金
4. **定期审计**：每周复查策略表现和风险指标

---

## 7. Agent-Trading 项目分析

> 注：`Bot-precict` 仓库当前为空。同账号下的 **Agent-Trading** 仓库包含了完整的加密货币交易 Bot 系统，以下为该项目的详细分析。

### 7.1 项目定位

Agent-Trading 是一个 **双轨道 AI 驱动加密货币交易智能平台**：

- **内部轨道**：监控 pump.fun 早期代币（Solana链，Bonding Curve 进度 3-35%），每日推送最多10个优质代币
- **外部轨道**：多链热门币排名（Solana、BSC、Base、Ethereum），每2小时更新，使用规则引擎+XGBoost ML

### 7.2 核心技术栈

| 层级 | 技术 |
|------|------|
| **后端** | Python, FastAPI, APScheduler |
| **移动端** | Flutter/Dart 3.x, Riverpod, GoRouter |
| **Web端** | Next.js, TypeScript |
| **数据库** | Supabase (PostgreSQL), Upstash Redis |
| **AI/ML** | Claude API (Sonnet/Haiku), XGBoost, SHAP, HMM |
| **区块链** | Solana (Helius WebSocket), EVM链 (OKX Wallet API) |
| **DEX** | OKX DEX 聚合器 v6, Jupiter (Solana), 1inch (EVM) |
| **数据源** | pump.fun WebSocket, GeckoTerminal, DexScreener, GoPlus, Dune, Twitter |

### 7.3 代币评分体系

**A. Pump.fun 代币评分（0-100分，7维度）：**

| 维度 | 权重 | 说明 |
|------|------|------|
| 买卖比 | 25% | 资金流向 |
| 聪明钱参与 | 20% | 精英钱包权重3x |
| 流入加速度 | 15% | 近期动量 vs 基线 |
| 创建者历史 | 15% | 历史成功率 |
| 买家多样性 | 10% | 集中度风险 |
| 社交完整度 | 10% | 社交信号 |
| 进度速度 | 5% | Bonding Curve推进 |
| 大额买入加分 | +5分 | 鲸鱼活动 |

**B. 热门币评分（M+Q+P = 50+30+20 = 100分）：**

- **动量 (50分)**：1h/24h价格变化、成交量加速、买压比率、动量新鲜度
- **质量 (30分)**：持有者数量、社交存在感、安全评估(GoPlus)、持有者集中度
- **潜力 (20分)**：市值定位(对数尺度)、代币年龄(7-30天黄金窗口)、多时间框架共振

### 7.4 AI 决策管线（3级）

```
Level 1 (免费)：纯规则引擎，无LLM调用，零成本
       │
Level 2 (~$0.003)：单次 Claude Sonnet 快速评估
       │
Level 3 (~$0.015)：完整多Agent管线
  ┌────┴────┐
  │ 3个并行分析师 │
  │ (技术/情绪/链上) │
  └────┬────┘
       │
  ┌────▼────┐
  │ 记忆集成  │ (情景记忆 + 工作记忆 + 体制检测)
  └────┬────┘
       │
  ┌────▼────┐
  │ 多空辩论  │ (牛熊观点对抗)
  └────┬────┘
       │
  ┌────▼────┐
  │ 决策Agent │ (置信度: 买入≥0.6, 卖出≥0.5)
  └────┬────┘
       │
  ┌────▼────┐
  │ 风险审查  │ (APPROVE / REDUCE / REJECT)
  └─────────┘
```

### 7.5 市场体制检测（3阶段）

1. **CUSUM** 变点检测（每根K线收盘时）
2. **HMM** 隐马尔可夫模型状态分类（每30分钟）
3. **Claude Haiku** 在体制转换时生成叙事说明

**7种市场状态：**
- TRENDING_UP / TRENDING_DOWN / RANGING / HIGH_VOLATILITY / BREAKOUT / RECOVERY / CRISIS

**危机检测器（1分钟频率）：**
- BTC 15分钟跌幅 > 5%
- 清算量 > $5亿/小时
- 资金费率 < -0.1%

### 7.6 风控参数

| 类别 | 参数 |
|------|------|
| 单笔上限 | ~$200 |
| 单笔占比 | 最大10%组合 |
| 并发持仓 | 最多20个 |
| 单笔止损 | 30% |
| 日亏损上限 | $50 |
| 周亏损上限 | $200 |
| 交易间隔 | 最短60秒 |
| 小时上限 | 5笔/小时 |
| 日上限 | 20笔/天 |
| 止盈 | 100% |
| 追踪止损 | 盈利50%后启动15%追踪 |
| 熔断 | 触发限额后暂停60分钟 |

### 7.7 Smart Money 追踪

- **1,506个钱包地址**（三级：矿工、Top持有者、Dune Analytics查询）
- Solana：Helius WebSocket，~400ms延迟
- EVM链：OKX Wallet API，5秒轮询，~2.5秒感知
- 分层分类：Elite/Verified/Watching（基于胜率和交易数）

### 7.8 KOL 系统

- **212个KOL账户**通过Twitter API监控
- 推文采集：每30分钟
- 共振信号检测：每小时
- 每日准确率评估
- 情绪评分集成到交易决策

---

## 8. 市场趋势与前沿动态

### 8.1 2024-2026 关键事件

| 时间 | 事件 | 影响 |
|------|------|------|
| 2024.04-2025.04 | 套利Bot从Polymarket提取$4,000万 | 暴露市场结构性低效 |
| 2024年底 | Theo/Fredi9999身份曝光，$8,500万利润 | 法国政府调查 |
| 2025.12 | $313→$438K延迟套利Bot | 引发平台费率改革 |
| 2026初 | Polymarket引入动态Taker费 | 打击延迟套利 |
| 2025 | CFTC创新工作组覆盖加密+AI+预测市场 | 监管明朗化 |
| 2026.03 | 伊朗局势交易者赚近$100万，93%胜率 | 引发信息优势vs内幕争议 |

### 8.2 趋势判断

1. **套利窗口急剧收窄**：从12.3秒→2.7秒，竞争白热化
2. **AI预测能力逼近人类**：预计2026年11月LLM达到超级预测者水平
3. **平台反Bot措施升级**：动态费率、速率限制
4. **跨平台套利成为新蓝海**：随着Kalshi、Robinhood入局，跨平台价差机会增多
5. **生态爆发**：Polymarket生态已有 170+ 工具/Bot/产品
6. **Bot 主导趋势加强**：人类交易者越来越难与自动化系统竞争

---

## 9. Bot 开发入门路线图

### 阶段一：学习与模拟（1-2周）

1. 注册 Manifold Markets（模拟币，零风险）
2. 阅读 Polymarket CLOB 文档
3. 用 `py-clob-client` 连接 Polymarket 测试环境
4. 实现简单的结构性套利检测（YES+NO < $1.00）
5. 在 Manifold 上部署第一个 Bot

### 阶段二：策略开发（2-4周）

1. 实现延迟套利检测器（需低延迟VPS）
2. 集成 AI 概率估计（Claude/GPT API）
3. 实现 Kelly 仓位计算
4. 构建回测框架验证策略
5. 纸盘交易 30-50 笔

### 阶段三：实盘部署（持续）

1. 以计划资金的 10-20% 开始实盘
2. 实时监控+报警系统
3. 每周复盘策略表现
4. 逐步增加资金和策略多样性
5. 探索跨平台套利

### 推荐学习资源

- Polymarket 官方文档：docs.polymarket.com
- Polymarket/agents（GitHub）：官方 AI Agent 框架
- NautilusTrader：专业级回测+实盘框架
- PredictOS：统一跨平台框架

---

## 10. 总结与建议

### 核心结论

1. **预测市场Bot是可以盈利的**，但仅有约 7-8% 的参与者持续盈利
2. **最赚钱的策略**是延迟套利（暴利但窗口收窄）和结构性套利（稳定但利润薄）
3. **AI/LLM预测**是未来最有潜力的方向，随着模型能力提升，信息优势将成为核心竞争力
4. **技术门槛在提高**：亚100ms执行、多模型AI、精密风控已成为盈利Bot的标配
5. **风控是生存底线**：87%的参与者亏损，没有严格风控的Bot注定失败

### 策略优先级建议

| 优先级 | 策略 | 原因 |
|--------|------|------|
| 🥇 高 | 跨平台套利 | 新蓝海，竞争较少，风险可控 |
| 🥇 高 | AI概率估计+方向性交易 | 长期竞争壁垒，随模型进步而增强 |
| 🥈 中 | 结构性套利 | 稳定但利润薄，适合作为基础策略 |
| 🥉 低 | 延迟套利 | 暴利但窗口极窄，需要极高技术投入 |
| 🥉 低 | 纯做市 | 逆向选择风险大，需要深厚的做市经验 |

### Agent-Trading 项目评价

Agent-Trading 是一个**架构完善、功能全面**的加密货币交易Bot系统。其亮点在于：
- 多维度代币评分体系（规则+ML双引擎）
- 3级AI决策管线（成本可控的渐进式分析）
- 完整的市场体制检测（CUSUM+HMM+LLM）
- 严格的多层风控体系

如果要将其扩展到预测市场领域，核心需要增加：
1. 预测市场API集成（Polymarket CLOB、Kalshi API）
2. 事件概率估计模块（利用现有的多Agent辩论框架）
3. 跨平台套利检测
4. 预测市场特有的仓位管理（二元结算特性）

---

## 参考资料

- [Arbitrage Bots Dominate Polymarket With Millions in Profits - Yahoo Finance](https://finance.yahoo.com/news/arbitrage-bots-dominate-polymarket-millions-100000888.html)
- [Trading bot turns $313 into $438,000 on Polymarket - Finbold](https://finbold.com/trading-bot-turns-313-into-438000-on-polymarket-in-a-month/)
- [The Polymarket 'whale' actually made $85 million - Yahoo Finance](https://finance.yahoo.com/news/polymarket-whale-actually-made-85-050139914.html)
- [How AI is helping retail traders exploit prediction market 'glitches' - CoinDesk](https://www.coindesk.com/markets/2026/02/21/how-ai-is-helping-retail-traders-exploit-prediction-market-glitches-to-make-easy-money)
- [Prediction Markets Are Turning Into a Bot Playground - Finance Magnates](https://www.financemagnates.com/trending/prediction-markets-are-turning-into-a-bot-playground/)
- [Polymarket HFT: How Traders Use AI for Arbitrage - QuantVPS](https://www.quantvps.com/blog/polymarket-hft-traders-use-ai-arbitrage-mispricing)
- [How Prediction Market Arbitrage Works - Trevor Lasn](https://www.trevorlasn.com/blog/how-prediction-market-polymarket-kalshi-arbitrage-works)
- [Market Making on Prediction Markets: Complete 2026 Guide - NYC Servers](https://newyorkcityservers.com/blog/prediction-market-making-guide)
- [Polymarket CLOB Documentation](https://docs.polymarket.com/developers/CLOB/introduction)
- [How whales profit from Polymarket inefficiencies - Straits Markets](https://straits-markets.com/2026/02/02/how-whales-profit-from-polymarket-inefficiencies-arbitrage-bots-and-market-microstructure/)
- [Building a Prediction Market Arbitrage Bot - Substack](https://navnoorbawa.substack.com/p/building-a-prediction-market-arbitrage)
- [Polymarket Introduces Dynamic Fees - Finance Magnates](https://www.financemagnates.com/cryptocurrency/polymarket-introduces-dynamic-fees-to-curb-latency-arbitrage-in-short-term-crypto-markets/)
- [Polymarket/agents - GitHub](https://github.com/Polymarket/agents)
- [The Definitive Guide to the Polymarket Ecosystem - DeFi Prime](https://defiprime.com/definitive-guide-to-the-polymarket-ecosystem)
