# 电力现货市场仿真模型

**Electricity Spot Market Simulation Model**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/)

---

一个基于 **中国实际电力市场数据** 的省级电力现货市场仿真工具，涵盖从完全竞争到寡头博弈的完整模型层次。支持 **节点电价 (LMP)**、**隐性合谋**、**风险规避报价** 等高级特性。

A hierarchical electricity spot market simulation tool based on **real China provincial market data**, covering models from perfect competition to oligopoly gaming. Supports **LMP**, **tacit collusion**, and **risk-averse bidding**.

---

## Table of Contents / 目录

- [Overview / 概述](#overview--概述)
- [Model Architecture / 模型架构](#model-architecture--模型架构)
  - [V1 — Perfect Competition / 完全竞争](#v1--perfect-competition-完全竞争)
  - [V2 — Oligopoly Gaming / 寡头博弈](#v2--oligopoly-gaming-寡头博弈)
  - [V3 — Advanced Features / 综合进阶](#v3--advanced-features-综合进阶)
- [Data Sources / 数据来源](#data-sources--数据来源)
- [Results / 结果](#results--结果)
- [Getting Started / 快速开始](#getting-started--快速开始)
- [Project Structure / 项目结构](#project-structure--项目结构)
- [Related Work / 参考文献](#related-work--参考文献)
- [License / 许可证](#license--许可证)

---

## Overview / 概述

中国电力现货市场（Day-Ahead Market）采用 **集中竞价、统一出清（Uniform Pricing）** 机制。本仿真模型模拟了该市场在不同市场结构下的运行：

| Model / 模型 | Core Assumption / 核心假设 | Key Concepts / 关键概念 |
|---|---|---|
| **V1** | Perfect Competition / 完全竞争 | Bid Stack, Marginal Pricing, Social Welfare |
| **V2** | Oligopoly + Q-learning / 寡头博弈 | Bayesian Nash Eq., Lerner Index, Bounded Rationality |
| **V3** | LMP + Collusion + Risk / 综合进阶 | DC-OPF, Trigger Strategy, CVaR Utility |

---

## Model Architecture / 模型架构

### V1 — Perfect Competition / 完全竞争

**Algorithm / 核心算法:** Merit Order + Uniform Pricing

1. Renewable energy dispatched first (zero marginal cost)
2. Conventional units sorted by **marginal cost** (Bid Stack / 供给曲线)
3. Last dispatched unit sets the **Market Clearing Price (MCP)**
4. All dispatched units paid at MCP (pay-as-clear)

**Output / 输出:**
- 168-hour time series of clearing prices
- Marginal unit distribution
- Scenario analysis (fuel price shocks, renewable penetration)
- Supply curve visualization

### V2 — Oligopoly Gaming / 寡头博弈

**Game-theoretic factors / 博弈因素:**

| Factor | Description | Implementation |
|--------|-------------|---------------|
| **Oligopoly** | 6 strategic groups with different portfolios | Markup-based bidding strategy |
| **Incomplete Info** | Unknown competitor costs | Q-learning from profit signals |
| **Non-cooperative** | Each group maximizes own profit | Profit-driven reward function |
| **Bounded Rationality** | Not fully rational optimizers | ε-greedy exploration, discrete actions |

### V3 — Advanced Features / 综合进阶

| Module | Mechanism | Output |
|--------|-----------|--------|
| **LMP (DC-OPF)** | PTDF matrix + congestion shadow prices | Nodal prices decomposition |
| **Tacit Collusion** | Trigger strategy: detect → punish → recover | Collusion premium |
| **Risk Aversion** | Mean-variance utility: U = E[π] − λ·CV(π) | Monotonic risk-response curve |

---

## Data Sources / 数据来源

All reference data is independently stored in [`market_data.json`](market_data.json) with source annotations.

| Data / 数据 | Value / 数值 | Source / 来源 |
|---|---|---|
| **Guangdong DA price / 广东日前均价** | 394 元/MWh (2025 H1) | Guangdong Power Exchange / 广东电力交易中心 |
| **Coal marginal cost / 煤电边际成本** | 220–380 元/MWh | Shaanxi Coal (601225) 2024 Annual Report / 陕西煤业年报 |
| **Nuclear fuel cost / 核电燃料成本** | ~50 元/MWh | CGN Power (003816) 2024 Annual Report / 中国广核年报 |
| **Installed capacity mix / 装机结构** | Coal 36%, Gas 4%, Nuclear 2%, Hydro 13%, Wind 16%, Solar 27% | National Energy Administration / 国家能源局, CEC / 中电联 2024 |
| **Load profile / 日负荷曲线** | M-shaped double peak | Nature Scientific Data (doi:10.1038/s41597-026-07327-8) |
| **Technical params / 技术参数** | Min output, ramp rate, forced outage | PyPSA, Springer literature |

---

## Results / 结果

### V1 — Perfect Competition

| Metric | Value | Real Comparison |
|--------|-------|----------------|
| Average MCP | 410.7 元/MWh | Guangdong 347 / Shandong 316 |
| Peak Price | 754.4 元/MWh | Gas peaker pricing |
| Valley Price | 287.2 元/MWh | Small coal pricing |
| Peak-Valley Spread | 467.2 元/MWh | Marginal unit switching |

**Marginal Unit Distribution:**
| Type | Share |
|------|-------|
| Medium Coal (supercritical) | 42.3% |
| Small Coal (subcritical) | 25.0% |
| CCGT | 17.9% |
| Gas Peaker | 14.9% |

### V2 — Oligopoly Gaming

| Metric | Competitive | Oligopoly | Change |
|--------|------------|-----------|--------|
| Average Price | 243.4 元/MWh | 264.5 元/MWh | **+8.7%** |
| Lerner Index | 0.0000 | 0.9704 | Market power |
| Social Cost | 149.4M 元 | 150.7M 元 | **+0.9%** |

### V3 — Advanced Features

| Module | Key Finding |
|--------|-------------|
| **LMP** | Congestion creates nodal spreads up to 56 元/MWh; congestion rent up to 6,638 |
| **Collusion** | Collusion maintained ~26% of time; trigger-punish-recover cycle learned |
| **Risk Aversion** | λ=5.0 reduces price volatility by 41% vs. λ=0 |

---

## Getting Started / 快速开始

### Prerequisites / 环境要求

```bash
pip install numpy pandas matplotlib ipykernel nbformat
```

### Run Notebooks / 运行笔记本

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/electricity-market-sim.git
cd electricity-market-sim

# Open in VS Code
code *.ipynb

# Or run via command line
jupyter nbconvert --to notebook --execute 电力现货市场仿真模型.ipynb --output output.ipynb
```

---

## Project Structure / 项目结构

```
├── README.md                                    ← This file
├── LICENSE                                      ← MIT License
├── .gitignore                                   ← Git exclusion rules
├── market_data.json                             ← Reference dataset with sources
│
├── 电力现货市场仿真模型.ipynb                    ← V1: Perfect Competition
├── 电力现货市场_进阶博弈模型.ipynb                ← V2: Q-learning Oligopoly
├── 电力现货市场_综合进阶模型.ipynb                ← V3: LMP + Collusion + Risk
└── 电力现货市场_标定分析.ipynb                   ← Calibration with real data
```

### Notebook Summary / 笔记本功能一览

| Notebook | Scope | Highlights |
|----------|-------|------------|
| [V1](电力现货市场仿真模型.ipynb) | Perfect Competition | Bid Stack, MCP, scenario analysis |
| [V2](电力现货市场_进阶博弈模型.ipynb) | Oligopoly Gaming | 6-group Q-learning, Lerner Index |
| [V3](电力现货市场_综合进阶模型.ipynb) | Advanced | DC-OPF LMP, Trigger Strategy, Risk-CVaR |
| [Calibration](电力现货市场_标定分析.ipynb) | Real Data Fit | 27-param grid search vs. Guangdong 2025 |

---

## Related Work / 参考文献

1. **Guangdong Smart Grid AI Dataset** — IEEE DataPort, DOI: [10.21227/9avf-qp24](https://ieee-dataport.org/documents/guangdong-smart-grid-ai-dataset-market-disclosure-dataand-industrial-load)
2. **Hourly electricity load curve dataset for Chinese provinces** — Scientific Data, DOI: [10.1038/s41597-026-07327-8](https://www.nature.com/articles/s41597-026-07327-8)
3. **陕西煤业 2024 年度报告** (601225.SH) — Coal-fired power generation costs
4. **中国核电 / 中国广核 2024 年度报告** — Nuclear fuel costs
5. **中电联 2024 年电力统计年报** — National installed capacity statistics

---

## License / 许可证

MIT License. Data sourced from public reports and academic datasets for research purposes only.

---

**Keywords:** Electricity Spot Market • Power System Simulation • Uniform Pricing • DC OPF • LMP • Oligopoly Game • Q-Learning • Tacit Collusion • Risk Aversion • China Electricity Market
