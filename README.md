# Zero-Copy SDO Benchmarks: Sub-Millisecond `mmap` Substrates & Structural S-Tokens for LLMs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24553576.svg)](https://doi.org/10.5281/zenodo.24553576)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Structured Data Objects (SDO)** address a familiar, costly bottleneck in enterprise AI and RAG pipelines: opening multi-format files and repeatedly serializing structured records across `JSON`, `Apache Arrow`, `Parquet`, and `SQLite`—or converting them into verbose text payloads before a Large Language Model (LLM) can inspect what is inside.

Using a unified 3D coordinate memory substrate (`S0/R0/C0`) mapped directly via `mmap` alongside compact **Structural S-Tokens**, SDO unifies rich document prose, spreadsheet grids, and relational tables inside a single zero-copy binary file.

---

## Research Scope & Key Observations

This repository contains independent systems research and open-source benchmark harnesses designed to evaluate whether a unified 3D memory-mapped substrate can reduce file-open latency and LLM context token overhead.

* **Not a universal silver bullet:** As independent research conducted without enterprise-scale cluster resources, SDO is not intended to replace every specialized storage engine across all workloads.
* **Promising benchmark potential:** In several of our controlled cross-substrate tests, SDO demonstrated over **99% reductions** in mount latency and LLM context token overhead compared to traditional text and tabular serialization pipelines—suggesting the 3D coordinate substrate model merits broader examination and testing by the data and AI engineering community.

---

## Architectural Comparison

| Capability / Characteristic | SDO (`mmap` Substrate + S-Tokens) | JSON / Markdown Serialization | Apache Arrow / Parquet | SQLite |
| :--- | :--- | :--- | :--- | :--- |
| **Access Mechanism** | Direct `mmap` virtual memory mount | Full text parsing & object allocation | Columnar buffer / file read | B-tree page-cache lookup |
| **Zero-Copy Execution** | Yes (direct pointer/coordinate access) | No (requires deserialization) | Columnar analytics only | Page-cache copy |
| **Unified Doc + Grid + Table** | Yes (`S0/R0/C0` 3D grid) | Partial (unstructured text only) | No (tabular schemas only) | Relational tables only |
| **LLM Context Efficiency** | High (compact Structural S-Tokens) | Low (verbose syntax & key bloat) | Requires export to text/JSON | Requires query + text export |

---

## Core Architecture

1. **3D Coordinate Memory Substrate (`S0/R0/C0`):**
   Every payload—whether a multi-page technical document, a financial spreadsheet grid, or a relational table—is addressed on a single deterministic three-dimensional coordinate grid (`Sheet/Section S0`, `Row R0`, `Column C0`). Applications mount the binary substrate directly into virtual memory via `mmap` in sub-millisecond time without parsing or deserializing intermediate objects.
2. **Virtual Memory Pipeline (VMP):**
   Allows cross-language processes (C++, Python, Java) to read and traverse the exact same physical memory pages simultaneously with zero memory duplication.
3. **Structural S-Tokens:**
   A compact structural representation designed for direct LLM context injection. S-Tokens preserve hierarchical document sections and 2D tabular relationships without the repetitive punctuation and key-name overhead of JSON or Markdown tables.

---

## Repository Structure

```text
Zero-Copy-SDO-Benchmarks/
├── benchmarks/          # Cross-substrate latency, memory, and throughput harnesses
├── sdo_core/            # S0/R0/C0 coordinate addressing and mmap substrate implementation
├── s_tokens/            # Structural S-Token encoder and LLM token-count evaluators
├── datasets/            # Mixed document, grid, and relational test payloads
└── results/             # Raw benchmark outputs and comparison charts


