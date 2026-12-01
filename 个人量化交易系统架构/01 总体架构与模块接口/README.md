# 总体架构与模块接口

> 文档状态：Proposed / Target Architecture。本文定义目标系统的逻辑边界和模块接口，不代表所有模块已经实现或通过实盘验收。现有 Data Engine 与 PME 知识库是设计资料；现有 crypto-factor-lab 是独立的离线多因子研究程序，不应误认为已具备交易账户连接或实盘下单能力。

> 当前授权边界：本项目目前只做设计、离线研究和回测。不得连接真实交易账户，不得使用或保存真实 API 密钥，不得下真实订单；任何实盘用途都需要用户单独批准。

## 1. 系统目标与已知约束

目标是建立一套面向 Crypto 多资产的个人量化交易系统，让研究、回测、模拟运行和未来实盘尽量共享同一套数据语义、策略接口、仓位逻辑与账本规则。

| 维度 | 当前规划 |
|---|---|
| 市场 | Crypto |
| 资产范围 | Multi-Asset |
| 交易产品 | Spot + USDT Linear Perpetual |
| 策略数量 | PME 当前设计为 Single Strategy |
| 决策周期 | 1h |
| 仓位增长基准 | Robust Half Kelly，作为研究基准 |
| 风险控制 | 组合约束 + 独立 Risk Controller + 安全状态机 |
| 运行阶段 | 先研究与回测，再 Shadow / Paper，最后才评估小额度实盘 |

尚未批准或仍待确认的事项包括：交易所、账户模式、抵押品币种、Universe、账户规模、策略信号定义、持仓周期、手续费等级、执行方式、最大回撤授权、风险预算和杠杆上限。不得把这些未知值写死为生产参数。

## 2. 一张图理解整个系统

```mermaid
flowchart LR
  EX["交易所 / 外部市场数据"] --> DE["Data Engine"]
  DE --> SE["Strategy Engine"]
  DE --> PME["Position Management Engine"]
  SE --> PME
  PME -- "TargetPortfolio + OrderIntent" --> RV["独立 Risk Controller"]
  RV -- "RiskDecision + 已批准 OrderIntent" --> OMS["Execution Engine / OMS"]
  OMS --> EX
  EX --> LED["Portfolio Ledger & Reconciliation"]
  LED --> PME
  LED --> MON["Monitoring / Governance / Replay"]
  DE -. "PIT 历史数据" .-> BT["Backtesting Engine"]
  SE -. "策略逻辑与版本" .-> BT
  PME -. "同一仓位决策逻辑" .-> BT
  BT --> SIM["Execution Simulator"]
  SIM --> SLED["Simulated Portfolio Ledger"]
  SLED --> MON
  MON -. "告警 / 熔断 / 恢复审批" .-> RV
```

核心闭环：

**外部数据 → Data Engine → Strategy Engine → PME → Risk Controller → OMS → 交易所 → Ledger → PME 下一轮决策。**

Backtesting Engine 使用历史时点数据和同一套核心决策接口，替换真实 OMS 为执行模拟器、真实 Ledger 为模拟账本。Monitoring 横跨实盘和回测，负责可观测性、审计、异常处置和复现。

## 3. 模块职责与边界

| 模块 | 核心职责 | 输入 | 输出 | 不负责什么 |
|---|---|---|---|---|
| Exchange / External Adapters | 接入行情、交易规则、账户、订单和成交 | 交易所 API / WebSocket / 历史数据 | 原始事件与响应 | 不做策略判断 |
| Data Engine | 采集、保存、标准化、PIT、质量校验和特征发布 | 原始行情、衍生品、元数据 | Market Snapshot、Feature Snapshot | 不决定买卖或仓位 |
| Strategy Engine | 根据特征和模型产生交易观点 | Feature Snapshot、策略配置 | Signal、Forecast Bundle | 不直接下单，不把信号强度等同仓位 |
| PME | 估计风险、计算目标组合、换算目标数量 | Signal、Forecast、Account Snapshot、市场与规则 | Target Portfolio、Order Intent | 不负责交易所订单状态管理 |
| Risk Controller | 独立检查硬限额和账户安全状态，同时审核目标组合和换算后的订单意图 | Target Portfolio、Order Intent、账户、风险指标 | Risk Decision / Veto | 不产生 Alpha |
| Execution Engine / OMS | 下单、撤单、改单、路由、重试和订单状态管理 | 通过风险审核的 Order Intent 及对应的 Risk Decision | Order Update、Fill Event | 不擅自改变策略目标，不接受没有 allow 决定的订单意图 |
| Portfolio Ledger | 按真实成交与现金流记账、计算净值并对账 | Fill、Fee、Funding、Balance、Mark Price | Portfolio State、Account Snapshot | 不用目标仓位代替真实持仓 |
| Backtesting Engine | 按时间顺序回放历史事件，模拟成交并生成绩效 | PIT 数据、策略、PME、执行模型 | Trades、Positions、Equity、Metrics | 不使用未来数据，不用理想成交代替真实执行 |
| Monitoring / Governance | 监控、告警、审计、版本管理、回放与审批 | 各模块事件、指标、日志 | Alerts、Audit Trail、Replay Record | 不静默修改策略或风险参数 |

**关键边界：** Strategy 产生观点；PME 提出目标；Risk Controller 有独立否决权；OMS 负责执行；Ledger 记录事实。任何模块都不能把“目标仓位”伪装成“实际持仓”。

## 4. 模块之间必须对齐的接口

以下是建议的逻辑数据契约。具体 Python 类型、字段约束、序列化格式和 API 版本将在接口规格中继续冻结。

| 契约 | 提供方 → 消费方 | 关键内容 |
|---|---|---|
| `MarketSnapshot` | Data Engine → Strategy / PME / Backtest | instrument、bid/ask、mark/index、OHLCV、funding、流动性、质量标记 |
| `FeatureSnapshot` | Data Engine → Strategy Engine | 特征值、窗口、as-of、available_at、feature_version |
| `StrategySignal` | Strategy → PME / Backtest | instrument、direction、strength、confidence、horizon、generated_at、valid_until、strategy_version |
| `ForecastBundle` | Strategy / Forecasting → PME | 预期收益、预期收益的估计不确定性（标准误）、预测期限、模型版本 |
| `RiskSnapshot` | Data Engine（Risk Analytics）→ PME / Risk Controller | 波动率、协方差和相关矩阵、ES、资产顺序、估计窗口、estimator、risk_version |
| `AccountSnapshot` | Ledger / Exchange Adapter → PME / Risk | equity、cash、free margin、positions、open orders、PnL、reconciliation status |
| `TargetPortfolio` | PME → Risk Controller / Backtest | 目标敞口、目标权重、风险预算、决策 ID、配置版本、有效期 |
| `RiskDecision` | Risk Controller → OMS | allow / reject / reduce-only / halt、限额快照、拒绝原因、decision_id、order_intent_id、有效期 |
| `OrderIntent` | PME → Risk Controller → OMS | order_intent_id、decision_id、instrument、side、quantity 或 target delta、order constraints（reduce-only、time-in-force 等）、valid_until |
| `OrderUpdate` / `FillEvent` | OMS / Exchange → Ledger | order_id、fill_id、数量、价格、费用、事件时间、交易所序列号 |
| `PortfolioState` | Ledger → PME / Monitoring | 真实持仓、现金、净值、已实现/未实现损益、保证金和对账状态 |
| `BacktestResult` | Backtest → Research / Governance | equity curve、trades、cost attribution、risk metrics、data/config/code fingerprint |

接口原则：

1. 传递有明确单位和语义的值，不能只传递含义不明的 `weight` 或 `size`。
2. 每次决策都有唯一 `decision_id`；订单、成交和账本事件能够追溯到该决策。
3. 每个模型、策略、风险配置和数据快照都记录版本或指纹。
4. 接口字段缺失、数据过期或账户未完成对账时，必须有明确的拒绝或降级策略。
5. 每个契约都必须带时间字段（至少 as_of 或生成时间、有效期）和 schema_version。
6. OMS 采用 fail-closed：没有对应 allow 决定的订单意图一律拒绝。

## 5. 全系统统一时间语义

时间口径是避免未来函数、错误回放和实盘/回测不一致的基础。

| 字段 | 含义 |
|---|---|
| `event_time` | 市场或交易事件实际发生时间 |
| `received_at`（旧称 ingested_at，统一使用 received_at） | 本系统收到事件的时间 |
| `available_at` | 该数据在当时真正可供策略使用的时间 |
| `as_of` | 构造某个快照时允许使用的信息截止时间 |
| `generated_at` | 策略或模型生成输出的时间 |
| `decision_at` | PME 形成目标仓位的时间 |
| `valid_until` | 信号、预测或订单意图失效时间 |
| `effective_at` | 成交、资金费或账户变化生效时间 |

所有时间统一存储 UTC。历史回放必须使用当时可获得的数据，即 `available_at <= as_of`；不能只按数据标签或事后修订值回填历史。

1h 是主要决策节奏，不代表所有模块只能每小时运行：订单回报、成交、资金费、保证金告警、数据故障和风险熔断应事件驱动处理。

## 6. 现货与永续的统一风险口径

- Spot：当前规划为现金现货做多，不支持借币做空；需跟踪基础资产数量、报价货币现金和实际成交现金流。
- USDT Linear Perpetual：可多可空；必须纳入合约乘数、标记价格、保证金、资金费、手续费、强平规则和交易所风险限额。
- PME 内部统一用带方向的名义敞口与账户净值归一化，不能把现货币数与永续合约张数直接相加。
- Sizing 根据各产品的合约规格、精度、最小名义金额、可用现金和保证金换算可执行数量。
- Ledger 以实际 Fill、Fee、Funding 和 Balance 变化为记账依据，重新计算净值与真实持仓。

## 7. 实盘与回测如何保持一致

| 环节 | 实盘 | 回测 |
|---|---|---|
| 数据 | Data Engine 实时/最新可用快照 | Data Engine PIT 历史快照 |
| 策略 | Strategy Engine 当前版本 | 同版本策略逻辑按时间回放 |
| 仓位 | PME 当前版本与账户快照 | 同一 PME 核心逻辑与模拟账户快照 |
| 风控 | Risk Controller 实时审核 | 同一规则按历史状态审核 |
| 执行 | OMS + 交易所 | Execution Simulator |
| 账本 | Portfolio Ledger + 交易所对账 | Simulated Ledger |
| 输出 | 实际持仓、净值、告警与审计 | 交易、净值、成本归因、风险指标 |

回测不能只模拟价格收益。至少需要考虑手续费、点差、滑点、延迟、部分成交、最小下单量、数量精度、资金费事件、保证金、强平和流动性约束。回测与实盘共享策略/仓位/风险的核心代码，但执行适配器和账本事件来源可以不同。

## 8. 安全状态与系统降级

建议统一状态机：

- `NORMAL`：数据、账户和风险检查均正常，可按授权策略调整仓位。
- `REDUCE_ONLY`：停止增加风险，只允许减仓或降低敞口。
- `HALT`：停止新订单；是否允许撤单、平仓由故障类型和安全策略决定。
- `RECOVERY`：故障解除后进行数据补齐、账户对账、订单核验和人工/规则批准，再恢复正常。

触发源包括数据质量失败、价格或账户快照过期、订单状态不一致、账户对账失败、保证金接近阈值、风险限额突破、模型异常和交易所故障。不得由 Alpha 模块自行解除风控状态。

## 8A. 补充：安全、执行与恢复要求

以下要求在原设计中缺失，属于目标架构的必要部分；具体数值待接口规格和风险章程确定。

**账户与密钥安全**

- API 权限最小化：研究和回测只用公开数据或只读密钥；交易权限使用独立密钥；永远禁用提现权限。
- 配置交易所 IP 白名单；研究、模拟、实盘使用不同密钥，必要时用子账户隔离。
- 密钥只放本机密钥库或环境变量，不写入代码仓库、Notion、日志或截图；定期轮换，并事先写好泄露后的应急步骤。

**重启与对账**

- 进程重启、断线或崩溃恢复后，默认进入 RECOVERY：先补齐数据，再对账持仓、挂单和余额，核对通过后才允许下单。
- 对账权威：持仓和余额以交易所账户状态为准。Ledger 与之不一致时，记录差异并告警，按 RECOVERY 处理，不默默改写任何一方。

**OMS 必须满足的不变量**

- 每个订单有幂等键（client order id），网络重试不会重复开仓。
- 订单有明确的状态机：新建、部分成交、全部成交、撤销、拒绝、过期、状态未知。
- 超时或状态未知时，先查询订单状态再决定，不盲目重发。
- 减仓单标记 reduce-only。
- 下单前有本地硬检查（价格带、单笔上限、频率限制、最小名义金额），它是独立于 Risk Controller 的最后一道防线。

**时钟与延迟**

- 本机时钟与交易所时间保持同步，并记录两者的偏差。
- 持续监控数据延迟和订单往返延迟；超过预算时进入 REDUCE_ONLY 或 HALT。
- 1h 决策时刻 decision_at 设在 K 线收盘之后，并留出数据发布延迟预算；不能把收盘瞬间当作可交易时刻。

**历史可得时间的构造**

- 历史下载数据通常没有真实的 received_at。此时 available_at 用保守的延迟假设估算，并标注为估计值；不能直接把 K 线结束时间当作可得时间。

**人工干预与告警**

- 人工紧急停止（kill switch）和人工平仓入口独立于策略和 PME，所有人工操作写入审计记录。
- 告警通道本身也要监控（心跳）；告警送不出去视为故障。

**记录保留**

- Ledger 保留可导出的完整成交、费用和资金费记录，用于对账和个人税务申报。税务规则因地区而异，这里只要求数据完整。

## 8B. 三份文档的命名对照（待统一）

总体架构页、PME 工程设计页和数据契约页对同一对象用了不同名字或不同字段。具体字段将在《Cross-Engine Data Contracts & API Specification》中冻结，在此之前按下表理解：

| 总体架构页 | PME 工程设计页 | 数据契约页 | 差异 |
|---|---|---|---|
| StrategySignal | StrategySignal | StrategyEngine 输出（未定义类型） | 架构页含 strength、horizon、valid_until；PME 页含 entry_price、stop_price、exit_signal；时间字段一个叫 generated_at，一个叫 timestamp。建议统一用 instrument_id、generated_at、valid_until，entry/stop/exit 作为可选的交易计划扩展 |
| ForecastBundle | ReturnForecast | ReturnEstimator 输出 | 原架构页把协方差也放进 ForecastBundle，而数据契约页把协方差放在 RiskSnapshot。本页已改为：预期收益及其不确定性来自预测模块，协方差和尾部风险来自 RiskSnapshot |
| MarketSnapshot | market_bar_1h 表 | MarketBar | 数据契约页的 MarketBar 没有 mark、index、bid/ask、funding，需要单独定义 MarketSnapshot |
| TargetPortfolio | PositionPlan / PositionTarget | PMEInputSnapshot（输入侧） | 名称不同，字段大体对应 |
| AccountSnapshot / PortfolioState | AccountState | AccountStateReader | PME 页的 AccountState 缺少持仓、已用保证金和对账状态，架构页的 AccountSnapshot 需要这些 |
| received_at | 本地接收时间 | received_at | 架构页旧称 ingested_at，已统一 |

PME 实施路线（06）的阶段 3 对应本页建设顺序的第 4–5 步，阶段 4 对应第 6 步，阶段 5（Canary）对应第 7 步。PME 路线没有单独列出 Execution / OMS 的建设阶段，而 Canary 必须以 OMS 已完成为前提，以本页第 7 步为准。

## 9. 推荐建设顺序

1. **冻结系统边界与风险章程：** 确定交易所、账户模式、Universe、现金/保证金口径、最大回撤授权和禁止事项。
2. **完成 Data Engine 契约：** 时间语义、MarketSnapshot、FeatureSnapshot、数据质量状态和 PIT 回放。
3. **完成 Strategy Signal 契约：** 方向、预期收益、预测周期、置信度、有效期和版本。
4. **实现 PME 离线计算核心：** 收益/风险估计、Robust Fractional Kelly、组合约束、Sizing、独立 Risk Validator。
5. **先打通事件驱动 Backtesting：** 使用同一 Strategy / PME 核心逻辑、执行模拟器和账本规则，完成成本与压力测试。
6. **建立 Shadow / Paper：** 接入实时数据和模拟账户，比较目标仓位、订单意图和实际可成交性。
7. **再接 Execution / OMS：** 先只读、再模拟、再小额度 Canary；生产额度必须单独审批。
8. **持续治理：** 配置与模型版本、审计、对账、告警、回放、回滚和定期风险复核。

## 10. 仍需明确的架构决策

- 交易所与账户模式（单账户还是子账户；现货和永续是否共享保证金）。
- 抵押品与计价货币，以及账户净值统一口径。
- Universe 的纳入/剔除规则和生效时间。
- Strategy Signal 与 Forecast 的精确定义及预测持有期。
- 订单类型、执行算法、延迟预算和成交模型。
- 风险限额、最大回撤授权、ES、Gross/Net Exposure 与杠杆边界。
- 数据库、消息总线、服务部署方式和故障恢复目标。
- 密钥与权限方案（存放位置、轮换、白名单、子账户）。
- 时钟同步与延迟预算。
- 人工紧急停止流程和告警通道。
- 个人税务所需的记录范围。

这些决策目前标记为 Open，不在本架构图中擅自填入数值。

## 11. 关联知识库与现有项目

### Data Engine

- [量化金融数据处理框架：理论、架构与系统接口](<../02 量化金融数据处理框架：理论、架构与系统接口/README.md>)
- [05 下游系统对接设计](<../02 量化金融数据处理框架：理论、架构与系统接口/05 下游系统对接设计/README.md>)
- [06 标准数据契约与 API](<../02 量化金融数据处理框架：理论、架构与系统接口/06 标准数据契约与 API/README.md>)
- [08 实盘回测一致性与工程验收](<../02 量化金融数据处理框架：理论、架构与系统接口/08 实盘回测一致性与工程验收/README.md>)

### Position Management Engine

- [仓位管理体系：个人方法、机构框架与个人系统实现](<../03 仓位管理体系：个人方法、机构框架与个人系统实现/README.md>)
- [04 成熟仓位管理系统架构与流程图](<../03 仓位管理体系：个人方法、机构框架与个人系统实现/04 成熟仓位管理系统架构与流程图/README.md>)
- [05 PME 工程设计与实现](<../03 仓位管理体系：个人方法、机构框架与个人系统实现/05 PME 工程设计与实现/README.md>)
- [07 参数基线、研究网格与待确认事项](<../03 仓位管理体系：个人方法、机构框架与个人系统实现/07 参数基线、研究网格与待确认事项/README.md>)

### 已有研究程序（独立范围）

- [crypto-factor-lab](<https://app.notion.com/p/42528bf4c52f81ce82b1f57e0ae34a51>)：当前记录的是离线多因子研究程序，已有数据、因子、组合与回测研究链路；它不是已连接交易账户的完整实盘系统。未来可复用研究模块，但需通过接口、时间语义和账本验收后再纳入总体系统。

## 12. 下一份应冻结的工程文档

建议下一步编写《Cross-Engine Data Contracts & API Specification》，逐个定义上述契约的 Python 类型、必填字段、单位、时间语义、版本兼容、异常处理和测试样例。先冻结接口，再分别实现模块，避免每个 Engine 各自定义一套不兼容的数据结构。

## 修订记录

- 2026-11-30（claude）：修正 Risk Controller 只审核目标组合、OrderIntent 可绕过风控的路径；明确协方差归 RiskSnapshot；统一 received_at；补充授权边界、密钥安全、重启对账、OMS 不变量、时钟延迟、历史可得时间构造、人工干预与记录保留，并新增三份文档的命名对照。
