# Proposed GitHub changes (nothing here has been applied)

Written 2026-12-29 on branch `profile-refresh`. Every item below goes live the moment it is made, so each one is listed with the exact step and can be approved or skipped on its own. The README and site rewrites are separate: they sit on the `profile-refresh` branches and go live only when merged (steps at the end).

State checked today with `gh`: 25 public repositories. All six current pins are trading or quant work.

This file is on a branch of a public repository, so it is readable by anyone who looks at the branch. It holds only what is already visible on the profile.

---

## 1. Pinned repositories

Pins can only be changed in the browser: open `github.com/jarvisss007`, click **Customize your pins**, tick the six below, drag them into this order, save.

| # | Pin | Why |
|---|---|---|
| 1 | `retrieval-eval-lab` | The question every team building search or RAG has to answer (which retriever to ship), answered with a frozen holdout and an honest negative on the reranker. Strongest piece for AI engineer roles. |
| 2 | `dispatch-desk` | Forward deployed work a stranger can open: built inside a real office, read-only by design, live demo, 33 tests. |
| 3 | `agent-verification-lab` | Reliability engineering around LLM agents, with 133 tests and its own open defects listed. |
| 4 | `signal-audit` | Agents doing real work under rules enforced in code, plus a hosted MCP server anyone can connect to. |
| 5 | `backtest-overfitting` | A published Python package (PyPI) and the bridge to finance and risk roles: it is model validation. |
| 6 | `regime-monte-carlo` | The strongest paper for risk analyst roles: VaR and expected-shortfall backtesting across 2008 and COVID. |

Unpinned by this: `dc-ml-trading`, `Investment-and-portfolio-project`, `crypto-microstructure`, `jarvisss007.github.io`. The site does not need a pin because the profile already links it as the website. If you would rather show financial modelling than a second research piece in slot 6, `scheme-dpr` is the alternative.

## 2. Profile bio

Current: "AI engineer & quantitative finance researcher — M.S. Finance (UCR). Honest backtests: walk-forward, real costs, significance tests before believing any edge."

Proposed (154 characters, limit is 160):

> AI engineer / forward deployed engineer. Only engineer inside a freight carrier. Retrieval evals, checks around LLM agents, reproducible finance research.

Change it at `github.com/settings/profile`. The `gh` token on this Mac has no `user` scope, so there is no one-line command for it.

## 3. Descriptions and topics

Each block is one command. Run only the ones you approve.

**`know-your-mla`** has two typos in its description ("023 election", "cses") and no topics.

```bash
gh repo edit jarvisss007/know-your-mla --description "What each of Karnataka's 224 MLAs declared in their 2023 election affidavit: wealth, debts and criminal cases." --add-topic civic-tech,open-data,karnataka,india,elections
```

**`retrieval-eval-lab`** has no topics, so it does not show up in topic searches.

```bash
gh repo edit jarvisss007/retrieval-eval-lab --add-topic information-retrieval,rag,evaluation,bm25,reranking,embeddings,pre-registration,python
```

**`risk-gate`**: plainer wording, without "cannot talk their way around" and "every desk reads".

```bash
gh repo edit jarvisss007/risk-gate --description "A risk rule for AI agents, enforced in code: one halt file every agent must read before it writes, rules set in advance, a reviewer agent at the gate."
```

**`signal-audit`** does not mention the MCP server or the hosted copy, and has no website link.

```bash
gh repo edit jarvisss007/signal-audit --description "A trading indicator tested by AI agents under rules enforced in code: pre-registration, a reviewer agent, a placebo gate, a one-shot holdout, a hash-chained ledger. Ends in an honest null. CLI and hosted MCP server." --homepage "https://signal-audit.onrender.com" --add-topic mcp,model-context-protocol
```

**`jarvisss007.github.io`** still describes the old site. Run this only after the site branch is merged.

```bash
gh repo edit jarvisss007/jarvisss007.github.io --description "Portfolio: AI engineering and forward deployed work, live demos, and reproducible quantitative finance research."
```

**`regime-monte-carlo`** describes an early version of the repo and never mentions the paper.

```bash
gh repo edit jarvisss007/regime-monte-carlo --description "Do hidden Markov regimes add out-of-sample value? Student-t HMM, GARCH-t and MS-GARCH from scratch; VaR/ES backtests over 5,600 to 8,900 out-of-sample days. Working paper and code."
```

**`retail-ltv`** has no topics. Its verdict is still pending, so it is not in the profile README yet; add it there when the holdout has been run.

```bash
gh repo edit jarvisss007/retail-ltv --add-topic customer-lifetime-value,churn-prediction,lightgbm,machine-learning,pre-registration,python
```

**`scheme-dpr`** is fine. **`agent-verification-lab`**, **`dispatch-desk`**, **`backtest-overfitting`**, **`strategy-lab`**, **`dc-ml-trading`**, **`insider-radar`**, **`crypto-microstructure`**, **`live-events-tracker`**, **`janani-english`** and **`panchatantra-storybook`** need no change.

**`SPACE-PRODUCT`** and **`highway-plaza-ranebennur`** have no topics; see the next section before touching them.

## 4. Public repositories that weaken the profile

A recruiter who opens the repository list sees all 25. These are the ones that pull against the AI engineer story. None of this has been done.

| Repo | What a visitor sees | Recommendation | Catch |
|---|---|---|---|
| `METAL-MATRICS` | All-caps name, description "Website for the business". It is the site for a raised-floor and ceiling company. | Move it off this account: transfer it to a GitHub account or organization for that business. | It serves a live GitHub Pages site. Making it private would take the site down on a free plan, and a transfer changes the site's address. Do not archive or hide it until the site has a new home. |
| `know-your-mla` | A political accountability site about named Karnataka MLAs, hosted under your personal name. | Transfer it to its own organization (its README already calls it an independent publication). At minimum fix the typos in section 3. | Same as above: it serves a live Pages site (336 MB repo), so private would take it down and a transfer changes its address. |
| `SPACE-PRODUCT` | Odd all-caps name for what is actually "Golapada", 50+ astronomy labs. | Rename to `golapada` and shorten the description to one sentence. | A rename moves the Pages address to `/golapada/`. The old address would 404, including the link on any page that already points to it. |
| `Stock-analysis` | 2024 experiments: a file named `0.py`, a committed model zip, two UI files. | Make private. The newer repos show the same skills with tests and results. | The profile README and the site link to it under "earlier work". Remove those two links first (one line each) or they will 404. |
| `Option-analysis` | 2024 experiments with committed CSVs and pickled models. | Make private, same reasoning. | Same two links to remove first. |
| `Investment-and-portfolio-project` | A coursework post-mortem with a clunky name. Honest and readable. | Keep public, unpin (section 1). Optional: archive it so it is marked as finished work. | None. |
| `highway-plaza-ranebennur` | A feasibility study for a highway rest stop in Karnataka. | Your call. It supports finance roles (financial models) but is unrelated to AI work. Keep it, or make it private. | `scheme-dpr` uses a highway kiosk as its test case; nothing links to this repo by name. |

Commands, for the ones you approve:

```bash
gh repo edit jarvisss007/Stock-analysis --visibility private --accept-visibility-change-consequences
```

```bash
gh repo edit jarvisss007/Option-analysis --visibility private --accept-visibility-change-consequences
```

```bash
gh repo archive jarvisss007/Investment-and-portfolio-project --yes
```

Transfers and the `SPACE-PRODUCT` rename are done in each repository's **Settings → General → Danger Zone**.

## Making the two branches live

Profile README:

```bash
cd ~/jarvisss007 && git checkout main && git merge --ff-only profile-refresh && git push origin main
```

Portfolio site (GitHub Pages rebuilds from `main` within a minute or two):

```bash
cd ~/jarvisss007.github.io && git checkout main && git merge --ff-only profile-refresh && git push origin main
```

`PROPOSED_GITHUB_CHANGES.md` would then sit on `main` of the public profile repository. Delete it from the branch before merging if you do not want that:

```bash
cd ~/jarvisss007 && git checkout profile-refresh && git rm PROPOSED_GITHUB_CHANGES.md && git commit -m "Remove proposal before merge"
```
