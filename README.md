# Awesome Alpha Agents and Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of agents, tools, and research for discovering and capturing alpha across markets.

---

## Contents

- [Prediction Markets](#prediction-markets)
- [MEV & Execution](#mev--execution)
- [DeFi](#defi)
- [Cross-Chain](#cross-chain)

---

## Prediction Markets

### Papers

#### Semantic & Relationship Discovery

- [Semantic Trading: Agentic AI for Clustering and Relationship Discovery in Prediction Markets](https://arxiv.org/abs/2512.02436) (2025) — LLM pipeline that clusters Polymarket contracts and discovers same/different-outcome pairs. 60-70% accuracy, ~20% weekly ROI via leader-follower strategy.
- [Semantic Non-Fungibility and Violations of the Law of One Price in Prediction Markets](https://arxiv.org/abs/2601.01706) (Gebele & Matthes, 2026) — Persistent 2-4% price deviations between semantically equivalent contracts across platforms. Pure arbitrage signal without predicting outcomes.
- [LLM as a Risk Manager: LLM Semantic Filtering for Lead-Lag Trading in Prediction Markets](https://arxiv.org/abs/2602.07048) (2026) — Granger causality finds lead-lag candidates, LLM filters spurious correlations. Reduces average loss by 46.5%.

#### LLM Forecasting & Evaluation

- [Approaching Human-Level Forecasting with Language Models](https://arxiv.org/abs/2402.18563) (NeurIPS 2024) — Retrieval-augmented LLM forecasting approaching human superforecaster performance on Metaculus/INFER/Polymarket questions.
- [Consistency Checks for Language Model Forecasters](https://arxiv.org/abs/2412.18544) (ICLR 2025 Oral) — Evaluates LLM forecasters without ground truth via logical consistency checks. Consistency correlates 0.85 with Brier score.

#### Multi-Agent Trading

- [PolySwarm: A Multi-Agent LLM Framework for Prediction Market Trading and Latency Arbitrage](https://arxiv.org/abs/2604.03888) (2026) — 50-agent swarm with diverse personas, Bayesian aggregation, and latency arbitrage. Brier score 0.10-0.18.

#### Agent Infrastructure

- [Autonomous Agents on Blockchains: Standards, Execution Models, and Trust Boundaries](https://arxiv.org/abs/2601.04583) (2026) — Survey of 317 works on agent-blockchain interoperability: integration patterns, threat models, and capability matrix across 20 systems.

### Projects & Tools

> **Note**: This space is full of SEO repos with inflated stars and no real code. Every project listed here has been manually reviewed for actual implementation quality.

#### Information-Driven Agents

- [Polymarket/agents](https://github.com/Polymarket/agents) — Official AI agent framework. RAG-filtered event selection → LLM superforecast → trade execution. The most popular open-source prediction market agent scaffold. `Python`
- [theSchein/pamela](https://github.com/theSchein/pamela) — News-driven trading agent: keyword extraction → relevance scoring → sentiment aggregation → Kelly-inspired sizing. More engineered than most agent repos. `TypeScript`

#### Smart Money Discovery

- [pselamy/polymarket-insider-tracker](https://github.com/pselamy/polymarket-insider-tracker) — Flags potential insiders via new wallets, unusual positions, and early entry in niche markets. `Python`
- [suislanchez/polymarket-insider-detector](https://github.com/suislanchez/polymarket-insider-detector) — Binomial p-value tests, pre-resolution time windows, whale detection, USDC-source sybil clustering. `JavaScript`
- [1f1n/Dragon](https://github.com/1f1n/Dragon) — Solana/ETH/BSC profitable wallet finder: top-100 holder scan, PnL/winrate calculation, MEV/volume bot filtering. Generalizable methodology. `Python`

#### Copy Trading & Wallet Tracking

- [leolopez007/polymarket-trade-tracker](https://github.com/leolopez007/polymarket-trade-tracker) — Polymarket trade parser with PnL, maker-taker analysis, and charts. `Python`
- [al1enjesus/polyclawster](https://github.com/al1enjesus/polyclawster) — Smart money tracking + signals + auto trading. `JavaScript`

#### Market Making

- [warproxxx/poly-maker](https://github.com/warproxxx/poly-maker) — Production-style market maker: WebSocket-driven orderbook, inventory management, opposing position merging, Google Sheets parameter control. Author honestly notes: "today's market this bot is not profitable." `Python`
- [Polymarket/poly-market-maker](https://github.com/Polymarket/poly-market-maker) — Official reference with BandsStrategy and AMMStrategy. Clean architecture, good for learning. `Python`

#### Structural Arbitrage

- [Polymarket/neg-risk-ctf-adapter](https://github.com/Polymarket/neg-risk-ctf-adapter) — Core infrastructure for multi-outcome markets (NegRisk). Converts NO tokens across mutually exclusive outcomes. Not a bot — the foundation that makes certain structural arb strategies possible. `Solidity`

#### Data & Infrastructure

- [warproxxx/poly_data](https://github.com/warproxxx/poly_data) — Most complete Polymarket data scraper (markets, orderbook events, trades). `Jupyter`
- [ent0n29/polybot](https://github.com/ent0n29/polybot) — Reverse-engineered Polymarket strategies: execution, MM, and trade ingestion. `Java`

### Products & Platforms

#### SDKs & APIs

- [Polymarket/polymarket-cli](https://github.com/Polymarket/polymarket-cli) — Official Rust CLI for Polymarket trading.
- [qualiaenjoyer/polymarket-apis](https://github.com/qualiaenjoyer/polymarket-apis) — Unified Pydantic-typed client for all Polymarket APIs (CLOB, Gamma, Data, WebSocket, GraphQL). `Python`
- [berlinbra/polymarket-mcp](https://github.com/berlinbra/polymarket-mcp) — MCP server for Polymarket, enabling LLM agents to interact with markets. `Python`

#### Dashboards & Analytics

- [NYTEMODEONLY/polyterm](https://github.com/NYTEMODEONLY/polyterm) — Terminal UI for Polymarket. `Python`
- [jose-donato/openbb-polymarket](https://github.com/jose-donato/openbb-polymarket) — OpenBB Workspace integration. `TypeScript`
- [Ankit-Dwij/polymarket_data_analysis](https://github.com/Ankit-Dwij/polymarket_data_analysis) — LP perspective analysis. `Python`
- [harish-garg/Awesome-Polymarket-Tools](https://github.com/harish-garg/Awesome-Polymarket-Tools) — Another curated list of Polymarket tools.

---

## MEV & Execution

*Coming soon — MEV searchers, block building, order priority, and execution edge.*

---

## DeFi

*Coming soon — AMM strategies, liquidity mining, lending/liquidation, and yield optimization.*

---

## Cross-Chain

### Papers

- [Cross-Chain Arbitrage: The Next Frontier of MEV in Decentralized Finance](https://arxiv.org/abs/2501.17335) (2025) — Year-long measurement: 242,535 cross-chain arbs totaling $868M across 9 blockchains. 5.5x volume growth post-Dencun, top-5 addresses capture ~50% of all trades.

---

## Contributing

PRs welcome! Please follow the format:

**Projects & Tools:**
```
- [owner/repo](link) — One-line description. `Language`
```

**Papers:**
```
- [Paper Title](link) (Venue Year) — Key contribution in one sentence.
```
Use `arXiv 2025` for preprints; update to the actual venue once accepted (e.g., `NeurIPS 2024`, `ICLR 2025`).

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
