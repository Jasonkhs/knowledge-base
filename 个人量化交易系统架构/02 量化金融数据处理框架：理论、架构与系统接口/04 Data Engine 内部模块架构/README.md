# 04 Data Engine 内部模块架构

## 4. Data Engine 内部模块架构

建议将 Data Engine 拆分为职责清晰、接口稳定的服务：

| 模块 | 职责 | 输出 |
|---|---|---|
| Market Data Adapter | 对接不同交易所和市场 | 原始行情事件 |
| Instrument Reference Service | 管理交易品种与规则版本 | InstrumentSpec |
| Data Normalizer | 统一字段、单位和产品标识 | Canonical Data |
| Data Validator | 检查数据质量和业务约束 | Validated Data / Quality Events |
| Data Repository | 历史数据写入与查询 | Historical Data |
| Feature Engine | 计算收益和市场特征 | FeatureSnapshot |
| Risk Analytics | 计算波动率、协方差和尾部风险 | RiskSnapshot |
| Data Snapshot Service | 生成时点一致的数据快照 | Point-in-Time Snapshot |
| Data API / Service | 统一对外数据访问 | Strategy / PME / Backtest API |
| Monitoring & Audit | 监控、日志、版本和追溯 | Metrics / Logs / Audit Records |

```mermaid
flowchart LR
    A["Exchange Adapters"] --> B["Normalizer"]
    B --> C["Validator"]
    C --> D["Canonical Repository"]

    E["Instrument Reference Service"] --> B
    D --> F["Feature Engine"]
    D --> G["Risk Analytics"]
    D --> H["PIT Snapshot Service"]
    F --> H
    G --> H

    H --> I["Unified Data API"]
    I --> J["Strategy"]
    I --> K["PME"]
    I --> L["Backtest"]

    M["Monitoring / Audit"] -.-> A
    M -.-> C
    M -.-> D
    M -.-> H
    M -.-> I
```

设计结果：

- 更换交易所时，优先修改 Adapter，而不是策略。
- 数据字段和单位变化时，修改 Normalizer 和数据契约。
- 新增特征时，扩展 Feature Engine。
- 更换策略时，不应重写数据存储。
- 修改 PME 时，不应重写行情采集。
- 回测与实盘使用相同的数据定义和计算逻辑。
