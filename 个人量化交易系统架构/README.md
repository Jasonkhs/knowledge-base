# 个人量化交易系统架构

> 项目定位：个人量化交易系统的总体架构与模块整合。此项目用于连接已有 Data Engine 与 PME 知识库，并规划 Strategy、Execution、Ledger、Backtesting 和 Monitoring 的边界与接口。

## 当前约束

- 市场：Crypto
- 资产范围：Multi-Asset
- 交易产品：Spot + USDT Linear Perpetual
- PME 当前设计：Single Strategy，1h 决策周期
- 仓位研究基准：Robust Half Kelly（研究基准，尚非生产参数）
- 当前状态：Planning；目标架构，不等同于已实现的交易系统

## 核心入口

- [量化金融数据处理框架：理论、架构与系统接口](<02 量化金融数据处理框架：理论、架构与系统接口/README.md>)
- [仓位管理体系：个人方法、机构框架与个人系统实现](<03 仓位管理体系：个人方法、机构框架与个人系统实现/README.md>)

## 当前下一步

先冻结跨模块接口与时间语义，再以同一套决策逻辑建立可回放的 Backtesting 闭环；之后才进入 Execution / OMS 与 Shadow / Paper 阶段。

## 子页面

1. [总体架构与模块接口](<01 总体架构与模块接口/README.md>)
2. [量化金融数据处理框架：理论、架构与系统接口](<02 量化金融数据处理框架：理论、架构与系统接口/README.md>)
3. [仓位管理体系：个人方法、机构框架与个人系统实现](<03 仓位管理体系：个人方法、机构框架与个人系统实现/README.md>)
