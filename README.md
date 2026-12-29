# SQL-to-MQL Query Rewriting with Automated Result-Equivalence Testing

A mapping-aware hybrid SQL-to-MongoDB Query Language (MQL) query rewriter and automated result-equivalence verification pipeline for MySQL 8 to MongoDB 8 migrations.

## Overview

When migrating a relational database to MongoDB using a structure-driven mapping (one MongoDB collection per relational table with foreign-key references preserved), schema and data can be transferred automatically, but existing SQL queries still need to be rewritten into MongoDB aggregation pipelines and verified for correctness.

This project implements:
1. **Structure-Driven Migration Engine:** Extracts MySQL metadata (`information_schema`), enforces `$jsonSchema` `NOT NULL` and BSON type validators, creates primary/foreign-key indexes, migrates rows to MongoDB 8 collections, and checks 100% row-to-document parity.
2. **Tier 1 — Mapping-Aware Rule-Based Compiler:** Parses SQL with `sqlglot` and deterministically compiles `SELECT`, `WHERE`, `LIKE`, `IN`, `BETWEEN`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, and `INNER`/`LEFT JOIN` (`$lookup` + `$unwind`) using the generated `mapping.json`.
3. **Tier 2 — Local LLM Fallback:** Routes unsupported complex SQL (CTEs, `CASE`, nested/correlated subqueries, `COUNT(DISTINCT)`, window functions) to local `Qwen/Qwen2.5-Coder-3B-Instruct` using schema-constrained few-shot prompting and a 1-step MongoDB error self-correction loop (no external API keys required).
4. **Automated Result-Equivalence Tester:** Executes original SQL on MySQL 8 and rewritten MQL on MongoDB 8, canonicalizes cross-engine types and row ordering, verifies cell-by-cell equivalence, and records warm execution latency.

## Environment & Datasets

- **Databases:** MySQL `8.0.46` -> MongoDB `8.0.40`
- **Hardware:** Google Colab (`Tesla T4` GPU)
- **Local LLM:** `Qwen/Qwen2.5-Coder-3B-Instruct` (`do_sample=False`)
- **Benchmark Workload:** 45 SQL queries (15 per dataset across Filter, Aggregation, Join, and Complex categories)

### Migration Parity Summary

| Dataset | Base Tables | MySQL Rows | MongoDB Docs | `NOT NULL` Rules | Indexes | Parity Pass |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Sakila | 16 | 47,268 | 47,268 | 73 | 38 | True |
| Northwind | 20 | 511 | 511 | 40 | 41 | True |
| TPC-H (SF=0.01) | 8 | 86,805 | 86,805 | 59 | 17 | True |

## Benchmark Results (45 Queries)

### Overall 4-Baseline Comparison

| Rewriter Mode | Total Queries | Rewrite Accuracy (%) | Result Equivalence (%) | Unsupported (%) | Avg. Latency (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MySQL Native (Reference) | 45 | 100.0 | 100.0 | 0.0 | 2.91 |
| Rule-Only Translator | 45 | 73.3 | 73.3 | 26.7 | 14.30 |
| LLM-Only (Local Qwen2.5-Coder) | 45 | 100.0 | 62.2 | 0.0 | 23.46 |
| **Hybrid (Rule + Local LLM)** | **45** | **100.0** | **95.6** | **0.0** | **12.41** |

### Hybrid Performance by Dataset

| Dataset | Queries | Rewrite Accuracy (%) | Result Equivalence (%) | Avg. MySQL (ms) | Avg. MongoDB 8 (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Sakila | 15 | 100.0 | 93.3 | 2.41 | 10.48 |
| Northwind | 15 | 100.0 | 100.0 | 0.60 | 1.92 |
| TPC-H | 15 | 100.0 | 93.3 | 5.43 | 24.83 |

### Hybrid Breakdown by Query Category

| Category | Queries | Rewrite Accuracy (%) | Result Equivalence (%) | Avg. MySQL (ms) | Avg. MongoDB 8 (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Filter | 12 | 100.0 | 100.0 | 0.97 | 3.42 |
| Aggregation | 9 | 100.0 | 100.0 | 9.05 | 8.04 |
| Join | 12 | 100.0 | 100.0 | 0.76 | 29.94 |
| Complex | 12 | 100.0 | 83.3 | 2.05 | 7.15 |

**Key Observation:** Under a strict structure-driven mapping (one collection per table), `$lookup` joins averaged **29.94 ms** in MongoDB 8 compared to **0.76 ms** in MySQL 8 (**39.39x slower**), confirming the join overhead of structure-driven NoSQL schemas.
