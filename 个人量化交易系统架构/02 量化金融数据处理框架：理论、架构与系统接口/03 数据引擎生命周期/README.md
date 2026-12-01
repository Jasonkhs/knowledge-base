# 03 数据引擎生命周期

## 3. 数据引擎的端到端生命周期

### 3.1 总体流程

```mermaid
flowchart TD
    A["Market Data Sources"] --> B["Data Acquisition"]
    A2["Instrument Reference Data"] --> B
    A3["Account and Execution Sources"] --> AC["Account / Execution Service"]

    B --> C["Raw Data Layer"]
    C --> D["Parse and Normalize"]
    D --> E["Data Quality Validation"]
    E --> F{"Data Valid?"}

    F -->|No| G["Quarantine / Retry / Backfill"]
    G --> B
    F -->|Yes| H["Timestamp and PIT Control"]

    H --> I["Canonical Data Layer"]
    I --> J["Historical Repository"]
    I --> K["Feature and Risk Analytics"]

    J --> L["Unified Data Service"]
    K --> L

    L --> M["Strategy Interface"]
    L --> N["PME Interface"]
    L --> O["Backtest Interface"]

    M --> P["Strategy Engine"]
    N --> Q["Position Management Engine"]
    AC --> Q
    O --> R["Backtesting Engine"]

    P --> Q
    Q --> S["Target Positions and Risk Validation"]
    S --> T["Execution Engine"]
    T --> AC

    U["Monitoring / Logging / Versioning / Audit"] -.-> B
    U -.-> E
    U -.-> K
    U -.-> L
    U -.-> Q
    U -.-> R
```

### 3.2 六个工作区域

1. Data Sources：交易所行情、合约规则、账户和成交数据。
2. Data Ingestion：采集、接收、分页、重试、断线恢复和补采。
3. Data Processing：解析、标准化、去重、质量验证和时间对齐。
4. Data Storage：原始数据、标准化数据、特征和风险快照的存储。
5. Data Analytics：收益率、波动率、协方差、流动性及衍生品特征计算。
6. Data Delivery：按统一数据契约向 Strategy、PME 和 Backtest 提供服务。

监控、日志、数据版本、异常隔离和审计是贯穿所有层的横切能力。

### 3.3 1h 多资产数据处理流程

```mermaid
flowchart TD
    A["BTC / ETH / SOL Market Events"] --> B["Receive 1h Bars and Derivatives Events"]
    B --> C["Check Finality and Availability Time"]
    C --> D["Validate OHLCV and Event Keys"]
    D --> E["Normalize Instruments and Units"]
    E --> F["Align 1h Decision Timeline"]

    F --> G["Calculate Returns"]
    G --> H["Calculate Volatility"]
    G --> I["Calculate Covariance / Correlation"]
    F --> J["Calculate ATR / Volume Features"]
    B --> K["Process Funding / Mark / Index / OI Events"]

    H --> L["Feature and Risk Store"]
    I --> L
    J --> L
    K --> L

    L --> M["Point-in-Time Data Snapshot"]
    M --> N["Strategy Signal"]
    M --> O["Risk Inputs"]
    N --> P["Return Estimator"]
    P --> Q["PME"]
    O --> Q
    Q --> R["Target Position"]
    R --> S["Risk Validation and Execution"]
```

资金费率、标记价格、指数价格和 OI 通常是事件或独立时间序列，不应为了配合 1h 决策周期而丢失原始事件。可以在决策时点计算聚合特征，但必须保留原始事件时间和可得时间。
