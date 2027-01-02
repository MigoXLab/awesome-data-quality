# Awesome Data Quality [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Resources, tools, papers, and projects for ensuring data reliability and effectiveness across traditional data, LLM pretraining/fine-tuning data, multimodal data, and more.

## Contents

- [Introduction](#introduction)
- [Traditional Data](#traditional-data)
  - [Papers](#papers)
  - [Tools & Projects](#tools--projects)
  - [Data Readiness Assessment](#data-readiness-assessment)
- [Large Language Model Data](#large-language-model-data)
  - [Pretraining Data](#pretraining-data)
  - [Fine-tuning Data](#fine-tuning-data)
  - [LLM Data Management](#llm-data-management)
  - [Cognition Engineering & Test-Time Scaling](#cognition-engineering--test-time-scaling)
- [Multimodal Data](#multimodal-data)
  - [Papers](#papers-1)
  - [Tools & Projects](#tools--projects-1)
- [Tabular Data](#tabular-data)
  - [Papers](#papers-2)
  - [Tools & Projects](#tools--projects-2)
- [Time Series Data](#time-series-data)
  - [Papers](#papers-3)
  - [Tools & Projects](#tools--projects-3)
- [Graph Data](#graph-data)
  - [Papers](#papers-4)
  - [Tools & Projects](#tools--projects-4)
- [Data-Centric AI](#data-centric-ai)
  - [Surveys](#surveys)
  - [Data Valuation](#data-valuation)
  - [Data Selection](#data-selection)
  - [Benchmarks](#benchmarks)

## Introduction

Data quality is a critical aspect of any data-driven application or research. This repository collects resources related to data quality across different data types, including traditional data, large language model data (both pretraining and fine-tuning), multimodal data, and more.

## Traditional Data

This section covers data quality for traditional structured and unstructured data.

### Papers

- [Data Cleaning: Problems and Current Approaches](https://www.researchgate.net/publication/220423285_Data_Cleaning_Problems_and_Current_Approaches) - A comprehensive overview of data cleaning approaches. (2000)
- [A Survey on Data Quality: Classifying Poor Data](https://ieeexplore.ieee.org/document/7423672) - A survey on data quality issues and classification. (2016)

### Tools & Projects

- [PageUtil CSV Fixer](https://pageutil.com/csv-fixer/) - A free browser-local tool for inspecting CSV encoding and malformed rows, reviewing text repairs, and exporting CSV or Excel with identifiers preserved as text.

- [Great Expectations](https://github.com/great-expectations/great_expectations) - A Python framework for validating, documenting, and profiling data. (2018)
- [Deequ](https://github.com/awslabs/deequ) - A library built on top of Apache Spark for defining "unit tests for data". (2018)
- [OpenRefine](https://openrefine.org/) - A powerful tool for working with messy data, cleaning it, and transforming it. (2010)
- [Free CSV Cleaner](https://tools.gougousongsong.dpdns.org/csv-cleaner/) - Browser-local CSV cleaner (no upload) that trims, deduplicates, normalises dates and money, and flags ambiguous cells such as decimal commas and impossible dates for human review instead of guessing. (2026)
- [Catalog Capture CSV Review](https://kit.chcbz.net/tools/catalog-capture-product-link-review/) - Browser-local checker for product names, displayed prices, and direct links, with optional comparison against a second capture by exact URL. (2026)
- [CSV Rescue Kit](https://csv-rescue-kit-20261002.samgelosh.chatgpt.site) - Offline browser HTML CSV cleaner with trimming and exact-row deduplication; free 100-row demo and a $19 one-time paid proprietary full kit. (2026)
- [CSV Quality Audit Mini-Trial](https://szqlin.itch.io/csv-quality-audit-free-demo) - Offline browser CSV/TSV mini-trial for up to 50 data rows, with header, column-count, and selected-column blank-cell checks; optional $9 paid full edition. (2026)
- [Pandas Profiling](https://github.com/pandas-profiling/pandas-profiling) - Generates profile reports from pandas DataFrames. (2016)
- [csv-peek](https://github.com/CindyLiao1106/csv-peek) - A zero-dependency command line profiler for CSV/TSV files: column types, null rates, unique counts and duplicate rows. (2026)
- [DataProfiler](https://github.com/capitalone/DataProfiler) - A Python library for automated data profiling. (2021)
- [PyDeequ](https://github.com/awslabs/python-deequ) - Python API for Deequ, enabling "unit tests for data". (2020)
- [Evidently](https://github.com/evidentlyai/evidently) - An open-source ML monitoring framework for data drift detection. (2021)
- [TensorFlow Data Validation (TFDV)](https://www.tensorflow.org/tfx/data_validation/get_started) - A library for exploring and validating ML data at scale. (2018)
- [Deepchecks](https://github.com/deepchecks/deepchecks) - A Python package for validating ML models and data. (2021)
- [Provero](https://github.com/provero-org/provero) - A vendor-neutral, declarative data quality engine. Define checks in YAML and run anywhere. (2026)
- [FairValid](https://fairvalid.com/help/api) - A hosted API for checking supplied email addresses in contact datasets, with bulk job results, an account requirement and 300 monthly free credits shared with FairMatch before paid additional use.
- [DataScreenIQ](https://datascreeniq.com) - A hosted real-time data quality screening API that returns PASS / WARN / BLOCK verdicts at the ingest boundary before data enters pipelines or warehouses. Detects schema drift, null spikes, and type mismatches in milliseconds. (2026)
- [statguard](https://github.com/Mullassery/statguard) - Rust-native data quality and validation library with a Python API. Declarative contract DSL compiled to a columnar execution plan (Polars + Arrow + Rayon). Schema checks, drift detection (PSI + KS), anomaly detection, Delta Lake/Iceberg/Parquet/Avro/ORC support. 13–25× faster than pandera and Great Expectations. (2025)
- [HighWater](https://github.com/FrankFu916/highwater) - A dependency-free, self-hosted monitor that watches tables (SQLite/Postgres/MySQL/ClickHouse), HTTP APIs and files for staleness, schema drift, null spikes and volume anomalies. YAML checks, live dashboard, Prometheus metrics, Slack/Discord/webhook alerts. (2026)
- [csv-quality-gate](https://github.com/hermes-labs-ai/csv-quality-gate) - A standard-library CLI that validates CSV inputs before pipeline ingestion, checking required columns, empty values, and duplicate rates; its outreach profile also supports configured suspicious company-name patterns and pass, warn, or fail results.
- [Local CSV Formula Risk Checker](https://joysky77.github.io/csv-cleanup-services/csv-formula-risk-checker.html) - A browser-local tool that reports formula-like CSV cells and positions without uploading, executing formulas, or changing the source file.
- [Bruin](https://github.com/bruin-data/bruin) - A data pipeline framework with column-level and custom SQL quality checks that run as part of each pipeline, across BigQuery, Snowflake, Postgres, Redshift, DuckDB and others. (2023)
- [china-usci](https://github.com/zbl1998-sdjn/china-usci) - An offline JavaScript library and CLI for 18-character Chinese USCI format and check-digit checks, with a [browser demo](https://currawongweb.com/verify/china-usci-checker/). Passing does not prove accurate transcription, registration, creditworthiness, or payment safety.
- [DataOps TestGen](https://github.com/DataKitchen/dataops-testgen) - An open-source data quality tool that profiles database tables and files, generates data quality tests from the profiling results, and monitors freshness, volume, and schema, with a web UI. (2024)
- [tracemodel](https://github.com/datayoga-io/tracemodel) - A Python library that runs declared checks on financial figures, such as totals that must equal the sum of their parts within a tolerance, and shows the source of each cell a failed check read. (2026)
- [kaggle-dataset-lint](https://github.com/tb91117/kaggle-dataset-pipelines) - A standard-library CLI that checks Kaggle dataset metadata against the data files and cover image before upload. (2026)
- [pii-scan](https://github.com/basovdanil/pii-scan) - A standard-library CLI that scans CSV exports for e-mail addresses, phone numbers, passport pairs and SNILS, reports masked examples only, and returns exit code 4 so a pipeline stops before personal data leaves the company. (2026)
- [Nullwake](https://github.com/akhilp-prog/nullwake) - A self-hosted service that checks warehouse tables (Postgres, Snowflake, BigQuery) for freshness, volume, schema and custom SQL rules, and alerts the team that owns each table. (2026)
- [EazyDataFix](https://github.com/suneelprojects/eazydatafix) - A Python library for data quality scoring, validation contracts, and cleaning pipelines for pandas, CSV, and Excel, with Power BI-ready output. (2026)
- [falseok](https://github.com/benchmarked-hq/falseok) - A dependency-free Python and JavaScript library and CLI that flags scraped pages that came back 200 OK but are really block pages, login walls or empty shells, and compares a dataset with the previous run to catch silent breakage. (2026)
- [dedupe-csv](https://github.com/ljm2002cn/automation-packs/tree/main/free-tools/dedupe-csv) - A standard-library Python CLI that trims whitespace, drops blank rows and removes duplicate rows by a chosen key column in one CSV file, keeping the first (or last) occurrence. (2026)
- [SheetReview](https://github.com/uniqueopensource/unique-sheetreview) - Checks CSV and Excel files for data-quality issues and exports an annotated Excel review workbook.
- [DataSimula](https://datasimula.com/) - A free browser-local synthetic data and relational fixture generator (no upload) with seeded SQLite, DuckDB, Parquet, JSON Schema boundary/negative cases, and CC0 reconciliation benchmarks. (2026)
- [Records FHIR Validator](https://github.com/medvertical/records-fhir-validator) - Pure TypeScript HL7 FHIR (R4, R4B, R5, R6) resource and Implementation Guide validator with CLI, GitHub Action, stateless HTTP $validate API, and zero-retention online UI for clinical data quality pipelines. (2026)
- [pygarble](https://github.com/brightertiger/pygarble) - A Python library that flags gibberish text (keyboard mashing, random strings, mojibake) locally with no dependencies in the base install, for data cleaning and input validation. (2025)
- [QuorumProof Data & Rounding Verifiers](https://quorumproof.com/tools/spreadsheet-compare/) - Free browser-local CSV/spreadsheet diffing and C# vs SQL Server banker's rounding tie-out tools with zero server upload, paired with the MIT offline SHA-256/MANIFEST.sha256 and batch rounding CLI [quorumproof-verify](https://github.com/Quorum-Proof/quorumproof-verify).
- [upc-tools](https://github.com/proofsku/upc-tools) - A dependency-free Python and JavaScript library that checks UPC, EAN and GTIN check digits, restores leading zeros dropped by Excel, flags codes already lost to scientific notation, and converts GTIN-14, EAN-13 and UPC-E to UPC-A where possible. (2026)
- [CAT by justcat.it](https://justcat.it) - Data quality toolkit for data teams: shared tests for databases, BI models and files, run from a desktop app, the command line or a pipeline, and written by people or coding agents. (2023)
- [Zetrenoid](https://zetrenoid.com/) - Free browser-local data toolbox (no signup, no upload) that cleans, validates, deduplicates, merges, splits and converts CSV, Excel, JSONL, Parquet and SQLite files. (2026)
- [WolfKatharsis](https://github.com/cristopv-dev/WolfKatharsis) - A local-first Python toolkit for cleaning and validating CSV/XLSX data, with multilingual schema inference and reproducible quality audits.
- [Free Offline CSV Duplicate Checker](https://zzjj9911-source.github.io/csv-duplicate-merge-demo/) - Browser-local checker (no upload, no signup) that normalizes capitalization/spaces and reports duplicate SKU/email/order-ID groups with row numbers; page links a paid $19 offline merging kit. (2027)

### Data Readiness Assessment

This subsection covers methods and tools for assessing data readiness for AI applications.

#### Papers

- [Data Readiness for AI: A 360-Degree Survey](https://arxiv.org/abs/2404.05779) - A comprehensive survey examining metrics for evaluating data readiness for AI training across structured and unstructured datasets. (2024)
- [Assessing Student Adoption of Generative Artificial Intelligence across Engineering Education](https://arxiv.org/abs/2503.04696) - An empirical study on data quality considerations in educational AI applications. (2025)

#### Tools & Projects

- [Data Readiness Assessment Framework](https://github.com/data-readiness/framework) - A framework for evaluating data quality and readiness for AI applications. (2024)
- [AI Data Quality Metrics](https://github.com/ai-data-quality/metrics) - Standardized metrics for assessing data quality in AI contexts. (2024)

## Large Language Model Data

### Pretraining Data

This section covers data quality for large language model pretraining data.

#### Papers

- [The Pile: An 800GB Dataset of Diverse Text for Language Modeling](https://arxiv.org/abs/2101.00027) - A large-scale curated dataset for language model pretraining. (2021)
- [Quality at a Glance: An Audit of Web-Crawled Multilingual Datasets](https://arxiv.org/abs/2103.12028) - An audit of the quality of web-crawled multilingual datasets. (2021)
- [Documenting Large Webtext Corpora: A Case Study on the Colossal Clean Crawled Corpus](https://arxiv.org/abs/2104.08758) - Documentation of the C4 dataset. (2021)
- [Recycling the Web: A Method to Enhance Pre-training Data Quality and Quantity for Language Models](https://arxiv.org/abs/2506.04689) - REWire method for recycling and improving low-quality web documents through guided rewriting, addressing the "data wall" problem in LLM pretraining. (2025)
- [Assessing the Role of Data Quality in Training Bilingual Language Models](https://arxiv.org/abs/2506.12966) - A study revealing that unequal data quality is a major driver of performance degradation in bilingual settings, with a practical data filtering strategy for multilingual models. (2025)

#### Tools & Projects

- [Dolma](https://github.com/allenai/dolma) - A framework for curating and documenting large language model pretraining data. (2023)
- [Text Data Cleaner](https://github.com/ChenghaoMou/text-data-cleaner) - A tool for cleaning text data for language model pretraining. (2022)
- [CCNet](https://github.com/facebookresearch/cc_net) - Tools for downloading and filtering CommonCrawl data. (2020)
- [Dingo](https://github.com/MigoXLab/dingo) - A comprehensive AI data quality evaluation tool supporting multiple data sources, types, and modalities. (2024)

### Fine-tuning Data

This section covers data quality for large language model fine-tuning data.

#### Papers

- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) - The RLHF paper from Anthropic. (2022)
- [Quality Not Quantity: On the Interaction between Dataset Design and Robustness of CLIP](https://arxiv.org/abs/2112.07295) - A study on the importance of data quality over quantity. (2021)
- [Data Quality for Machine Learning Tasks](https://arxiv.org/abs/2108.02711) - A survey on data quality for machine learning. (2021)

#### Tools & Projects

- [LMSYS Chatbot Arena](https://github.com/lm-sys/FastChat) - A platform for evaluating LLM responses. (2023)
- [OpenAssistant](https://github.com/LAION-AI/Open-Assistant) - A project to create high-quality instruction-following data. (2022)
- [Argilla](https://github.com/argilla-io/argilla) - An open-source data curation platform for LLMs. (2021)
- [Adaption](https://docs.adaptionlabs.ai/adaptive-data/overview/) - A commercial platform that adapts and optimizes source data into model-ready fine-tuning datasets and compares quality signals for the source and adapted data. (2026)
- [Inter-Annotator Agreement Calculator](https://groundsetdata.com/tools/inter-annotator-agreement-calculator) - A free browser calculator for percent agreement, Cohen's kappa, Fleiss' kappa and Krippendorff's alpha, with CSV or TSV file loading, result download and a shareable link.

### LLM Data Management

This section covers comprehensive data management approaches for LLMs, including data processing, storage, and serving.

#### Papers

- [A Survey of LLM × DATA](https://arxiv.org/abs/2505.18458) - A comprehensive survey on data-centric methods for large language models covering data processing, storage, and serving. (2025)
- [Fixing Data That Hurts Performance: Cascading LLMs to Relabel Hard Negatives for Robust Information Retrieval](https://arxiv.org/abs/2505.16967) - A method for identifying and relabeling false negatives in training data to improve model performance. (2025)

#### Tools & Projects

- [awesome-data-llm](https://github.com/weAIDB/awesome-data-llm) - Official repository of "LLM × DATA" survey paper with curated resources. (2025)
- [CommonCrawl](https://commoncrawl.org/) - A massive web crawl dataset covering diverse languages and domains. (2008)
- [RedPajama](https://github.com/togethercomputer/RedPajama-Data) - An open-source reproduction of the LLaMA training dataset. (2023)
- [FineWeb](https://huggingface.co/datasets/HuggingFaceFW/fineweb) - A large-scale, high-quality web dataset for language model training. (2024)
- [Dokime](https://github.com/dokime-ai/dokime) - An open-source CLI toolkit for scoring, filtering, deduplicating, and diagnosing ML training data quality. (2026)

### Cognition Engineering & Test-Time Scaling

This section focuses on cognition engineering and test-time scaling methods that improve data quality through enhanced reasoning and thinking processes.

#### Surveys

- [Generative AI Act II: Test Time Scaling Drives Cognition Engineering](https://arxiv.org/abs/2504.13828) - A comprehensive survey on cognition engineering through test-time scaling and reinforcement learning. (2025)
- [Unlocking Deep Thinking in Language Models: Cognition Engineering through Inference Time Scaling and Reinforcement Learning](https://gair-nlp.github.io/cognition-engineering/) - A framework for developing AI thinking capabilities through test-time scaling paradigms. (2025)

#### Data Engineering 2.0

- [O1 Journey--Part 1](https://github.com/GAIR-NLP/O1-Journey) - A dataset for math reasoning with long chain-of-thought. (2024)
- [Marco-o1](https://github.com/AIDC-AI/Marco-o1) - Reasoning dataset synthesized from Qwen2-7B-Instruct. (2024)
- [STILL-2](https://github.com/RUCAIBox/Slow_Thinking_with_LLMs) - Long-form thought data for math, code, science, and puzzle domains. (2024)
- [OpenThoughts-114k](https://github.com/open-thoughts/open-thoughts) - Large-scale dataset of reasoning trajectories distilled from DeepSeek R1. (2024)

#### Training Data Quality

- [High-impact Sample Selection](https://arxiv.org/abs/2502.11886) - Methods for prioritizing training samples based on learning impact measurement. (2025)
- [Noise Reduction Filtering](https://arxiv.org/abs/2502.03373) - Techniques for removing noisy web-extracted data to improve generalization. (2025)
- [Length-Adaptive Training](https://arxiv.org/abs/2504.05118) - Approaches for handling variable-length sequences in training data. (2024)

## Multimodal Data

This section covers data quality for multimodal data, including image-text pairs, video, and audio.

### Papers

- [LAION-5B: An open large-scale dataset for training next generation image-text models](https://arxiv.org/abs/2210.08402) - A large-scale dataset of image-text pairs. (2022)
- [DataComp: In search of the next generation of multimodal datasets](https://arxiv.org/abs/2304.14108) - A benchmark for evaluating data curation strategies. (2023)

### Tools & Projects

- [Autelica Capture QA API](https://app.autelica.com/check/docs/api) - A commercial API that scores real-world video captured for robot learning second by second (sync, blur, exposure, camera motion) and returns a usable/unusable timeline with a reason for each rejected second; OpenAPI 3.1 spec, self-serve API keys, free preview. (2026)
- [CLIP-Benchmark](https://github.com/LAION-AI/CLIP-Benchmark) - A benchmark for evaluating CLIP models. (2021)
- [img2dataset](https://github.com/rom1504/img2dataset) - A tool for efficiently downloading and processing image-text datasets. (2021)
- [Kalanos](https://github.com/KalanosAI/kalanos) - Open-source CLI for auditing LeRobot, HDF5, and ROS 2 MCAP recordings before training, with per-episode HTML and JSON reports and optional frozen-frame checks.
- [leCop](https://github.com/michele-xilo/leCop) - A fast Rust CLI that checks LeRobot robot-learning datasets (state, action and video) for broken episodes, timestamp drift, wrong stats and video/metadata mismatches, without decoding video. (2026)
- [What moved?](https://github.com/abdumutalipabay0/what-moved) - An open-source browser page and CLI that finds after which episode a standing camera moved in a LeRobot robot-learning recording, and lists which episodes share one viewpoint. (2026)

## Tabular Data

This section covers data quality for tabular data.

### Papers

- [Automating Data Quality Validation for Dynamic Data Ingestion](https://ieeexplore.ieee.org/document/8731379) - A framework for automating data quality validation. (2019)
- [A Survey on Data Quality for Machine Learning in Practice](https://arxiv.org/abs/2103.05251) - A survey on data quality issues in machine learning. (2021)

### Tools & Projects

- [feature-contracts](https://github.com/RishabhPande/feature-contracts) - Experimental Python feature-relation checks and paging with a runnable synthetic corruption example; the historical reproduction package is incomplete. (2026)
- [DataCheck](https://datacheck.cc) - Checks research data tables (CSV, TSV, XLSX) for reused values, shifted sequences and fixed-multiple patterns, tracing each finding to its source cells. (2026)
- [web-fact-verifier-qwen3-4b](https://huggingface.co/PrivateSchool/web-fact-verifier-qwen3-4b) - Open 4B QLoRA verifier that audits extracted structured facts against raw webpage quotes (verifying, correcting, or rejecting unsupported extractions; 0.894 bad-fact F1 and 93.4% bad-fact recall on unseen domains). Apache 2.0. (2026)
- [us-tariff-invoice-auditor](https://github.com/ww1049282751/us-tariff-invoice-auditor) - Zero-dependency MIT tabular reconciliation CLI and browser-local auditor for detecting duplicate AWBs, unverified fallback HTS codes, origin mismatches, and bundle double-taxing in carrier duty CSVs.
- [Pandas Profiling](https://github.com/pandas-profiling/pandas-profiling) - A tool for generating profile reports from pandas DataFrames. (2016)
- [DataProfiler](https://github.com/capitalone/DataProfiler) - A Python library for data profiling and data quality validation. (2021)
- [CSV Row Realigner Browser Edition](https://github.com/zhailong8845-art/csv-row-realigner-web) - A local browser tool that repairs over-wide CSV rows and emits a fail-closed record-count audit. (2026)
- [Spreadsheet Data Quality Audit - Fictional Sample](https://github.com/ja9740913/spreadsheet-data-quality-audit-sample) - A fixed fictional XLSX input with redacted Excel, Markdown, and JSON audit outputs; sample only, not an audit engine. (2026)
- [ChartReceipt mismatch walkthrough](https://github.com/israeldi/flamingo-api-examples/blob/main/chartreceipt/README.md) - A free fictional PowerPoint deck and recorded JSON receipt illustrating a chart-cache/embedded-workbook mismatch; sample only, with a separate $9 one-time checker.
- [SQLite deduplication walkthrough](https://gist.github.com/koni20/fbdbba70559d22ffad0855a30d3ab5b3) - A free four-row exercise showing how to detect a missing settlement when cash totals still agree.
- [compara](https://github.com/andrey-usa/compara) - A Rust CLI for exhaustive comparison of two tabular files (CSV, TSV, NDJSON, Parquet) on a composite key, reporting row-level and column-level differences. (2026)
- [Local Row Check](https://github.com/jhrch7/local-row-check) - A Python CLI with no external dependencies for reconciling CSVs, reviewing blank or duplicate keys, and reporting selected value changes, row counts, and file hashes. (2026).
- [Every Number Sample Exports](https://github.com/309dot/every-number-sample-exports) - Six sets of fictional weekly CSV and XLSX exports with known rows to leave out (test accounts, spam, duplicates, totals rows) for testing parsers and data quality checks; CC0. (2026)
- [EnviroQC](https://github.com/LiuxinBlade/EnviroQC) - Data-quality screening for environmental monitoring CSV/XLSX tables with YAML rules and row-level traceability. (2026)
- [RowSlate](https://lukaslabs.top/rowslate) - Local-first VS Code/Cursor extension and zero-upload browser tools for primary-key visual table diffing, column profiling, and streaming inspection of Parquet, SQLite (>250 MB), Excel (.xlsx), CSV, and JSONL files. (2026)
- [Order Check](https://lz020316.github.io/order-check/#sample) - Compares ordered and shipped quantities by order and SKU across split shipments and traces mismatches to source rows. (2026)
- [RowVista](https://github.com/kkm6744/rowvista) - Checks successive CSV and TSV exports for missing keys, changed values and schema drift against configurable thresholds. (2026)
- [Data Reconciliation Checker](https://metricoak.com/tools/data-reconciliation-checker) - A free browser tool that compares two CSV or JSON exports by key and separates missing rows, changed values and formatting-only differences, with no upload. (2026)
- [pptx-chart-map](https://github.com/jtzoinvestments/pptx-chart-map) - A single-file Python scanner that finds PowerPoint charts sharing one data source across slides and separate charts holding identical cached data, with two look-alike test decks. (2026)
- [shopify-csv-preflight](https://github.com/ww1049282751/shopify-csv-preflight) - Zero-dependency Node.js CLI preflight validator for Shopify and WooCommerce supplier CSVs with reproducible bad-CSV fixtures, catching Excel 1.23E+11 barcode truncation, stripped GS1 leading zeros, EU comma decimals, UTF-8 BOM/mojibake, and variant handle conflicts. (2026)
- [FeedLatch](https://github.com/kinglongxxx/feedlatch) - Matches physical stock counts by SKU and location, distinguishes uncounted items from zeros and compares supplier CSV snapshots for stock and price changes. (2026)
- [BinaryTap Reconcile Two Datasets](https://binarytap.com/tools/reconcile-data?utm_source=awesome-data-quality&utm_medium=directory&utm_campaign=directories_2027q1) - A free browser tool that reconciles two CSV or Excel datasets by key, with optional numeric tolerance and total checks, and processes files without uploading them. (2026)

- [Rowfox](https://github.com/danielfullsite/rowfox) - Local Python CLI to compare tabular exports by row ID and flag missing or changed rows even when totals match.

 ## Time Series Data

This section covers data quality for time series data.

### Papers

- [Cleaning Time Series Data: Current Status, Challenges, and Opportunities](https://arxiv.org/abs/2201.05562) - A survey on cleaning time series data. (2022)
- [Time Series Data Augmentation for Deep Learning: A Survey](https://arxiv.org/abs/2002.12478) - A survey on time series data augmentation. (2020)

### Tools & Projects

- [Darts](https://github.com/unit8co/darts) - A Python library for time series forecasting and anomaly detection. (2020)
- [tslearn](https://github.com/tslearn-team/tslearn) - A machine learning toolkit dedicated to time series data. (2017)
- [tagtwins](https://github.com/yunusemrejr/tagtwins) - A command-line tool that finds sensor tags in a historian export that silently read the same sensor: exact, rescaled and delayed copies. (2026)
- [market-data-sanity-checker](https://github.com/pacocartones/market-data-sanity-checker) - A TypeScript CLI, SDK and GitHub Action that validates, scores and explains anomalies in OHLCV, dividend, split and fundamentals market data. (2026)


## Graph Data

This section covers data quality for graph data.

### Papers

- [A Survey on Graph Cleaning Methods for Noise and Errors in Graph Data](https://arxiv.org/abs/2201.00443) - A survey on graph cleaning methods. (2022)
- [Graph Data Quality: A Survey from the Database Perspective](https://arxiv.org/abs/2201.05236) - A survey on graph data quality from a database perspective. (2022)

### Tools & Projects

- [DGL](https://github.com/dmlc/dgl) - A Python package for deep learning on graphs. (2018)
- [NetworkX](https://github.com/networkx/networkx) - A Python package for the creation, manipulation, and study of complex networks. (2008)
- [Relational Identity Structure (RIS)](https://github.com/antofallea/relational-identity-structure) - Graph-based entity resolution and deduplication prototype using deterministic weighted relational hash signatures with reproducible benchmarks. (2026)

## Data-Centric AI

This section focuses on data quality management for machine learning models, following the Data-Centric AI paradigm. It includes papers and resources related to data valuation, data selection, and benchmarks for evaluating data quality in ML pipelines.

### Surveys

- [A Survey on Data Quality Dimensions and Tools for Machine Learning](https://arxiv.org/pdf/2406.19614) - A comprehensive survey reviewing 17 data quality tools for ML applications. [GitHub resource](https://github.com/haihua0913/awesome-dq4ml). (2024)
- [Data Quality Awareness: A Journey from Traditional Data Management to Data Science Systems](https://arxiv.org/pdf/2411.03007) - A comprehensive survey on data quality awareness across traditional data management and modern data science systems. (2024)
- [A Survey on Data Selection for Language Models](https://arxiv.org/pdf/2402.16827.pdf) - A survey focusing on data selection techniques for language models. (2024)
- [Advances, challenges and opportunities in creating data for trustworthy AI](https://www.nature.com/articles/s42256-022-00516-1) - A Nature Machine Intelligence paper discussing the challenges and opportunities in creating high-quality data for AI. (2022)
- [Data-centric Artificial Intelligence: A Survey](https://arxiv.org/pdf/2303.10158.pdf) - A comprehensive survey on data-centric AI approaches. (2023)
- [Data Management For Large Language Models: A Survey](https://arxiv.org/pdf/2312.01700.pdf) - A survey on data management techniques for large language models. (2023)
- [Training Data Influence Analysis and Estimation: A Survey](https://arxiv.org/pdf/2212.04612.pdf) - A survey on methods for analyzing and estimating the influence of training data on model performance. (2022)
- [Data Management for Machine Learning: A Survey](https://luoyuyu.vip/files/DM4ML%5FSurvey.pdf) - A TKDE survey on data management techniques for machine learning. (2022)
- [Data Valuation in Machine Learning: "Ingredients", Strategies, and Open Challenges](https://www.ijcai.org/proceedings/2022/0782.pdf) - An IJCAI paper on data valuation methods in machine learning. (2022)
- [Explanation-Based Human Debugging of NLP Models: A Survey](https://aclanthology.org/2021.tacl-1.90.pdf) - A TACL survey on explanation-based debugging of NLP models. (2021)

### Data Valuation

- [Data Shapley: Equitable Valuation of Data for Machine Learning](https://proceedings.mlr.press/v97/ghorbani19c/ghorbani19c.pdf) - An ICML paper introducing the Data Shapley method for valuing training data. (2019)
- [Efficient task-specific data valuation for nearest neighbor algorithms](https://vldb.org/pvldb/vol12/p1610-jia.pdf) - A VLDB paper on efficient data valuation for nearest neighbor algorithms. (2019)
- [Towards Efficient Data Valuation Based on the Shapley Value](https://proceedings.mlr.press/v89/jia19a/jia19a.pdf) - An AISTATS paper on efficient data valuation using Shapley values. (2019)
- [Understanding Black-box Predictions via Influence Functions](https://arxiv.org/pdf/1703.04730.pdf) - An ICML paper introducing influence functions for understanding model predictions. (2017)
- [Data Cleansing for Models Trained with SGD](https://proceedings.neurips.cc/paper%5Ffiles/paper/2019/file/5f14615696649541a025d3d0f8e0447f-Paper.pdf) - A NeurIPS paper on data cleansing for SGD-trained models. (2019)

### Data Selection

- [MIRA: Mid-training Rubric Anchoring for Source-Aware Data Selection](https://arxiv.org/abs/2605.30288) - Discovers source-specific rubrics and distills their judgments into scalable scorers for code-oriented LLM mid-training data selection. (2026)
- [Modyn: Data-Centric Machine Learning Pipeline Orchestration](https://arxiv.org/pdf/2312.06254) - A SIGMOD paper on pipeline orchestration for data-centric machine learning. (2023)
- [Data Selection via Optimal Control for Language Models](https://openreview.net/pdf?id=dhAL5fy8wS) - An ICLR paper on optimal control methods for data selection in language models. (2024)
- [ADAM Optimization with Adaptive Batch Selection](https://openreview.net/pdf?id=BZrSCv2SBq) - An ICLR paper on adaptive batch selection for ADAM optimization. (2024)
- [Adaptive Data Optimization: Dynamic Sample Selection with Scaling Laws](https://openreview.net/pdf?id=aqok1UX7Z1) - An ICLR paper on dynamic sample selection using scaling laws. (2024)
- [Selection via proxy: Efficient data selection for deep learning](https://openreview.net/pdf?id=HJg2b0VYDr) - An ICLR paper on efficient data selection using proxy models. (2020)

### Benchmarks

- [DataPerf: Benchmarks for Data-Centric AI Development](https://openreview.net/pdf?id=LaFKTgrZMG) - A NeurIPS paper introducing benchmarks for data-centric AI development. (2023)
- [OpenDataVal: a Unified Benchmark for Data Valuation](https://openreview.net/pdf?id=eEK99egXeB) - A NeurIPS paper on a unified benchmark for data valuation. (2023)
- [Improving multimodal datasets with image captioning](https://proceedings.neurips.cc/paper%5Ffiles/paper/2023/file/45e604a3e33d10fba508e755faa72345-Paper-Datasets%5Fand%5FBenchmarks.pdf) - A NeurIPS paper on improving multimodal datasets with image captioning. (2023)
- [Large Language Model as Attributed Training Data Generator: A Tale of Diversity and Bias](https://proceedings.neurips.cc/paper%5Ffiles/paper/2023/file/ae9500c4f5607caf2eff033c67daa9d7-Paper-Datasets%5Fand%5FBenchmarks.pdf) - A NeurIPS paper on using LLMs as training data generators. (2023)
- [dcbench: A Benchmark for Data-Centric AI Systems](https://dl.acm.org/doi/pdf/10.1145/3533028.3533310) - A DEEM paper introducing a benchmark for data-centric AI systems. (2022)
