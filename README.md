# High-Frequency Market Microstructure & Post-Trade Markout Analysis (AAPL)

A quantitative post-trade analysis framework evaluating passive market-making profitability, adverse selection, and quote-protection strategies using **NASDAQ Level-10 LOBSTER** limit order book data (`AAPL`, 2012-06-21).

---

## Project Overview

Naive passive market making on liquid equities often appears profitable at execution (`t = 0`) but rapidly erodes due to toxic order flow. This project builds an end-to-end diagnostic and simulation pipeline across four modules:

1. **Multi-Clock Markout Analysis** — Quantifies markout decay across wall-clock and trade-clock horizons.
2. **Spread Decomposition & Statistical Validation** — Applies Huang-Stoll decomposition and Moving Block Bootstrap to separate signal from high-frequency autocorrelation noise.
3. **Conditional Toxicity Attribution** — Slices fills by trade size, pre-trade L2 Order Book Imbalance (OBI), and intraday session to isolate sources of adverse selection.
4. **Counterfactual Simulation** — Evaluates an OBI-based quote-protection filter (Edge vs. Volume trade-off) and signal latency decay.

---

## Repository Structure

```text
├── 01_multi_clock_markout.ipynb        # Wall-clock vs. Trade-clock baseline markout
├── 02_spread_decomp_bootstrap.ipynb    # Huang-Stoll decomposition & Block Bootstrap CI
├── 03_conditional_toxicity_obi.ipynb   # Conditional attribution (Size, L2 OBI, Session)
├── 04_latency_and_filter_sim.ipynb     # OBI filter trade-off & latency decay simulation
├── figures/
│   ├── module2_huang_stoll_bootstrap.png
│   ├── module3_conditional_markout.png
│   └── module4_counterfactual_sim.png
└── README.md
