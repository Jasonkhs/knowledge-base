# 05 PME 工程设计与实现

## 五、个人仓位管理系统的具体实现方案

本节将机构风险框架缩减为个人可以实现、测试和维护的系统。目标不是一开始就复制机构的全部基础设施，而是建立一个可解释、可审计、能回测、能安全降级的 Position Management Engine（PME）。

### 5.1 本项目已经确定的设计范围

| 维度 | 当前选择 |
|---|---|
| 策略数量 | Single Strategy |
| 市场 | Crypto |
| 产品 | Spot + USDT Linear Perpetual |
| 标的范围 | Multi-Asset |
| 决策周期 | 1 hour |
| 优化目标 | Growth / 长期几何财富增长 |
| 仓位方法 | Robust Fractional Kelly，研究基准 Half Kelly |
| 现货规则 | 现金现货做多，不支持借币做空 |
| 永续规则 | USDT 线性永续，可多可空 |
| 风险框架 | 协方差、波动率、ES、止损、杠杆、保证金、流动性和回撤状态机 |

暂不纳入反向合约、期权、现货借贷做空、多策略资金分配和跨账户保证金调拨。

尚未确定的实施输入包括：交易所及账户模式、币种 Universe、账户规模、抵押品币种、策略信号定义、持仓周期、手续费等级、执行方式、最大回撤授权和最终风险预算。它们应作为配置和上线前决策项，而不是在代码中硬编码猜测。

### 5.2 建议的软件模块

```
position_management_engine/
├── config/          # 参数、交易所规则、风险限额
├── domain/          # Instrument、Signal、Account、Position
├── data/             # 行情、资金费率、账户、Universe
├── forecasting/      # Return、Volatility、Covariance、Scenario
├── optimization/     # Kelly、Portfolio、Constraints、Solver
├── sizing/            # 数量换算、止损、杠杆、精度
├── risk/              # ES、Margin、Liquidity、Drawdown、Circuit Breaker
├── execution/         # Spot/Perp Adapter、Order Router、Fill Manager
├── persistence/       # Repository、Ledger、Audit
├── monitoring/        # Metrics、Alerts、Replay
├── backtest/          # Event-driven Engine、Broker、Portfolio、Metrics
└── tests/             # unit、integration、regression、acceptance
```

核心职责：

- Forecasting 不负责下单，只提供预测及其不确定性。
- Optimizer 负责目标敞口，不直接假设订单一定成交。
- Sizing 负责产品数量、合约乘数、精度和最小名义金额。
- Risk Validator 独立检查所有硬性限制。
- Execution 负责订单生命周期和真实成交。
- Ledger 是账户净值、资金费率、手续费和 P&L 的事实来源。

### 5.3 核心数据对象

- Instrument：instrument_id、venue、symbol、base_asset、quote_asset、product_type、contract_multiplier、tick_size、lot_size、min_notional、rules_version。
- StrategySignal：instrument_id、timestamp、direction、confidence、entry_price、stop_price、exit_signal、strategy_version。
- ReturnForecast：timestamp、instrument_ids、mu_hourly、mu_standard_error、factor_covariance_hourly、scenario_returns、model_version。
- AccountState：equity、available_cash、available_collateral、peak_equity、drawdown、timestamp。
- RiskLimits：kelly_fraction、target_volatility、gross_leverage、single_asset_cap、stop_risk、ES_budget、participation_rate、max_drawdown。
- PositionTarget：instrument_id、current_notional、target_notional、target_quantity、full_kelly_weight、fractional_kelly_weight、final_weight、binding_constraints、approved。
- PositionPlan：decision_id、timestamp、risk_state、targets、expected_growth、forecast_volatility、expected_ES、model_version、config_version。

统计优化可使用 NumPy/SciPy/CVXPY 等数值工具；价格、数量、手续费和现金账本使用 Decimal 或定点数；下单前必须按交易所规则校验精度、最小数量和最小名义金额。具体求解器应通过数值稳定性、可复现性和部署条件选择，不预先假定某个求解器就是生产标准。

### 5.4 数据库与账本

建议以 PostgreSQL 保存账户状态、决策、订单、成交和审计记录；TimescaleDB 可选用于时序行情；大量历史行情可另存 Parquet 或对象存储。

核心表：

| 表 | 作用 |
|---|---|
| instrument_master | 产品信息、合约乘数和历史交易规则 |
| market_bar_1h | 小时 OHLCV、Mark Price、Index Price、Bid/Ask |
| funding_event | 资金费率及真实结算时间 |
| strategy_signal | 策略信号和策略版本 |
| forecast_run / forecast_value | 预测批次、预期收益和标准误 |
| factor_covariance | 因子协方差、因子顺序和估计窗口 |
| account_snapshot | 权益、现金、抵押品、保证金和回撤 |
| position_snapshot | 实际持仓、数量、名义金额和标记价格 |
| position_decision | 决策输入、模型版本、配置版本和输入哈希 |
| position_target | Full Kelly、Fractional Kelly、最终目标及绑定约束 |
| orders / fills | 订单和真实成交 |
| cash_ledger | 资金费率、手续费、转账和其他现金流 |
| risk_event | 风险越限、告警、熔断和处置动作 |
| model_registry | 模型版本、训练窗口、参数和审批状态 |
| backtest_run | 回测配置、版本、区间和结果 |

数据库必须满足：

- 全部时间戳统一使用 UTC，同时保存交易所事件时间和本地接收时间。
- 行情、信号、资金费率和交易规则支持 point-in-time 查询与历史重放。
- orders、fills、cash_ledger 使用追加式事实记录，不覆盖历史成交。
- 每次仓位决策保存输入哈希、Universe、模型和配置版本。
- 协方差矩阵保存因子顺序、估计窗口、估计器和模型版本。
- 订单请求具有幂等键，防止网络重试造成重复开仓。
- 历史交易规则保留版本，不允许用当前精度或保证金档位重写历史。

### 5.5 每小时决策流程

1. 小时 K 线完成，只读取当前时点已经可用的数据。
2. 更新账户权益、持仓、现金、保证金和资金费率事件。
3. 读取策略信号和当时有效的交易规则。
4. 估计预期净收益、参数不确定性、协方差和压力情景。
5. 计算 Full-Kelly 参考目标。
6. 乘以分数系数，得到 Robust Half-Kelly 参考目标。
7. 运行成本感知的组合约束优化。
8. 将目标敞口转换为 Spot/Perp 数量，检查现金、保证金、精度和流动性。
9. 由独立 Risk Validator 再次检查硬性约束。
10. 保存决策和输入指纹，再交给执行模块。
11. 从下一可交易时点模拟或执行订单，记录部分成交、费用、滑点和资金费率。
12. 更新权益、回撤和风险状态，生成告警与审计记录。

同一小时收盘价不能既用于产生信号，又假设以该价格无成本成交。真实交易和回测都必须遵守可得时间与可成交时间的顺序。

### 5.6 回测与验证

回测必须是事件驱动的，并分别模拟现货和永续：

| 项目 | Spot | USDT Linear Perpetual |
|---|---|---|
| 资金使用 | 买入消耗现金 | 占用保证金 |
| 多头 | 买入并持有库存 | 正向合约数量 |
| 空头 | V1.0 不支持 | 负向合约数量 |
| 价格损益 | 库存数量乘价格变化 | 有符号名义敞口乘标记价格变化 |
| 资金费率 | 无 | 按真实结算事件入账 |
| 强平 | 无合约强平 | 按交易所规则模拟 |
| 核心约束 | 可用现金、库存、最小交易额 | 初始/维持保证金、风险档位、清算距离 |

重点防止：

- 未来函数：信号只使用已完成数据，成交从下一可交易时点开始。
- 幸存者偏差：Universe 按历史上市和下架时间构建。
- 成本遗漏：手续费、价差、滑点、市场冲击和资金费率完整入账。
- 强平遗漏：按 Mark Price、维持保证金和历史交易规则模拟。
- 成交过于理想：模拟盘口深度、部分成交、未成交订单和参与率。
- 账本错误：账户权益必须能由现金、现货库存、衍生品盯市和所有现金流重建。
- 参数过拟合：最终 OOS 区间不能用于选择参数。

### 5.7 对照实验和统计验证

在相同 Alpha、Universe、交易成本和执行假设下比较：

| 组别 | 方法 |
|---|---|
| B0 | 固定名义仓位 |
| B1 | 固定单笔风险 |
| B2 | Volatility Targeting |
| B3 | Full Kelly |
| B4 | Quarter Kelly / Half Kelly |
| B5 | Robust Half Kelly + Portfolio Constraints |

重点观察 Robust Half Kelly 是否在样本外几何增长、回撤、尾部风险、换手和执行成本之间形成更好的平衡。

Walk-forward 的初始研究切分可设为：滚动训练 180 天、验证 30 天、OOS 30–60 天；这只是研究起点，不是固定行业标准。若标签重叠，应使用 Purged CV / Embargo；Universe、模型和交易规则都应满足 point-in-time 要求。

统计检验可包括：

- OOS 几何增长与净收益；
- 最大回撤、恢复时间和收益回撤比；
- 年化波动率与风险贡献；
- ES/CVaR 和压力情景损失；
- 换手、手续费、滑点和市场冲击；
- Deflated Sharpe Ratio（DSR）；
- Probability of Backtest Overfitting（PBO）；
- 参数邻域稳定性和区块 Bootstrap 置信区间。

现有研究草案中的 DSR ≥ 0.95、PBO ≤ 20%、至少 10,000 次区块 Bootstrap，以及 24/72/168 小时区块长度，可作为研究门槛候选，不是行业统一标准，也不构成盈利保证。所有阈值都必须在研究方案中预先登记，不能根据 OOS 结果事后调整。

### 5.8 测试与验收

**数学与功能测试**

- Kelly 系数为 0 时，不产生新增目标敞口。
- 无约束近似场景下，Half Kelly 参考目标等于 Full Kelly 的 50%。
- 协方差矩阵对称、半正定；病态时触发收缩或正则化。
- 高相关资产的联合风险正确反映在组合风险中。
- Spot 做空被拒绝；Perp 做空按策略授权和风险限制校验。
- 正、负资金费率方向正确；资金费率不重复入账。
- 保证金占用不被误记为交易亏损。
- 数据过期、行情缺失或账户状态不一致时禁止正常增加风险。
- 数量精度、最小下单额和幂等逻辑通过测试。

**风险安全测试**

- 所有批准仓位均通过独立硬约束校验。
- 保证金、清算距离和压力情景满足设定要求。
- HALT 状态禁止新增风险；Reduce-only 路径可用。
- API 断连、撤单失败和部分成交不会导致重复开仓或账本失真。
- 风险限额越界有可追踪事件、告警和处置记录。

**生产准备**

- 回测和 Shadow 决策差异可以解释。
- 实际手续费、资金费率和滑点被完整记录。
- 相同输入、模型版本和配置版本可以确定性重放。
- 小规模 Canary 稳定后才逐步提高风险额度。

## 上游理论依据

PME 的收益预测、风险矩阵和执行成本模型依赖 Data Engine 的理论定义。进入参数优化或回测实现前，应先核验：[02 理论基础](<../../02 量化金融数据处理框架：理论、架构与系统接口/02 理论基础/README.md>)，以及该页的 [理论基础深度校验与补强](<../../02 量化金融数据处理框架：理论、架构与系统接口/02 理论基础/01 理论基础深度校验与补强/README.md>)。
