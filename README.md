<h1 align="center">Anupam Patil</h1>

<p align="center">
  <b>AI engineer &middot; forward deployed engineer</b><br>
  A Southern California freight carrier runs its dispatch, documents and operations on software I wrote as its only engineer.<br>
  I build AI and automation inside a working business, and I measure whether it works before anyone relies on it.
</p>

<p align="center">
  <a href="https://jarvisss007.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-jarvisss007.github.io-1f6feb?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://linkedin.com/in/anupam-p-patil"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-anupam--p--patil-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:apati077@ucr.edu"><img alt="Email" src="https://img.shields.io/badge/Email-apati077%40ucr.edu-444c56?style=flat-square"></a>
</p>

<p align="center">
  Master of Finance, UC Riverside &middot; B.E. Medical Electronics, BMS College of Engineering<br>
  Open to forward deployed engineer and AI engineer roles, and to finance and risk analytics roles.
</p>

---

## Production work (private code)

Since February 2026 I have been the forward deployed engineer, and the sole technical person, inside a Southern California drayage carrier, building its operating stack end to end. Requirements come from dispatchers during the working day, and the software has to hold up in the same office that week.

- **Dispatch automation platform.** 47,000+ lines of Python across 226 modules, 72 test suites in CI. Broker emails are classified, matched to loads on the live dispatch board, and answered with drafts a human approves. The code has no auto-send scope.
- **Driver channel and documents.** WhatsApp driver messaging, mobile proof-of-delivery upload, automatic detention claims, and rate-confirmation extraction with an LLM fallback for scanned PDFs.
- **Backhaul optimizer.** Live GPS positions, broker load offers and Google Routes mileage combined to recommend the return load that minimises empty miles for each truck.
- **Operations dashboard.** A fleet map on 30-second GPS updates, per-load net income across 7,000+ annual loads, and profit-and-loss reporting, behind weekly billing and payroll verification gates.

The company code is private. **[dispatch-desk](https://github.com/jarvisss007/dispatch-desk)** below is a public version of the dispatch tooling, rebuilt on fictional data so anyone can run it.

Before this I was a financial analyst (FP&amp;A) for a 60-unit restaurant portfolio: monthly reporting, forecasting models, lender and covenant reporting.

## AI engineering

| Project | What it does and what it found |
|---|---|
| **[motive-helpcenter-retrieval](https://github.com/jarvisss007/motive-helpcenter-retrieval)** &middot; **[live demo](https://jarvisss007.github.io/motive-helpcenter-retrieval/)** | How much context does an internal assistant have to send a model to have the answer in it? Four retrievers on Motive's 1,359 public help articles and 194 questions, with the rules committed before the questions were written and a 96-question holdout scored once. Over all 194 questions the reranker has the answer in its top 5 passages 91% of the time, where hybrid search needs its top 10: about half the context tokens. None of the three planned significance tests cleared the bar, and the report says so. The study also runs as a small web app with a SQLite cost log and an n8n workflow that trims context to a token budget; 12 tests in CI. An independent study, not affiliated with Motive. |
| **[retrieval-eval-lab](https://github.com/jarvisss007/retrieval-eval-lab)** | Which retriever should a search system over financial filings ship? BM25, dense, hybrid and hybrid plus a cross-encoder reranker, compared on 44 public 10-K filings and 147 questions, with a hash-frozen holdout scored exactly once. Hybrid beat BM25 by +0.090 and dense by +0.073 nDCG@10, so hybrid is the one to ship. The reranker looked like the big win during development (+0.192) and shrank to +0.029 on the holdout at about 30 times the latency, so it is reported as not supported. Measures retrieval only, not answer quality. 18 tests in CI. |
| **[dispatch-desk](https://github.com/jarvisss007/dispatch-desk)** &middot; **[live demo](https://jarvisss007.github.io/dispatch-desk/)** | A read-only dispatch assistant for a trucking office, built at the carrier and rebuilt here on fictional data. It reads the office's Excel board, truck GPS and the dispatch inbox, then publishes a numbered day plan: loads that will miss their time, trucks running up detention, customers short of trailers, loads with no driver. Trucks going out are matched to return loads across the whole fleet at once (Hungarian algorithm). It never writes, sends or books; it logs each suggestion and scores it against what the dispatchers did. 33 tests in CI, demo site rebuilt every weekday. |
| **[agent-verification-lab](https://github.com/jarvisss007/agent-verification-lab)** | Four small components that sit between an LLM's decision and its execution: a state guard, an idempotent executor, a default-deny policy gate, and a hash-chained event log with crash replay. 133 tests (27 unit, 102 adversarial scenarios, 4 property-based) on Python 3.11 to 3.13. 116 pass; the other 17 are scenarios that hit three open defects, which are listed in the README and kept as strict expected failures so CI goes red if one changes. |
| **[agent-fleet-governance](https://github.com/jarvisss007/agent-fleet-governance)** | Four tested controls for running many AI agents over months: a decision register, a resolver, a sweep gate and a review gate. Built from running about 16 scheduled agents. |
| **[signal-audit](https://github.com/jarvisss007/signal-audit)** &middot; **[hosted](https://signal-audit.onrender.com)** | A trading indicator tested by AI agents under rules enforced in code, not in prompts. A read-only reviewer agent caught a biased yardstick (it "found" +1.45% on shuffled prices) before the one-shot holdout was scored. The corrected test on 408 fresh stocks: +0.29% [&minus;0.72, +1.15], not supported. Ships as a CLI and an MCP server with 8 tools, hosted so any agent can connect over HTTP; all 11 scripted shortcut attempts are refused. 27 tests in CI. The host is a free tier, so the first request can take a minute. |

More in the same line:

- **[risk-gate](https://github.com/jarvisss007/risk-gate)**: a stop-loss request tested on 33 years of SPY before anything was built (a 3% trailing stop cut 10.8% a year to 3.4%), then one halt file that every agent must read before it writes a new paper trade. A reviewer agent passed one of four proposed rules. 17 tests in CI.
- **[scheme-dpr](https://github.com/jarvisss007/scheme-dpr)**: turns a small-business idea in Karnataka, India into a government-scheme eligibility check, a 5-year financial model with live formulas and a bank-ready project report. Numbers are computed in code and rules live in versioned YAML; Claude writes the prose only. 118 tests.
- **[Case study: One Wrong Price](https://jarvisss007.github.io/qbts-case-study.html)**: a stale price feed put one wrong fill past about 50 green automated checks in my paper-trading system. The diagnosis, the correction (including the mistake I made making it), and the input check that was missing.

## Research: working papers, reproducible from public data

| Paper | Finding |
|---|---|
| **[Do Hidden Markov Regimes Add Out-of-Sample Value?](https://github.com/jarvisss007/regime-monte-carlo)** | Fat tails, not hidden states, drive tail-risk calibration. Student-t HMM, GARCH-t and MS-GARCH estimated from scratch; VaR/ES backtests over 5,600 to 8,900 out-of-sample days spanning 2008 and COVID. |
| **[Do ML Filters on Directional-Change Events Survive Out-of-Sample?](https://github.com/jarvisss007/dc-ml-trading)** | No. A published edge fails walk-forward testing with costs and block-bootstrap inference on the S&amp;P 500, NASDAQ and WTI crude. Every number reproduces with two commands. |
| **[How Many Retail Trading Strategies Survive Honest Evaluation?](https://github.com/jarvisss007/strategy-lab)** | Eight strategy families across full parameter grids on 15 years of data, judged by a pre-registered Deflated Sharpe and PBO gate. No market-neutral family survives. |

CI re-runs the tests behind the first two papers on every commit, so a published number that drifts fails the build.

**[backtest-overfitting](https://github.com/jarvisss007/backtest-overfitting)** is the library behind that work: Deflated Sharpe Ratio, Probability of Backtest Overfitting (CSCV) and minimum backtest length, on PyPI as `pip install backtest-overfitting`. The case studies turn it on my own strategies, and it marked one of them as overfit. 29 tests in CI.

## Live apps: public data, no login

| App | What it does |
|---|---|
| **[Dispatch Desk](https://jarvisss007.github.io/dispatch-desk/)** &middot; [code](https://github.com/jarvisss007/dispatch-desk) | The dispatch assistant above, running on a fictional carrier. |
| **[Crypto order-flow lab](https://jarvisss007.github.io/crypto-microstructure/)** &middot; [code](https://github.com/jarvisss007/crypto-microstructure) | Coinbase order-flow dashboard with an in-browser forecaster that scores itself against a baseline. The longer-running version scored 147,819 forecasts, showed no skill and was retired; the repo says so. |
| **[Insider Radar](https://jarvisss007.github.io/insider-radar/)** &middot; [code](https://github.com/jarvisss007/insider-radar) | Live SEC Form 4 open-market purchase feed with buy-cluster detection. Its own audit shows no edge, stated at the top of the README. |
| **[Live events map](https://jarvisss007.github.io/live-events-tracker/)** &middot; [code](https://github.com/jarvisss007/live-events-tracker) | Earthquakes (USGS) and the ISS on a live map, with a self-learning seismic module. |

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

## Personal projects

- **[janani-english](https://github.com/jarvisss007/janani-english)**: an offline English-learning app I built for my mother, a Kannada speaker. No account, no API. [Open it](https://jarvisss007.github.io/janani-english/).
- **[panchatantra-storybook](https://github.com/jarvisss007/panchatantra-storybook)**: an illustrated, offline course in the Panchatantra: five books, 48 tales. [Open it](https://jarvisss007.github.io/panchatantra-storybook/).

<details>
<summary><b>Earlier coursework</b></summary>
<br>

- **[Investment-and-portfolio-project](https://github.com/jarvisss007/Investment-and-portfolio-project)**: a winning StockTrak portfolio (+109% in eight weeks), followed by the CAPM post-mortem that showed it was leverage (beta 7.5), not skill.
- **[Stock-analysis](https://github.com/jarvisss007/Stock-analysis)** and **[Option-analysis](https://github.com/jarvisss007/Option-analysis)**: early Python experiments in feature engineering, reinforcement learning and options Greeks.

</details>
