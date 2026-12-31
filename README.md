<a href="https://zaid-data.vercel.app/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/portrait-still.webp">
    <img src="assets/portrait.webp" width="100%" alt="The cold open of zaid-data.vercel.app: quick cuts through black-and-white engravings and paintings land on a portrait of Zaid Shaikh in dark sunglasses against a golden-orange sky, with the art drifting behind him.">
  </picture>
</a>

<a href="https://zaid-data.vercel.app/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.png">
    <img src="assets/hero.gif" width="100%" alt="Zaid Shaikh. Every pipeline I build ships with the number that decided it. Data Engineer · Seattle, WA · Full-time from December 2026 · MS CS, Northeastern, 4.0.">
  </picture>
</a>

[**Portfolio ↗**](https://zaid-data.vercel.app/) · [**Résumé ↗**](https://zaid-data.vercel.app/Zaid-Shaikh-Resume.pdf) · [**Email ↗**](mailto:zaid07sk@gmail.com) · [**LinkedIn ↗**](https://www.linkedin.com/in/zaidshaikhengineer/)

Data engineer who also builds AI products. MS Computer Science at Northeastern, December 2026, 4.0 GPA.
Open to full-time roles in data engineering and AI & product engineering from December 2026.

&nbsp;

## `01` &nbsp;Proof

A number on its own is a claim. Each of these says how it was taken.

| | |
|:--|:--|
| **0 lost** <br> `CONFIRMED MESSAGES` | Chatflow tells a sender "saved" only once Kafka has the message. Across 109 test runs, 104 of them with an injected failure, it lost **none of 1,050,990** confirmed messages. On real AWS servers it lost 0 of 144,734 over 10 runs, 8 with an injected failure. |
| **8 of 8** <br> `FAILURES RECOVERED` | I broke the crypto pipeline in eight ways, including three minutes without Kafka, and it recovered by itself each time. Trades missed along the way were fetched again by trade ID, leaving **0 of 26,063 missing** and 0 wrong candles. |
| **2 of 5** <br> `HYPOTHESES THE DATA COULD NOT ANSWER` | Written down before any transformation ran, then tested on Medicare payment records. I first published both as refuted. The dashboard now says this file can't answer them, and lists the correction. |

&nbsp;

## `02` &nbsp;Work

### [Chatflow](https://github.com/DiazSk/chatflow-messaging-system) &nbsp;·&nbsp; a chat backend that says "saved" only when it is

`BACKEND` · **0 of 1,050,990 confirmed messages lost · 109 test runs, a failure injected in 104**

My first version, on RabbitMQ and MySQL, told clients "saved" too early: killing the service that stored messages
under heavy load lost 463 to 13,900 of 240,000. I rebuilt it on Kafka, Cassandra and Redis, and the gateway now
replies only once Kafka has the message. The price is speed and memory: the new version stores fewer messages per
second and needs more RAM. Debezium moved 420,261 old messages from MySQL to Cassandra while the first version kept
running, and every one matched by count and checksum.

<details><summary><b>Architecture</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/chatflow-dark.png">
  <img src="assets/diagrams/chatflow.png" width="100%" alt="Chatflow architecture: chat clients send messages over WebSocket to two gateways, which write to Kafka (12 partitions, keyed by room) and reply success only once Kafka has the message. Three consumers read Kafka independently: fanout sends live messages back to both gateways through Redis Pub/Sub, history stores messages in Cassandra, and analytics keeps counts in Redis. A read API serves history and counts over HTTP.">
</picture>
</details>

`Java 21` `Kafka` `Cassandra` `Redis` `Debezium` `WebSockets` `Docker` `Terraform` `AWS EC2` `GitHub Actions`

### [Medicare Reimbursement Gap Analyzer](https://github.com/DiazSk/medicare-reimbursement-gap-analyzer) &nbsp;·&nbsp; lakehouse with in-browser SQL

`DATA ENGINEERING` · **48.5M records, 2020 to 2024 · monthly Databricks job for the newest year · no backend** · [live dashboard ↗](https://diazsk.github.io/medicare-reimbursement-gap-analyzer/)

One dashboard panel was **41% wrong while still looking plausible**: once rows are summed, a filter on single rows
can't be applied any more. Those filters now run when the tables are built, and 13 checks compare the dashboard's
answers with the published figures. Two of my first 13 data checks could never fail, because a `NULL` inside
`isin("F","O",None)` makes the condition `NULL` for every row. Now 25 checks run before the marts, each with a test
that proves it can fail. DuckDB-WASM reads summary tables in the browser over HTTP range requests. 358 automated tests.

<details><summary><b>Architecture</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/medicare-dark.png">
  <img src="assets/diagrams/medicare.png" width="100%" alt="Medicare medallion: five yearly CMS files, 48,531,184 records, move from Bronze (Delta, one partition per year) to Silver (typed, exact decimals), Gold (star schema with a history of 1.5M providers, and 25 checks that run before the marts), five marts with a yearly trend, and through parity checks to Parquet summary tables served by DuckDB-WASM on GitHub Pages with no backend. A laptop runs all five years, a monthly Databricks job runs the newest year, and the original Azure path is retired.">
</picture>
</details>

`PySpark` `Delta Lake` `Databricks` `Unity Catalog` `SQL` `DuckDB-WASM` `Terraform` `GitHub Actions`

### [Real-Time Crypto Analyzer](https://github.com/DiazSk/Real-Time-Cryptocurrency-Market-Analyzer) &nbsp;·&nbsp; streaming market analysis

`SYSTEMS` · **8 of 8 injected failures recovered · 0 of 26,063 trades missing after automatic repair**

Every trade for 8 Coinbase pairs, deduplicated on trade ID and rolled into 1-minute candles in **event time**
with an EWMA z-score detector on top. Each sink carries a different guarantee on purpose: JDBC insert-or-skip,
transactional Kafka alerts per 30 s checkpoint, at-least-once Redis with client dedupe. Chaos testing found a
real bug: the API's pub/sub listener died on redis-py's own `ConnectionError`, so live trades never resumed after
a Redis restart. Fixed, and covered by a test. On one laptop
the API answers 1,559 requests a second (50 clients, p95 61 ms), and 400 WebSocket clients each got every live trade.

<details><summary><b>Architecture</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/crypto-dark.png">
  <img src="assets/diagrams/crypto.png" width="100%" alt="Real-time crypto analyzer: Coinbase trades for 8 pairs flow through a Python producer and Kafka into Apache Flink, which deduplicates them and builds 1-minute candles in event time. Flink writes candles to TimescaleDB (insert-or-skip), the latest prices to Redis (at-least-once) and alerts back to Kafka exactly once. The producer also sends live trades straight to Redis. FastAPI and a Next.js site serve both stores, and every hour Airflow repairs gaps, archives raw trades to Apache Iceberg and runs a dbt build against TimescaleDB.">
</picture>
</details>

`Python` `Kafka` `Flink (Java)` `TimescaleDB` `Redis` `Iceberg` `dbt` `Airflow` `FastAPI` `Next.js` `Docker`

### [TripMate](https://github.com/DiazSk/tripmate) &nbsp;·&nbsp; AI trip planner for web and iPhone

`FULL-STACK · AI` · **108 s → 41 s median story latency, found in the traces**

Plans each day against data fetched for the actual dates (forecast, public holidays, OpenStreetMap opening
hours). Every model call goes through one dispatcher that writes a trace row on every outcome. Those traces
showed the CLI making a background model call on 87 of 88 requests; removing it, plus a 2,048-token thinking
budget, took story scripts from 108 s to 41 s. Answers can't name a place that was never fetched: one unknown
evidence id replaces the whole answer with "nothing checked". 2,508 automated tests; MapLibre picked over Cesium
by measurement, **3.4× fewer draw calls**.

<details><summary><b>Architecture</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/tripmate-dark.png">
  <img src="assets/diagrams/tripmate.png" width="100%" alt="TripMate architecture: the web app and the iPhone app call 52 Next.js API routes over REST and SSE. The routes use fail-soft fact fetchers that call open travel data, plan checks for evidence ids and guardrails, and runClaude(), the one choke point that prompts Claude through the CLI or the Anthropic API and writes every call to SQLite or Turso, where trips are also stored.">
</picture>
</details>

`TypeScript` `Next.js 16` `React 19` `Expo` `SQLite (libsql)` `Claude API` `MapLibre GL` `WebGPU`

#### Also shipped

| | |
|:--|:--|
| **410.3M** real events | [**E-commerce Funnel Lakehouse**](https://github.com/DiazSk/ecommerce-funnel-lakehouse) · Cart reach was **1.45 points higher** in Black Friday week (95% CI 0.56 to 2.33). I had published 2.5, then found the store silently changed its cart logging on Nov 8, 2019, and corrected it. |
| **3** marts in dbt | [**NYC Taxi Data Lakehouse**](https://github.com/DiazSk/nyc-taxi-data-lakehouse) · A Glue PySpark job drops null and out-of-range trips **once at ingest**, so every dbt model reads the same clean copy instead of filtering the raw files again. |
| **1.58M** rows | [**Olist Data Warehouse**](https://github.com/DiazSk/sql-data-warehouse-project) · 14 sources in PostgreSQL. A star schema with **two fact tables**, one for orders and one for items, so each total is counted once. |
| **37,355** records | **LLM Paraphrase Drift**, an NLP project at Northeastern · Measures how much meaning is lost when a language model rewrites a text again and again, with one score built from SBERT, METEOR and ROUGE-L. |

&nbsp;

## `03` &nbsp;Beyond the pipeline

<img src="assets/beyond.png" width="100%" alt="Beyond the pipeline, a departures board of roles and the builds that prove them. AI / LLM engineering, proven by TripMate: shipped. Product engineering, proven by Chatflow and TripMate: shipped. UI/UX and product design, proven by Kitchen: shipping. Design engineering, proven by my portfolio site: shipping.">

Data engineering is the job I'm going for first. I also build the products around the data, and lately I design
them too.

| Role | Proven by | Status |
|:--|:--|:--|
| AI / LLM engineering | [TripMate](https://github.com/DiazSk/tripmate): checks its plan against real forecast, holiday and opening-hours data, every model call traced | Shipped |
| Product engineering | Chatflow · TripMate: a messaging system that lost none of 1.05M confirmed messages in failure tests, and an AI planner in Next.js | Shipped |
| UI/UX & product design | Kitchen: a family's kitchen-tablet app, every screen redesigned | Shipping |
| Design engineering | [zaid-data.vercel.app](https://zaid-data.vercel.app/): explored through dozens of directions in MagicPath, built into one system with Claude Code | Shipping |

### Kitchen &nbsp;·&nbsp; a family's kitchen-tablet app

`UI/UX · PRODUCT DESIGN` · **8 Home directions · 63 revisions on the one I chose · 13 screens redesigned, 3 new**

A wall tablet read from 2–3 m and touched with wet hands. I explored eight Home directions side by side in
MagicPath, carried one through 63 revisions, and wrote the UX rules before the screens: 48 px minimum targets,
a type scale from 14 to 96 px, 4.5:1 contrast and a 5-second Undo on every check-off. Then every screen was
rebuilt in code and checked at four viewports in day and night themes. Still in progress.

`MagicPath` `Claude Code` `Next.js` `React` `TypeScript` `Tailwind CSS`

&nbsp;

## Stack

The core I reach for, by layer.

| | |
|:--|:--|
| `LANGUAGES` | Python · Java · SQL · TypeScript |
| `STREAMING & MESSAGING` | Kafka · Flink · Debezium · WebSockets |
| `COMPUTE & ORCHESTRATION` | Spark · Databricks + Delta Lake · dbt · Airflow |
| `STORAGE & WAREHOUSE` | Snowflake · PostgreSQL · DuckDB · Cassandra |
| `CI/CD & INFRA` | GitHub Actions · Docker · Terraform · AWS · Azure |
| `APPS & AI` | Next.js · Claude API · MCP |

## Experience

**Graduate Teaching Assistant, Machine Learning (CS6140)** · Khoury College, Northeastern · May – August 2026<br>
Held weekly office hours debugging student implementations of PCA, regression and regularization, and graded model
code and written analyses.

&nbsp;

<a href="mailto:zaid07sk@gmail.com">
  <img src="assets/wordmark.png" width="100%" alt="Contact. Zaid Shaikh. Fin. Full-time from December 2026: data, AI and product engineering. Seattle, WA.">
</a>

[**zaid07sk@gmail.com**](mailto:zaid07sk@gmail.com) · [**LinkedIn**](https://www.linkedin.com/in/zaidshaikhengineer/) · [**zaid-data.vercel.app**](https://zaid-data.vercel.app/)
