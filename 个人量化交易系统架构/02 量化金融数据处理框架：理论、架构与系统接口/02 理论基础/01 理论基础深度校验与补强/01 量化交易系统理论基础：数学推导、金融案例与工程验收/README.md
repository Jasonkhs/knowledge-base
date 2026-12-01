# 量化交易系统理论基础：数学推导、金融案例与工程验收

## 阅读导航

本笔记按四个层次展开：时间与信息 → 收益率与风险统计 → 市场微观结构 → 工程验证与回测。前两者定义“系统知道什么、如何量化风险”，第三部分定义“订单如何成交”，第四部分将前三者变成可测试的工程系统。

---

> 文档定位：Data Engine《02 理论基础》第一重点的深度研究补充。本文不替代原有 2.1、2.11—2.12 及《理论基础深度校验与补强》中的内容，而是把“时间与信息”从概念层推进到数学定义、真实数据解释、查询逻辑、Python 接口和自动化验收。
数据范围：Crypto 现货与 USDT 线性永续；默认决策周期 1h；所有内部时间统一存 UTC。
证据标记：引用的数据行注明来源与日期；教学构造的时间线、版本修订和统计列联表明确标记为算例，不伪装成历史市场观测。

## 0. 本章要解决的核心问题

时间与信息理论回答的不是“这条数据属于哪一天”，而是：

1. 市场事件何时发生？
2. 某条信息何时被外部发布、被本地系统收到、完成验证并允许使用？
3. 在历史决策时点，系统实际拥有哪一个数据版本？
4. 某个决策是否只依赖当时已经可得的信息？
5. 一个未来收益标签何时真正成熟，能够进入训练集？
6. 如何度量一个特征对未来收益方向包含多少统计信息？

本章的主线：

`时间坐标 → 信息集 → PIT 版本选择 → 因果回放 → 标签成熟 → 信息量度量 → 工程验收`

---

## 1. 时间不是一个字段：多时间坐标与因果顺序

### 1.1 先把不同时间拆开

对一条市场数据记录，至少区分：

| 字段 | 数学记号 | 回答的问题 |
|---|---|---|
| Event Time | `t_event` | 市场事件或交易何时发生？ |
| Valid / Effective Time | `[v_from,v_to)` | 这条事实在市场中何时生效？ |
| Published Time | `t_publish` | 外部来源何时公布？ |
| Receive Time | `t_receive` | 本地采集器何时收到？ |
| Ingested Time | `t_ingest` | 何时写入原始存储？ |
| Validated Time | `t_validate` | 何时完成必要校验？ |
| Available Time | `t_available` | 何时允许策略或模型使用？ |
| Decision Time | `t_decision` | 策略何时形成决策？ |
| Order Send / Arrival | `t_send,t_arrival` | 订单何时发出、何时抵达交易场所？ |
| Fill Time | `t_fill` | 成交何时发生？ |

这里有两个不同维度：

- **有效时间（Valid Time）**：事实在现实市场中适用的时间。
- **知识时间（Knowledge Time）**：系统何时知道并保存了该事实版本。

例如，交易所 11:50 公布一条 12:00 才生效的新最小下单数量规则。系统可以在 11:52 已经知道它，但 11:55 的订单仍可能要遵循旧规则；若订单计划在 12:05 才抵达，则需要按 12:05 的有效规则校验。

因此，有效时间不能与可得时间混为一谈。

### 1.2 从业务因果推导时间约束

对于同一条数据处理链，系统内部应满足：

`t_receive ≤ t_ingest ≤ t_validate ≤ t_available ≤ t_decision`

对订单链应满足：

`t_decision ≤ t_send ≤ t_arrival ≤ t_fill`

这表达的是业务因果顺序，不意味着所有交易所时钟天然同步。跨系统比较时间戳前，还必须检查时钟偏差与精度。

一条数据只有在所有必需依赖都已经到达、处理并验证后，才可以被标记为可用：

```
available_at =
max(
    received_at,
    ingested_at,
    validation_completed_at,
    required_dependencies_available_at...
)
```

对于一根最终 K 线，还必须满足 finality 条件；仅仅到达了一个正在更新的 K 线消息，不足以将它标记为 final。

### 1.3 真实金融数据案例：BTCUSDT 永续合约的事件时间与接收时间

CryptoHFTData 公布了一份真实小时文件样例：Binance Futures 的 BTCUSDT，2026-09-02 12:00 UTC，记录每次 Mark Price 更新。首行数据如下：

| 字段 | 样例值 |
|---|---|
| event_time | 1788350400000 |
| received_time | 1788350400237188417 |
| symbol | BTCUSDT |
| mark_price | 76799.00902899 |
| index_price | 76830.04000000 |
| estimated_settle_price | 76652.43289481 |
| funding_rate | 0.00005745 |
| next_funding_time | 1788364800000 |

将时间戳转换为 UTC：

- event_time = 2026-09-02 12:00:00.000 UTC。
- received_time = 2026-09-02 12:00:00.237188417 UTC。
- next_funding_time = 2026-09-02 16:00:00.000 UTC。

接收时间与事件时间之差：

`Δt = received_time - event_time`

`Δt = 237,188,417 ns = 237.188417 ms`

这表示该数据采集器记录到的接收时间比交易所事件时间晚约 237 ms。它是一个可观测的端到端时间差；若没有独立校准两端时钟，不能把它全部解释成纯网络传输延迟。

再计算 Mark 与 Index 的相对偏离：

`Premium = Mark / Index - 1`

`= 76799.00902899 / 76830.04000000 - 1`

`≈ -0.000403891 = -0.0403891%`

这说明同一个 BTCUSDT 永续合约，在同一观测时刻就有不同语义的 Mark Price 与 Index Price。两者不可只因字段都叫 Price 就互相替代。

样例 funding_rate = 0.00005745，即每个资金费周期 0.005745%。若仅作静态算例，假设结算时费率仍保持该值、名义价值仍为 100,000 USDT，则资金费金额约为：

`100,000 × 0.00005745 = 5.745 USDT`

在 Binance 常见正费率规则下，多头向空头支付。但这条 Mark Price 流中的当前费率不是已经入账的 Funding Cashflow；费率可能在结算前变化，真正历史结算应读取资金费历史与账户账本事件。

**工程结论：** 对 12:00:00.100 才做出的决策，该数据在接收时间上尚未到达，不能使用；若 12:00:00.300 才决策，仍需等本地验证完成后才可使用。

来源：[CryptoHFTData 真实 BTCUSDT 样例与字段定义](<https://www.cryptohftdata.com/datasets/crypto-funding-rate-data>)；[Binance USDⓈ-M Futures Market Data API](<https://developers.binance.info/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data>)。

---

## 2. K 线区间、收盘时刻与最终可用时刻

### 2.1 K 线是一个区间，不是一个瞬时点

对一根 1h K 线，推荐在内部统一定义：

`Bar_t = [t_open,t_close)`

例如：

`[10:00:00,11:00:00)`

它包含 10:00（含）到 11:00（不含）的市场事件。对于毫秒时间戳接口，close time 字段可能表示区间最后一个毫秒，例如 10:59:59.999；这不代表策略已经在 10:59:59.999 收到并验证最终数据。

Binance Kline Stream 的字段语义包括：

- `E`：事件时间；
- `k.t`：K 线开始时间；
- `k.T`：K 线结束时间；
- `k.x`：该 K 线是否已经闭合；
- `k.o/h/l/c/v`：开、高、低、收、成交量。

官方文档说明 K 线流会持续推送当前 K 线更新，`x=false` 表示尚未闭合；因此正在形成的 Close 是暂定值，不是最终收盘价。

### 2.2 从时间线推导最早合法决策

以下为工程教学算例，时间值用于说明，不声称是某次真实行情：

| 事件 | 时间 |
|---|---|
| 1h Bar 区间开始 | 10:00:00.000 |
| 1h Bar 区间结束 | 11:00:00.000 |
| 交易所发出最终 K 线 | 11:00:00.080 |
| 本地收到最终 K 线 | 11:00:00.210 |
| 质量校验完成 | 11:00:00.260 |
| 策略决策 | 11:00:00.300 |
| 订单发出 | 11:00:00.320 |
| 订单抵达撮合系统 | 11:00:00.380 |
| 实际成交 | 11:00:00.410 |

由此：

`available_at = 11:00:00.260`

`decision_time = 11:00:00.300`

`fill_time ≥ order_arrival_time = 11:00:00.380`

回测如果在 11:00:00 读取最终 Close，并假设按该 Close 成交，就把“区间结束”“数据可用”“订单可成交”三个不同事件错误地合并了。

### 2.3 1h 决策周期不代表 1h 内数据只更新一次

实时 K 线可能在闭合前多次更新。系统至少要区分：

- `PARTIAL`：当前区间尚未结束；
- `FINAL_RECEIVED`：已收到交易所最终消息；
- `FINAL_VALIDATED`：已完成必要质量检查；
- `AVAILABLE`：已允许进入策略信息集。

不能只依赖本地当前时间大于 bar_close_time 就认定最终数据已可用；必须结合交易所闭合标记、接收时间和校验状态。

### 2.4 UTC 与 UTC+8 的边界

Binance 文档提供 UTC K 线流，也提供 UTC+8 对齐的 K 线流；UTC+8 流的区间边界按 UTC+8 划分，但时间戳本身仍按 UTC 表示。

本项目建议：

1. 存储、排序、PIT 查询一律使用 UTC。
2. 本地展示时再转换时区。
3. 记录 `bar_timezone` 或 `calendar_id`，不要只保存一个无时区的字符串。
4. 对日线、周线和交易日边界尤其要显式指定时区。
5. 同一个时间戳不能因为展示时区不同而被当作两条不同的市场事件。

来源：[Binance WebSocket Kline Stream 字段、闭合标记与时区说明](<https://developers.binance.com/zh-CN/docs/products/spot/testnet/web-socket-streams>)。

---

## 3. 信息集与过滤族：决策必须是“当时信息”的函数

### 3.1 从可得数据集合到信息集

令 `Z_i` 表示一条原始数据或信息事件。对决策时点 `t`，先定义可用数据集合：

`D_t = { Z_i : available_at_i ≤ t }`

若还需要检查事实在市场时点 `V` 是否有效，则进一步定义：

`D_{V,t} = { Z_i : available_at_i ≤ t, valid_from_i ≤ V < valid_to_i }`

概率论中可把截至时点 `t` 已知的全部信息写为过滤族（filtration）：

`F_t = σ(D_t)`

其中 `σ(·)` 表示由这些信息生成的 σ-代数。直观上，`F_t` 就是系统在时点 `t` 真正能够使用的信息。

### 3.2 决策函数的可测性

一个合法的策略决策必须只依赖当时信息：

`Action_t = g(F_t)`

如果特征 `X_t` 要进入决策，它必须满足：

`X_t is F_t-measurable`

这在工程上意味着：计算 `X_t` 所需的每一条输入数据，都必须在决策时点之前可用。只检查输入的 event_time 是否早于决策时间是不够的。

**未来信息泄漏的严格表达：**

若某个特征使用了 `available_at > t` 的数据，那么该特征不属于 `F_t`，不能被当作时点 `t` 的合法输入。

### 3.3 BTCUSDT 案例：event_time 早于决策，但 receive_time 晚于决策

继续使用上一节的真实 Mark Price 样例：

- event_time = 12:00:00.000；
- received_time = 12:00:00.237188417；
- 假设决策发生在 12:00:00.100。

虽然交易所事件时间早于决策，但本地系统在 12:00:00.100 尚未收到数据，因此：

`event_time ≤ decision_time`

并不能推出：

`available_at ≤ decision_time`

这就是为什么 PIT 必须使用可得时间，而不是仅用事件时间做 as-of join。

### 3.4 特征、预测与仓位都要继承信息时点

对任一特征：

`Feature_t = φ(D_t)`

对预测：

`Forecast_t = h(Feature_t, ModelVersion_t)`

对目标仓位：

`TargetPosition_t = PME(Forecast_t,RiskSnapshot_t,AccountSnapshot_t)`

所有输入快照必须具有可核验的 `as_of_time`、`available_at` 和版本信息。否则即使每个模块单独的数学公式正确，跨模块拼接仍可能发生时间错位。

---

## 4. 双时间数据库与 Point-in-Time 版本选择

### 4.1 为什么至少需要两条时间轴

对一个会修订的事实版本 `v`，至少保存：

- `valid_from_v, valid_to_v`：事实在市场中适用的区间；
- `knowledge_from_v, knowledge_to_v`：系统知道该版本的区间；
- `available_at_v`：经过验证、允许使用的时间；
- `version_seq_v`：稳定的版本顺序。

在市场有效时间 `V` 和历史知识时点 `K` 上，可用版本必须满足：

`valid_from_v ≤ V < valid_to_v`

`knowledge_from_v ≤ K < knowledge_to_v`

`available_at_v ≤ K`

最终从符合条件的版本中，选择当时已经可用的最新版本：

`v*(V,K) = arg max_v (available_at_v, version_seq_v)`

这里的 `V` 与 `K` 不必相同。比如今天在回测某次历史订单时，`V` 是历史订单预计抵达交易所的时点，`K` 是当时策略做决策的时点。

### 4.2 具体案例：合约规则提前公布、未来生效

以下为教学构造的版本化案例：

| 版本 | min_qty | valid_from | available_at |
|---|---|---|---|
| v1 | 0.001 BTC | 2026-01-01 00:00 | 2026-01-01 00:00 |
| v2 | 0.010 BTC | 2026-09-02 12:00 | 2026-09-02 11:52 |

解释：

- 11:45 决策、11:45 订单抵达：v2 尚未可知，且未生效，应使用 v1。
- 11:55 决策、计划 12:05 才抵达：v2 已经可知，并且在 12:05 有效，应按 v2 校验计划订单。
- 12:05 决策、12:05 订单抵达：使用 v2。
- 事后重建 11:45 的决策：不能因为数据库今天只保留 v2，就把 v2 回填到 11:45。

### 4.3 具体案例：历史值修订

以下是 PIT 单元测试用的教学构造数据：

| 版本 | 值 | available_at |
|---|---|---|
| v1 | funding_rate = 0.00005 | 12:00 |
| v2 | funding_rate = 0.00006 | 14:00 |

则：

- as-of 12:30 必须返回 0.00005；
- as-of 15:00 可以返回 0.00006；
- 不能用今天的最新版本重写 12:30 的历史决策快照。

S&P 关于 Point-in-Time 与滞后基本面数据的研究也强调，后续修订会改变历史研究所能看到的数据；简单统一滞后并不能在所有数据类型下替代 PIT 版本。

### 4.4 SQL 查询骨架

```sql
SELECT *
FROM instrument_spec_versions
WHERE instrument_id = :instrument_id
  AND valid_from <= :valid_time
  AND :valid_time < COALESCE(valid_to, 'infinity')
  AND knowledge_from <= :knowledge_time
  AND :knowledge_time < COALESCE(knowledge_to, 'infinity')
  AND available_at <= :knowledge_time
ORDER BY available_at DESC, version_seq DESC
LIMIT 1;
```

如果数据表只保存 append-only 版本而不显式维护 `knowledge_to`，可以在写入新版本时关闭旧版本的知识区间，或在查询时用下一版本的知识时间推导区间。关键是不能覆盖掉旧版本。

### 4.5 不能把所有数据都强行建模成同一种有效区间

- K 线：用 bar_open、bar_close 和 finality 表示区间。
- 逐笔成交：用 event_time / trade_time 表示事件发生时间。
- 合约规格：通常需要 valid_from / valid_to。
- 资金费结算：用 funding_time 表示结算事件，用 available_at 表示本地可用时间。
- 宏观公告或交易所公告：同时记录发布时间与生效时间。

PIT 的目标是还原当时的信息，不是把所有数据硬塞进同一种表结构。

---

## 5. 事件顺序、乱序到达与历史回放

### 5.1 为什么只按 event_time 排序不够

不同交易流可能出现：

- 相同毫秒时间戳；
- 同一时间戳下多个事件；
- 网络延迟造成的乱序到达；
- REST 补采晚于 WebSocket 实时事件；
- 重复推送或重连后的重放。

如果历史回放要重建策略当时“看见了什么”，应保留两套顺序：

1. **市场事件顺序**：尽可能按交易所 event_time 与 exchange sequence 恢复市场事件。
2. **策略可见顺序**：按本地 available_at 与 ingest_sequence 恢复系统实际可用顺序。

二者不是同一件事。

### 5.2 稳定的事件排序键

建议事件表至少保留：

`(source_id, stream_id, exchange_event_time, exchange_sequence, received_at, ingest_sequence, event_id)`

对于同一交易所、同一 stream，若交易所提供可靠 sequence，应优先使用 sequence。跨 stream 通常不存在天然全局 sequence，不能把相同毫秒时间戳强行解释成真实的先后关系。

回放策略决策时，可使用：

`ORDER BY available_at, ingest_sequence`

其中 `ingest_sequence` 必须稳定且可复现。

### 5.3 迟到事件与 watermark

对于允许有限迟到的流式处理，可定义：

`watermark_t = max_seen_event_time_t - allowed_lateness`

watermark 之前的事件可被认为已达到当前系统的迟到容忍边界；之后到达的旧事件应进入 late-event / correction 路径，而不是静默改写已发布的历史决策快照。

对于交易所明确提供 K 线最终闭合标记的场景，应优先利用最终标记；watermark 不能替代交易所 finality 语义。

### 5.4 回放的关键不变量

- 同一批事件、同一排序规则、同一版本配置，必须产生相同状态。
- 迟到事件可以修正研究用历史数据，但不能篡改已经保存的历史决策输入。
- 订单和成交事件不能早于相应订单抵达时间。
- 同一事件重复消费不得重复增加成交量、资金费或账户权益。

---

## 6. 时钟偏差与时间戳精度

### 6.1 时间戳单位必须成为数据契约的一部分

同样是整数，可能表示：

- 秒：s；
- 毫秒：ms；
- 微秒：µs；
- 纳秒：ns。

转换关系：

`1 s = 10^3 ms = 10^6 µs = 10^9 ns`

Binance WebSocket 文档说明，时间相关字段默认以毫秒传输，也可以通过 `timeUnit=MICROSECOND` 请求微秒；Binance Public Data 仓库还特别说明，现货历史数据自 2025-01-01 起采用微秒时间戳。

因此不能只根据字段名 `timestamp` 猜测单位。必须在 adapter/schema 中声明：

`timestamp_unit ∈ {s, ms, us, ns}`

### 6.2 整数时间转换

推荐在存储与排序阶段保留整数，不要先转成浮点秒再转换回整数：

```python
def epoch_to_ns(value: int, unit: str) -> int:
    scale = {
        "s": 1_000_000_000,
        "ms": 1_000_000,
        "us": 1_000,
        "ns": 1,
    }
    return value * scale[unit]
```

例如上一节 BTCUSDT 样例：

- event_time 是毫秒；
- received_time 是纳秒。

只有先统一到同一单位，才可以计算延迟。

### 6.3 时钟偏差与不确定区间

定义：

`δ = local_clock - exchange_clock`

则本地时钟校正值：

`t_local_corrected = t_local - δ`

若时钟同步误差上界为 `ε`，应将时间理解为区间：

`t_true ∈ [t_corrected - ε, t_corrected + ε]`

如果两个事件的时间不确定区间重叠，就不能仅凭时间戳断言谁先发生；应使用可靠 sequence、接收顺序或其他因果证据。

---

## 7. 资金费率：预测信息、结算事件与账本现金流

### 7.1 必须分开保存三个对象

| 对象 | 代表什么 | 是否等于真实现金流 |
|---|---|---|
| Current / Indicative Funding Rate | 当前观测或估计的费率 | 否 |
| Historical Funding Rate Event | 交易所记录的某次结算费率与时间 | 仍需结合持仓和结算规则 |
| Funding Cashflow | 账户在实际结算中发生的现金流 | 是 |

Binance Futures API 区分 Mark Price / Funding Rate 查询、Funding Rate History 和 Funding Info。历史接口返回 `fundingRate`、`fundingTime` 与对应 `markPrice`；Mark Price 接口返回 `lastFundingRate`、`nextFundingTime` 和查询时间。Funding Info 对调整过费率上限、下限或周期的交易对提供 `fundingIntervalHours`。

因此，不能把“当前页面显示的费率”“下一次预计费率”和“历史最终结算费率”当成同一个字段。

### 7.2 使用真实样例推导资金费金额

上一节真实 BTCUSDT 样例：

- observed funding_rate = 0.00005745；
- next_funding_time = 2026-09-02 16:00 UTC；
- 该数据样例在 12:00 UTC 被观测；
- 该样例的费率单位是每个 funding period 的小数比例。

若名义价值为 `N=100,000 USDT`，且费率到结算时不变：

`FundingAmount = N × f = 100,000 × 0.00005745 = 5.745 USDT`

在正费率常见规则下，多头支付 5.745 USDT，空头收取对应金额。**这是基于观测费率保持不变的估算，不是该账户实际发生的现金流。**

真实现金流还依赖：

- 结算时是否持有仓位；
- 结算名义价值；
- 实际结算费率；
- 合约数量与方向；
- 交易所实际结算规则与时间。

Binance 官方说明：正资金费率时多头支付、空头收取；实际结算周期通常为 8 小时，但可根据合约规则调整，部分合约存在 4 小时周期。不能将“所有币种固定每 8 小时”写成系统假设。

### 7.3 PIT 对资金费率的要求

若 12:00 的决策只知道 12:00 时观测到的费率，那么回测不能把 16:00 结算后才最终确定的历史费率提前填到 12:00。

推荐字段：

- `funding_rate_observed`
- `funding_rate_available_at`
- `next_funding_time`
- `funding_rate_final`
- `funding_settlement_time`
- `funding_cashflow`
- `funding_interval_hours`
- `instrument_spec_version`

来源：[Binance Funding Rate History / Mark Price / Funding Info API](<https://developers.binance.info/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data>)；[Binance Futures Funding Rate 规则说明](<https://www.binance.com/en/support/faq/detail/360033525031>)。

---

## 8. 标签成熟时间：未来收益何时才能用于训练

### 8.1 从未来收益定义开始

假设 1h 决策时点为 `t`，研究未来 `H=24h` 的对数收益：

`Y_{t,H} = ln(P_{t+H}/P_t)`

这个标签在 `t` 时刻尚不存在，因为 `P_{t+H}` 还没有发生。

因此：

`label_available_at ≥ t + H`

如果标签还需要最终价格、资金费、手续费或其他现金流，则必须等这些输入也可得：

`label_available_at = max(`
`label_end_time,`
`all_required_inputs_available_at,`
`label_compute_completed_at)`

### 8.2 具体案例：24h 标签

教学时间线：

| 事件 | 时间 |
|---|---|
| 特征与决策 | 2026-09-02 12:00 |
| 未来 24h 区间结束 | 2026-09-03 12:00 |
| 终点价格最终可用 | 2026-09-03 12:00:00.300 |
| 标签计算完成 | 2026-09-03 12:00:00.350 |

那么该样本最早只能在 2026-09-03 12:00:00.350 之后进入训练数据。

若训练数据截止时间为 2026-09-03 12:00:00.200，该样本必须排除，即使它的起始特征早在前一天已经存在。

### 8.3 重叠标签与 Purge / Embargo

若每小时生成一个未来 24h 标签，相邻样本共享 23h 的未来价格路径：

`Y_t = ln(P_{t+24}/P_t)`

`Y_{t+1} = ln(P_{t+25}/P_{t+1})`

二者的标签区间大量重叠，不能当成独立观测。做交叉验证时，应按标签区间进行 purge；必要时在测试区间后设置 embargo，避免相邻样本通过重叠区间泄漏信息。

---

## 9. Shannon 信息论：特征究竟包含多少未来信息

### 9.1 从不确定性定义熵

Claude Shannon 在 1948 年建立信息熵的经典定义。对离散随机变量 `Y`，其熵为：

`H(Y) = -Σ_y p(y) log₂ p(y)`

单位是 bit。若未来收益方向有三个状态：

`Y ∈ {Down, Flat, Up}`

且三种状态概率相同，则：

`H(Y) = -3 × (1/3)log₂(1/3) = log₂3 ≈ 1.585 bit`

熵越高表示状态越难预测；熵低不代表策略就有优势，只表示分布更集中。

### 9.2 条件熵与互信息

给定特征 `X` 后，未来收益方向仍剩多少不确定性：

`H(Y|X) = -Σ_x Σ_y p(x,y) log₂ p(y|x)`

特征 `X` 对未来状态 `Y` 的互信息：

`I(X;Y) = H(Y) - H(Y|X)`

互信息也可以写为：

`I(X;Y) = Σ_x Σ_y p(x,y) log₂[p(x,y)/(p(x)p(y))]`

若 `I(X;Y)=0`，在总体分布层面二者独立；若大于 0，说明知道 X 后，Y 的不确定性平均下降。但这不代表 X 对 Y 有因果作用，也不代表扣除成本后可以盈利。

### 9.3 Crypto 案例设计：Funding Regime 与下一小时 BTC 收益方向

研究问题：

> 在 1h 决策时点已经可得的 BTCUSDT Funding Rate，是否包含下一小时 BTCUSDT 收益方向的信息？

定义：

- `X_t`：决策时点已可得的 funding regime，分为 Negative / Neutral / Positive；
- `Y_{t+1}`：下一小时 BTCUSDT 收益方向，分为 Down / Flat / Up；
- `X_t` 必须使用 PIT 版本；
- `Y_{t+1}` 必须等下一小时价格最终可用后才成熟。

以下列联表是用于演示互信息计算的**教学构造数据，不是 Binance 的实证统计结果**：

| Funding Regime | Next Hour Down | Flat | Up | Total |
|---|---|---|---|---|
| Negative | 10 | 10 | 30 | 50 |
| Neutral | 20 | 20 | 20 | 60 |
| Positive | 30 | 10 | 10 | 50 |
| Total | 60 | 40 | 60 | 160 |

边际概率：

`p(X) = (50/160,60/160,50/160)`

`p(Y) = (60/160,40/160,60/160)`

未来收益方向的熵：

`H(Y) ≈ 1.5613 bit`

由列联表计算互信息：

`I(X;Y) ≈ 0.1101 bit`

因此：

`H(Y|X) = H(Y)-I(X;Y) ≈ 1.4512 bit`

在这个构造样例里，知道 Funding Regime 后，下一小时收益方向的不确定性平均减少约 0.1101 bit。这个数字只演示计算方式，不能作为真实 BTC 预测能力的证据。

### 9.4 真正的实证检验必须怎样做

1. 从 Binance Futures 获取历史 funding rate、fundingTime 和 markPrice；从现货/永续行情获取对应收益序列。
2. 将费率按 `available_at` 与决策时点做 PIT join，而不是用最终结算时间向前填充。
3. 先定义 Neutral 区间、收益方向阈值和样本频率，再看结果，避免看完结果才挑阈值。
4. 对 `I(X_t;Y_{t+h})` 分别计算多个预测期限，但每个标签必须成熟。
5. 使用 walk-forward / out-of-sample 评估。
6. 用 block bootstrap 或其他考虑时间依赖的方法评估不确定性。
7. 对比交易成本、资金费、滑点与执行限制；互信息不等于可交易 Alpha。
8. 记录尝试过的特征、阈值、预测期限和检验次数，防止多重检验和研究选择偏差。

**重要边界：** Shannon 熵度量的是不确定性，互信息度量统计依赖。它们不能单独证明因果关系，也不能替代经济机制解释、样本外验证和交易成本评估。

来源：[Claude E. Shannon (1948), A Mathematical Theory of Communication](<https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf>)。

---

## 10. Data Engine 工程落地：数据结构与接口

### 10.1 推荐的统一时间字段

所有时间字段建议采用 timezone-aware UTC datetime 或整数 epoch 纳秒，并保留原始单位：

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

@dataclass(frozen=True)
class TemporalMetadata:
    event_time: Optional[datetime]
    valid_from: Optional[datetime]
    valid_to: Optional[datetime]
    published_at: Optional[datetime]
    received_at: datetime
    ingested_at: datetime
    validated_at: Optional[datetime]
    available_at: Optional[datetime]
    knowledge_from: datetime
    knowledge_to: Optional[datetime]
    exchange_sequence: Optional[int]
    ingest_sequence: int
    timestamp_unit: str
    is_final: bool
    quality_status: str
    version_seq: int
```

不要强制每一类数据都填满所有时间字段。某个时间概念不适用时使用 null，并明确数据类型与语义；不要把缺失时间伪装成 event_time。

### 10.2 核心模块接口

```python
def compute_available_at(
    received_at,
    ingested_at,
    validated_at,
    dependency_available_times=(),
):
    """返回所有必要输入均已可用后的最早时间。"""

def query_pit(
    records,
    valid_time,
    knowledge_time,
    require_final=True,
):
    """按有效时间和知识时间选择历史上可用的版本。"""

def is_bar_available(bar, decision_time):
    """检查 bar 是否 final、validated 且 available_at <= decision_time。"""

def order_for_replay(events):
    """按可见时间和稳定 ingest_sequence 重建策略输入顺序。"""

def compute_label_available_at(
    label_end_time,
    required_input_available_times,
    compute_completed_at,
):
    """计算未来标签真正成熟的时间。"""

def mutual_information_discrete(x, y, base=2):
    """在离散样本上计算互信息；调用方负责 PIT 与样本成熟筛选。"""
```

### 10.3 数据库表建议

| 表 | 关键字段 | 主要职责 |
|---|---|---|
| `market_event_raw` | source、event_time、received_at、ingested_at、sequence、payload | 保存原始事件与接收事实 |
| `bar_version` | instrument_id、bar_open、bar_close、is_final、available_at、version_seq | 保存 K 线版本与闭合状态 |
| `temporal_fact_version` | fact_key、valid_from/to、knowledge_from/to、available_at、version_seq | 保存合约规则、Universe、费率等双时间事实 |
| `funding_rate_observation` | funding_rate、event_time、received_at、next_funding_time | 保存实时观测/估计费率 |
| `funding_settlement` | funding_time、final_rate、mark_price、cashflow | 保存实际结算事件与账户现金流 |
| `decision_snapshot` | decision_time、input_snapshot_ids、data_version、feature_version | 固定历史决策实际使用的信息集 |
| `label_store` | origin_time、label_end_time、label_available_at、label_version | 管理训练标签成熟时间 |

### 10.4 必须保存的决策快照

每次 1h 决策都应能追溯：

- 决策时间；
- 使用的市场数据 snapshot ID；
- 每个输入的 event_time 与 available_at；
- K 线是否 final；
- 合约规则版本；
- funding rate 观测版本及 next_funding_time；
- 特征计算代码和配置版本；
- 数据质量状态；
- 决策与订单的关联 ID。

仅保存最终 Feature 值而不保存其输入版本，不足以证明当时没有未来数据泄漏。

---

## 11. 自动化测试与验收标准

| ID | 测试 | 输入条件 | 预期结果 |
|---|---|---|---|
| TIME-01 | 接收延迟 | event_time=12:00:00；received_at=12:00:00.237 | 决策 12:00:00.100 不得读取 |
| TIME-02 | Bar Finality | `x=false` 的 K 线 | 不得标记 FINAL / AVAILABLE |
| TIME-03 | Bar Finality | `x=true` 且验证完成 | 仅在 validated_at 后可用 |
| PIT-01 | 历史修订 | v1 12:00 可用，v2 14:00 可用 | as-of 12:30 返回 v1 |
| PIT-02 | 双时间坐标 | v2 11:52 可知、12:00 生效 | V=11:55 用 v1；V=12:05 且 K=11:55 可选 v2 |
| PIT-03 | 快照不可变 | 新版本在决策后到达 | 已保存的旧 decision snapshot 不得改变 |
| ORDER-01 | 同时间戳 | 多条事件 event_time 相同 | 按 sequence / ingest_sequence 稳定重放 |
| ORDER-02 | 重复事件 | 同一 event_id 被消费两次 | 账户和成交状态不得重复变化 |
| CLOCK-01 | 时间单位 | 同时出现 ms、µs、ns | 统一换算后顺序与时间差正确 |
| CLOCK-02 | 时钟偏差 | 两事件不确定区间重叠 | 不得只凭时间戳断言先后 |
| FUND-01 | 费率观测与结算 | current rate 与 final settlement 分离 | 决策只读取当时可用观测；账本读取真实结算 |
| LABEL-01 | 标签成熟 | 24h 标签未到终点 | 不得进入训练集 |
| LABEL-02 | 标签依赖 | 终点价格或资金费尚未可用 | label_available_at 不得提前 |
| INFO-01 | 互信息计算 | 使用上文 3×3 教学列联表 | I(X;Y) ≈ 0.1101 bit |
| INFO-02 | PIT 特征 | 特征可得时间晚于决策时间 | 该样本不得进入该时点的信息集 |
| REPLAY-01 | 确定性回放 | 相同事件、版本和排序规则 | 多次运行输出状态完全一致 |

### 11.1 验收分级

- **理论通过**：能解释每种时间语义，并独立推导 PIT、信息集和标签成熟条件。
- **数值通过**：能复算真实数据样例中的接收延迟、Mark/Index 偏离和资金费估算。
- **数据通过**：能从原始事件重建当时可用的信息集，并正确处理修订、迟到与重复事件。
- **工程通过**：自动化测试全部通过，历史决策快照不可被后续数据修订污染。
- **研究通过**：互信息或其他预测统计量只在 PIT、标签成熟、样本外和依赖结构控制后报告。

---

## 12. 本章最终应形成的能力

完成本章后，应该能够独立回答并验证：

1. 为什么 event_time 早于决策时间，仍不代表数据当时可用？
2. 为什么一根 1h K 线的 close_time 不等于 available_at？
3. 为什么实时 K 线的 `x=false` 不能用于最终决策？
4. 为什么 valid time 与 knowledge time 必须分开？
5. 为什么历史修订不能回填旧决策？
6. 为什么策略决策必须是当时信息集的可测函数？
7. 为什么回放需要同时保存市场事件顺序与策略可见顺序？
8. 为什么时钟单位和偏差会直接影响 PIT 与延迟计算？
9. 为什么 funding_rate observation 不等于 funding settlement cashflow？
10. 为什么未来收益标签必须等待真正成熟？
11. 为什么互信息大于零不等于因果关系，更不等于可交易收益？
12. 如何通过数据库、Python 接口和自动化测试证明系统没有使用未来信息？

**本章完成的工程定义：** 每一条进入 Strategy、PME 或 Backtesting 的数据，都必须回答“它描述什么事实、在哪个市场时点有效、系统何时知道、何时验证完成、哪个版本被使用，以及这条信息是否在决策时点之前可得”。无法回答这些问题的数据，不应被静默地当作可信决策输入。

---

## 13. 参考资料与数据来源

13. [Binance WebSocket Kline Stream](<https://developers.binance.com/zh-CN/docs/products/spot/testnet/web-socket-streams>) — K 线事件时间、开收区间、闭合标记 `x`、UTC / UTC+8 与时间戳单位。
14. [Binance USDⓈ-M Futures Market Data API](<https://developers.binance.info/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data>) — Kline、Mark Price、Funding Rate History、Funding Info 字段与查询语义。
15. [Binance Public Data Repository](<https://github.com/binance/binance-public-data>) — 官方公开数据归档方式、K 线字段及 2025-01-01 起现货数据微秒时间戳说明。
16. [CryptoHFTData: Historical Crypto Funding Rate Data](<https://www.cryptohftdata.com/datasets/crypto-funding-rate-data>) — 2026-09-02 12:00 UTC Binance Futures BTCUSDT 真实 Mark / Index / Funding 样例，含 event_time 与 received_time。
17. [Binance: Introduction to Binance Futures Funding Rates](<https://www.binance.com/en/support/faq/detail/360033525031>) — 资金费方向、名义价值计算、结算时间与动态调整说明。
18. [S&P Global: Point-in-Time vs. Lagged Fundamentals](<https://www.spglobal.com/content/dam/spglobal/mi/en/documents/general/sp-capitaliq-quantamental-point-in-time-vs-lagged-fundamentals.pdf>) — PIT 数据与后续修订对历史研究的影响。
19. [Claude E. Shannon (1948), A Mathematical Theory of Communication](<https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf>) — 信息熵与信息论的经典基础。

**数据真实性说明：** BTCUSDT Mark Price 样例来自公开数据提供方展示的真实小时文件；Binance 文档中的接口字段用于解释官方协议；版本修订、K 线延迟时间线和互信息列联表均为教学/测试构造数据，不应误读为历史市场实证结论。

---

## 第二部分：收益率与风险统计理论

> 本部分目标：从价格变化推导到交易 PnL、账户权益收益、波动率、协方差、尾部风险和资本配置。所有统计量必须声明资产、时间尺度、估计窗口、收益口径与可得时点。

## 14. 收益率、PnL 与账户收益：三个不同层次

### 14.1 简单收益率与对数收益率

设价格从 $P_{t-1}$ 变为 $P_t$。

简单收益率：

$$
R_t = \frac{P_t-P_{t-1}}{P_{t-1}}
= \frac{P_t}{P_{t-1}}-1
$$

对数收益率：

$$
r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
= \ln(1+R_t)
$$

反向转换：

$$
R_t=e^{r_t}-1
$$

简单收益率适合表达单期资金百分比变化；对数收益率适合跨期加总与统计建模。两者在收益绝对值较小时接近，但不能在大幅波动时互换。

多期简单收益必须复利：

$$
R_{0,T}=\prod_{t=1}^{T}(1+R_t)-1
$$

多期对数收益可以相加：

$$
r_{0,T}=\sum_{t=1}^{T}r_t
$$

注意：价格从 100 上涨 10% 到 110，再下跌 10% 到 99，累计简单收益是 -1%，不是 0%。

### 14.2 真实 BTCUSDT 市场数据案例：2026 年 6 月的月内价格变化

CryptoStruct 公布的 Binance USDT-M BTCUSDT tick archive 月度汇总显示：

| 字段 | 2026-06 |
|---|---|
| 月初开盘价 | 73,653 USDT |
| 月末收盘价 | 58,605 USDT |
| 月内涨跌幅（来源展示） | -20.4% |
| 成交笔数 | 146,586,897 |
| 成交额 | 383.3B USD |
| 日均成交额 | 12.8B USD |

数据来自其按 UTC 日历月聚合的 tick archive。这里使用月初开盘价到月末收盘价计算，不把它冒充成完整日收益序列。

简单收益：

$$
R=\frac{58,605}{73,653}-1
=-0.2043094
\approx -20.4309\%
$$

对数收益：

$$
r=\ln\left(\frac{58,605}{73,653}\right)
\approx -0.2285449
\approx -22.8545\%
$$

两个数值不同，是因为对数收益描述财富乘数的对数。不能把 -22.85% 当成简单收益或直接当作实际账户亏损百分比。

若在一个纯示例中，假设月初持有 0.1 BTC，月末按该价格估值，忽略费用、资金费与其他现金流：

$$
PnL_{spot}=0.1\times(58,605-73,653)
=-1,504.80\ USDT
$$

初始名义价值为 7,365.30 USDT，价格损失占初始名义价值约 20.43%。这只是按两个观测价格做的持仓损益演算，不代表真实成交记录。

来源：[CryptoStruct BTCUSDT Binance USDT-M 历史 tick 数据及月度汇总](<https://cryptostruct.com/pairs/btc-usdt>)。

### 14.3 Spot、Linear Perpetual 与账户 PnL

**现货：** 持有 $Q$ 个基础资产，买入价 $P_0$，卖出或估值价 $P_1$：

$$
PnL_{spot}=Q(P_1-P_0)
$$

**USDT 线性永续：** 若交易方向 $s\in\{+1,-1\}$（多头 +1，空头 -1），基础资产等价数量为 $Q$，则：

$$
PnL_{perp}=sQ(P_1-P_0)
$$

如果交易所合约按张数 $n$ 和乘数 $m$ 计量，则 $Q=nm$。必须以历史 InstrumentSpec 确认乘数、数量单位、最小数量和精度，不能把合约张数直接当成 BTC 数量。

永续合约的净交易结果还要考虑：

$$
PnL_{net}
=
PnL_{price}
+FundingCashflow
-Fee
-OtherCharges
$$

其中 FundingCashflow 应按真实结算事件记账；Fee 按每次实际 Fill 计费。若 Fill Price 已经反映滑点，不能再从账户 PnL 中重复扣一次同口径 Slippage。滑点可以作为执行成本归因指标单独报告。

**账户权益收益：** 账户收益不是某个币的价格收益，也不是一笔交易的 PnL。先定义权益：

$$
Equity_t
=
Cash_t
+SpotMarketValue_t
+PerpUnrealizedPnL_t
-Liabilities_t
$$

具体账户还需纳入保证金资产折扣、借贷负债、未结费用和交易所规则。若期间存在外部入金或出金，应采用时间加权收益率（TWR）或明确的现金流调整方法，不能把入金当作策略盈利。

对每个无外部现金流子区间计算收益 $R_i$，再链接：

$$
R_{TWR}=\prod_{i=1}^{n}(1+R_i)-1
$$

### 14.4 量纲检查

每个收益和 PnL 计算必须标注：

- 计价币：USDT、USD 或其他；
- 资产数量单位：BTC、ETH、合约张数或基础资产等价数量；
- 价格口径：Last、Bid、Ask、Mark、Index 或实际 Fill；
- 收益期限：1h、24h、7d 等；
- 是否已扣手续费、资金费和借贷利息；
- 是否经过外部现金流调整。

如果一个模块输出 return=0.02，但没有资产、时间范围、分母和成本口径，这个数值不能安全进入 PME。

---

## 15. 波动率、EWMA 与 Sharpe：从样本统计到时间尺度

### 15.1 样本方差与样本标准差

给定 $n$ 个收益观测 $r_1,\ldots,r_n$，样本均值：

$$
\bar r=\frac{1}{n}\sum_{t=1}^{n}r_t
$$

无偏样本方差：

$$
s^2=\frac{1}{n-1}\sum_{t=1}^{n}(r_t-\bar r)^2
$$

样本标准差：

$$
s=\sqrt{s^2}
$$

$n-1$ 是估计总体均值后自由度的修正。若数据是完整总体或某些模型定义要求总体矩，分母可以不同；实现时必须显式声明 ddof。

### 15.2 Realized Variance 与 Realized Volatility

在一个固定区间内，将高频收益 $r_i$ 聚合：

$$
RV=\sum_{i=1}^{M}r_i^2
$$

$$
RealizedVol=\sqrt{RV}
$$

这与样本方差不是同一概念：RV 是某个时间区间内平方收益的累加估计，通常不减去区间内均值；若采样频率太高，市场微观结构噪声会污染估计。1h PME 可以用 1m、5m 或更细收益构造小时 RV，但必须说明采样频率、缺失处理、异步交易与噪声过滤方式。

### 15.3 EWMA 波动率推导

波动率具有聚集性：大波动后更容易继续出现大波动。EWMA 让近期平方收益获得更高权重：

$$
\sigma_t^2
=
\lambda\sigma_{t-1}^2
+(1-\lambda)r_{t-1}^2
$$

这里下标非常重要：在 $t$ 时点决策时，估计只使用截至 $t-1$ 已经成熟的收益；不能把 $r_t$ 或尚未结束的 bar 填入 $\sigma_t$。

展开递推：

$$
\sigma_t^2
=
(1-\lambda)\sum_{j=1}^{\infty}\lambda^{j-1}r_{t-j}^2
$$

权重和为 1。半衰期 $h$ 与 $\lambda$ 的关系：

$$
\lambda=\exp\left(-\frac{\ln 2}{h}\right)
$$

例如以小时收益计算，半衰期设为 24 小时：

$$
\lambda=\exp(-\ln2/24)\approx0.971532
$$

这意味着 24 小时前的观测权重约为最新一小时观测权重的一半。半衰期是模型参数，不应把常见的日频 $\lambda=0.94$ 不加调整地直接用于小时数据。

### 15.4 年化波动率：平方根时间规则的假设

若小时收益独立同分布、方差有限且时间尺度稳定，则 1 年按 365×24=8760 小时计：

$$
\sigma_{annual}\approx\sigma_{1h}\sqrt{8760}
$$

但一般情况下，$q$ 期累计收益的方差为：

$$
Var\left(\sum_{t=1}^{q}r_t\right)
=
q\gamma_0+
2\sum_{k=1}^{q-1}(q-k)\gamma_k
$$

其中 $\gamma_k=Cov(r_t,r_{t-k})$，$\gamma_0=Var(r_t)$。若定义自相关 $\rho_k=\gamma_k/\gamma_0$：

$$
\sigma_q
=
\sigma_1
\sqrt{
q+2\sum_{k=1}^{q-1}(q-k)\rho_k
}
$$

这说明正自相关会使多期风险高于 IID 平方根规则；负自相关则可能降低多期方差。对于有明显波动聚集、趋势或重叠收益的 Crypto 策略，应该直接估计相应期限风险，或使用 HAC / Newey-West 长期方差估计。

Andrew Lo 对 Sharpe Ratio 的研究推导了自相关下的时间聚合关系，并指出平方根时间年化只在特殊条件下成立；其对冲基金样本中，忽略序列相关会显著高估部分策略 Sharpe。[Lo (2002), The Statistics of Sharpe Ratios](<https://rpc.cfainstitute.org/research/financial-analysts-journal/2002/the-statistics-of-sharpe-ratios>)。

### 15.5 Sharpe Ratio 与风险调整后收益

单周期 Sharpe：

$$
SR=\frac{E[r-r_f]}{\sigma(r-r_f)}
$$

样本估计：

$$
\widehat{SR}=\frac{\bar r-\bar r_f}{s_r}
$$

若 IID，年化 Sharpe 可近似：

$$
SR_{annual}=SR_{1h}\sqrt{8760}
$$

若存在序列相关，应使用累计收益均值和累计收益标准差：

$$
SR(q)
=
\frac{q(\bar r-\bar r_f)}
{\sqrt{q\gamma_0+2\sum_{k=1}^{q-1}(q-k)\gamma_k}}
$$

这里的无风险/现金基准也必须匹配计价币、期限与账户实际可得收益；不能默认 USDT 现金收益永远为零。

**验收要求：** Sharpe 报告同时提供原始周期、年化假设、样本数、标准误或置信区间、自相关诊断和净成本口径。只给一个年化 Sharpe 数字不合格。

---

## 16. 协方差、相关性与组合风险

### 16.1 从单资产波动率到组合方差

设 $N$ 个资产的同步收益向量为 $R_t$，组合在期初的权重向量为 $w$。在权重于该区间固定、收益近似线性的情况下：

$$
R_{p,t}=w^\top R_t
$$

收益协方差矩阵：

$$
\Sigma=Cov(R_t)
$$

组合方差：

$$
\sigma_p^2=w^\top\Sigma w
$$

组合波动率：

$$
\sigma_p=\sqrt{w^\top\Sigma w}
$$

两资产的展开式：

$$
\sigma_p^2
=
w_1^2\sigma_1^2
+w_2^2\sigma_2^2
+2w_1w_2\rho_{12}\sigma_1\sigma_2
$$

相关性决定分散化效果。仅知道 BTC 与 ETH 各自波动率，不足以计算组合风险。

### 16.2 数值算例：BTC + ETH 组合

以下参数是教学构造，不是某段历史数据估计：

- BTC 小时波动率：1.0%；
- ETH 小时波动率：1.5%；
- BTC/ETH 小时收益相关系数：0.80；
- 组合权重：BTC 60%，ETH 40%。

协方差：

$$
Cov(BTC,ETH)=0.8\times0.01\times0.015=0.00012
$$

组合方差：

$$
\begin{aligned}
\sigma_p^2
&=0.6^2(0.01)^2+0.4^2(0.015)^2\\
&\quad+2(0.6)(0.4)(0.00012)\\
&=0.0001296
\end{aligned}
$$

因此：

$$
\sigma_p=\sqrt{0.0001296}=1.1384\%
$$

如果错误地假设相关系数为 0：

$$
\sigma_{p,\rho=0}=\sqrt{0.000072}=0.8485\%
$$

把相关性忽略，会把本例组合小时波动率从 1.1384% 低估到 0.8485%。在压力市场中，相关性还可能上升，平时的分散化并不保证极端行情中有效。

### 16.3 样本协方差与估计误差

样本协方差：

$$
S=\frac{1}{T-1}\sum_{t=1}^{T}(R_t-\bar R)(R_t-\bar R)^\top
$$

当资产数量 $N$ 相对样本数 $T$ 很大时，样本协方差包含显著估计误差；优化器可能把噪声当作真实低风险关系，从而配置极端权重。

Ledoit 与 Wolf 提出收缩估计的核心思想：在样本矩阵 $S$ 与结构化目标矩阵 $F$ 之间折中：

$$
\widehat\Sigma_{shrink}
=
\hat\delta F+(1-\hat\delta)S
$$

其中 $0\leq\hat\delta\leq1$，收缩强度应通过适当统计方法估计，而不是任意指定。原研究指出样本协方差的估计误差会显著影响组合优化，并在真实股票数据中研究收缩估计的效果。[Ledoit & Wolf, Honey, I Shrunk the Sample Covariance Matrix](<https://ledoit.net/honey.pdf>)。

### 16.4 协方差矩阵的工程约束

每次风险快照至少检查：

1. 资产顺序固定，矩阵行列必须与 symbol list 一致。
2. 所有资产收益必须使用相同起止时间和频率。
3. 缺失值不能静默按 0 收益填充。
4. 不能把不同交易所、不同时间区间的价格直接拼成同步收益。
5. 矩阵应对称，数值上应为正半定；若出现明显负特征值，应排查数据对齐与估计方法。
6. 记录有效样本数、缺失比例、窗口、估计器和收缩参数。
7. 组合仓位变化时使用区间期初权重或逐时真实持仓，不能拿期末权重回算整段历史收益。

若采用 pairwise complete observations，各协方差元素可能使用不同样本集合，最终矩阵可能非正半定。优先采用一致的完整样本面板、显式缺失模型或可保证矩阵性质的估计方法。

---

## 17. VaR、Expected Shortfall 与尾部风险

### 17.1 先定义损失变量

令 $L=-PnL$，损失为正数，盈利为负数。置信水平 $\alpha$ 下的 VaR：

$$
VaR_\alpha(L)=\inf\{l:F_L(l)\geq\alpha\}
$$

VaR 回答的是：“在给定模型与期限下，损失分布的 $\alpha$ 分位点在哪里？”它不回答超过该阈值后会亏多少。

### 17.2 Expected Shortfall 的积分定义

对一般损失分布，推荐采用分位数积分定义：

$$
ES_\alpha(L)
=
\frac{1}{1-\alpha}
\int_\alpha^1 VaR_u(L)\,du
$$

在连续分布下，这与“超过 VaR 的条件平均损失”通常一致；在离散分布或 VaR 点有概率质量时，两者可能不同。Acerbi 与 Tasche 说明，ES 的不同定义在有不连续点的损失分布中可能产生不同结果，必须使用严谨定义以保留一致性。[Acerbi & Tasche (2002), On the Coherence of Expected Shortfall](<https://arxiv.org/abs/cond-mat/0104295>)。

### 17.3 离散损失算例：为什么不能直接平均所有大于 VaR 的样本

以下 10 个损失百分比为教学构造，已按从小到大排序：

[0%, 0%, 1%, 1%, 1%, 2%, 2%, 3%, 5%, 10%]

取置信水平 $\alpha=80\%$：

- 最近秩经验 VaR 为第 8 个观测，即 3%。
- 最差 20% 的尾部由 5% 和 10% 构成。
- 积分定义的经验 ES 为最差 20% 样本的平均损失：7.5%。

$$
ES_{80\%}=\frac{5\%+10\%}{2}=7.5\%
$$

若错误地把所有满足 $L\geq VaR$ 的样本（3%、5%、10%）全部平均，则得到 6%，这不是上述离散分布的 80% ES。该例刻意使用 80% 便于手算，真实风险报告应使用明确的 95% 或 99% 水平，并说明经验分位数算法和边界质量处理。

### 17.4 三类常见估计方法

| 方法 | 假设 | 优点 | 主要风险 |
|---|---|---|---|
| Historical Simulation | 历史损失分布可代表未来 | 不强加正态分布 | 样本外极端风险未必出现过 |
| Parametric / Normal | 指定分布及参数 | 计算快、可解析 | Crypto 尾部、偏度和波动聚集可能被低估 |
| EVT / Peaks Over Threshold | 阈值以上尾部服从广义帕累托近似 | 专注极端尾部 | 阈值选择、样本量和状态变化敏感 |

VaR / ES 必须明确持有期。1h VaR 不能未经验证直接代表 24h 风险；也不能简单把 1h VaR 乘以 24，除非采用的模型确实支持该缩放。

### 17.5 ES 回测

对每个预测时点记录预测 VaR、ES 与实际未来损失。验收至少包含：

- VaR 超越频率是否与目标置信水平相容；
- 超越事件是否聚集；
- ES 超越后的损失严重程度是否系统性偏大；
- 不同波动状态和市场压力期是否存在结构性失准；
- 预测期限与实现损失区间严格对齐。

---

## 18. 回撤、Kelly 与 PME 资本配置

### 18.1 Drawdown 与 Maximum Drawdown

权益曲线为 $E_t$，历史高水位：

$$
HWM_t=\max_{0\leq s\leq t}E_s
$$

时点回撤：

$$
DD_t=\frac{E_t}{HWM_t}-1
$$

最大回撤：

$$
MDD=\min_t DD_t
$$

最大回撤同时依赖起止时间、权益口径和现金流处理。价格回撤、策略净值回撤与账户权益回撤不可混用。

### 18.2 Kelly 从对数财富增长推导

单资产、单期、无成本的简化模型，投资比例为 $f$，收益随机变量为 $R$：

$$
\max_f E[\ln(1+fR)]
$$

一阶条件：

$$
E\left[\frac{R}{1+fR}\right]=0
$$

一般情况下需要根据收益分布数值求解。若 $|fR|$ 较小，使用二阶近似：

$$
\ln(1+fR)\approx fR-\frac12f^2R^2
$$

于是：

$$
E[\ln(1+fR)]
\approx f\mu-\frac12f^2(\sigma^2+\mu^2)
$$

一阶近似解：

$$
f^*\approx\frac{\mu}{\sigma^2+\mu^2}
$$

当 $\mu^2$ 相对方差较小时：

$$
f^*\approx\frac{\mu}{\sigma^2}
$$

多资产小收益近似：

$$
\max_w\left(w^\top\mu-\frac12w^\top\Sigma w\right)
$$

无约束解：

$$
w^*=\Sigma^{-1}\mu
$$

但这不是实际交易系统的最终仓位。真实 PME 还需加入交易成本、杠杆、保证金、流动性、持仓集中度、尾部风险、交易所限额和仓位离散约束。

### 18.3 为什么 Half Kelly 不是安全保证

Half Kelly 将理论仓位缩小一半，可能降低模型误差造成的财富路径波动，但不能修复：

- 错误的预期收益 $\mu$；
- 错误的协方差矩阵 $\Sigma$；
- 训练集未来信息泄漏；
- 对交易成本和资金费的低估；
- 极端跳跃、清算和流动性枯竭；
- 市场机制发生变化。

因此 PME 应把 Kelly 类结果视为一个理论配置参考，再由风险预算、约束和稳健折扣共同决定最终仓位。

### 18.4 PME 输入与输出契约

风险引擎应提供：

- return_horizon：收益预测与风险统计对应的期限；
- mu / mu_standard_error：预期收益与估计不确定性；
- covariance：协方差矩阵、资产顺序和估计窗口；
- volatility：单资产和组合波动率；
- VaR / ES：置信水平与风险期限；
- drawdown_state：当前回撤与高水位；
- liquidity_capacity：可执行仓位容量；
- data_as_of / available_at：输入信息时点。

PME 输出必须区分目标仓位、风险限额仓位、执行可达仓位和最终实际持仓。

### 18.5 第二部分的关键验收

- 能从价格推导简单收益、对数收益和多期复利。
- 能区分 Spot PnL、Perp PnL、账户权益收益与外部现金流。
- 能解释并实现 EWMA 的时间下标和半衰期。
- 能推导自相关下多期方差，不盲目使用平方根时间规则。
- 能从协方差推导组合风险，并检查矩阵质量。
- 能按积分定义计算离散分布 ES。
- 能解释 Kelly 近似的假设、边界和失效条件。
- 所有统计量都能追溯输入窗口、PIT 版本和代码版本。

---

## 第三部分：市场微观结构理论

> 本部分目标：把“策略想买多少”转化为“订单到达交易所后可能以什么价格、成交多少、承担多少成本”。1h 是策略决策频率，不是执行模拟的充分数据频率。

## 19. 价格、报价与可成交性

### 19.1 市场中不存在唯一的“价格”

至少区分：

| 价格 | 定义 | 主要用途 |
|---|---|---|
| Last | 最近一笔成交价 | 成交回看、部分图表 |
| Bid | 当前最佳买价 | 卖出可立即成交的参考 |
| Ask | 当前最佳卖价 | 买入可立即成交的参考 |
| Mid | 最佳买卖价中点 | 参考估值、报价基准 |
| Mark | 交易所标记价格 | 永续合约风险与未实现盈亏相关计算 |
| Index | 现货指数或参考价格 | 合约定价锚、基差观察 |
| Fill Price | 自己实际成交的价格 | 真实交易账本与 PnL |

中间价：

$$
Mid_t=\frac{Bid_t+Ask_t}{2}
$$

报价点差：

$$
Spread_t=Ask_t-Bid_t
$$

相对点差（bps）：

$$
Spread_{bps}=10,000\times\frac{Ask_t-Bid_t}{Mid_t}
$$

Mid 不是承诺成交价格；Last 也不是当前可交易报价。买入市价单通常消耗 Ask 侧流动性，卖出市价单通常消耗 Bid 侧流动性。

Binance Futures 对 Mark Price 的说明指出，它与合约 Last Price、盘口买卖价、资金费和现货指数等因素有关，并用于降低因短时价格偏离导致的不必要清算。因此，Mark、Index、Last 与实际 Fill 的语义必须分开。[Binance: What Are Mark Price and Price Index in USDⓈ-Margined Futures?](<https://www.binance.com/en/support/faq/detail/360033525071>)。

### 19.2 报价成本的第一层：半点差

假设：

- Bid = 100.00；
- Ask = 100.20；
- Mid = 100.10。

买方立即成交于 Ask，相对 Mid 的价格成本：

$$
Cost_{buy,spread}=\frac{100.20-100.10}{100.10}
\approx 9.99\ bps
$$

卖方立即成交于 Bid，相对 Mid 的价格成本同样约为 9.99 bps。单边完整报价点差约 19.98 bps。

这只是最佳档位的报价成本，不包括大订单向更差价位扫单造成的额外成本。

---

## 20. 订单簿深度、VWAP 与市场冲击

### 20.1 从订单簿推导成交均价

买入目标数量 $Q$，卖盘从低价到高价依次为 $(p_i,q_i)$。逐档消耗：

$$
x_i=\min\left(q_i,Q-\sum_{j<i}x_j\right)
$$

成交均价：

$$
VWAP_{buy}(Q)=\frac{\sum_i p_ix_i}{\sum_i x_i}
$$

若可用卖盘总量小于目标数量，剩余数量不能被假设为已成交，应返回部分成交和未成交数量。

卖出时对 Bid 侧按价格从高到低做同样计算。

### 20.2 数值算例：大订单跨越多档盘口

以下是教学构造盘口，不是某一历史时刻的 Binance 真实盘口：

| 卖盘价格 | 可卖数量 |
|---|---|
| 100.20 | 50 |
| 100.30 | 40 |
| 100.50 | 30 |

最佳买价为 100.00，最佳卖价为 100.20，Mid 为 100.10。买入 120 单位：

$$
VWAP=
\frac{
50(100.20)+40(100.30)+30(100.50)
}{120}
=100.308333
$$

相对 Mid 的执行偏离：

$$
\frac{100.308333}{100.10}-1
\approx0.2081\%=20.81\ bps
$$

其中约 9.99 bps 来自半点差，剩余部分主要来自订单跨越更高 Ask 档位的价格影响。这个演算尚未计入手续费、传输延迟、订单簿撤单和订单到达时盘口变化。

### 20.3 订单簿深度不是固定库存

订单簿每次更新都可能出现：

- 新挂单；
- 撤单；
- 价格档位数量变化；
- 其他订单先于本订单消耗流动性；
- 快速行情中报价跳跃；
- 网络丢包导致本地订单簿状态失真。

因此，历史 L2 replay 必须保留事件时间、接收时间、更新序列和盘口快照。若序列不连续，本地盘口必须标记失效并重新同步，不能继续用旧深度计算成交。

Binance 的 Diff Depth 文档要求先缓存 WebSocket 更新，再获取 REST 深度快照，按 update ID 对齐；若检测到更新缺口，应丢弃本地订单簿并重新同步。[Binance Spot WebSocket Streams: Diff. Depth and Local Order Book Procedure](<https://github.com/binance/binance-spot-api-docs/blob/master/web-socket-streams.md>)。

### 20.4 市场冲击模型：只能校准，不能照搬

在一些市场与样本中，订单市场冲击常用平方根形式描述：

$$
Impact\approx Y\,\sigma\sqrt{\frac{Q}{V}}
$$

其中：

- $Q$：订单规模；
- $V$：相同时间窗口内的成交量或可比成交量；
- $\sigma$：相同期限的波动率；
- $Y$：依赖市场、订单类型和执行方式的经验系数。

这是经验模型，不是普适定律。Crypto 不同交易所、币种、永续/现货、波动状态和时间段的 $Y$ 可能不同。PME 必须用自己的历史订单与成交数据进行样本外校准，并报告置信区间。

订单簿逐档 VWAP 可以估计立即扫单成本；平方根模型可用于订单簿覆盖范围不足时的补充估计。二者不能对同一段成本重复相加。

---

## 21. 执行成本：Spread、Slippage、Impact、Fee 与机会成本

### 21.1 统一基准价格

令方向 $d=+1$ 表示买入，$d=-1$ 表示卖出；参考价格为决策时 Mid 或订单到达时 Mid，必须明确选用哪一个。

单笔成交相对参考价的方向调整偏离：

$$
Shortfall_{price}
=
d(P_{fill}-P_{ref})
$$

若乘以成交数量：

$$
IS_{price}=d(P_{fill}-P_{ref})Q_{fill}
$$

再加入手续费：

$$
IS_{cash}=IS_{price}+Fee
$$

对分批成交订单，应对每个 Fill 分别计算并汇总。

### 21.2 四类成本的区分

| 成本 | 经济含义 | 需要的数据 |
|---|---|---|
| Spread | 买 Ask / 卖 Bid 相对 Mid 的报价成本 | 同时点 Bid / Ask |
| Slippage | 实际成交相对预先定义基准价的偏离 | 决策、到达和 Fill 价格 |
| Market Impact | 自己的订单消耗深度或推动价格变化 | L2、成交流、订单规模 |
| Fee | 交易所按 Fill 收取的手续费 | 历史费率档位、Maker/Taker、成交额 |

另外还有：

- Latency Cost：订单发出到抵达期间价格变化；
- Adverse Selection：被动成交后价格向不利方向变化；
- Opportunity Cost：限价单未成交或部分成交导致的机会损失；
- Funding / Borrow Cost：永续资金费或现货杠杆借贷利息。

归因时要先固定参考价和时间点。例如若直接使用 Fill 相对决策 Mid 的偏离，已经混合了等待期间价格变化、点差与盘口冲击，不能再把各分项不加区分地重复相加。

### 21.3 Effective Spread、Realized Spread 与 Price Impact

方向 $d$、成交价 $P_{fill}$、成交时 Mid $M_t$、未来标记时点 Mid $M_{t+\Delta}$：

$$
EffectiveSpread=2d(P_{fill}-M_t)
$$

$$
RealizedSpread=2d(P_{fill}-M_{t+\Delta})
$$

$$
PriceImpact=2d(M_{t+\Delta}-M_t)
$$

按此定义：

$$
EffectiveSpread=RealizedSpread+PriceImpact
$$

除以 $M_t$ 并乘 10,000 可转换成 bps。未来标记窗口 $\Delta$ 必须固定，例如 1s、10s 或 1m，且不得混用不同窗口的结果。

Kyle (1985) 的经典模型将价格变化与带信息的净订单流联系起来，说明订单流本身会影响价格形成；流动性并不是与交易行为无关的常数。[Kyle (1985), Continuous Auctions and Insider Trading](<https://people.hec.edu/lovo/wp-content/uploads/sites/28/2019/03/Continuous-auctions-and-insider-trading.pdf>)。

### 21.4 手续费的真实数据案例

Binance 当前公开的 Spot 标准 Regular User 费率页面列示 Maker / Taker 基础费率均为 0.100%；VIP 档位、BNB 折扣、交易对活动与账户条件可能改变实际费率。[Binance Spot Trading Fee Rate](<https://www.binance.com/en/fee/trading>)。

若只作费用量级示例，假设买入成交额为 12,037 USDT，适用 0.1% Taker 费率：

$$
Fee_{buy}=12,037\times0.001=12.037\ USDT
$$

若卖出成交额也近似相同，往返手续费约为 24.074 USDT。此处是 Spot 费率示例，不可将其当作 USDⓈ-M Futures 费率；永续合约需读取其独立费率表和账户 VIP 等级，并按每次实际成交额计费。

### 21.5 限价单不是“零成本成交”

限价单虽然可以避免主动跨越点差，但必须建模：

- 排队位置与前方数量；
- 新订单进入后是否获得时间优先级；
- 前方订单撤单和成交；
- 价格触及是否真的意味着本订单可成交；
- 部分成交、撤单、过期和订单替换；
- 被动成交后的不利价格变化。

如果回测仅因 K 线 Low 触及买入限价，就认定完整买单成交，通常会高估成交概率。OHLCV 没有队列顺序，无法证明订单在该价位排到了前面。

---

## 22. Spot 与 USDT Perpetual 的执行和风险差异

### 22.1 Spot 执行链

Spot 买入会减少计价币现金、增加基础资产数量；卖出相反。若使用杠杆现货，还需增加借款、利息、可借额度与强平规则。

现货账户权益可概念化为：

$$
Equity_{spot}
=
Cash+\sum_i Q_iP_i-Liabilities
$$

价格估值口径应明确。用于回测的中间价估值不等于可立即平仓的可实现价值。

### 22.2 USDT Linear Perpetual 执行链

永续合约至少区分：

- 合约数量与基础资产等价敞口；
- 成交价与标记价格；
- 未实现与已实现 PnL；
- 初始保证金与维持保证金；
- 资金费率与实际资金费现金流；
- 强平价格、清算费用和风险限额。

方向为 $s$，基础资产等价数量 $Q$，持仓价格变动 PnL：

$$
PnL_{price}=sQ(P_{mark,1}-P_{entry})
$$

账户的真实结算仍以交易所账本与规则为准；上述公式是线性合约的经济近似，不能代替交易所的逐笔成交、保证金和清算计算。

资金费的简化方向表达：

$$
FundingCashflow\approx-s|N|f
$$

其中 $N$ 是结算名义价值，$f$ 是最终结算费率。正费率常见规则下多头支付、空头收取；必须使用具体交易所、具体合约和对应结算时间的实际规则。

### 22.3 InstrumentSpec 必须历史版本化

至少保存：

- tickSize；
- stepSize；
- minQty / maxQty；
- minNotional；
- contract multiplier / contract size；
- price precision / quantity precision；
- margin tiers；
- maintenance margin；
- marketTakeBound；
- funding interval 与费率上下限；
- 上线、下线、暂停交易和规则生效时间。

Binance USDⓈ-M Futures Exchange Info 提供 tickSize、stepSize、minQty、notional、marketTakeBound 等规则字段；这些规则会变化，历史回测不能只读取今天的交易规则。[Binance USDⓈ-M Futures Market Data / Exchange Info](<https://developers.binance.info/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data>)。

---

## 23. 1h OHLCV 的能力边界与真实流动性案例

### 23.1 真实成交额不等于某一时刻的可执行深度

CryptoStruct 的 BTCUSDT Binance USDT-M tick archive 显示，2026 年 6 月记录到约 146.6M 笔成交、约 383.3B USD 成交额，日均约 12.8B USD。[BTCUSDT historical tick archive](<https://cryptostruct.com/pairs/btc-usdt>)。

这个数据能说明该月交易活动非常大，却不能说明任意时刻都能以 Mid 成交一笔 100 万 USDT 的订单。要回答具体订单能否成交，仍需订单抵达时的 L2 深度、队列变化和实际成交记录。

### 23.2 1h OHLCV 能与不能做什么

1h OHLCV 可以支持：

- 小时价格收益与波动率；
- 趋势、动量和部分量价特征；
- 低频策略信号；
- 粗略的成交量与换手约束。

1h OHLCV 无法重建：

- 订单抵达时的 Bid / Ask；
- 多档订单簿深度；
- 订单队列优先级；
- 部分成交路径；
- 订单到达前后的撤单；
- 秒级市场冲击与不利选择。

因此 1h 是决策周期，不是执行数据周期。若没有 L1/L2 和逐笔数据，只能使用校准过的成本模型、保守假设与压力区间，并将结果标注为模型模拟，不得写成真实历史成交。

### 23.3 第三部分的关键验收

- 买入按 Ask 侧消耗，卖出按 Bid 侧消耗。
- 大订单按逐档数量计算 VWAP。
- 盘口序列缺口时，盘口状态必须失效并重新同步。
- 未成交、部分成交、撤单和延迟均被模拟。
- Spread、Slippage、Impact、Fee、Funding 与机会成本分开记录。
- 费用按历史费率和实际 Fill 计算。
- Spot 与 Perpetual 的数量、PnL、保证金和资金费规则分开。
- 没有 L2 数据时，报告明确披露执行模型的不确定性。

---

## 第四部分：工程验证、回测与验收

> 本部分把前面三部分的数学定义变成可运行的数据契约、Python 模块、数据库表、事件驱动回测、自动化测试和验收门槛。工程通过不等于策略盈利；它只说明系统按声明的规则正确运行。

## 24. 总体工程架构：从数据到决策再到真实账本

### 24.1 推荐的数据流

$$
RawData
\rightarrow
PITData
\rightarrow
Features
\rightarrow
Forecast
\rightarrow
RiskSnapshot
\rightarrow
PME
\rightarrow
Order
\rightarrow
Execution
\rightarrow
FillLedger
\rightarrow
AccountEquity
$$

具体流程：

1. **Market Data Ingestion**：接收交易所 K 线、逐笔成交、盘口、Mark、Index、Funding 和 InstrumentSpec。
2. **Temporal / PIT Layer**：统一时间戳单位、校验 available_at、版本化历史事实。
3. **Data Quality Layer**：检查缺口、重复、乱序、异常价格、K 线 finality 和盘口 sequence。
4. **Feature Engine**：只使用决策时点已可用的数据计算特征。
5. **Forecast Engine**：生成带预测期限、模型版本和不确定性的收益预测。
6. **Risk Engine**：生成波动率、协方差、VaR、ES、回撤与流动性容量。
7. **Position Management Engine**：结合风险预算、账户状态、保证金和约束计算目标仓位。
8. **Order Management**：将目标仓位变化转化为可执行订单。
9. **Execution Simulator / Live Execution**：根据订单抵达时的盘口、费用、延迟和订单类型模拟或执行。
10. **Ledger & Reconciliation**：记录 Fill、Fee、Funding、Borrow、PnL、保证金与账户权益。
11. **Monitoring**：比较模型估算与真实成交、风险预测与实际损失，触发异常和降级机制。

### 24.2 两种回测精度必须区分

| 模式 | 输入数据 | 可以验证 | 无法可靠验证 |
|---|---|---|---|
| Bar-based Backtest | 1h / 1m OHLCV、Funding 历史 | 信号、持仓、粗略成本和风险 | 真实盘口、队列、细粒度冲击 |
| Event / Order-book Replay | Trades、L1/L2、订单事件、时间戳和序列 | 订单到达、扫档、部分成交、延迟和更细执行成本 | 没有 L3 / 交易所队列信息时的精确排队位置 |

系统可以先用 Bar-based 验证研究逻辑，再用事件级数据验证执行。两种回测不能混称为同等精度。

---

## 25. 数据库结构：原始事实、风险快照、订单与账本

### 25.1 设计原则

- 原始交易所事件 append-only，不用后到版本覆盖旧事实。
- 统一存 UTC 时间，原始时间戳数值和单位也保留。
- 价格和数量尽可能使用 Decimal、定点整数或 tick/lot 整数，避免二进制浮点造成订单精度错误。
- 统计模型可以使用 float64，但必须记录计算输入版本与配置。
- 任何决策都能追溯到 input snapshot、模型版本和参数版本。
- Spot 与 Perpetual 的账户、持仓、PnL、保证金和现金流语义分开。

### 25.2 建议核心表

| 表 | 主键 / 关键字段 | 职责 |
|---|---|---|
| market_event_raw | event_id、venue、product、symbol、event_time、received_at、sequence、payload | 原始行情事件 |
| bar_version | venue、symbol、interval、bar_open、version_seq | K 线版本、finality 和可用时间 |
| orderbook_snapshot | venue、symbol、event_time、last_update_id | 盘口快照 |
| orderbook_delta | venue、symbol、first_update_id、final_update_id | 盘口增量 |
| instrument_spec_version | venue、symbol、valid_from、knowledge_from、version_seq | 历史合约规格 |
| funding_observation | venue、symbol、rate、available_at、next_funding_time | 决策时可见资金费观测 |
| funding_settlement | venue、symbol、funding_time、final_rate、mark_price | 真实结算事件 |
| feature_snapshot | snapshot_id、decision_time、feature_version、input_ids | 决策特征快照 |
| forecast_snapshot | forecast_id、as_of、horizon、mu、mu_se、model_version | 预测输出 |
| risk_snapshot | risk_id、as_of、horizon、symbols、covariance、VaR、ES、method | 风险估计 |
| decision_snapshot | decision_id、decision_time、input_snapshot_ids、target_positions | PME 决策 |
| order_event | order_id、client_order_id、send_time、arrival_time、status | 订单生命周期 |
| fill_event | fill_id、order_id、fill_time、price、qty、fee、liquidity_role | 真实或模拟成交 |
| account_ledger | ledger_id、event_type、asset、amount、event_time、source_id | Fee、Funding、PnL、转账等账本事件 |
| equity_snapshot | account_id、as_of、equity、margin_used、available_balance | 账户权益与保证金快照 |

### 25.3 SQL 结构示例

下面是 PostgreSQL 风格的简化示意，正式实现需要根据数据规模、分区策略和多交易所需求扩展：

```sql
CREATE TABLE market_event_raw (
    event_id           TEXT PRIMARY KEY,
    venue              TEXT NOT NULL,
    product            TEXT NOT NULL,
    symbol             TEXT NOT NULL,
    event_time         TIMESTAMPTZ,
    received_at        TIMESTAMPTZ NOT NULL,
    ingested_at        TIMESTAMPTZ NOT NULL,
    available_at       TIMESTAMPTZ,
    exchange_sequence  BIGINT,
    ingest_sequence    BIGINT NOT NULL,
    timestamp_unit     TEXT NOT NULL,
    payload            JSONB NOT NULL
);

CREATE TABLE bar_version (
    venue              TEXT NOT NULL,
    symbol             TEXT NOT NULL,
    interval           TEXT NOT NULL,
    bar_open           TIMESTAMPTZ NOT NULL,
    bar_close          TIMESTAMPTZ NOT NULL,
    open_price         NUMERIC(38, 18) NOT NULL,
    high_price         NUMERIC(38, 18) NOT NULL,
    low_price          NUMERIC(38, 18) NOT NULL,
    close_price        NUMERIC(38, 18) NOT NULL,
    volume             NUMERIC(38, 18) NOT NULL,
    is_final           BOOLEAN NOT NULL,
    available_at       TIMESTAMPTZ,
    version_seq        BIGINT NOT NULL,
    source_event_id    TEXT,
    PRIMARY KEY (venue, symbol, interval, bar_open, version_seq)
);

CREATE TABLE decision_snapshot (
    decision_id        TEXT PRIMARY KEY,
    decision_time      TIMESTAMPTZ NOT NULL,
    strategy_version   TEXT NOT NULL,
    pme_version        TEXT NOT NULL,
    data_snapshot_hash TEXT NOT NULL,
    input_manifest     JSONB NOT NULL,
    target_positions   JSONB NOT NULL
);

CREATE TABLE fill_event (
    fill_id            TEXT PRIMARY KEY,
    order_id           TEXT NOT NULL,
    fill_time          TIMESTAMPTZ NOT NULL,
    symbol             TEXT NOT NULL,
    side               TEXT NOT NULL,
    price              NUMERIC(38, 18) NOT NULL,
    quantity           NUMERIC(38, 18) NOT NULL,
    fee_amount         NUMERIC(38, 18) NOT NULL,
    fee_asset          TEXT NOT NULL,
    liquidity_role     TEXT NOT NULL
);
```

### 25.4 重要索引与版本约束

- 原始行情按 venue、symbol、event_time 分区或建立复合索引。
- K 线按 venue、symbol、interval、bar_open 查询；版本号必须唯一且稳定。
- PIT 查询必须同时过滤 valid time、knowledge time 和 available_at。
- decision_snapshot 的 input_manifest 应保存每个输入的 source ID、version ID、available_at 和数据 hash。
- Fill 与 Ledger 必须支持幂等写入，避免 WebSocket 重放造成重复成交或重复入账。
- 账户余额、资金费和手续费以账本事件为准，定期与交易所账户快照核对。

---

## 26. Python 模块接口与实现边界

### 26.1 建议的模块划分

| 模块 | 主要职责 | 不应承担的职责 |
|---|---|---|
| data/[temporal.py](<http://temporal.py/>) | 时间单位、available_at、PIT 查询 | 策略预测 |
| data/[quality.py](<http://quality.py/>) | K 线、盘口、事件质量校验 | 自动修补并隐藏原始错误 |
| analytics/[returns.py](<http://returns.py/>) | 收益、PnL、账户收益 | 订单成交模拟 |
| analytics/[risk.py](<http://risk.py/>) | 波动率、协方差、VaR、ES、Drawdown | 直接下单 |
| execution/[orderbook.py](<http://orderbook.py/>) | 盘口重建、VWAP、盘口完整性 | 决定策略方向 |
| execution/[costs.py](<http://costs.py/>) | Fee、Spread、Slippage、Impact 归因 | 账户现金流重复扣费 |
| execution/[simulator.py](<http://simulator.py/>) | 市价/限价订单与 Fill 模拟 | 修改原始行情 |
| portfolio/[pme.py](<http://pme.py/>) | 风险预算与目标仓位 | 假定目标仓位必然成交 |
| accounting/[ledger.py](<http://ledger.py/>) | Fill、Funding、Fee、权益核算 | 用行情估算代替真实账本 |
| backtest/[engine.py](<http://engine.py/>) | 事件回放与实验编排 | 隐藏数据或参数版本 |

### 26.2 统计函数接口

```python
def simple_returns(prices, *, axis=0):
    """计算简单收益；要求价格正值且时间顺序明确。"""

def log_returns(prices, *, axis=0):
    """计算对数收益；要求价格正值且时间顺序明确。"""

def ewma_variance(returns, *, lam, initial_variance):
    """按严格时点顺序计算 EWMA 方差。"""

def covariance_matrix(returns, *, estimator, min_observations):
    """返回协方差、资产顺序、样本数和质量诊断。"""

def portfolio_volatility(weights, covariance):
    """计算 sqrt(w.T @ Sigma @ w)。"""

def historical_var_es(losses, *, alpha, quantile_method):
    """按明确的离散分布定义计算 VaR 与 ES。"""

def max_drawdown(equity_curve):
    """返回最大回撤、发生区间和恢复时间。"""

def annualized_sharpe_hac(returns, *, periods_per_year, max_lag):
    """使用长期方差 / HAC 方法估计年化 Sharpe。"""
```

### 26.3 交易与执行函数接口

```python
def spot_pnl(quantity_base, entry_price, exit_price):
    """现货价格损益，不含费用与现金流。"""

def linear_perp_pnl(side, quantity_base_equiv, entry_price, exit_price):
    """线性永续价格损益；数量单位必须明确。"""

def walk_order_book(side, target_qty, bids, asks):
    """返回逐档 Fill、VWAP、已成交量和未成交量。"""

def compute_implementation_shortfall(
    side, reference_price, fills, fees
):
    """按统一参考价格计算方向调整后的执行偏离。"""

def simulate_market_order(order, book_at_arrival, fee_schedule):
    """在订单抵达时盘口上执行市价单。"""

def simulate_limit_order(order, queue_model, trade_events):
    """模拟限价单排队、部分成交、撤单和过期。"""
```

### 26.4 PIT 与回测接口

```python
def query_asof(
    source,
    valid_time,
    knowledge_time,
    require_available=True,
):
    """返回历史时点合法可见的数据版本。"""

def validate_decision_inputs(input_manifest, decision_time):
    """拒绝 available_at 晚于 decision_time 的输入。"""

def run_event_replay(
    market_events,
    strategy,
    pme,
    execution_model,
    accounting_model,
    config,
):
    """按可见事件顺序执行完整历史回放。"""
```

### 26.5 关键实现约束

- 价格、数量、手续费和资金费账本尽可能使用 Decimal 或定点数。
- 统计计算使用 float64，并在输入/输出边界做单位检查。
- 时间对象必须带时区，统一 UTC。
- 所有函数尽量纯函数化：相同输入、相同版本、相同参数必须得到相同结果。
- 函数不能静默丢弃异常行、缺失行或异常值；必须返回质量诊断。
- 每个模型输出带 as_of_time、available_at、window、horizon、model_version 和 input_hash。
- 不允许模块内部调用“当前最新行情”来补齐历史决策输入。

---

## 27. 回测方案：从研究正确性到可执行性

### 27.1 回测事件循环

对每个 1h 决策时点：

1. 读取当时已可用且通过验证的行情和账户快照。
2. 检查所有 bar 是否 final，所有 PIT 版本是否符合决策时点。
3. 计算特征与收益预测。
4. 更新波动率、协方差、VaR / ES 和账户风险状态。
5. PME 计算目标仓位、风险上限和允许交易量。
6. 订单管理器根据当前持仓计算需要交易的数量。
7. 计算订单 send time 和 arrival time。
8. 从 arrival time 之后可见的盘口/成交事件模拟 Fill。
9. 逐笔记录手续费、资金费、持仓变化与现金流。
10. 更新 Mark-to-Market 权益、保证金占用和清算风险。
11. 保存决策快照、订单、Fill、Ledger 与风险快照。

不能在决策时直接用该小时最终 Close 成交；也不能让 Fill 早于订单抵达时间。

### 27.2 时间切分与防止训练泄漏

建议使用滚动 Walk-forward：

- 训练窗口：仅使用训练截止时点之前已经成熟的标签。
- 验证窗口：选择超参数、成本模型与阈值。
- 测试窗口：只用于最终样本外评价。
- 滚动更新：按照预先声明的频率前滚，不能根据测试结果随意修改规则后仍称为未触碰测试。

对于未来 24h 标签或其他重叠持有期，训练/测试边界要按标签区间进行 Purge；必要时加入 Embargo。所有数据集切分必须按时间进行，不能随机打散时间序列。

### 27.3 基准策略

至少比较：

1. Cash / Flat：不持仓基准。
2. BTC Buy-and-Hold：方向性基准。
3. 简单固定仓位：检查 PME 是否只是改变杠杆。
4. 固定波动目标：检查风险缩放贡献。
5. 策略信号 + PME：完整系统。

所有基准必须使用相同时间区间、资产价格口径和成本假设。若某基准无法执行，应明确标记。

### 27.4 执行成本情景

至少跑三组：

| 情景 | Spread / Slippage / Impact | Fee | Funding |
|---|---|---|---|
| Base | 用历史盘口或校准模型 | 历史账户费率 | 历史结算 |
| Conservative | 成本上调，例如 Base 的 1.5 倍 | 历史费率或更不利等级 | 对策略不利的历史/压力区间 |
| Severe | 成本上调，例如 Base 的 2 倍或流动性冲击情景 | 不使用优惠假设 | 极端资金费和持仓跨结算情景 |

1.5 倍和 2 倍是压力测试参数，不是市场恒定规律。必须报告模型敏感性，而不是只展示最乐观成本结果。

### 27.5 必须覆盖的压力情景

- BTC/ETH 突发跳空或快速下跌；
- 多资产相关性上升；
- 波动率突然放大；
- Funding Rate 极端偏离；
- 盘口深度骤降与点差扩大；
- WebSocket 丢包、REST 延迟、交易所短时不可用；
- 订单部分成交或完全未成交；
- 交易规则更新、最小数量变化和精度变化；
- 保证金率变化与清算触发；
- 资产下架、交易暂停或流动性消失。

### 27.6 回测输出指标

**收益：** Net Return、CAGR、TWR、月度收益、收益分布。

**风险：** Realized Volatility、HAC Sharpe、Sortino、Maximum Drawdown、Calmar、VaR、ES。

**执行：** Turnover、Fill Ratio、Partial Fill Ratio、Effective Spread、Implementation Shortfall、Fee、Funding、Impact、Opportunity Cost。

**组合：** Gross / Net Exposure、Leverage、Concentration、Margin Utilization、Available Balance。

**运营：** 数据缺口、PIT 拒绝次数、订单失败、重复事件、账本对账差异、模型降级次数。

不能只展示净收益和 Sharpe。执行成本、资金费、回撤、杠杆和数据质量同样是系统验收指标。

---

## 28. 自动化测试集与数值验收

### 28.1 统计计算测试

| ID | 测试输入 | 预期结果 |
|---|---|---|
| RET-01 | BTC 价格 73,653 → 58,605 | 简单收益约 -20.43094% |
| RET-02 | 同一价格序列 | 对数收益约 -22.85449% |
| PNL-01 | 0.1 BTC，买入 73,653，退出 58,605 | Spot PnL = -1,504.80 USDT |
| EWMA-01 | 小时半衰期 24 | lambda ≈ 0.971532 |
| COV-01 | BTC vol 1%、ETH vol 1.5%、corr 0.8、权重 0.6/0.4 | 组合波动率约 1.13842% |
| ES-01 | [0,0,1,1,1,2,2,3,5,10]%，alpha=80% | 最近秩 VaR=3%，积分 ES=7.5% |
| DD-01 | 人工权益曲线 100→110→99→120 | 最大回撤 = -10% |

### 28.2 时间与 PIT 测试

| ID | 测试 | 预期结果 |
|---|---|---|
| PIT-01 | 数据 available_at 晚于 decision_time | 输入被拒绝 |
| PIT-02 | 同一事实先后有 v1、v2 | 历史 as-of 查询返回当时版本 |
| BAR-01 | K 线 final=false | 不允许作为最终 bar 输入 |
| BAR-02 | final=true 但尚未验证 | 仍不得进入决策 |
| LABEL-01 | 未来收益区间未结束 | 标签不得进入训练集 |
| EVENT-01 | 事件乱序到达 | 按可见顺序确定性回放 |
| EVENT-02 | 相同 event_id 重放 | 不重复改变状态或账本 |
| CLOCK-01 | ms、us、ns 混合时间戳 | 统一换算后时间差正确 |

### 28.3 盘口与订单测试

| ID | 测试 | 预期结果 |
|---|---|---|
| BOOK-01 | 三档 Ask，50@100.2、40@100.3、30@100.5，买入 120 | VWAP = 100.308333 |
| BOOK-02 | 盘口总量小于目标订单 | 返回部分成交和剩余量，不虚构 Fill |
| BOOK-03 | 盘口 update ID 出现缺口 | 本地盘口失效并重新同步 |
| ORDER-01 | Fill 时间早于 order arrival | 测试失败 |
| ORDER-02 | 限价触及但前方队列未消耗 | 不得假设本订单成交 |
| ORDER-03 | 同一 Fill 重复消息 | 只记账一次 |
| COST-01 | Fill 价格已反映滑点 | 账户 PnL 不得再次重复扣同一滑点 |
| FEE-01 | Maker/Taker 不同费率 | 每个 Fill 使用正确历史费率 |
| FUND-01 | Funding observation 与 settlement 不同 | 决策使用观测，账本使用真实结算 |

### 28.4 账户与组合测试

- Spot 与 Perpetual 数量单位不能混用。
- 多空方向、合约乘数和价格变化符号必须正确。
- Funding 现金流方向与实际结算事件一致。
- 外部入金不能计入策略收益。
- 每笔 Fill、Fee、Funding 和转账都有唯一来源 ID。
- 账户权益能够从现金、持仓、未实现 PnL 和负债重建。
- 保证金占用和风险限额不能因统计窗口缺失而被跳过。
- 协方差矩阵对称、维度与资产列表一致，正半定检查通过或触发明确修正/拒绝。
- 任何交易都不能突破 InstrumentSpec 的 tickSize、stepSize、minQty 和 minNotional 约束。

### 28.5 可复现性与回测审计测试

- 相同输入数据、模型版本和配置，多次回放结果一致。
- 每次实验记录代码 commit、配置 hash、数据版本和运行环境。
- 每笔订单可追溯到决策快照。
- 每个 Fill 可追溯到订单和执行模型。
- 每笔现金流可追溯到账本事件。
- 任意时点账户权益可重建。
- 研究集、验证集和测试集的时间边界可复现。
- 训练标签均已在训练截止时间前成熟。
- 任何回测指标都能追溯到原始收益序列与计算参数。

---

## 29. 最终工程验收标准与实施顺序

### 29.1 五层验收门槛

| 层级 | 通过条件 | 不通过的典型情况 |
|---|---|---|
| L1 数学正确 | 公式、单位、符号、时间期限和边界条件正确 | 简单收益与对数收益混淆 |
| L2 数据可信 | 数据完整、版本正确、PIT 可追溯 | 用事后修订值回填历史 |
| L3 统计可靠 | 估计误差、相关性、尾部风险和样本外验证充分 | 只报告 IID 年化 Sharpe |
| L4 执行可信 | 盘口、延迟、费用、资金费和 Fill 逻辑合理 | 按 Close 成交、忽略部分成交 |
| L5 账户正确 | PnL、保证金、现金流与权益能够对账 | Funding 漏记、费用重复扣除 |

只有五层全部通过，才能把相应回测版本标记为 Engineering Accepted。策略是否盈利必须另行通过样本外、成本压力与长期稳定性评估。

### 29.2 推荐开发顺序

1. **Phase A — 数据契约**：统一时间、价格、数量、合约规格、PIT 和质量状态。
2. **Phase B — 统计引擎**：实现收益、PnL、EWMA、协方差、VaR、ES、Drawdown 和 HAC Sharpe。
3. **Phase C — 账户与账本**：实现 Spot、Perpetual、Funding、Fee、Margin 和 Equity。
4. **Phase D — 执行引擎**：实现盘口重建、VWAP、延迟、市价单、限价单和成本归因。
5. **Phase E — 回测引擎**：实现事件回放、Walk-forward、Purge / Embargo、压力测试和报告。
6. **Phase F — PME 集成**：将预测、风险预算、可执行容量和账户限制连接为目标仓位。
7. **Phase G — Shadow / Paper Trading**：使用实时数据但不承担真实资金风险，对比模型预估与实时盘口/模拟成交。
8. **Phase H — 小规模实盘验证**：只有在数据、风险、执行和账本验收通过后，才讨论有限风险额度下的真实执行。

### 29.3 上线前的硬性 Gate

- PIT 泄漏测试：0 个未解释的未来信息输入。
- Final Bar 测试：所有最终特征均来自已闭合且验证完成的 bar。
- 事件回放：相同输入可确定性复现。
- 订单时间：所有 Fill 均不早于订单抵达。
- 订单簿完整性：序列缺口不能被忽略。
- 成本归因：Spread、Slippage、Impact、Fee 和 Funding 无重复记账。
- 账户对账：内部账本与交易所快照差异在预设精度容忍范围内，所有差异可解释。
- 风险估计：波动率、协方差、VaR、ES 的期限与 PME 约束一致。
- 压力测试：明确展示流动性下降、费用上升、资金费不利和相关性上升时的结果。
- 回测审计：数据、代码、配置、订单和账本均可追溯。

---

## 全笔记总结：从信息正确到仓位可执行

整套理论最终形成四个相互依赖的层次：

| 层次 | 核心问题 | 系统产物 |
|---|---|---|
| 时间与信息理论 | 决策时系统真正知道什么？ | PIT 数据、信息集、决策快照 |
| 收益率与风险统计 | 收益与风险如何量化？ | Return、PnL、Volatility、Covariance、VaR、ES |
| 市场微观结构 | 目标订单能否以合理成本成交？ | Order Book、VWAP、Fill、Execution Cost |
| 工程验证 | 整套系统是否按定义正确工作？ | 数据库、Python 模块、回测、测试与审计 |

最终决策链：

$$
\boxed{
Information
\rightarrow
Forecast
\rightarrow
Risk
\rightarrow
Position
\rightarrow
Order
\rightarrow
Fill
\rightarrow
Ledger
}
$$

需要始终牢记：

1. 没有 PIT，就不能证明历史决策没有未来信息。
2. 没有正确收益与风险统计，就不能可靠分配资本。
3. 没有执行模型，目标仓位不等于真实可实现仓位。
4. 没有账本和回放验收，回测结果不能被视为可信的系统表现。
5. 没有样本外与压力验证，工程正确也不能证明策略存在可持续 Alpha。

**本笔记的最终完成定义：** 不是所有章节都有文字，而是每个核心公式都有可复算案例，每个重要假设都有失效边界，每个数据字段都有时间和单位契约，每个模块都有输入输出定义，每条决策都能追溯到成交与账户账本，每项工程行为都有自动化测试。

## 30. 第二至第四部分参考资料与数据来源

### 30.1 市场数据

6. [CryptoStruct — BTC/USDT Historical Market Data](<https://cryptostruct.com/pairs/btc-usdt>) — Binance USDT-M BTCUSDT tick archive；本笔记引用 2026 年 6 月月初开盘价 73,653、月末收盘价 58,605、成交笔数和成交额汇总。数据是第三方对 tick archive 的整理，不等同于 Binance 官方研究报告。
7. [Binance Public Data Repository](<https://github.com/binance/binance-public-data>) — Binance 官方公开历史行情文件、K 线和聚合成交数据的下载说明；现货数据自 2025-01-01 起采用微秒时间戳的说明也应纳入时间单位校验。

### 30.2 收益与风险统计

8. [Andrew W. Lo (2002), The Statistics of Sharpe Ratios](<https://rpc.cfainstitute.org/research/financial-analysts-journal/2002/the-statistics-of-sharpe-ratios>) — Sharpe Ratio 的统计误差、序列相关和时间聚合。
9. [Olivier Ledoit & Michael Wolf (2003), Honey, I Shrunk the Sample Covariance Matrix](<https://ledoit.net/honey.pdf>) — 样本协方差估计误差与收缩估计。
10. [Carlo Acerbi & Dirk Tasche (2002), On the Coherence of Expected Shortfall](<https://arxiv.org/abs/cond-mat/0104295>) — 离散损失分布中的 ES 定义与一致性。

### 30.3 交易与市场微观结构

11. [Binance Spot Trading Fee Rate](<https://www.binance.com/en/fee/trading>) — Spot 标准费率与 VIP 档位。页面费率会变化，实际回测必须使用对应账户和历史时点费率。
12. [Binance Spot WebSocket Streams — Diff. Depth](<https://github.com/binance/binance-spot-api-docs/blob/master/web-socket-streams.md>) — 深度增量、update ID 和本地订单簿同步规则。
13. [Binance USDⓈ-M Futures Market Data / Exchange Info](<https://developers.binance.info/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data>) — Funding Rate History、Funding Info、Mark Price 与 Exchange Info 字段。
14. [Binance — Mark Price and Price Index in USDⓈ-Margined Futures](<https://www.binance.com/en/support/faq/detail/360033525071>) — Mark Price 与 Index Price 的计算用途及关系。
15. [Albert S. Kyle (1985), Continuous Auctions and Insider Trading](<https://people.hec.edu/lovo/wp-content/uploads/sites/28/2019/03/Continuous-auctions-and-insider-trading.pdf>) — 信息不对称、订单流与价格冲击的经典理论。

### 30.4 案例真实性与模型边界

- BTCUSDT 2026 年 6 月月度开盘/收盘与成交活动数据：来源于 CryptoStruct 展示的 Binance USDT-M tick archive 汇总。
- BTC / ETH 组合波动率算例：教学构造参数，不是历史相关性估计。
- 离散 VaR / ES 算例：教学构造损失样本，用于展示分位数积分与边界概率质量的区别。
- 订单簿三档 VWAP 算例：教学构造盘口，不是某一历史时刻的真实盘口。
- 费用金额算例：按 Binance 页面显示的 Spot Regular User 0.1% 费率演算；不是 Futures 费率，也不是对任何账户当前实际费率的断言。
- 所有实证策略结论仍需使用可追溯的原始历史数据，按 PIT 和标签成熟规则完成样本外验证。
