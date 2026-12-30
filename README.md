# Takumu Hata

**[English](#english) · [日本語](#日本語)** · Website / サイト: [taku629.github.io](https://taku629.github.io/)

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3B82F6&width=580&lines=Quantitative+Research+%26+Trading;Low-Latency+Systems+(C%2B%2B20+%2F+Rust+%2F+OCaml);Kaggle+Silver+Medalist;Competitive+Programmer+(AtCoder)" alt="Typing SVG" /></a>

## English

Second-year information engineering student in Tokyo, working toward quantitative trading and research.
I build trading systems (order books, matching engines, market-data handlers, pre-trade risk) and reproducible research labs, and I report the results that didn't work as carefully as the ones that did.
Part-time, I build RAG chatbots on Azure OpenAI.

### Highlights

- **Kaggle silver medal:** 80th of 4,017 teams, [BioHub: Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)
- **AtCoder:** [thatat](https://atcoder.jp/users/thatat), rating 1436
- **Open source on PyPI:** [`backtest-leak-auditor`](https://pypi.org/project/backtest-leak-auditor/) [![PyPI](https://img.shields.io/pypi/v/backtest-leak-auditor)](https://pypi.org/project/backtest-leak-auditor/), catches look-ahead and survivorship bias in strategy code
- **Hackathons:** Finalist, [Engineer Guild Hackathon 2025](https://github.com/Engineer-Guild-Hackathon/team-21-app) · [Shenzhen FinTechathon 2026](https://github.com/taku629/ledgerpilot) · [Qloo Agentic Hackathon](https://github.com/taku629/opening-act) · [AMD AI League](https://github.com/taku629/amd-ai-league-mc3-rag) · [Agenthon 2026](https://github.com/taku629/agenthon2026-t2-iput)

### Featured projects

| Project | What it is |
|---------|------------|
| [backtest-auditor](https://github.com/taku629/backtest-auditor) | Deterministic checks for look-ahead bias, survivorship bias and overfitting (PBO, deflated Sharpe) in trading strategies. CLI, GitHub Action and pre-commit hook. |
| [cpp-lob-engine](https://github.com/taku629/cpp-lob-engine) | Zero-allocation C++20 L3 order book and matching engine with a NASDAQ ITCH 5.0 decoder and a lock-free SPSC pipeline (20.6M ops/s, 14.2M ITCH msgs/s), checked with ASan, UBSan and TSan. |
| [rust-fix-matching-gateway](https://github.com/taku629/rust-fix-matching-gateway) | Zero-copy FIX 4.4 parser in safe Rust with an O(1) pre-trade risk gateway: price collar, rate limit, position caps and kill switch. |
| [quant-microstructure-lab](https://github.com/taku629/quant-microstructure-lab) | Order-book microstructure research on public tick data over 15 phases, with strict leakage control and the hypotheses that failed written up too. |
| [mm-stochastic-control-lab](https://github.com/taku629/mm-stochastic-control-lab) | Avellaneda–Stoikov and GLFT market making, Hawkes order-flow estimation, and VPIN / Kyle's λ for adverse selection. |
| [QUANT-RUSH](https://github.com/taku629/QUANT-RUSH) | 3D arcade game that teaches market making: spread choice, inventory risk and adverse selection. |

I also have a private OCaml trading-systems portfolio (matching engine, exchange simulator, ITCH 5.0 feed handler, and a real-time risk screen on Jane Street's Incremental and Bonsai). Happy to share it on request.

<details>
<summary><b>All research labs</b></summary>

| Area | Projects |
|------|----------|
| Low-latency & numerics | [cpp-lowlatency-lob-sim](https://github.com/taku629/cpp-lowlatency-lob-sim) · [cpp-quant-pricer](https://github.com/taku629/cpp-quant-pricer) · [pde-aad-pricing-lab](https://github.com/taku629/pde-aad-pricing-lab) |
| Systematic trading & ML | [ml-alpha-research-lab](https://github.com/taku629/ml-alpha-research-lab) · [macro-cta-riskparity-lab](https://github.com/taku629/macro-cta-riskparity-lab) · [rl-execution-kalman-lab](https://github.com/taku629/rl-execution-kalman-lab) · [event-nlp-alpha-lab](https://github.com/taku629/event-nlp-alpha-lab) · [bayesian-blacklitterman-lab](https://github.com/taku629/bayesian-blacklitterman-lab) · [crypto-defi-arb-lab](https://github.com/taku629/crypto-defi-arb-lab) |
| Derivatives, rates & risk | [options-vol-hedging-lab](https://github.com/taku629/options-vol-hedging-lab) · [vol-hedging-lab](https://github.com/taku629/vol-hedging-lab) · [rates-curve-lab](https://github.com/taku629/rates-curve-lab) · [credit-xva-lab](https://github.com/taku629/credit-xva-lab) · [tail-risk-evt-lab](https://github.com/taku629/tail-risk-evt-lab) |
| Other engineering | [whiteboard2repo](https://github.com/taku629/whiteboard2repo) · [directory-management](https://github.com/taku629/directory-management) · [agent-remote](https://github.com/taku629/agent-remote) |

</details>

## 日本語

東京の大学で情報工学を学ぶ2年生です。クオンツトレーディング・リサーチの仕事を目指しています。
取引システム（板・マッチングエンジン・マーケットデータ処理・発注前リスク管理）や、再現できるリサーチを作っています。うまくいかなかった結果も、うまくいった結果と同じくらい丁寧に書き残すようにしています。
アルバイトでは Azure OpenAI を使った RAG チャットボットを開発しています。

### 実績

- **Kaggle 銀メダル:** 4,017チーム中80位（[BioHub: Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)）
- **AtCoder:** [thatat](https://atcoder.jp/users/thatat)、レーティング 1436
- **PyPI で公開中の OSS:** [`backtest-leak-auditor`](https://pypi.org/project/backtest-leak-auditor/)（売買戦略コードの未来情報リークや生存者バイアスを検出）
- **ハッカソン:** [エンジニアギルドハッカソン 2025](https://github.com/Engineer-Guild-Hackathon/team-21-app) 決勝進出 · [Shenzhen FinTechathon 2026](https://github.com/taku629/ledgerpilot) · [Qloo Agentic Hackathon](https://github.com/taku629/opening-act) · [AMD AI League](https://github.com/taku629/amd-ai-league-mc3-rag) · [Agenthon 2026](https://github.com/taku629/agenthon2026-t2-iput)

### 主なプロジェクト

| プロジェクト | 内容 |
|------------|------|
| [backtest-auditor](https://github.com/taku629/backtest-auditor) | 売買戦略の未来情報リーク・生存者バイアス・過学習（PBO、Deflated Sharpe）を決定的に検査するツール。CLI・GitHub Action・pre-commit に対応。日本語 README あり。 |
| [cpp-lob-engine](https://github.com/taku629/cpp-lob-engine) | C++20 のヒープ確保ゼロの板・マッチングエンジン。NASDAQ ITCH 5.0 デコーダとロックフリーのパイプライン付き（2,060万 ops/秒、ITCH 1,420万メッセージ/秒）。ASan・UBSan・TSan で検証。 |
| [rust-fix-matching-gateway](https://github.com/taku629/rust-fix-matching-gateway) | unsafe なしの Rust で書いたゼロコピー FIX 4.4 パーサと、O(1) の発注前リスクゲートウェイ（価格制限・レート制限・ポジション上限・キルスイッチ）。 |
| [quant-microstructure-lab](https://github.com/taku629/quant-microstructure-lab) | 公開ティックデータを使った板のマイクロストラクチャー研究（15フェーズ）。リーク対策を徹底し、支持されなかった仮説も記録。 |
| [mm-stochastic-control-lab](https://github.com/taku629/mm-stochastic-control-lab) | Avellaneda–Stoikov と GLFT のマーケットメイク、Hawkes 過程による注文フロー推定、VPIN と Kyle の λ による逆選択の分析。 |
| [QUANT-RUSH](https://github.com/taku629/QUANT-RUSH) | マーケットメイクを遊びながら学べる 3D アーケードゲーム（スプレッド・在庫リスク・逆選択）。 |

ほかに、OCaml で作った非公開の取引システム一式（マッチングエンジン、取引所シミュレータ、ITCH 5.0 フィードハンドラ、Jane Street の Incremental と Bonsai を使ったリアルタイムリスク画面）があります。ご希望があればお見せします。

その他のリサーチは、英語セクションの「All research labs」にまとめています。

## Tech Stack / 技術スタック

![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white)
![OCaml](https://img.shields.io/badge/-OCaml-EC6813?style=flat&logo=ocaml&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy%20%2F%20SciPy-013243?style=flat&logo=numpy&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)

<img src="https://atcoder-trophies.vercel.app/api/v1/atcoder?username=thatat" alt="AtCoder Trophies" />

<img src="https://github-readme-stats.vercel.app/api?username=taku629&show_icons=true&theme=default" height="160" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=taku629&layout=compact" height="160" alt="Top Languages" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/taku629/taku629/output/github-contribution-grid-snake.svg" />
</picture>

## Links / リンク

- LinkedIn: [Takumu Hata](https://www.linkedin.com/in/takumu-hata-9b6146455)
- X: [@thatakumu](https://x.com/thatakumu)
- PyPI: [backtest-leak-auditor](https://pypi.org/project/backtest-leak-auditor/)
- Kaggle: [@takumuhata](https://www.kaggle.com/takumuhata)
- AtCoder: [thatat](https://atcoder.jp/users/thatat)
- Zenn: [@taku629](https://zenn.dev/taku629)
