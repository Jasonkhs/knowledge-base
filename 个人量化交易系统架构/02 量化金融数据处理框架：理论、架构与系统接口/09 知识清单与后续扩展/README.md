# 09 知识清单与后续扩展

## 12. 附录：后续需要补充的知识清单

以下内容来自数据工程所需的基础能力与技术栈整理。它是知识清单，不是周计划；每项可以随着理论理解和工程实现逐步补充。

### A. Python 与软件工程基础

- [ ] Python 数据类型：int、float、str、bool、None。
- [ ] List、Tuple、Dictionary、Set。
- [ ] 条件判断、循环、函数和参数。
- [ ] 类、对象、模块、包和导入机制。
- [ ] 文件读写与 CSV / JSON 解析。
- [ ] 异常处理、日志和调试。
- [ ] 虚拟环境、依赖管理和项目结构。
- [ ] 类型提示、Protocol、Dataclass。
- [ ] 单元测试、集成测试和回归测试。

### B. 数值计算与表格数据

- [ ] NumPy ndarray、索引、切片和广播。
- [ ] 向量化计算与矩阵运算。
- [ ] Pandas Series、DataFrame 和 Index。
- [ ] Filtering、Sorting、Groupby。
- [ ] Merge、Join 和 As-of Join。
- [ ] Rolling Window 与 Resampling。
- [ ] 缺失值、重复值和异常值处理。
- [ ] Datetime、Unix Timestamp、UTC 和时区。
- [ ] 多资产面板数据与资产顺序对齐。
- [ ] Polars（后续性能优化选项）。

### C. 金融市场与产品数据

- [ ] OHLCV、Trade、Bid / Ask 和 Order Book。
- [ ] Spread、Depth、Turnover 和 Liquidity。
- [ ] Spot 与 Perpetual 的数据差异。
- [ ] Last Price、Mark Price 和 Index Price。
- [ ] Funding Rate 原始事件与现金流。
- [ ] Open Interest、Liquidation 和 Basis。
- [ ] Base Asset、Quote Asset、Settlement Asset。
- [ ] Contract Multiplier、Tick Size、Lot Size 和 Min Notional。
- [ ] 账户权益、保证金、持仓和未实现盈亏。
- [ ] Order、Fill、Fee、Slippage 和 Partial Fill。

### D. 数据采集与接入

- [ ] HTTP、REST API、Request / Response。
- [ ] JSON Schema 和数据解析。
- [ ] 分页、Rate Limit 和 Retry。
- [ ] 历史数据下载与增量补采。
- [ ] WebSocket 与实时事件流。
- [ ] Asyncio 与异步 I/O。
- [ ] 断线重连、Heartbeat 和 Backfill。
- [ ] 交易所 Adapter 抽象与统一接入协议。

### E. 数据治理与质量

- [ ] Schema Validation。
- [ ] Completeness、Accuracy、Consistency、Uniqueness、Timeliness、Validity。
- [ ] Duplicate Detection。
- [ ] Missing Data Classification。
- [ ] Outlier Detection。
- [ ] Cross-Exchange Validation。
- [ ] 数据延迟与新鲜度监控。
- [ ] 数据隔离、补采和对账。
- [ ] Data Versioning 与 Data Lineage。

### F. 金融数学与统计

- [ ] Simple Return 与 Log Return。
- [ ] Mean、Variance、Standard Deviation。
- [ ] Historical Volatility 与 Rolling Volatility。
- [ ] EWMA Volatility。
- [ ] Covariance 与 Correlation。
- [ ] Covariance Matrix 与正半定性。
- [ ] Quantile、Skewness、Kurtosis。
- [ ] Maximum Drawdown。
- [ ] VaR 与 Expected Shortfall。
- [ ] Annualization 与不同时间频率的换算。
- [ ] Covariance Shrinkage。
- [ ] 压力情景和尾部风险估计。

### G. 特征工程

- [ ] Returns 与 Momentum。
- [ ] ATR 与 Realized Volatility。
- [ ] Volume Z-score。
- [ ] Funding Z-score。
- [ ] Basis Features。
- [ ] Open Interest Change。
- [ ] Spread、Depth 和 Liquidity Features。
- [ ] Rolling Correlation。
- [ ] Feature Window、Warm-up 和 Feature Availability。
- [ ] Feature Versioning。

### H. 数据库与存储

- [ ] CSV、JSON、Parquet。
- [ ] SQL 查询、筛选、聚合和连接。
- [ ] Primary Key、Foreign Key 和 Index。
- [ ] PostgreSQL。
- [ ] TimescaleDB 与时间分区。
- [ ] Database Migration。
- [ ] 批量写入、增量更新和历史修订。
- [ ] Redis（实时缓存的后续选项）。
- [ ] 数据备份、恢复和保留策略。

### I. PIT、回测与执行数据工程

- [ ] Event Time、Available Time 和 Ingestion Time。
- [ ] Point-in-Time Query。
- [ ] Look-ahead Bias 与 Data Leakage。
- [ ] Survivorship Bias。
- [ ] Label Maturity。
- [ ] Historical Data Replay。
- [ ] Event-driven Backtesting。
- [ ] 历史产品规格和费用版本。
- [ ] Funding、Mark Price 和清算模拟。
- [ ] Bid / Ask、Slippage 和 Market Impact。
- [ ] Portfolio Ledger 与现金流对账。
- [ ] Live / Backtest Parity。

### J. 系统工程与运维

- [ ] Data Contract 与 API 设计。
- [ ] 模块边界与依赖方向。
- [ ] Logging、Monitoring 和 Alerting。
- [ ] Data Freshness 与 Latency。
- [ ] Heartbeat 与故障恢复。
- [ ] Unit、Integration、Regression 和 Property-based Testing。
- [ ] Reproducibility、Run Fingerprint 和 Audit Trail。
- [ ] 配置管理、代码版本和数据版本。
- [ ] Polars、Kafka、Spark 等扩展技术的适用场景评估；在数据规模和架构需求明确前不作为第一阶段必需依赖。

## 13. 后续扩展边界

当前文档定义基础理论、逻辑架构、数据契约和预留接口，不代表所有模块已完成实现。后续可分别深化：

1. 各数据类别的完整字段字典、单位和来源协议。
2. Spot 与 USDT Linear Perpetual 的具体数据适配规范。
3. PostgreSQL / TimescaleDB 的物理 Schema、索引和迁移方案。
4. Feature Engine 的公式、窗口、边界条件和单元测试。
5. Risk Analytics 的估计方法、稳定性与压力测试。
6. Strategy、PME 和 Backtest 的正式 API 版本与兼容性规则。
7. 实盘数据延迟、断线恢复和运行监控规范。

任何尚未验证的设计都应标记为 Proposed；只有经过实现、测试和验收后，才能标记为 Implemented 或 Accepted。
