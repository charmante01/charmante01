# Miras Saugambayev

Data Science & Business Analytics student in Almaty (KBTU / University of London). I build applied machine learning pipelines, careful offline evaluations, and browser-based data tools that run without heavy backend infrastructure.

---

### Selected Projects

| Project | What it does | Verified result / highlight | Links |
| :--- | :--- | :--- | :--- |
| **Wortzeit** | German vocabulary trainer with client-side ML review prioritization (`Python`, `JavaScript`) | `v3` piecewise-monotonic logistic model (`11.4 KB`) on 1.45M Duolingo traces: cuts `< 1 min` bias from `+14.05 pp` to `+0.73 pp` and catches **+25.2% relative** (`+6.36 pp`) more forgotten words in top-10 daily slots vs. due-order | [Live Demo](https://trywortzeit.netlify.app) · [Repo](https://github.com/charmante01/wortzeit) · [Report](https://github.com/charmante01/wortzeit/blob/main/evaluation/RESEARCH_REPORT.md) |
| **FlowSQL** | Visual SQL pipeline builder, debugger, and chart studio running DuckDB in the browser (`TypeScript`, `DuckDB`) | Traces row counts per node, flags duplicate join keys, exports reproducible DuckDB SQL & Python; verified by CI and live browser smoke checks | [Live Demo](https://flowsql.netlify.app/) · [Repo](https://github.com/charmante01/FlowSQL) |
| **Ripple** | Local graph-backed change-impact tracker built on Relate by Neo4j (`Python`, `Relate`, `Cytoscape.js`) | Maps sources, assumptions, decisions, and tasks; opens explained review queues automatically when upstream facts change | [Repo](https://github.com/charmante01/ripple) |
| **MDQ Card Classifier** | Positive-Unlabeled (PU) Bagging pipeline detecting hidden business activity on consumer cards (`Python`, `LightGBM`) | 30-bag PU ensemble with leakage-free per-bag WOE across 12.8M synthetic competition transactions; packaged as a tested CLI with pytest CI | [Repo](https://github.com/charmante01/mdq-card-classifier) |

---

### Also on GitHub

- **[kaspi-llm-evidence-test](https://github.com/charmante01/kaspi-llm-evidence-test)** — Paired-evidence evaluation checking whether an LLM distinguishes documented disclosure discrepancies from unverifiable claims (`Node.js`, CI-tested).
- **[loop-pp1](https://github.com/charmante01/loop-pp1)** — Browser-based C++17 practice trainer with automated problem-set validation and Netlify Functions runner (`JavaScript`, CI-tested).

---

### Core Stack

`Python` · `SQL / DuckDB` · `TypeScript / JavaScript` · `scikit-learn` · `LightGBM` · `pytest` · `GitHub Actions` · `Netlify`
