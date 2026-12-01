# 01 金融数据分类体系

## 1. 金融数据分类体系

完整的量化交易系统不能只依赖 OHLCV。建议把金融数据划分为六类。

### 1.1 市场行情数据（Market Data）

| 数据 | 英文 | 金融含义 | 主要用途 |
|---|---|---|---|
| 开盘价 | Open | 统计区间开始价格 | K线与收益分析 |
| 最高价 | High | 区间内最高成交价 | 波动与价格区间分析 |
| 最低价 | Low | 区间内最低成交价 | 波动与价格区间分析 |
| 收盘价 | Close | 区间结束价格 | 收益率和特征计算 |
| 成交量 | Volume | 成交数量 | 活跃度与流动性分析 |
| 成交额 | Turnover / Quote Volume | 按报价资产计价的成交规模 | 市场活跃度和容量分析 |
| 逐笔成交 | Trades | 单笔实际成交事件 | 成交行为、主动买卖分析 |
| 买卖报价 | Bid / Ask | 当前最佳买价与卖价 | Spread 和可执行价格估计 |
| 订单簿 | Order Book | 不同价格档位的挂单深度 | 市场深度、冲击成本和流动性分析 |

重要区别：

- OHLCV 是区间内价格与成交活动的压缩表达，不能还原区间内价格变化的完整路径。
- 成交量本身不代表方向，需要结合价格变化、主动买卖方向和订单簿理解。
- K线收盘价不等于真实可执行价格；成交需要考虑 Bid、Ask、Spread、深度、滑点和市场冲击。

### 1.2 衍生品数据（Derivatives Data）

| 数据 | 金融含义 | 主要用途 |
|---|---|---|
| Last Price | 最近成交价格 | 成交行情和价格特征 |
| Mark Price | 按交易所规则计算的标记价格 | 未实现盈亏、保证金及清算风险估计 |
| Index Price | 参考现货市场构建的指数价格 | 合约相对指数的偏离分析 |
| Funding Rate | 永续合约资金费率事件 | 持仓现金流和市场状态分析 |
| Open Interest | 未平仓合约规模 | 杠杆与持仓变化分析 |
| Liquidation Data | 强平事件 | 杠杆市场压力分析 |
| Basis | 合约价格与参考现货/指数价格的差异 | 基差和市场状态分析 |

Last Price、Mark Price 和 Index Price 不能混用。策略可能使用成交价格计算动量；风险估值可能使用 Mark Price；基差分析需要比较合约价格与 Index Price。具体估值与清算逻辑必须遵循对应交易所的合约规则。

Funding Rate 必须按原始事件保存，包括费率、事件时间、结算时间、计价基数、结算价格口径和适用合约。简化现金流关系为：

$$
FundingCashflow = PositionNotional \\times FundingRate
$$

实际现金流的正负方向、结算规则和计价基数依交易所、合约和持仓方向而定，不能把不同交易所的符号约定直接混用。

### 1.3 金融产品参考数据（Instrument Reference Data）

交易品种与合约规则决定了价格、数量、名义价值、保证金和订单是否合法。BTCUSDT 现货与 BTCUSDT 永续合约必须被识别为不同的金融工具。

| 字段 | 含义 |
|---|---|
| instrument_id | 系统内部唯一产品标识 |
| exchange | 交易所 |
| market_type | Spot / Perpetual |
| exchange_symbol | 交易所原始交易代码 |
| base_asset | 基础资产 |
| quote_asset | 报价资产 |
| settlement_asset | 结算资产 |
| contract_multiplier | 合约乘数 |
| tick_size | 最小价格变动单位 |
| lot_size | 最小数量单位 |
| min_notional | 最小名义金额 |
| price_precision / quantity_precision | 价格与数量精度 |
| margin_type | 保证金类型 |
| trading_status | 交易状态 |
| effective_from / effective_to | 规则生效区间 |
| available_at | 系统何时能够知道该版本规则 |

产品规格可能随时间变化。历史回测必须使用当时有效且当时可得的产品规格，不能直接用今天的规则覆盖过去。

### 1.4 账户与组合数据（Account & Portfolio Data）

| 数据 | 含义 | 主要用途 |
|---|---|---|
| Account Equity | 账户权益 | 风险预算与资金规模 |
| Available Balance | 可用余额 | 新订单资金约束 |
| Used Margin | 已使用保证金 | 保证金风险 |
| Initial Margin | 初始保证金 | 开仓约束 |
| Maintenance Margin | 维持保证金 | 维持仓位与清算风险 |
| Current Positions | 当前持仓 | 当前组合状态 |
| Unrealized PnL | 未实现盈亏 | 账户估值 |
| Realized PnL | 已实现盈亏 | 账本与绩效 |
| Open Orders | 未完成订单 | 订单和资金占用状态 |
| Funding Payments | 资金费现金流 | 合约持仓成本或收入 |
| Fees | 手续费 | 真实净收益和成本分析 |

市场风险数据描述市场如何变化；账户状态数据描述账户当前承担了多少风险。PME 必须同时使用两类信息。账户状态应由独立 Account State Service 提供，回测则使用模拟账户状态。

### 1.5 交易执行数据（Execution Data）

| 数据 | 含义 |
|---|---|
| Order Request | 下单请求 |
| Order Acknowledgement | 交易所订单确认 |
| Order Status | 订单状态变化 |
| Fill | 实际成交事件 |
| Fill Price / Fill Quantity | 成交价格与数量 |
| Commission | 手续费 |
| Slippage | 成交价格相对基准价格的偏差 |
| Market Impact | 订单对市场价格造成的影响 |
| Latency | 决策、提交、确认和成交延迟 |
| Rejected Order | 被拒绝的订单 |
| Partial Fill | 部分成交 |

执行数据是连接回测与实盘的重要依据。策略计算出的理论价格不能代替真实成交价格；回测必须对手续费、点差、滑点、市场冲击、部分成交和订单延迟作出明确建模。

### 1.6 外部与辅助数据（Alternative Data）

可作为后续扩展层，包括宏观经济数据、利率、美元指数、链上数据、新闻事件和市场情绪数据。接入时必须增加来源、发布/公告时间、可得时间、修订版本和单位定义。外部数据不是当前数据引擎第一阶段的必要依赖。
