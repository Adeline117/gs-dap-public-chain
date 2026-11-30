# GS DAP vs Public RWA

> Goldman Sachs bet ~$500M on the permissioned Canton Network — our analysis of public on-chain RWA data finds that choice sits outside ~73% of the $1.85B public tokenized-asset market.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![On-chain research](https://img.shields.io/badge/type-on--chain%20research-6f42c1)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

Wall Street is tokenizing real-world assets (RWA) — treasuries, credit, funds — on blockchains. But *which* blockchain? This repo compares Goldman Sachs' **GS DAP**, built on the **permissioned Canton Network**, against the leading **public-chain** RWA protocols, and asks a simple question: by choosing a walled garden, how much of the open market did Goldman wall itself off from?

## 🔑 Key findings

*Figures are compiled in `data/public_rwa_analysis.json` from public protocol disclosures and on-chain dashboards. TVL = total value locked.*

- **$1.85B** total public-chain RWA TVL across the tracked protocols.
- **GS DAP: ~$500M TVL across just 3 clients** (the $500M is a *reported/rumored* spin-out valuation, not an on-chain-verifiable balance — treated as an estimate throughout).
- **~73% market-share gap** — the share of public RWA TVL that lives on chains GS DAP's permissioned design does not address.
- **Per-protocol TVL:** Centrifuge $425M · Maple $380M · Ondo OUSG $245M · Backed IB01 $180M · Ondo USDY $176M · Clearpool $145M · Goldfinch $120M · TrueFi $95M · Credix $85M.
- **Capital-efficiency (valuation / TVL) estimates:** Ondo 2.85× · Centrifuge 0.82× · Maple 0.74× — computed in `analyze_public_rwa_competitors.py` (see caveats).

## 📊 Charts

| | |
|---|---|
| ![Public RWA breakdown](./charts/public_rwa_breakdown.png) | ![GS DAP market share](./charts/gs_dap_market_share.png) |
| ![Capital efficiency](./charts/capital_efficiency.png) | ![Valuation multiples](./charts/valuation_multiples.png) |

![Strategic matrix](./charts/strategic_matrix.png)

## 🧪 Method & data

- `analyze_public_rwa_competitors.py` — compiles the competitor set, TVL, client counts, and derived capital-efficiency multiples.
- `create_visualizations.py` — renders the charts in `charts/` from that analysis.
- Source snapshot: `data/public_rwa_analysis.json`.

## 🚀 Reproduce

```bash
pip install requests matplotlib numpy
python analyze_public_rwa_competitors.py
python create_visualizations.py
```

## 🗂️ What's in here

```
analyze_public_rwa_competitors.py   # the analysis
create_visualizations.py            # chart generation
charts/                             # 5 output charts
data/public_rwa_analysis.json       # source snapshot
TWITTER_THREAD.md                   # the narrative, thread form
RECOMMENDATIONS.md                  # takeaways
```

## ⚠️ Caveats

Independent research, not investment advice, and not affiliated with Goldman Sachs, Canton Network, or any RWA protocol. The **$500M GS DAP figure is reported/rumored**, and the **valuation multiples are analyst estimates** derived in-script, not fetched on-chain. Numbers are a point-in-time snapshot (March 2026) and will drift.

## 📄 License

Code: MIT — see [LICENSE](./LICENSE). Written analysis: CC-BY-4.0.

---

*By Adeline Wen · University of Washington CAIS Lab. Independent blockchain research.*
