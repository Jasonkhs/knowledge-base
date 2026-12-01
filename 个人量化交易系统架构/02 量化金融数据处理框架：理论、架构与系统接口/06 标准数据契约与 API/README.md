# 06 标准数据契约与 API

## 6. 标准数据契约（Canonical Data Contracts）

接口应先于具体实现定义。所有模块必须对字段、单位、时间语义、缺失状态和版本有一致理解。

### 6.1 MarketBar

```python
from dataclasses import dataclass
from datetime import datetime
from decimal import Decimal

@dataclass
class MarketBar:
    instrument_id: str
    exchange: str
    exchange_symbol: str
    market_type: str
    timeframe: str

    open_time: datetime
    close_time: datetime
    received_at: datetime
    available_at: datetime

    open: Decimal
    high: Decimal
    low: Decimal
    close: Decimal
    volume_base: Decimal
    volume_quote: Decimal

    is_final: bool
    quality_status: str
    source_id: str
    data_version: str
```

时间字段必须明确时区和区间边界约定。open_time 与 close_time 的含义要在协议中固定；available_at 表示数据被允许用于决策的时间。

补充：MarketBar 只描述 K 线。总体架构页的 MarketSnapshot 还需要 mark、index、bid/ask、funding 和流动性字段，应单独定义 MarketSnapshot，其中各字段带自己的 available_at。PME 页的 market_bar_1h 表已经包含 Mark Price、Index Price、Bid/Ask，与本页的 MarketBar 不一致。

### 6.2 FeatureSnapshot

```python
@dataclass
class FeatureSnapshot:
    instrument_id: str
    as_of: datetime
    available_at: datetime

    feature_set: str
    feature_version: str
    values: dict[str, float]

    lookback_definition: dict
    quality_status: str
    source_data_version: str
```

特征值必须记录计算版本、窗口定义、来源数据版本和可得时间。特征缺失不能被无标记地填成零。

### 6.3 RiskSnapshot

```python
@dataclass
class RiskSnapshot:
    as_of: datetime
    instruments: list[str]
    return_frequency: str
    lookback: int

    returns: dict[str, float]
    volatility: dict[str, float]
    covariance_matrix: list[list[float]]
    correlation_matrix: list[list[float]]
    expected_shortfall: dict[str, float]

    estimator: str
    risk_version: str
    source_data_version: str
```

矩阵的行列顺序必须与 instruments 完全一致；同时记录收益频率、窗口、估计方法和数据版本。矩阵不应仅凭形状判断资产顺序。

### 6.4 InstrumentSpec

```python
@dataclass
class InstrumentSpec:
    instrument_id: str
    exchange: str
    market_type: str

    base_asset: str
    quote_asset: str
    settlement_asset: str

    tick_size: Decimal
    lot_size: Decimal
    min_notional: Decimal
    contract_multiplier: Decimal
    contract_type: str  # spot / perpetual
    min_qty: Decimal
    max_qty: Decimal
    status: str  # trading / halted / delisted
    funding_interval_hours: int | None  # 现货为 None
    margin_tiers: list  # 按名义价值分档：档位上限、最大杠杆、维持保证金率

    effective_from: datetime
    effective_to: datetime | None
    available_at: datetime
    spec_version: str
```

历史查询必须按当时有效区间和可得时间返回产品规则。

补充两点：一是手续费率取决于账户等级和结算币种，不属于产品规格，应使用单独的 FeeSchedule（含 maker/taker、费用币种、生效区间、可得时间）。二是保证金分档 margin_tiers 必须随版本保存，历史强平模拟只能使用当时的分档。总体架构页要求考虑合约乘数、保证金、资金费、手续费和强平规则，原有字段不足以支撑这些要求。

### 6.5 通用数据契约要求

所有数据对象都应明确：

- 主体标识：instrument_id、exchange、market_type。
- 时间：event/valid time、available_at、必要时 received_at（与总体架构页旧的 ingested_at 同义，统一用 received_at）；所有 datetime 统一为带时区的 UTC。
- 单位：价格、数量、金额、费率、收益和风险指标的单位。
- 质量：valid、partial、stale、missing、invalid 等状态。
- 版本：数据版本、计算版本、来源版本。
- 缺失语义：未提供、尚不可得、无成交、产品停用不能混为一谈。

## 7. 预留 API 与模块接口

### 7.1 MarketDataReader

```python
from datetime import datetime
from typing import Protocol

class MarketDataReader(Protocol):

    def get_bars(
        self,
        instruments: list[str],
        timeframe: str,
        start_time: datetime,
        end_time: datetime,
        as_of: datetime,
    ):
        ...

    def get_market_snapshot(
        self,
        instruments: list[str],
        as_of: datetime,
    ):
        ...

    def get_features(
        self,
        instruments: list[str],
        feature_set: str,
        as_of: datetime,
    ):
        ...

    def get_risk_snapshot(
        self,
        instruments: list[str],
        lookback: int,
        as_of: datetime,
    ):
        ...

    def get_instrument_specs(
        self,
        instruments: list[str],
        as_of: datetime,
    ):
        ...

    def get_funding_history(
        self,
        instruments: list[str],
        start_time: datetime,
        end_time: datetime,
        as_of: datetime,
    ):
        ...
```

as_of 必须限制数据版本的可得时间。具体查询还应明确是否允许 partial bar、数据质量最低要求和缺失值处理策略。

### 7.2 AccountStateReader

```python
class AccountStateReader(Protocol):

    def get_account_snapshot(self, as_of: datetime):
        ...

    def get_positions(self, as_of: datetime):
        ...

    def get_open_orders(self, as_of: datetime):
        ...
```

实盘实现连接真实账户状态；回测实现返回模拟账户状态。两者的数据结构应尽可能一致，但数据来源和执行语义必须区分。

### 7.3 HistoricalReplayReader

```python
class HistoricalReplayReader(Protocol):

    def iter_market_events(
        self,
        start_time: datetime,
        end_time: datetime,
    ):
        ...

    def get_snapshot(self, as_of: datetime):
        ...
```

Replay 应按真实事件顺序提供数据，并支持在历史时点重建当时可得的数据快照。

### 7.4 Strategy / Return Estimator 接口边界

Strategy 接收行情与特征，输出交易信号：

```python
class StrategyEngine(Protocol):

    def generate_signals(
        self,
        market_snapshot,
        feature_snapshot,
        as_of: datetime,
    ):
        ...
```

Return Estimator 将信号转换为预期收益估计：

```python
class ReturnEstimator(Protocol):

    def estimate(
        self,
        signals,
        historical_features,
        as_of: datetime,
    ):
        ...
```

输出需要包含资产顺序、预期收益定义、预测期限、可得时间、估计方法和版本。信号强度不应未经校准直接当成 μ。

### 7.5 PME 输入接口

```python
@dataclass
class PMEInputSnapshot:
    as_of: datetime
    market_snapshot: object
    expected_returns: object
    risk_snapshot: RiskSnapshot
    account_snapshot: object
    current_positions: object
    instrument_specs: object
    execution_constraints: object
    source_versions: dict
```

PME 根据这些输入完成组合优化、仓位规模计算、风险约束和目标仓位输出。Data Engine 不计算最终仓位，也不负责下单。

### 7.6 Backtest 数据接口

回测使用与实盘一致的 MarketDataReader、Feature Engine 和 Risk Analytics 逻辑，并额外使用 HistoricalReplayReader、历史产品规格、历史费用和执行模拟数据。数据访问层应通过实现不同 Reader 来切换 Live 与 Historical 模式，而不是复制两套计算逻辑。
