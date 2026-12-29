# taku629

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3B82F6&width=580&lines=Quantitative+Research+%26+Trading;Low-Latency+Systems+(C%2B%2B20+%2F+Rust);Kaggle+Silver+Medalist;Competitive+Programmer+(AtCoder)" alt="Typing SVG" /></a>

Student engineer focused on **quantitative research, derivatives & market microstructure modeling, and low-latency C++20/Python systems**.
I build reproducible empirical research labs, compete on Kaggle, and do competitive programming.

## Highlights

- **Kaggle — Silver Medal**: 80th / 3,947 teams, [BioHub: Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)
- **AtCoder**: [thatat](https://atcoder.jp/users/thatat), rating 1436
- **PyPI Package**: [`backtest-leak-auditor`](https://pypi.org/project/backtest-leak-auditor/) [![PyPI](https://img.shields.io/pypi/v/backtest-leak-auditor)](https://pypi.org/project/backtest-leak-auditor/) — deterministic look-ahead, survivorship & PBO audit CLI (`pip install backtest-leak-auditor`), pre-commit hook & GitHub Action
- **Hackathons**: [2026 Shenzhen FinTechathon (Topic E)](https://github.com/taku629/ledgerpilot) · [Qloo Agentic Hackathon](https://github.com/taku629/opening-act) · [AMD AI League](https://github.com/taku629/amd-ai-league-mc3-rag) · [Agenthon 2026](https://github.com/taku629/agenthon2026-t2-iput)

<img src="https://atcoder-trophies.vercel.app/api/v1/atcoder?username=thatat" alt="AtCoder Trophies" />

## Quantitative Finance & Systems Portfolio

### Low-Latency Systems & Numerical Computing (QD / HFT / Strats)
| Project | Description |
|---------|-------------|
| [cpp-lob-engine](https://github.com/taku629/cpp-lob-engine) | Zero-allocation C++20 L3 order book & matching engine (20.6M ops/s, 43ns p50), STP, Iceberg, NASDAQ ITCH 5.0 binary parser (14.2M msgs/s), L2 incremental diff feed, lock-free SPSC pipeline, verified with ASan/UBSan/TSan & 0-alloc proofs |
| [cpp-lowlatency-lob-sim](https://github.com/taku629/cpp-lowlatency-lob-sim) | C++20 zero-heap-allocation $O(1)$ price-time LOB (`47.5M ops/s`, `20.1ns` p50, `27.1ns` p99, `4.23×` p99 reduction vs `std::map`), `alignas(64)` lock-free SPSC ring buffer (`20.4M msgs/s`), 50k-event STL bit-equivalence, verified with ASan/UBSan/TSan |
| [rust-fix-matching-gateway](https://github.com/taku629/rust-fix-matching-gateway) | Zero-copy Rust FIX 4.4 parser/encoder (`#![deny(unsafe_code)]`, 0 external crates) & $O(1)$ pre-trade risk gateway (fat-finger collar, rate limit, notional/inventory caps, kill switch, live `35=F` cancel release, `#[global_allocator]` 0-alloc proof): `7.78M msgs/s` parse (`90ns` p50), `5.22M msgs/s` full E2E (`160ns` p50) |
| [cpp-quant-pricer](https://github.com/taku629/cpp-quant-pricer) | High-performance C++20 numerical pricing & risk engine: Reverse-Mode AAD (24.3× speedup at 101 Basket Greeks), AVX2+FMA+OpenMP SIMD batch BS (167.6M opts/s, 19.2× vs NumPy), Sobol QMC + Kemna-Vorst CV, and Crank-Nicolson/Rannacher + PSOR PDE solver |
| [pde-aad-pricing-lab](https://github.com/taku629/pde-aad-pricing-lab) | Numerical PDE & Reverse-Mode AAD pricing lab: 1D Crank-Nicolson + Rannacher smoothing (verified $O(h^2)$ order `2.005`), American Put PSOR free boundary, 2D Heston Douglas-Rachford ADI (`0.0107` err vs Fourier CF), and Wengert-tape AAD (`14.4×` speedup at 100 portfolio Greeks) |
| [backtest-auditor](https://github.com/taku629/backtest-auditor) ([PyPI](https://pypi.org/project/backtest-leak-auditor/)) | Deterministic look-ahead bias, survivorship bias, PBO/CSCV, DSR, and search-aware optimizer significance testing (`search_aware_test`) for trading strategies (`pip install backtest-leak-auditor`, `--static-only`, `--list-rules`, pre-commit, GitHub Action, SARIF) |

### Market Microstructure, Market Making & Systematic Trading (QR / QT)
| Project | Description |
|---------|-------------|
| [quant-microstructure-lab](https://github.com/taku629/quant-microstructure-lab) | Reproducible LOB microstructure research on public Binance/Tardis tick data (Phases 1–15): Stoikov micro-price, queue-aware passive simulator, spot–perp lead-lag, JAX temporal CNN vs GBDT vs Ridge, and pre-registered one-shot OOS confirmation |
| [mm-stochastic-control-lab](https://github.com/taku629/mm-stochastic-control-lab) | Optimal market-making stochastic control lab: Avellaneda-Stoikov (`Sharpe 9.10` vs `4.60` Symmetric) & GLFT quoting, Hawkes self-exciting order flow MLE (KS $p=0.554$), and VPIN / Kyle's $\lambda$ adverse selection |
| [ml-alpha-research-lab](https://github.com/taku629/ml-alpha-research-lab) | AFML financial ML research on real 10Y US ETFs: CUSUM sampling, Triple-Barrier labeling, Sample Uniqueness weights, Purged CPCV (`C(6,2)=15`) leakage diagnostic, Meta-Labeling (`Sharpe +0.01 → +1.10`, `MaxDD -87.1% → -15.7%`), and Purged OOS MDA |
| [macro-cta-riskparity-lab](https://github.com/taku629/macro-cta-riskparity-lab) | Systematic Macro, CTA & Risk Parity lab on real 10Y multi-asset ETFs: Spinu ERC (`Sharpe +1.21`), López de Prado HRP (`MaxDD -10.9%`, `CrisisAlpha +7.1%`), TSMOM CTA, and 2-state Gaussian HMM regimes |
| [rl-execution-kalman-lab](https://github.com/taku629/rl-execution-kalman-lab) | Model-free Q-Learning RL optimal execution (`-19.3%` cost vs Static Almgren-Chriss under Markov liquidity regimes) and Online Kalman Filter dynamic hedge-ratio pairs trading on real 10Y US ETFs (`-94%` OOS RMSE & `-55.6%` MaxDD vs Static OLS) |
| [crypto-defi-arb-lab](https://github.com/taku629/crypto-defi-arb-lab) | Crypto & DeFi Quant lab on real 5Y BTC/ETH & real OKX `BTC-USDT-SWAP` 8h funding rates: Uniswap v3 CLMM exact pathwise LVR vs Fees, Delta-Hedged LP (`>90%` vol reduction), and Perp-Spot Funding-Rate Basis Carry |
| [bayesian-blacklitterman-lab](https://github.com/taku629/bayesian-blacklitterman-lab) | Bayesian portfolio & MCMC lab on real 10Y multi-asset ETFs: Black-Litterman (`Sharpe 1.24` vs `0.71` Sample MVO, `MaxDD -10.8%`), Jorion Bayes-Stein shrinkage, Rockafellar-Uryasev Posterior CVaR-95 LP (`MaxDD -6.6%`, `-64%` turnover), and Metropolis-Hastings MCMC stochastic volatility |
| [event-nlp-alpha-lab](https://github.com/taku629/event-nlp-alpha-lab) | Financial NLP & event-driven alpha lab: negation-aware Loughran-McDonald polarity, causal expanding-window TF-IDF Ridge, PEAD event-study CAR (`+5.14%` Q5−Q1 spread, `10d IC +0.397`), and dollar/beta-neutral OOS backtest (`Net Sharpe 2.69`, `β = +0.015`) |

### Derivatives, Fixed Income, Credit & Tail Risk (QT / Strats / Risk)
| Project | Description |
|---------|-------------|
| [options-vol-hedging-lab](https://github.com/taku629/options-vol-hedging-lab) | Constrained Raw SVI, Global SSVI + Dupire local volatility, American options (CRR + LSMC), Whalley-Wilmott & MV skew-delta hedging, multi-instrument Delta-Gamma-Vega under Bates jumps, and 2D Spot×Vol MM risk ladder |
| [vol-hedging-lab](https://github.com/taku629/vol-hedging-lab) | Stochastic volatility calibration (SABR/Heston), dynamic Delta-Gamma-Vega hedging under transaction costs, and Greeks P&L Explain |
| [rates-curve-lab](https://github.com/taku629/rates-curve-lab) | Yield curve bootstrapping (Deposits/FRAs/Swaps), Nelson-Siegel-Svensson, DV01/Key-Rate Duration hedging, and Hull-White 1F short-rate model |
| [credit-xva-lab](https://github.com/taku629/credit-xva-lab) | Credit risk & XVA engine: CDS hazard-rate bootstrapping, Merton structural model, Gaussian Copula CDO tranches, and IRS EE/PFE/CVA/DVA/FVA with Wrong-Way Risk, CSA collateral & CRN hedging Greeks (`CS01_CVA`, `DV01_CVA`, `Vega_CVA`) |
| [tail-risk-evt-lab](https://github.com/taku629/tail-risk-evt-lab) | Extreme tail risk & FRTB engine on real 10Y US ETFs: GJR-GARCH, POT-GPD EVT VaR/ES, Kupiec/Christoffersen backtests, MES & Delta-CoVaR |

## Selected Engineering & Side Projects

| Project | Description |
|---------|-------------|
| [QUANT-RUSH](https://github.com/taku629/QUANT-RUSH) | 3D arcade game teaching market-making spread selection, inventory control, adverse selection, and counterfactual replay |
| [whiteboard2repo](https://github.com/taku629/whiteboard2repo) | Snap a whiteboard architecture sketch → get a running, tested FastAPI + docker-compose repo |
| [directory-management](https://github.com/taku629/directory-management) | Sift — local file/folder manager built with Rust (Tauri 2 + React, <10MB) |
| [agent-remote](https://github.com/taku629/agent-remote) | Remote approval & kill-switch controller for risky AI agent tool calls |

## Tech Stack

![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white)
![OCaml](https://img.shields.io/badge/-OCaml-EC6813?style=flat&logo=ocaml&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy%20%2F%20SciPy-013243?style=flat&logo=numpy&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)

## Stats

<img src="https://github-readme-stats.vercel.app/api?username=taku629&show_icons=true&theme=default" height="160" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=taku629&layout=compact" height="160" alt="Top Languages" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake.svg" />
</picture>

## Links

- GitHub: [@taku629](https://github.com/taku629)
- PyPI: [backtest-leak-auditor](https://pypi.org/project/backtest-leak-auditor/)
- Kaggle: [@takumuhata](https://www.kaggle.com/takumuhata)
- AtCoder: [thatat](https://atcoder.jp/users/thatat)
- Zenn: [@taku629](https://zenn.dev/taku629)
