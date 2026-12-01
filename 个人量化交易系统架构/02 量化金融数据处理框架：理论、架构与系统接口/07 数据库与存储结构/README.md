# 07 数据库与存储结构

## 8. 数据库与存储结构建议

建议采用分层数据存储。PostgreSQL / TimescaleDB 可作为结构化和时间序列数据的候选主存储，Parquet 可用于批量历史数据归档和分析；最终选择应由数据量、查询模式、并发和运维要求决定。

### 8.1 建议数据表

| 数据表 | 类别 | 主要内容 |
|---|---|---|
| instrument_master | Reference | 产品主数据 |
| instrument_spec_versions | Reference | 历史合约规则版本 |
| raw_market_events | Raw | 原始行情事件 |
| market_bars | Market | 标准化 OHLCV |
| market_trades | Market | 逐笔成交 |
| orderbook_snapshots | Market | 订单簿快照 |
| mark_index_prices | Derivatives | 标记价格和指数价格 |
| funding_rates | Derivatives | 原始资金费率事件 |
| open_interest | Derivatives | 未平仓合约数据 |
| market_features | Features | 金融特征 |
| risk_snapshots | Risk | 风险统计快照 |
| data_quality_events | Quality | 数据质量异常 |
| ingestion_runs | Operations | 数据采集任务记录 |
| data_versions | Governance | 数据版本和血缘 |
| account_snapshots | Account | 账户状态 |
| positions | Account | 持仓状态 |
| orders | Execution | 订单 |
| fills | Execution | 成交 |
| decision_audit | Audit | 决策输入、输出和版本引用 |

### 8.2 主键与索引原则

- 行情逻辑唯一键通常包括 exchange、instrument_id、market_type、timeframe 和 open_time；若允许修订，另存 revision/version。
- 逐笔成交和订单簿事件应优先使用交易所事件 ID 或序列号；没有唯一 ID 时定义可审计的复合键。
- 资金费率按 instrument、事件时间、结算事件 ID 和版本管理，不能只按日期去重。
- 特征数据的逻辑键应包含 instrument、feature_set、as_of、feature_version 和来源数据版本。
- 风险快照应包含 as_of、资产集合及其顺序、窗口、估计方法和版本。
- 对常见时间范围查询、资产查询和 PIT 查询建立适当索引；高频大表考虑按时间分区或 TimescaleDB hypertable。

### 8.3 存储与更新原则

1. Raw Data 原则上只追加，不因清洗覆盖原始记录。
2. Canonical Data 的修订需要保留版本和来源。
3. Feature Data 应能按代码版本和参数重新生成。
4. Risk Snapshot 应记录资产顺序和估计方法。
5. Decision Audit 应保存输入快照引用，而不只是最终目标仓位。
6. Account、Orders 和 Fills 应能够形成可对账的事件记录。
