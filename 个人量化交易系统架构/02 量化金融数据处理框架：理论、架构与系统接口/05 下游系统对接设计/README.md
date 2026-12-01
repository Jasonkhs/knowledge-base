# 05 下游系统对接设计

## 5. 下游系统对接设计

整体采用一个统一 Data Engine、多个独立 Consumer 的模式。三个系统读取同一套标准数据，但职责和读取范围不同。

### 5.1 对接 Strategy Engine

策略系统的职责是识别交易机会并产生信号。数据引擎提供：

- Market Snapshot：当前可用价格和市场状态。
- OHLCV History：历史 K 线。
- Returns：历史收益率。
- Volatility：波动率。
- Volume Features：成交量和活跃度特征。
- Funding Features：资金费率特征。
- Correlation：资产相关性。
- Liquidity Features：点差、深度和流动性指标（在数据可用时）。

建议策略输出 Signal，而不是把信号强度直接当作仓位：

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Literal

@dataclass
class StrategySignal:
    instrument_id: str
    direction: Literal[-1, 0, 1]
    signal_strength: float
    confidence: float
    holding_horizon: str
    generated_at: datetime
    available_at: datetime
    valid_until: datetime | None
    strategy_version: str
```

Signal、Forecast 和 Target Position 必须分开。若 PME 需要预期收益向量，应由独立 Return Estimator 根据策略信号、历史表现或预测模型生成，并记录估计方法和版本。

### 5.2 对接 Position Management Engine（PME）

PME 需要四组输入：

**A. Market Data**

| 字段 | 用途 |
|---|---|
| Last Price | 市场参考 |
| Bid / Ask | 可执行价格参考 |
| Mark Price | 合约风险估值 |
| Index Price | 合约价格偏离分析 |
| Funding Rate | 持仓现金流 |
| Volume / Depth | 流动性评估 |

**B. Risk Data**

| 字段 | 用途 |
|---|---|
| Historical Returns | 收益历史 |
| Volatility | 单资产风险 |
| Covariance Matrix | 组合风险 |
| Correlation Matrix | 资产关联 |
| ATR | 价格波动区间 |
| Expected Shortfall | 尾部风险估计 |
| Stress Scenarios | 压力情景输入 |

**C. Portfolio & Account Data**

| 字段 | 用途 |
|---|---|
| Equity | 账户权益 |
| Available Balance | 可用资金 |
| Current Positions | 当前持仓 |
| Gross Exposure | 总敞口 |
| Net Exposure | 净敞口 |
| Used Margin | 已用保证金 |
| Unrealized PnL | 未实现盈亏 |

**D. Instrument & Execution Constraints**

| 字段 | 用途 |
|---|---|
| Tick Size | 价格精度 |
| Lot Size | 数量精度 |
| Min Notional | 最小订单金额 |
| Contract Multiplier | 合约数量换算 |
| Fee Schedule | 手续费 |
| Liquidity Limits | 流动性约束 |
| Margin Rules | 保证金规则 |

账户状态来自 Account State Service；实盘读取交易所账户状态，回测读取模拟账户状态。产品规则和交易成本应有历史版本，避免回测使用今天的规则重算过去。

```mermaid
flowchart TD
    A["Data Engine"] --> B["Market Snapshot"]
    A --> C["Risk Snapshot"]
    A --> D["Instrument Specifications"]

    E["Strategy Engine"] --> F["Strategy Signal"]
    F --> G["Return Estimator"]
    G --> H["Expected Return Vector"]

    B --> I["PME Input Snapshot"]
    C --> I
    D --> I
    H --> I

    J["Account State Service"] --> I
    K["Current Portfolio State"] --> I

    I --> L["Portfolio Optimizer"]
    L --> M["Position Sizer"]
    M --> N["Independent Risk Controller"]
    N --> O["Target Positions"]
    O --> P["Execution Adapter"]
```

数据引擎提供市场和风险估计，不负责计算最终目标仓位。PME 负责将预期收益、协方差、当前账户、交易成本和约束结合，完成仓位优化与独立风险检查。

从数据角度，PME 至少需要：

- 预期收益向量 μ：来自 Strategy Signal 经 Return Estimator 形成的预测，不应由 Data Engine 擅自生成。
- 协方差矩阵 Σ：由 Risk Analytics 估计并提供。
- 账户权益、持仓、保证金和可用余额：来自 Account State Service。
- 产品规则、资金费率、点差和成本信息：来自 Reference / Market / Execution Data Services。

### 5.3 对接 Backtesting Engine

回测必须调用 Data Engine 的历史查询和回放接口，而不是自己读取另一套 CSV 并重新计算特征。

| 数据 | 回测用途 |
|---|---|
| Historical OHLCV | 历史行情 |
| Historical Features | 历史特征 |
| Funding History | 资金费现金流 |
| Mark Price History | 合约估值、风险与清算模拟 |
| Bid / Ask History | 成交成本估计 |
| Instrument Rules | 历史合约与订单约束 |
| Fee Schedule | 历史手续费 |
| Data Availability Time | PIT 与未来数据泄露控制 |
| Account / Portfolio State | 模拟账户状态 |
| Orders / Fills | 交易和账本记录 |

```mermaid
flowchart TD
    A["Historical Data Repository"] --> B["Historical Replay"]
    B --> C["Point-in-Time Snapshot"]
    C --> D["Strategy Engine"]
    D --> E["Return Estimator"]
    E --> F["PME"]

    F --> G["Target Position"]
    G --> H["Execution Simulator"]

    H --> I["Simulated Fill"]
    I --> J["Portfolio Ledger"]
    J --> K["Equity Curve"]
    J --> L["Risk and Performance Metrics"]

    M["Historical Funding"] --> H
    N["Historical Bid / Ask"] --> H
    O["Fees and Slippage Model"] --> H
    P["Historical Mark Price"] --> H
    Q["Historical Instrument Rules"] --> H
```

回测必须保证：

1. 策略只能读取决策时点已经可获得的数据。
2. 1h K 线正式收盘并可用后才能使用最终 OHLCV。
3. 成交发生在允许的未来执行时点，不能无条件假设按信号 K 线收盘价成交。
4. 手续费、滑点、资金费和市场冲击进入模拟。
5. 永续合约根据标记价格和历史保证金规则进行风险与清算模拟。
6. 模拟账户账本逐事件维护现金、持仓、费用、资金费和权益。
7. 每次运行保留数据、特征、策略、PME、执行模型和配置版本。
