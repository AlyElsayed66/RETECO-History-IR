# AlexIR · RETECO – SemEval-2027 Task 1 · Track 1 · Sub-task 1A (History)

**Hybrid lexical–dense retrieval with gated temporal reranking for history questions.**

![Task](https://img.shields.io/badge/SemEval--2027-Task%201%20·%201A%20History-1f6feb)
![nDCG@10](https://img.shields.io/badge/dev%20nDCG%4010-0.2719-2ea44f)
![Format](https://img.shields.io/badge/TREC%20runs-13%2F13%20valid-2ea44f)
![Platform](https://img.shields.io/badge/Google%20Colab-GPU-f9ab00)

**Team:** Aly's Team · Alexandria National University - Computer Science

---

## Table of Contents

1. [Highlights](#1-highlights)
2. [Results](#2-results)
3. [Retrieval Methods](#3-retrieval-methods)
4. [Repository Contents](#4-repository-contents)
5. [Dataset](#5-dataset)
6. [Requirements](#6-requirements)
7. [How to Run](#7-how-to-run)
8. [Recorded Configuration](#8-recorded-configuration)
9. [Outputs](#9-outputs)
10. [Validation and Reproducibility](#10-validation-and-reproducibility)
11. [Troubleshooting](#11-troubleshooting)
12. [Project Status](#12-project-status)
13. [Team](#13-team)
14. [References and Tools](#14-references-and-tools)

---

## 1. Highlights

Given a long, temporally grounded history question, the system ranks passages from a corpus of **200,252 documents**.

| | Highlight |
|---|---|
| 🚀 | **0.2719 dev nDCG@10** with the final system (Hybrid RRF + Temporal Reranking), about **3×** the published official BM25 reference (0.0873) |
| 🧠 | Zero-shot dense retrieval lifts nDCG@10 from **0.0755 → 0.2665** (3.5×) and Recall@100 from **0.177 → 0.667** |
| ⏱️ | **Temporal reranking** adds a statistically significant gain over the hybrid on dev (**+0.0082**, 95% CI [+0.0017, +0.0152]) |
| 🔒 | **Leak-free protocol:** every parameter and the final system are selected on the training split only; `gold_answers` is never used |
| ✅ | **13 / 13 TREC run files** pass the RETECO Starter Kit format checker with 0 errors and 0 warnings |
| 🎯 | nDCG@10 **matches `pytrec_eval` and the Starter Kit scorer** (max difference < 1e-5) |
| ⚡ | Whole corpus encoded in about **334 s** on one Tesla T4; BM25 searches all 801 queries in about **10 s** |

---

## 2. Results

### Development results (240 queries)

| System | nDCG@10 |
|---|---:|
| Custom BM25 | 0.07552 |
| Dense Retrieval (BGE Small) | 0.26648 |
| Hybrid (RRF) | 0.26363 |
| Hybrid (Score Fusion) | 0.26972 |
| Custom BM25 + Temporal Reranking | 0.07719 |
| **Hybrid (RRF) + Temporal Reranking** ⭐ | **0.27185** |

### Selected final system

| Item | Value |
|---|---|
| System | **Hybrid (RRF) + Temporal Reranking** |
| Selection rule | Best nDCG@10 on the **training** split |
| Train nDCG@10 | **0.24981** |
| Dev nDCG@10 | **0.27185** |

### Temporal reranking in detail

| Measure (dev) | Value |
|---|---:|
| Gain over hybrid RRF | **+0.0082** (95% CI [+0.0017, +0.0152]) |
| Resamples where reranking wins | **99.5%** |
| Dev queries where the temporal gate opens | 119 of 240 |
| Mean gain on gated queries | **+0.0166** |

### Retrieval improvements at a glance

| Comparison (dev) | Result |
|---|---|
| Dense vs. BM25 (paired bootstrap) | **+0.1905**, CI [+0.158, +0.226], better in 100% of resamples |
| Recall@100, BM25 → dense | 0.177 → **0.667** |
| Dense beats BM25 on | **139** dev queries |
| Queries with no relevant passage in top 10, BM25 → final system | 193 → **82** |

> These are the values recorded in the supplied output archive (development split). They are local development results, not official test-set or leaderboard results.

---

## 3. Retrieval Methods

| # | Method | Description |
|---|---|---|
| 1 | **Custom BM25** | Lexical retrieval with Lucene-style weights (k1 = 0.9, b = 0.4) over a sparse term–document matrix |
| 2 | **Dense Retrieval** | Zero-shot semantic retrieval with `BAAI/bge-small-en-v1.5` (384-dim, exact search) |
| 3 | **Hybrid (RRF)** | Weighted Reciprocal Rank Fusion of the BM25 and dense rankings |
| 3b | **Hybrid (Score Fusion)** | Min–max normalised BM25 and dense scores combined with a tuned dense weight |
| 4 | **BM25 + Temporal Reranking** | Gated temporal reranker applied to the BM25 top 100 |
| 5 | **Hybrid (RRF) + Temporal Reranking** | Gated temporal reranker applied to the hybrid RRF top 100 (**final system**) |

### Pipeline

```text
Query (title + body) ─┬─► BM25 (Lucene weights) ──┐
                      │                           ├─► Fusion (RRF / score) ─► Temporal rerank (top 100) ─► TREC run (top 100)
Corpus (200,252 docs) ┴─► Dense (bge-small) ──────┘
                      └─► Date extraction → year intervals ─────────────────────┘
```

### Gated temporal reranker

| Step | What it does |
|---|---|
| Query gate | Dates in the query become year intervals; the ranking is unchanged if there are none or more than 8 |
| Document evidence | Candidates with no dates, or more than 30 intervals, receive no bonus and no penalty |
| Compatibility | `t(q, d) = exp(−gap / τ)`, rewarding nearby dates and not only exact matches |
| Rescoring | `score = normalised_base_score + λ · t(q, d)` on the top 100 only |

### Selected hyper-parameters (tuned on train only)

| Component | Value |
|---|---|
| BM25 | k1 = 0.9, b = 0.4, depth 1,000 |
| RRF | k = 20, w_dense = 4, w_BM25 = 1, depth 1,000 |
| Score fusion | w_dense = 4, w_BM25 = 1, depth 1,000 |
| Temporal rerank (hybrid) | λ = 0.2, τ = 50 |
| Temporal rerank (BM25) | λ = 0.3, τ = 50 |
| Rerank scope / gates | top 100; ≤ 8 query intervals, ≤ 30 document intervals |

---

## 4. Repository Contents

```text
RETECO-History-IR/
├── NLP Project.ipynb         # complete retrieval and evaluation workflow
├── NLP Project Output.zip    # reports, evaluation tables, validation results, TREC runs
└── README.md                 # this file: overview, requirements and running instructions
```

| File | Purpose |
|---|---|
| `NLP Project.ipynb` | Executable Google Colab / Jupyter notebook with the whole workflow |
| `NLP Project Output.zip` | Saved experiment reports, evaluation tables, validation results and TREC run files from the recorded run |
| `README.md` | Project overview, dependency list and step-by-step running instructions |

Repository: <https://github.com/AlyElsayed66/RETECO-History-IR>

The original RETECO dataset is **not** included; obtain it separately and upload it to Colab (see [Dataset](#5-dataset)).

---

## 5. Dataset

The notebook expects **one ZIP archive** containing these five files:

| File | Description |
|---|---|
| `documents.jsonl` | Historical document collection |
| `examples_train.jsonl` | Training queries |
| `examples_dev.jsonl` | Development queries |
| `qrels_train.txt` | Relevance judgments for training queries |
| `qrels_dev.txt` | Relevance judgments for development queries |

| Statistic | Train | Dev |
|---|---:|---:|
| Queries | 561 | 240 |
| Relevance judgments | 2,535 | 1,010 |
| Relevant docs per query (mean) | 4.52 | 4.21 |
| Queries with an explicit date | 52.6% | 50.8% |
| Corpus documents | 200,252 | |

All **23 integrity checks** (missing or duplicate IDs, malformed lines, query/qrel/corpus mismatches, train/dev overlap) passed with zero warnings.

The files may sit at the ZIP root or in subfolders. If duplicates exist, the notebook prefers a copy inside a folder whose name contains `history`; if it is still ambiguous, it stops and lists the conflicting paths.

---

## 6. Requirements

**Recommended environment:** Google Colab with a **GPU** runtime (a GPU is strongly recommended for encoding the full collection).

### Recorded environment

| Component | Recorded value |
|---|---|
| Python | 3.13.18 |
| Platform | Linux |
| GPU | NVIDIA Tesla T4 (14.56 GB) |
| System RAM | 12.67 GB |
| PyTorch | 2.14.1+cu130 (supplied by Colab) |

### Python packages

| Package | Version | Role |
|---|---|---|
| numpy | 2.4.6 | Numerics |
| pandas | 2.2.3 | Tables and reports |
| scipy | 1.16.3 | Sparse matrices |
| scikit-learn | 1.6.1 | Utilities |
| sentence-transformers | 5.7.0 | Dense encoder |
| nltk | 3.10.4 | Stemming and stop words |
| pytrec-eval-terrier | 0.5.11 | Official-style nDCG evaluation |
| tqdm | latest | Progress display |
| psutil | latest | Memory diagnostics |
| gensim | 4.4.0 | Optional official-BM25 path |
| pyserini | 2.5.0 | Optional official-BM25 path |

### `requirements.txt` (merged here)

```text
# RETECO SemEval-2027 Task 1 – Track 1 – Sub-task 1A (History)
# Versions are taken from the recorded experiment_config.json.

numpy==2.4.6
pandas==2.2.3
scipy==1.16.3
scikit-learn==1.6.1
sentence-transformers==5.7.0
nltk==3.10.4
pytrec-eval-terrier==0.5.11

# Progress display and memory diagnostics
tqdm
psutil

# Optional official-baseline dependencies
gensim==4.4.0
pyserini==2.5.0
```

> **PyTorch:** use the build already provided by the Colab runtime (recorded: `torch==2.14.1+cu130`). Its wheel depends on the runtime's CUDA version, so do not reinstall it blindly.
> **Java 21** is a system dependency of the optional official RETECO BM25 path; it is not installed through pip.
> The notebook checks and installs its core packages (`sentence-transformers`, `nltk`, `tqdm`, `pytrec-eval-terrier` with a `pytrec_eval` fallback) automatically.

---

## 7. How to Run

### Step 1 · Open the notebook

1. Open <https://colab.research.google.com/>.
2. Upload **`NLP Project.ipynb`** (or open it from the GitHub repository).
3. Choose **Runtime → Change runtime type → GPU** (the recorded run used a Tesla T4).

### Step 2 · Provide the dataset ZIP

1. Open the **Files** panel in Colab.
2. Upload or drag the dataset ZIP into `/content/`.
3. Remove unrelated ZIP files so the right archive is picked (the newest usable one is tried first).

If no ZIP is found, the notebook opens the Colab upload dialog. If the five files already exist loose in `/content/`, they can be used directly.

| Extraction behaviour | |
|---|---|
| Location | The five files are extracted individually into `/content/reteco_data` |
| Memory | The full ZIP is never loaded into memory |
| Reuse | Existing extracted files are reused only if size and CRC-32 match the ZIP member |
| Other files | Ignored |

### Step 3 · Run every cell in order

| Notebook section | Purpose |
|---|---|
| Package setup and imports | Check/install packages and import libraries |
| Configuration and diagnostics | Parameters, random seed, device, memory monitoring |
| Starter Kit setup | Prepare Java 21, Gensim, Pyserini and RETECO tools |
| Dataset loading | Find the ZIP, extract and validate the five required files |
| Inspection and preprocessing | Inspect queries, documents and temporal fields; clean text |
| Custom BM25 | Build the lexical index and retrieve candidates |
| Dense retrieval | Encode documents and queries with `BAAI/bge-small-en-v1.5` |
| Hybrid experiments | Reciprocal Rank Fusion and score-based fusion |
| Temporal experiments | Tune and apply temporal reranking |
| Evaluation and analysis | Metrics, comparisons, bootstrap tests, error analysis |
| TREC generation and validation | Write run files and run format/scoring checks |
| Packaging | Save reports and run files, build the output ZIP |

### Step 4 · Download the results

All files are written to `/content/outputs_1A/`, and the notebook builds `/content/outputs_1A/outputs_1A.zip` (it tries to download it automatically; otherwise download it from the Files panel).

### Quick reproduction checklist

1. Start a fresh Colab session with a GPU runtime.
2. Upload `NLP Project.ipynb`.
3. Upload the dataset ZIP into `/content/`.
4. Run all cells in order.
5. Confirm the input integrity checks pass.
6. Wait for dense encoding, hybrid retrieval, temporal reranking and evaluation to finish.
7. Review `evaluation_results.json`, `comparison_table.csv` and `submission_readiness.csv`.
8. Download `outputs_1A.zip` and keep it with the notebook and README.

---

## 8. Recorded Configuration

| Setting | Value |
|---|---|
| Dense model | `BAAI/bge-small-en-v1.5` |
| Document max sequence length | 256 tokens |
| Query max sequence length | 512 tokens |
| Max document text passed to the encoder | 3,000 characters |
| Dense batch size | 32 |
| Embedding shard size | 20,000 documents |
| Retrieval depth | 1,000 |
| TREC run depth | 100 |
| Primary random seed | 42 |
| Bootstrap seeds | 42, 1337, 2027 |
| Bootstrap resamples | 1,000 |

Document embeddings are cached in `/content/outputs_1A/cache`, so completed shards are reused if the session and cache are still available. The extra seeds drive the bootstrap statistics; all retrieval systems are deterministic.

### Recorded run times (Tesla T4)

| Stage | Time |
|---|---:|
| Preprocessing | 65.7 s |
| BM25 indexing | 2.3 s |
| BM25 retrieval (801 queries) | 10.1 s |
| Dense encoding of the corpus | 333.6 s |
| RRF tuning | 7.7 s |
| Temporal reranking (tuning and application) | 236.3 s |
| Peak process memory | 3.6 GB |

---

## 9. Outputs

Everything is written to `/content/outputs_1A/`:

| File or folder | Purpose |
|---|---|
| `evaluation_results.json` | Metrics and selected final system |
| `experiment_config.json` | Configuration, environment, package versions, run metadata |
| `comparison_table.csv` | Retrieval-system comparison |
| `findings.md` | Summary generated from the measured results |
| `bootstrap_confidence_intervals.csv` | Bootstrap confidence intervals |
| `bootstrap_paired_comparisons.csv` | Paired system comparisons |
| `per_query_ndcg_train.csv` / `per_query_ndcg_dev.csv` | Per-query nDCG@10 |
| `error_analysis_examples.md` (+ related files) | Qualitative and quantitative error analysis |
| `submission_readiness.csv` | Readiness and validation checks |
| `official_format_checker_results.csv` | TREC format-checker results |
| `official_run_file_scoring.csv` | Run-file scoring comparison |
| `official_runs/` | Organised TREC run files |
| `run_1a_dev.trec` | Final system's Dev predictions |
| `outputs_1A.zip` | Archive of the reports, tables and run files |

The archive holds reports, analysis tables and run files. It does not contain the original dataset or the large embedding/index caches.

---

## 10. Validation and Reproducibility

| Check | Outcome |
|---|---|
| Input integrity (5 files, 23 checks) | ✅ Passed, 0 warnings |
| nDCG@10 vs. `pytrec_eval` (12 system/split pairs) | ✅ Max abs. difference 2.2 × 10⁻¹⁶ |
| nDCG@10 vs. Starter Kit scorer | ✅ Difference < 5 × 10⁻⁶ (its five-decimal rounding) |
| 13 generated TREC run files, official `format_checker.py` | ✅ 0 errors, 0 warnings |
| Scores recomputed from run files vs. notebook scores | ✅ Match (max diff < 1e-6) |
| Parameter and final-system selection | ✅ Train split only |
| Statistical comparison | ✅ Paired bootstrap, 3 seeds, 1,000 resamples |

Results can vary if the dataset, runtime, package versions, model revision or hardware change.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| No ZIP found | Upload the dataset ZIP to `/content/` (not only to GitHub) |
| Wrong ZIP selected | Remove unrelated ZIP files from `/content/` and rerun the data-loading cell |
| Duplicate required files in the ZIP | Keep one copy of each file, or place the intended copy under a folder containing `history` |
| GPU unavailable | The notebook falls back to CPU, but dense encoding is much slower |
| Colab disconnects | Rerun from the top; cached embedding shards are reused if they still exist |
| Missing package | Rerun the first setup cell and check the install output; do not force-install a PyTorch wheel |
| Official BM25 shows `NOT RUN` | This is the recorded configuration (see below); the custom BM25 experiment is unaffected |

---

## 12. Project Status

| Item | Status |
|---|---|
| Custom BM25, dense, hybrid, temporal experiments | ✅ Complete |
| Train and Dev TREC run files | ✅ Generated and validated locally |
| Local format checker and scorer | ✅ 13 / 13 valid |
| Official test-phase submission | 🗓️ Evaluation phase opens **10 Jan 2027** |
| Official Starter Kit BM25 | The recorded BM25 numbers come from the **custom** implementation (same k1 and b). Cell 45 skips the official BM25 run to protect Colab RAM, so its status is **NOT RUN**; the published reference (dev 0.0873) is cited for comparison only |

`run_1a_dev.trec` contains Dev predictions for local evaluation. Passing the local checker validates the file format; acceptance by the competition platform is confirmed at submission time.

---

## 13. Team

| Team member | Student ID | Assigned responsibility |
|---|---:|---|
| Aly Elsayed Nagy | 2305424 | GitHub Repository + Code |
| Mohamed Hamed Kamal | 2305376 | GitHub Repository + Code |
| Mohamed Essam | 2305468 | Report |
| Ahmed Alaa | 2305445 | Report |
| Mahmoud Amir Abdlhady | 2205148 | Presentation + Scientific Paper |

**Alexandria National University - Computer Science**

---

## 14. References and Tools

| Resource | Link |
|---|---|
| RETECO Starter Kit | <https://github.com/DataScienceUIBK/RETECO> |
| Dense encoder | `BAAI/bge-small-en-v1.5` (Hugging Face) |
| Project repository | <https://github.com/AlyElsayed66/RETECO-History-IR> |

Generative AI assistance was used during development for code explanations, debugging support and documentation preparation. The team reviewed the code, verified the reported results and is responsible for the submitted work.
