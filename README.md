# Prática de dados: pandas, SQL e PySpark

*Português primeiro; [English below](#english).*

Notebooks para praticar exercícios de dados ao vivo e testes de código online: vários arquivos estruturados (CSV, XML, JSON, Parquet), perguntas para responder enquanto explica o método, e código e saídas entregues no fim. Todos os dados são sintéticos, gerados para estes exercícios.

## O que tem na pasta, em ordem de prioridade

Os notebooks mantêm os números do arquivo (`01`…`08`), mas aqui aparecem na ordem em que vale estudar, com os mesmos temas juntos. ★ marca a prioridade atual.

**1 · Teste de código ao vivo: uma questão de pandas e uma de SQL** ★

| Arquivo | O que é | Tempo |
|---|---|---|
| `08_hackerrank_live.ipynb` | ★ **Comece aqui.** 23 questões de pandas no formato do HackerRank (completar uma função, colunas e ordem exatas) e 21 de SQL escritas em **MySQL**, rodadas localmente com `mysql(...)`. Questões longas (uma história de negócio, vários passos) se alternam com curtas (uma lista precisa de requisitos). Cobre limpeza de CSV em formato brasileiro, páginas de JSON aninhado, XML, correspondências imperfeitas, joins "as-of", features sem vazamento, top-N com empates, pivôs, totais acumulados, retenção, gaps and islands e reescrever uma consulta lenta | 8–10 h |
| `02_hackerrank_practice.ipynb` | 29 problemas no estilo do HackerRank com testes automáticos (inclusive entradas grandes com limite de tempo). Para o teste ao vivo: os problemas de dados 14, 18, 19, 28 e 29. Os algorítmicos (1–13, 15–17, 20–27) são base | 7–9 h |
| `01_farmabem_exercises.ipynb` | 71 exercícios sobre uma rede de farmácias, do lembrar os comandos (nível 0) ao nível de entrevista (nível 5): pandas, SQL (em MySQL), qualidade de dados, XML/JSON, joins com correspondências imperfeitas, séries temporais, features, APIs, otimização de SQL, revisão de código, estatística, um modelo pequeno e PySpark. O nível 6, no fim, é extra: Parquet e um fluxo completo de modelagem. Serve também para a etapa 2 | 9–14 h, em vários dias |
| `07_sql_optimisation.ipynb` | 12 exercícios, em MySQL, para deixar SQL rápido num banco em memória de 400 mil linhas: ler planos de consulta, índices (compostos, funcionais, de cobertura), filtros sargable, agregar antes de juntar, subconsultas correlacionadas, duplicação em joins, `NOT IN` e `NULL`, top-N, paginação por chave e uma consulta de painel de enunciado longo | 3–4 h |

**2 · Hora de habilidades práticas: 60 minutos no Jupyter, vários arquivos, explicando enquanto faz**

| Arquivo | O que é | Tempo |
|---|---|---|
| `03_mock_interview_60min.ipynb` | Um simulado completo de 60 minutos com outra base (entregas), sem verificações, como na prova | 1 h + 30 min de revisão |
| `04_real_apis.ipynb` | **APIs públicas reais** (precisa de internet): feriados brasileiros (BrasilAPI), geocodificação e clima histórico (Open-Meteo) e GitHub com paginação e limite de requisições. Enriquece a FarmaBem com dados reais | 2–3 h |

**3 · Base e extras**

| Arquivo | O que é | Tempo |
|---|---|---|
| `06_data_structures.ipynb` | 20 problemas de estruturas de dados, de construir cada uma a usá-la com limite de tempo: pilhas, filas, hash maps, listas ligadas, árvores e BSTs, heaps, grafos (BFS, ordenação topológica, Dijkstra), tries, union-find | 6–8 h |
| `05_pyspark_track.ipynb` | **Opcional.** 20 exercícios e um case curto refazendo a FarmaBem em PySpark: leitura com schema, as 9 regras de limpeza, JSON aninhado e XML, joins broadcast e anti, pivot, funções de janela, Spark SQL, planos, cache, partições em Parquet e UDFs. Os resultados batem com as respostas em pandas | 4–5 h |

| Pasta | |
|---|---|
| `solutions/` | Soluções **explicadas** de todos os notebooks. Cada exercício também tem a sua dentro do próprio notebook, atrás de "📘 Solution". Abra só depois de tentar. |
| `data/`, `mock_data/` | Os arquivos que os notebooks leem |

Nos notebooks de exercício, a dica, a resposta esperada e a solução completa de cada exercício ficam **escondidas** atrás de "💡 Hint", "✅ Check your answer" e "📘 Solution: code and explanation". Clique só quando precisar.

## Preparar o ambiente

Você precisa de Python e JupyterLab; o Spark é opcional.

**No macOS** (Python do Homebrew), `pip install` fora de um ambiente virtual falha com `externally-managed-environment`. Crie um dentro desta pasta, uma vez:

```bash
cd practical_skills_practice
python3 -m venv .venv
source .venv/bin/activate          # o prompt passa a começar com (.venv)
python -m pip install --upgrade pip
python -m pip install pandas numpy lxml jupyter matplotlib scikit-learn pyarrow requests duckdb sqlglot
jupyter lab                        # comece pelo 08_hackerrank_live.ipynb
```

Sempre que abrir um Terminal novo, rode `source .venv/bin/activate` de novo antes do `jupyter lab`. Dentro do ambiente, `python` e `pip` funcionam sem o 3.

**PySpark (opcional):** `brew install openjdk@17`, siga a mensagem do `brew` para fazer o link (ou `export JAVA_HOME=$(brew --prefix openjdk@17)`) e rode `python -m pip install pyspark` com o ambiente ativo.

Confira o ambiente com esta célula:

```python
import pandas, numpy, lxml, sklearn, matplotlib, pyarrow, duckdb, sqlglot
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate(); print(spark.version, pandas.__version__)
```

Para entregar código **e saídas** no fim: rode o notebook de cima a baixo (Kernel → Restart Kernel and Run All Cells) e depois
`jupyter nbconvert --to html 01_farmabem_exercises.ipynb`; anexe o `.ipynb` e o `.html`.

## Ordem sugerida

| Ordem | Etapa | Faça |
|---|---|---|
| 1 | ★ 1 · questão de pandas | `08` P1–P23. Longas em 25–30 minutos, curtas em 10–15, explicando em voz alta em inglês |
| 2 | ★ 1 · questão de SQL | `08` S1–S21, em MySQL |
| 3 | ★ 1 · mais do mesmo | `02`: problemas de dados 14, 18, 19, 28 e 29 (reescreva os de SQL em MySQL) |
| 4 | ★ 1 · pandas e SQL de base | `01` nível 0 e 3.1–3.15 |
| 5 | ★ 1 · SQL rápido | `07_sql_optimisation` e `01` 4.7 |
| 6 | ★ 1 · simular | Uma questão de pandas e uma de SQL que você não viu, 30 minutos cada, falando o tempo todo |
| 7 | 2 · exploração e qualidade de dados | `01` 1.1–1.8, 2.1–2.6 e 4.8 (analisar código existente) |
| 8 | 2 · joins e correspondências imperfeitas | `01` 1.6, 2.3, 2.6, 3.1, depois 4.4, 4.5, 4.9 |
| 9 | 2 · features e APIs | `01` 4.6, 4.10, depois `04_real_apis` |
| 10 | 2 · simular | `03_mock_interview_60min` cronometrado; `01` 5.1 e 5.4; teste de entrega (reiniciar, rodar tudo, `nbconvert`) |
| 11 | Base | `01` 4.1–4.3; `02` problemas algorítmicos; `06_data_structures` |
| Opcional | Extras | `01` 4.11, 4.12, 5.2, 5.3, 5.5, nível 6; `05_pyspark_track` |

Cronometre e **fale em inglês** enquanto trabalha: as duas etapas são ao vivo.

## O que pode cair e onde se pratica

★ marca as áreas prioritárias. A prática da etapa 1 (`08_hackerrank_live`) aparece com número P ou S.

| Tema | Exercícios |
|---|---|
| ★ Ler CSV, JSON, JSON Lines, XML e JSON aninhado de API | 1.1–1.8, M1; P1, P4, P7 |
| Lembrar o básico de pandas (selecionar, filtrar, ordenar, criar colunas) | 0.1–0.8 |
| Lembrar o básico de SQL (SELECT, WHERE, GROUP BY, HAVING) | 0.9–0.12 |
| ★ Explorar e perfilar os dados | 2.1, 2.2, M1 |
| ★ Qualidade de dados: duplicados, tipos, formatos, faltantes, outliers, inconsistências entre arquivos | 2.2–2.6, 2.2b, M1–M2; P1, P3, P22 |
| ★ Juntar vários DataFrames com segurança (`validate`, contagem de linhas) | 1.6, 2.3, 2.6, 3.1, 3.2, 4.5, M3; P2, P6, P7 |
| ★ Correspondências imperfeitas (normalizar, fuzzy matching, join pelo tempo mais próximo) | 4.4, 4.9, M5; P11, P14, S20 |
| groupby, pivot, melt, ranking, participações | 3.1–3.5, 3.13; P5, P8, P9, P12, P13, P20, P21; S9, S10 |
| Joins em SQL, CTEs, funções de janela (ROW_NUMBER, LAG, totais acumulados), CASE, anti-joins | 3.6–3.12, M4; S1–S19 |
| Séries temporais: crescimento mensal, dias da semana, resample, janelas móveis, joins por intervalo | 3.14, 4.1–4.3; P15–P17, P23; S12–S14 |
| Texto e expressões regulares | 3.15, HackerRank 15; P10, P19; S2, S5 |
| ★ Feature engineering sem vazamento | 4.6, M7, HackerRank 29; P18 |
| ★ Trabalhar com APIs (paginação, novas tentativas, cache, JSON) | 1.8, 4.10 (simuladas); A1–C2 no `04_real_apis` (reais) |
| ★ Otimizar consultas SQL e ler planos de consulta | 4.7; `07_sql_optimisation` 1–12; S21 |
| ★ Analisar e corrigir código existente | 4.8 |
| Desempenho e escala: vetorizar, chunks, memória, PySpark, shuffles | 2.7, 4.12, 5.2, 5.5; `05_pyspark_track` S5 |
| PySpark da leitura às janelas e ao Spark SQL | `05_pyspark_track` S0–S6 |
| Estruturas de dados: pilha, fila, hash map, lista ligada, árvore/BST, heap, grafo, trie, union-find | `06_data_structures` 1–20 |
| Estatística (intervalo de confiança por bootstrap) | 4.11, 6.11 |
| Um modelo simples com baseline e métrica adequados | 5.3, 6.7 |
| Parquet: filtros de coluna e linha, datasets particionados, um leitor para todos os formatos | 6.1–6.3 |
| Divisão treino/teste à mão, KFold vs StratifiedKFold, random forest, ajuste com GridSearchCV | 6.4–6.8 |
| Identificar vazamento do alvo | 4.6, 6.9 |
| Transformar scores em decisão (limite, precisão, recall, lift) | 6.10 |
| Probabilidade (binomial) | 6.11 |
| Explicar o método e escrever uma recomendação | 5.1, M8 |
| Gráficos e entrega das saídas | 5.4, M8 |
| Algoritmos e estruturas de dados (HackerRank) | HackerRank 1–13, 15–17, 20–27 |
| ★ Sintaxe do MySQL (o dialeto dos testes de SQL online) | S1–S21; tabela na introdução do `08` |

## Referência rápida: a mesma coisa em pandas, SQL e PySpark

| Tarefa | pandas | SQL | PySpark |
|---|---|---|---|
| Filtrar | `df[(df.a > 1) & (df.b == "x")]` | `WHERE a > 1 AND b = 'x'` | `df.filter((F.col("a") > 1) & (F.col("b") == "x"))` |
| Nova coluna | `df.assign(c=df.a * 2)` | `SELECT a * 2 AS c` | `df.withColumn("c", F.col("a") * 2)` |
| Se / senão | `np.where(cond, x, y)` | `CASE WHEN cond THEN x ELSE y END` | `F.when(cond, x).otherwise(y)` |
| Agrupar | `df.groupby("k").agg(t=("v", "sum"))` | `SELECT k, SUM(v) AS t ... GROUP BY k` | `df.groupBy("k").agg(F.sum("v").alias("t"))` |
| Filtrar grupos | `.query("t > 10")` depois do agg | `HAVING SUM(v) > 10` | `.filter("t > 10")` depois do agg |
| Juntar | `a.merge(b, on="k", how="left", validate="many_to_one")` | `a LEFT JOIN b ON a.k = b.k` | `a.join(b, "k", "left")` |
| Anti-join | `a[~a.k.isin(b.k)]` | `WHERE NOT EXISTS (...)` | `a.join(b, "k", "left_anti")` |
| Posição no grupo | `df.groupby("g").v.rank(ascending=False)` | `ROW_NUMBER() OVER (PARTITION BY g ORDER BY v DESC)` | `F.row_number().over(Window.partitionBy("g").orderBy(F.desc("v")))` |
| Linha anterior | `df.groupby("g").v.shift()` | `LAG(v) OVER (PARTITION BY g ORDER BY t)` | `F.lag("v").over(w)` |
| Total do grupo em cada linha | `df.groupby("g").v.transform("sum")` | `SUM(v) OVER (PARTITION BY g)` | `F.sum("v").over(Window.partitionBy("g"))` |
| Pivotar | `df.pivot_table(index="r", columns="c", values="v", aggfunc="sum")` | `SUM(CASE WHEN c = 'x' THEN v END)` por coluna | `df.groupBy("r").pivot("c").sum("v")` |
| Datas | `pd.to_datetime(s, format=...)`, `.dt.to_period("M")` | MySQL `DATE_FORMAT(d, '%Y-%m')`, `DATEDIFF` | `F.to_date`, `F.date_format(..., "yyyy-MM")` |
| Faltantes | `isna()`, `fillna()` | `IS NULL`, `COALESCE` | `F.col(c).isNull()`, `fillna`, `F.coalesce` |
| Ler arquivos | `read_csv`, `json_normalize`, `read_json(lines=True)`, `read_xml` | `pd.read_sql(query, con)` | `spark.read.csv/json/parquet` |

---

<a id="english"></a>

# Data practice: pandas, SQL and PySpark

Practice notebooks for live data exercises and online coding tests: several structured files (CSV, XML, JSON, Parquet), questions to answer while you explain your method, and code and outputs handed in at the end. All the data is synthetic, generated for these exercises.

## What's in the folder, in order of priority

The notebooks keep their file numbers (`01`…`08`), but here they are listed in the order worth studying, with the same subjects together. ★ marks the current priority.

**1 · Live coding test: one pandas question and one SQL question** ★

| File | What it is | Time |
|---|---|---|
| `08_hackerrank_live.ipynb` | ★ **Start here.** 23 pandas questions in HackerRank format (complete a function, exact columns and order) and 21 SQL questions written in **MySQL**, run locally with `mysql(...)`. Long questions (a business story, several steps) alternate with short ones (a precise list of requirements). Covers cleaning a Brazilian-format CSV, nested JSON pages, XML, non-perfect matches, as-of joins, features without leakage, top-N with ties, pivots, running totals, retention, gaps and islands, and rewriting a slow query | 8–10 h |
| `02_hackerrank_practice.ipynb` | 29 HackerRank-style problems with automatic tests (including large inputs with time limits). For the live test: the data problems 14, 18, 19, 28 and 29. The algorithmic ones (1–13, 15–17, 20–27) are foundations | 7–9 h |
| `01_farmabem_exercises.ipynb` | 71 exercises on a pharmacy-chain dataset, from remembering the commands (Level 0) to interview level (Level 5): pandas, SQL (in MySQL), data quality, XML/JSON, joins with imperfect matches, time series, features, APIs, SQL optimisation, code review, statistics, a small model, PySpark. Level 6, at the end, is an extra: Parquet and a full modelling workflow. Also used for stage 2 | 9–14 h over several days |
| `07_sql_optimisation.ipynb` | 12 exercises, written in MySQL, on making SQL fast on a 400,000-row in-memory database: reading query plans, indexes (composite, functional, covering), sargable filters, aggregating before joins, correlated subqueries, join duplicates, `NOT IN` and `NULL`, top-N, keyset pagination, and a long-statement dashboard query | 3–4 h |

**2 · Practical skills hour (60 minutes in Jupyter, several files, explain as you go)**

| File | What it is | Time |
|---|---|---|
| `03_mock_interview_60min.ipynb` | A full 60-minute mock on a different dataset (deliveries), with no checks, like the real thing | 1 h + 30 min review |
| `04_real_apis.ipynb` | **Real public APIs** (needs internet): Brazilian holidays (BrasilAPI), geocoding and historical weather (Open-Meteo), and GitHub with pagination and rate limits. Enriches FarmaBem with real data | 2–3 h |

**3 · Foundations and extras**

| File | What it is | Time |
|---|---|---|
| `06_data_structures.ipynb` | 20 problems on data structures, from building each one to using it under a time limit: stacks, queues, hash maps, linked lists, trees and BSTs, heaps, graphs (BFS, topological sort, Dijkstra), tries, union-find | 6–8 h |
| `05_pyspark_track.ipynb` | **Optional.** 20 exercises and a short case redoing FarmaBem in PySpark: reading with schemas, the 9 cleaning rules, nested JSON and XML, broadcast and anti joins, pivot, window functions, Spark SQL, plans, caching, Parquet partitions, UDFs. Results match the pandas answers | 4–5 h |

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

**PySpark (optional):** `brew install openjdk@17`, follow the `brew` message to link it (or `export JAVA_HOME=$(brew --prefix openjdk@17)`), then `python -m pip install pyspark` with the environment active.

Check the environment with this cell:

```python
import pandas, numpy, lxml, sklearn, matplotlib, pyarrow, duckdb, sqlglot
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate(); print(spark.version, pandas.__version__)
```

To send code **and outputs** at the end: run the notebook top to bottom (Kernel → Restart Kernel and Run All Cells), then
`jupyter nbconvert --to html 01_farmabem_exercises.ipynb` and attach the `.ipynb` and the `.html`.

## Suggested order

| Order | Stage | Do |
|---|---|---|
| 1 | ★ 1 · pandas question | `08` P1–P23. Long ones 25–30 minutes, short ones 10–15, explaining out loud in English |
| 2 | ★ 1 · SQL question | `08` S1–S21, in MySQL |
| 3 | ★ 1 · more of the same | `02` data problems 14, 18, 19, 28, 29 (write the SQL ones again in MySQL) |
| 4 | ★ 1 · pandas and SQL basics | `01` Level 0 and 3.1–3.15 |
| 5 | ★ 1 · fast SQL | `07_sql_optimisation` and `01` 4.7 |
| 6 | ★ 1 · simulate | One pandas and one SQL question you haven't seen, 30 minutes each, talking the whole time |
| 7 | 2 · data exploration and quality | `01` 1.1–1.8, 2.1–2.6, and 4.8 (analysing existing code) |
| 8 | 2 · joins and non-perfect matches | `01` 1.6, 2.3, 2.6, 3.1, then 4.4, 4.5, 4.9 |
| 9 | 2 · features and APIs | `01` 4.6, 4.10, then `04_real_apis` |
| 10 | 2 · simulate | `03_mock_interview_60min`, timed; `01` 5.1 and 5.4; hand-in check (restart, run all, `nbconvert`) |
| 11 | Foundations | `01` 4.1–4.3; `02` algorithmic problems; `06_data_structures` |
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
