<p align="center">
  <a href="https://www.ayvid.ai">
    <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-banner.png" alt="AYVID: financial research that shows its work" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://www.ayvid.ai"><b>ayvid.ai</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/LEOATIS/AYVID"><b>Source</b></a> &nbsp;·&nbsp;
  <a href="https://likhith.ayvid.ai"><b>Founder</b></a> &nbsp;·&nbsp;
  <a href="mailto:likhith@ayvid.ai"><b>likhith@ayvid.ai</b></a>
</p>

<p align="center">
  <img alt="Research only, no orders" src="https://img.shields.io/badge/research%20only-no%20orders-0E2AC5">
  <img alt="Sources: SEC EDGAR filings" src="https://img.shields.io/badge/sources-SEC%20EDGAR%20filings-2F69FF">
  <img alt="Stack" src="https://img.shields.io/badge/stack-Python%20%7C%20Next.js%20%7C%20Neo4j%20%7C%20LangGraph-081C8F">
</p>

---

### <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-mark.svg" height="20" alt=""> What AYVID is

**AYVID is evidence-first AI financial research.** When a shock hits a market (an outage, a supply bottleneck, a new export rule), general AI tools summarise the headline and guess at the arithmetic. AYVID traces which companies are exposed one, two and three steps away along the supply chain, computes every figure from SEC filings in code, and links every sentence to the filing or calculation it came from.

Save a thesis with the conditions that would break it, and AYVID keeps checking them as new data lands.

AYVID is a research tool. It places no orders and makes no return promises.

### <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-mark.svg" height="20" alt=""> How an answer is built

| Step | What happens |
|---|---|
| **Ask** | Tickers are resolved per exchange. Ambiguity is surfaced, not guessed. |
| **Retrieve** | Statements come live from SEC EDGAR, with daily prices and the supply-chain graph. |
| **Verify** | Margins, growth, volatility and drawdown are computed in Python. Period, currency and scale mismatches are refused. |
| **Analyse** | Shocks propagate through supplier, customer and competitor links, ranked by dependence. |
| **Inspect** | Every citation opens the filing, or the formula and inputs behind a number. |
| **Monitor** | "What changed?" re-checks a saved thesis. Missing data reads unknown, never zero. |

Models never write the numbers. Every sentence is labelled as a reported fact, a deterministic calculation, a management statement, a model interpretation or an unverified hypothesis.

### <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-mark.svg" height="20" alt=""> What we measure, including what didn't work

- **Citation accuracy.** 25 questions on 10 large caps, every answer re-checked against SEC EDGAR: of 175 checked sentences, 115 matched the filing exactly, 0 disagreed, and 60 were price calculations with no filing to check. ([eval](https://github.com/LEOATIS/AYVID/blob/main/document/evals/citation_accuracy.json))
- **Shock Lab.** 20 historical shocks from 2018 to 2025, replayed on paper and point-in-time, using only the 2,325 supplier, customer and competitor links filed with the SEC before each shock. It comes out about even, and the interval for the mean still includes zero, so it is not evidence of an edge. It tests whether the graph finds the right companies, not whether it makes money. ([rerun](https://github.com/LEOATIS/AYVID/blob/main/document/backtests/pit_rerun_v2.json))
- **We withdrew our first backtest.** It mixed simulated trades with real ones and picked the exposed companies in hindsight, so we took it down and published the rerun instead.

### <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-mark.svg" height="20" alt=""> What's in the repo

| Part | What it is |
|---|---|
| **Research workspace** | Ask about a company, an event or a comparison. Cited answers, theses, screener and watchlists. |
| **Shock Lab** | The engine underneath: detects shocks, propagates them through a supply-chain graph and replays them historically. Paper only. |
| **Website** | The public site at [ayvid.ai](https://www.ayvid.ai). |

`Python` · `FastAPI` · `LangGraph` · `Neo4j` · `Qdrant` · `QuestDB` · `Next.js` · `C++` · `Docker`

The research workspace has no import path to the execution code, and CI enforces it.

### <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-mark.svg" height="20" alt=""> Founder

**[Likhith Manjunatha](https://likhith.ayvid.ai)** builds AYVID end to end: data, graph, backend, workspace and site.

- Software Engineer Apprentice at Mercedes-Benz R&D India, Bengaluru
- Previously software engineer at EXO Drones (ROS 2 and NVIDIA Isaac autonomy) and data infrastructure engineer at IEEE DataPort (PySpark ETL pipelines)
- One of 12 builders picked from 16,000 applicants for the Nas Daily AI Residency in Dubai
- Computer Science and Engineering, BMS College of Engineering, Bengaluru

<!-- TODO(Likhith): add one line on who uses AYVID today, only what you're happy to make public. -->

[LinkedIn](https://linkedin.com/in/likhithmanjunath) · [GitHub](https://github.com/Likhith-BlueLotus) · [likhith@ayvid.ai](mailto:likhith@ayvid.ai)

---

<p align="center">
  <a href="https://www.ayvid.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-wordmark-dark.svg">
      <img src="https://raw.githubusercontent.com/LEOATIS/.github/main/profile/assets/ayvid-wordmark-light.svg" alt="AYVID" height="96">
    </picture>
  </a>
</p>

<p align="center"><sub>LEOATIS · Latent Edge. Operational Alpha. Truth In Signal.</sub></p>
