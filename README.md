# Data wrangling practice: pandas, SQL and PySpark

Practice notebooks for live data exercises and online coding tests: several structured files (CSV, XML, JSON, Parquet), questions to answer while you explain your method, and code and outputs handed in at the end. All the data is synthetic, generated for these exercises.

## What's in the folder, by stage

The notebooks keep their numbers (`01`…`08`), but they are grouped here by the stage they prepare. ★ marks the current priority.

**Stage 1 · Live coding test: one pandas question and one SQL question** ★

| File | What it is | Time |
|---|---|---|
| `08_hackerrank_live.ipynb` | ★ **Start here.** 23 pandas questions in HackerRank format (complete a function, exact columns and order) and 21 SQL questions written in **MySQL**, run locally with `mysql(...)`. Long questions (a business story, several steps) alternate with short ones (a precise list of requirements). Covers cleaning a Brazilian-format CSV, nested JSON pages, XML, non-perfect matches, as-of joins, features without leakage, top-N with ties, pivots, running totals, retention, gaps and islands, and rewriting a slow query | 8–10 h |
| `02_hackerrank_practice.ipynb` | 29 HackerRank-style problems with automatic tests (including large inputs with time limits). For this stage: the data problems 14, 18, 19, 28 and 29. The algorithmic ones (1–13, 15–17, 20–27) are foundations | 7–9 h |
| `07_sql_optimisation.ipynb` | 12 exercises, written in MySQL, on making SQL fast on a 400,000-row in-memory database: reading query plans, indexes (composite, functional, covering), sargable filters, aggregating before joins, correlated subqueries, join duplicates, `NOT IN` and `NULL`, top-N, keyset pagination, and a long-statement dashboard query | 3–4 h |

**Stage 2 · Practical skills hour (60 minutes in Jupyter, several files, explain as you go)**

| File | What it is | Time |
|---|---|---|
| `01_farmabem_exercises.ipynb` | 71 exercises on a pharmacy-chain dataset, from remembering the commands (Level 0) to interview level (Level 5): pandas, SQL (in MySQL), data quality, XML/JSON, joins with imperfect matches, time series, features, APIs, SQL optimisation, code review, statistics, a small model, PySpark. Level 6, at the end, is an extra: Parquet and a full modelling workflow (train/test, cross-validation, random forest, leakage) | 9–14 h over several days |
| `03_mock_interview_60min.ipynb` | A full 60-minute mock on a different dataset (deliveries), with no checks, like the real thing | 1 h + 30 min review |
| `04_real_apis.ipynb` | **Real public APIs** (needs internet): Brazilian holidays (BrasilAPI), geocoding and historical weather (Open-Meteo), and GitHub with pagination and rate limits. Enriches FarmaBem with real data | 2–3 h |

**Foundations and extras**

| File | What it is | Time |
|---|---|---|
| `06_data_structures.ipynb` | 20 problems on data structures, from building each one to using it under a time limit: stacks, queues, hash maps, linked lists, trees and BSTs, heaps, graphs (BFS, topological sort, Dijkstra), tries, union-find | 6–8 h |
| `05_pyspark_track.ipynb` | **Optional.** 20 exercises redoing FarmaBem in PySpark: reading with schemas, the 9 cleaning rules, nested JSON and XML, broadcast and anti joins, pivot, window functions, Spark SQL, plans, caching, Parquet partitions, UDFs, and a short case. Results match the pandas answers | 4–5 h |

| Folder | |
|---|---|
| `solutions/` | Solutions with **explanations** for every notebook. Each exercise also has them inside the exercise notebook, behind "📘 Solution". Open only after trying. |
| `data/`, `mock_data/` | The files the notebooks read |

In the exercise notebooks, the hint, the expected answer and the full solution of each exercise are **hidden behind** "💡 Hint", "✅ Check your answer" and "📘 Solution: code and explanation". Click them only when you need them.

## Setup

You need Python and JupyterLab; Spark is optional.

**On macOS** (Python from Homebrew), `pip install` outside a virtual environment fails with `externally-managed-environment`. Create one inside this folder, once:

```bash
cd practical_skills_practice
python3 -m venv .venv
source .venv/bin/activate          # the prompt now starts with (.venv)
python -m pip install --upgrade pip
python -m pip install pandas numpy lxml jupyter matplotlib scikit-learn pyarrow requests duckdb sqlglot
jupyter lab                        # start with 08_hackerrank_live.ipynb
```

Every time you open a new Terminal, run `source .venv/bin/activate` again before `jupyter lab`. Inside the environment, `python` and `pip` work without the 3.

**PySpark (optional backup):** `brew install openjdk@17`, follow the `brew` message to link it (or `export JAVA_HOME=$(brew --prefix openjdk@17)`), then `python -m pip install pyspark` with the environment active.

Check the environment with this cell:

```python
import pandas, numpy, lxml, sklearn, matplotlib, pyarrow, sqlite3, duckdb, sqlglot
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate(); print(spark.version, pandas.__version__)
```

To send code **and outputs** at the end: run the notebook top to bottom (Kernel → Restart Kernel and Run All Cells), then
`jupyter nbconvert --to html 01_farmabem_exercises.ipynb` and attach the `.ipynb` and the `.html`.

## Suggested order

Stage 1 comes first. `estudo/study_checklist.html` has the same order as a checklist with links.

| Order | Stage | Do |
|---|---|---|
| 1 | ★ 1 · pandas question | `08` P1–P23. Long ones 25–30 minutes, short ones 10–15, explaining out loud in English |
| 2 | ★ 1 · SQL question | `08` S1–S21, in MySQL |
| 3 | ★ 1 · more of the same | `02` data problems 14, 18, 19, 28, 29 (write the SQL ones again in MySQL), then `07_sql_optimisation` |
| 4 | ★ 1 · simulate | One pandas and one SQL question you haven't seen, 30 minutes each, talking the whole time |
| 5 | 2 · data exploration and quality | `01` 1.1–1.8, 2.1–2.6, and 4.8 (analysing existing code) |
| 6 | 2 · joins and non-perfect matches | `01` 1.6, 2.3, 2.6, 3.1, then 4.4, 4.5, 4.9 |
| 7 | 2 · features and APIs | `01` 4.6, 4.10, then `04_real_apis` |
| 8 | 2 · SQL optimisation | `01` 4.7 |
| 9 | 2 · simulate | `03_mock_interview_60min`, timed; `01` 5.1 and 5.4; hand-in check (restart, run all, `nbconvert`) |
| 10 | Foundations | `01` Level 0, 3.2–3.15, 4.1–4.3; `02` algorithmic problems; `06_data_structures` |
| Optional | Extras | `01` 4.11, 4.12, 5.2, 5.3, 5.5, Level 6; `05_pyspark_track` |

Time yourself and **speak in English** as you work: both stages are live.

## What could be asked, and where it is practised

★ marks the priority areas. Stage 1 practice (`08_hackerrank_live`) is listed with a P or S number.

| Topic | Exercises |
|---|---|
| ★ Reading CSV, JSON, JSON Lines, XML, API-style nested JSON | 1.1–1.8, M1; P1, P4, P7 |
| Remembering pandas basics (select, filter, sort, new columns) | 0.1–0.8 |
| Remembering SQL basics (SELECT, WHERE, GROUP BY, HAVING) | 0.9–0.12 |
| ★ Data exploration and profiling | 2.1, 2.2, M1 |
| ★ Data quality: duplicates, types, formats, missing values, outliers, inconsistencies between files | 2.2–2.6, 2.2b, M1–M2; P1, P3, P22 |
| ★ Joining several DataFrames safely (`validate`, row counts) | 1.6, 2.3, 2.6, 3.1, 3.2, 4.5, M3; P2, P6, P7 |
| ★ Non-perfect matches (normalising, fuzzy matching, nearest-time joins) | 4.4, 4.9, M5; P11, P14, S20 |
| groupby, pivot, melt, ranking, shares | 3.1–3.5, 3.13; P5, P8, P9, P12, P13, P20, P21; S9, S10 |
| SQL joins, CTEs, window functions (ROW_NUMBER, LAG, running totals), CASE, anti-joins | 3.6–3.12, M4; S1–S19 |
| Time series: monthly growth, weekdays, resampling, rolling windows, interval joins | 3.14, 4.1–4.3; P15–P17, P23; S12–S14 |
| Text and regular expressions | 3.15, HackerRank 15; P10, P19; S2, S5 |
| ★ Feature engineering without leakage | 4.6, M7, HackerRank 29; P18 |
| ★ Working with APIs (pagination, retries, caching, JSON) | 1.8, 4.10 (simulated); A1–C2 in `04_real_apis` (real) |
| ★ Optimising SQL queries and reading query plans | 4.7; `07_sql_optimisation` 1–12; S21 |
| ★ Analysing and fixing existing code | 4.8 |
| Performance and scale: vectorising, chunks, memory, PySpark, shuffles | 2.7, 4.12, 5.2, 5.5; `05_pyspark_track` S5 |
| PySpark from reading to windows and Spark SQL | `05_pyspark_track` S0–S6 |
| Data structures: stack, queue, hash map, linked list, tree/BST, heap, graph, trie, union-find | `06_data_structures` 1–20 |
| Statistics (bootstrap confidence interval) | 4.11, 6.11 |
| A simple model with a proper baseline and metric | 5.3, 6.7 |
| Parquet: column and row filters, partitioned datasets, one loader for every format | 6.1–6.3 |
| Train/test split by hand, KFold vs StratifiedKFold, random forest, tuning with GridSearchCV | 6.4–6.8 |
| Spotting target leakage | 4.6, 6.9 |
| Turning scores into a decision (threshold, precision, recall, lift) | 6.10 |
| Probability (binomial) | 6.11 |
| Explaining the method and writing a recommendation | 5.1, M8 |
| Charts and sending outputs | 5.4, M8 |
| Algorithms and data structures (HackerRank) | HackerRank 1–13, 15–17, 20–27 |
| ★ MySQL syntax (the dialect of online SQL tests) | S1–S21; table in the introduction of `08` |

## Quick reference: the same thing in pandas, SQL and PySpark

| Task | pandas | SQL | PySpark |
|---|---|---|---|
| Filter | `df[(df.a > 1) & (df.b == "x")]` | `WHERE a > 1 AND b = 'x'` | `df.filter((F.col("a") > 1) & (F.col("b") == "x"))` |
| New column | `df.assign(c=df.a * 2)` | `SELECT a * 2 AS c` | `df.withColumn("c", F.col("a") * 2)` |
| If / else | `np.where(cond, x, y)` | `CASE WHEN cond THEN x ELSE y END` | `F.when(cond, x).otherwise(y)` |
| Group | `df.groupby("k").agg(t=("v", "sum"))` | `SELECT k, SUM(v) AS t ... GROUP BY k` | `df.groupBy("k").agg(F.sum("v").alias("t"))` |
| Filter groups | `.query("t > 10")` after agg | `HAVING SUM(v) > 10` | `.filter("t > 10")` after agg |
| Join | `a.merge(b, on="k", how="left", validate="many_to_one")` | `a LEFT JOIN b ON a.k = b.k` | `a.join(b, "k", "left")` |
| Anti-join | `a[~a.k.isin(b.k)]` | `WHERE NOT EXISTS (...)` | `a.join(b, "k", "left_anti")` |
| Rank in group | `df.groupby("g").v.rank(ascending=False)` | `ROW_NUMBER() OVER (PARTITION BY g ORDER BY v DESC)` | `F.row_number().over(Window.partitionBy("g").orderBy(F.desc("v")))` |
| Previous row | `df.groupby("g").v.shift()` | `LAG(v) OVER (PARTITION BY g ORDER BY t)` | `F.lag("v").over(w)` |
| Group total on each row | `df.groupby("g").v.transform("sum")` | `SUM(v) OVER (PARTITION BY g)` | `F.sum("v").over(Window.partitionBy("g"))` |
| Pivot | `df.pivot_table(index="r", columns="c", values="v", aggfunc="sum")` | `SUM(CASE WHEN c = 'x' THEN v END)` per column | `df.groupBy("r").pivot("c").sum("v")` |
| Dates | `pd.to_datetime(s, format=...)`, `.dt.to_period("M")` | MySQL `DATE_FORMAT(d, '%Y-%m')`, `DATEDIFF` | `F.to_date`, `F.date_format(..., "yyyy-MM")` |
| Missing | `isna()`, `fillna()` | `IS NULL`, `COALESCE` | `F.col(c).isNull()`, `fillna`, `F.coalesce` |
| Read files | `read_csv`, `json_normalize`, `read_json(lines=True)`, `read_xml` | `pd.read_sql(query, con)` | `spark.read.csv/json/parquet` |
