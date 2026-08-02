# Tuberculosis Burden vs. Population — Data Wrangling Project

A complete, end-to-end **data wrangling** project in Python: gathering two related
real-world datasets using two different methods, assessing them for quality and tidiness
issues, cleaning and merging them, storing raw and cleaned versions, and answering a
research question with exploratory data analysis and visualizations.

The project explores how a country's reported **tuberculosis (TB) case burden** relates to
its **population size**, and how the TB **incidence rate** (cases per 100,000 people) varies
across countries and changes over time.

---

## Table of Contents

- [Research Question](#research-question)
- [Datasets](#datasets)
- [Project Workflow](#project-workflow)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Requirements](#requirements)
- [Reflection & Next Steps](#reflection--next-steps)
- [License](#license)

---

## Research Question

> How does a country's reported tuberculosis case burden relate to its population size, and
> how does the TB incidence rate (cases per 100,000 people) vary across countries and change
> over time?

Raw TB counts are hard to compare because larger countries naturally report more cases. To
make a fair comparison the data is normalized by population into an **incidence rate**, which
reveals where the real per-capita burden lies.

---

## Datasets

Two related datasets are gathered using **two different data-gathering methods**. They share
the keys **`country`** and **`year`**, which allows them to be merged into a single
analysis-ready table.

| # | Dataset | Gathering method | Shape | Coverage |
|---|---------|------------------|-------|----------|
| 1 | **WHO Tuberculosis** | Programmatic download via `requests` | 7,240 × 60 | 219 countries, 1980–2013 |
| 2 | **World Population** | SQL query against a local SQLite database | 4,060 × 3 | 219 countries, 1995–2013 |

- **WHO TB** — annual reported new TB cases. The 56 case-count columns (e.g. `new_sp_m014`)
  encode three variables in their names: diagnosis **type** (`sp`/`sn`/`ep`/`rel`), **sex**
  (`m`/`f`), and **age group** (`014`, `1524`, …, `65`).
- **World Population** — annual mid-year population per country; the denominator used to
  compute incidence per 100,000.

> Original public source for both files: the `tidyverse/tidyr` project data
> (WHO Global Tuberculosis Report + world population estimates). The raw files are included
> in `data/` so the notebook runs without any download. See `datasets_links.txt` for the URLs.

---

## Project Workflow

1. **Gather** — download the WHO TB CSV programmatically; extract population from a SQLite
   database with a SQL `SELECT`. Save raw copies locally.
2. **Assess** — document **two quality** and **two tidiness** issues, each checked visually
   and programmatically:

   | Issue | Type | Pillar / Rule | Description |
   |-------|------|---------------|-------------|
   | Q1 | Quality | Completeness | ~81% of the 56 case cells are missing; 3,756 rows fully empty. |
   | Q2 | Quality | Consistency | Same countries spelled differently across sources (e.g. `Cote d'Ivoire` vs `Côte d'Ivoire`), breaking the join. |
   | T1 | Tidiness | Each variable a column | WHO headers encode `type`, `sex`, and `age_group`. |
   | T2 | Tidiness | Each observational unit a table | A country-year observation is split across two tables → merge required. |

3. **Clean** — melt the encoded headers into real columns, drop/repair missing values,
   standardize country names, remove unnecessary variables, and merge into one tidy table.
   Every fix is justified and validated. The final combined dataset has **6 variables**.
4. **Store** — keep both **raw** and **cleaned** versions as CSV and SQLite, with descriptive
   file names.
5. **Analyze (EDA)** — answer the research question with four interpreted visualizations.

---

## Key Findings

- **Raw TB counts scale almost mechanically with population** (strong positive log–log
  relationship), so raw counts are a poor basis for comparison.
- After normalizing to **cases per 100,000**, the heaviest per-capita burden falls on
  **smaller, lower-income countries**, not the most populous ones.
- Globally, reported incidence **rose then plateaued** across 1995–2013 — partly reflecting
  expanding WHO reporting coverage.
- TB burden concentrates in **working-age adults (25–44)** and is consistently
  **higher among men than women**.

---

## Repository Structure

```
.
├── Data_Wrangling_Project_Starter.ipynb   # Completed, executed notebook
├── data/
│   ├── raw_who_tb.csv                      # Raw dataset 1 (before cleaning)
│   ├── raw_population.csv                  # Raw dataset 2 (before cleaning)
│   ├── population.db                       # Raw SQLite store (source for SQL gathering)
│   ├── cleaned_tb_tidy.csv                 # Cleaned tidy TB data (type/sex/age long form)
│   ├── cleaned_tb_population.csv           # FINAL cleaned + merged analysis dataset
│   └── cleaned_data.db                     # Cleaned SQLite store (tb_population, tb_tidy)
├── datasets_links.txt                      # Data source URLs and file guide
└── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/tb-population-data-wrangling.git
   cd tb-population-data-wrangling
   ```
2. Install the requirements (see below).
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook Data_Wrangling_Project_Starter.ipynb
   ```
4. Run all cells (**Kernel → Restart & Run All**). The notebook downloads the WHO data
   programmatically, and **falls back to the bundled raw files in `data/` if offline**, so it
   always runs top-to-bottom without errors.

---

## Requirements

- Python 3.8+
- `pandas`, `numpy`, `matplotlib`, `requests` (plus the standard-library `sqlite3`)

Install with:
```bash
pip install pandas numpy matplotlib requests
```

---

## Reflection & Next Steps

With more time, the project would: reconcile country names against an ISO-3166 reference
table (rather than a hand-built mapping) so the join generalizes; investigate whether missing
case values mean "zero cases" or "not reported"; and enrich the analysis with GDP or
health-expenditure data — and TB mortality — to test whether economic factors predict
incidence and to move from case burden toward outcomes.

---

## License

Released under the MIT License. The underlying data belongs to its original providers
(World Health Organization and world population estimates distributed via `tidyverse/tidyr`).