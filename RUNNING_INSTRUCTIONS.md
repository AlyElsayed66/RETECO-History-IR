# Running Instructions – RETECO Sub-task 1A (History)

This guide explains how to run **`NLP Project.ipynb`** in Google Colab, provide the RETECO dataset, reproduce the retrieval experiments, and download the generated outputs.

## 1. Recommended Environment

Use **Google Colab with a GPU runtime**. A GPU is strongly recommended because the notebook encodes the full document collection using a sentence-transformer model. CPU execution may be substantially slower.

The supplied recorded run used:

| Component | Recorded value |
|---|---|
| Python | 3.13.18 |
| Platform | Linux |
| GPU | NVIDIA Tesla T4 |
| GPU memory | 14.56 GB |
| System RAM | 12.67 GB |
| PyTorch | 2.14.1+cu130 |
| Sentence Transformers | 5.7.0 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| SciPy | 1.16.3 |
| Scikit-learn | 1.6.1 |
| NLTK | 3.10.4 |
| Gensim | 4.4.0 |
| Pyserini | 2.5.0 |
| pytrec-eval-terrier | 0.5.11 |

These are the versions recorded for the supplied run, not a guarantee that every future Colab session will provide the same versions or hardware.

## 2. Open the Notebook

1. Open https://colab.research.google.com/.
2. Upload **`NLP Project.ipynb`** from your computer, or open it from the GitHub repository.
3. Select **Runtime → Change runtime type**.
4. Choose **GPU** if available. The recorded run used an NVIDIA Tesla T4.
5. Run the notebook from the first cell, in order. Do not skip setup, data-loading, or validation cells.

The notebook checks and installs its core packages (`sentence-transformers`, `nltk`, and `tqdm`). It also attempts to install `pytrec-eval-terrier` (with `pytrec_eval` as a fallback). The notebook uses the PyTorch build already supplied by Colab; do not blindly reinstall PyTorch from `requirements.txt`.

## 3. Prepare and Upload the Dataset ZIP

Upload one dataset ZIP archive containing these five files:

```text
documents.jsonl
examples_train.jsonl
examples_dev.jsonl
qrels_train.txt
qrels_dev.txt
```

The five files may be stored at the ZIP root or inside subfolders. If the archive contains duplicate copies, the notebook prefers a copy in a folder whose name includes `history`. If the choice is still ambiguous, the notebook stops and reports the conflicting paths.

### Recommended upload procedure

1. In Colab, open the **Files** panel on the left.
2. Upload or drag the dataset ZIP into `/content/`.
3. Then run the notebook from the beginning.

If no ZIP is found, the notebook opens the Colab upload dialog. If the five required files are already present directly in `/content/`, the notebook can use those loose files instead.

### Automatic extraction behavior

- The notebook searches `/content` for ZIP archives.
- If multiple ZIP files are present, it tries the newest usable archive first. Remove unrelated ZIP files before running if you want to avoid selecting the wrong archive.
- The five required files are extracted individually into `/content/reteco_data`.
- The complete ZIP is not loaded into memory.
- Existing extracted files are reused only when their file size and CRC-32 checksum match the corresponding ZIP member.
- Other files in the dataset ZIP are ignored.

## 4. Package and Environment Setup

The notebook automatically checks/installs these core Python packages when needed:

- `sentence-transformers`
- `nltk`
- `tqdm`
- `pytrec-eval-terrier` (or the `pytrec_eval` fallback)

It also imports common scientific packages such as NumPy, pandas, SciPy, scikit-learn, and PyTorch. The supplied `requirements.txt` lists the recorded versions.

For the optional RETECO official BM25 path, the notebook attempts to prepare:

- Java 21 JDK
- Gensim (`LuceneBM25Model`)
- Pyserini's Lucene analyzer
- RETECO Starter Kit code

The Starter Kit repository is:
https://github.com/DataScienceUIBK/RETECO

The notebook may clone the Starter Kit automatically. A successful setup of the Starter Kit tools does not mean the official BM25 experiment was actually executed; see Section 8.

## 5. Run the Notebook in Order

Run every cell from top to bottom. The main stages are:

| Notebook section | Purpose |
|---|---|
| Package setup and imports | Check/install packages and import libraries |
| Configuration and diagnostics | Set experiment parameters, random seed, device, and memory monitoring |
| Starter Kit setup | Attempt to prepare Java 21, Gensim, Pyserini, and RETECO tools |
| Dataset loading | Find the ZIP, extract the five required files, and validate the inputs |
| Dataset inspection and preprocessing | Inspect queries, documents, temporal fields, and prepare text |
| Custom BM25 | Build the lexical baseline and retrieve candidate passages |
| Dense Retrieval | Encode documents and queries with `BAAI/bge-small-en-v1.5` |
| Hybrid experiments | Run Reciprocal Rank Fusion (RRF) and score-based fusion |
| Temporal experiments | Tune and apply temporal reranking |
| Evaluation and analysis | Calculate metrics, compare systems, run bootstrap comparisons, and inspect errors |
| TREC generation and validation | Write run files and run available format/scoring checks |
| Packaging | Save reports and TREC files into the output directory and ZIP archive |

### Recorded retrieval configuration

The supplied run used:

- Dense model: `BAAI/bge-small-en-v1.5`
- Document maximum sequence length: 256 tokens
- Query maximum sequence length: 512 tokens
- Maximum document text passed to the encoder: 3,000 characters
- Dense batch size: 32
- Embedding shard size: 20,000 documents
- Retrieval depth: 1,000
- TREC run depth: 100
- Primary random seed: 42
- Bootstrap seeds: 42, 1337, and 2027
- Bootstrap resamples: 1,000

The additional seeds are used for bootstrap statistical analysis; they are not three independent full model-training runs. Document embeddings are cached in `/content/outputs_1A/cache`, so completed shards can be reused if the Colab session and cache remain available.

## 6. Expected Dataset Size and Runtime Considerations

The recorded dataset contained:

- 200,252 documents
- 561 training queries
- 240 development queries

The dense encoder processes the full document collection. A GPU is strongly recommended. If Colab disconnects during embedding generation, rerun the notebook from the beginning in the same session when possible; completed embedding shards can be reused from the cache. If the runtime is reset and the cache is lost, embeddings must be generated again.

## 7. Evaluation Metrics and Recorded Results

The primary metric is **nDCG@10**. The notebook also calculates Recall@10 and Recall@100. Parameter selection and final-system selection use the training split; development results are reported separately.

The supplied output archive records these development results:

| System | nDCG@10 |
|---|---:|
| Custom BM25 | 0.07552 |
| Dense Retrieval (BGE Small) | 0.26648 |
| Hybrid (RRF) | 0.26363 |
| Hybrid (Score Fusion) | 0.26972 |
| Custom BM25 + Temporal Reranking | 0.07719 |
| **Hybrid + Temporal Reranking** | **0.27185** |

The selected system was Hybrid + Temporal Reranking:

- Train nDCG@10: 0.24981
- Dev nDCG@10: 0.27185

A new run may produce different results if the data, runtime, package versions, model revision, or hardware changes.

## 8. Official BM25 and Submission Status

**Official BM25 was not executed in the supplied recorded run.** In Cell 45, the notebook explicitly skips this experiment to protect Colab RAM and continues with the custom BM25 implementation. Therefore:

- The reported BM25 scores are from **Custom BM25**.
- Do not describe these scores as a reproduction of the published RETECO official BM25 baseline.
- The saved metadata and readiness report contain inconsistent wording about whether the official stack was available. The reliable status for the recorded experiment is **NOT RUN**. If this status is changed, update the notebook and regenerate the readiness report consistently.

The notebook generates Train and Dev run files. The Dev file (`run_1a_dev.trec`) is for local development evaluation; it is **not** an official Test submission.

The available RETECO Starter Kit format checker marked all 13 generated run files as valid with zero errors and zero warnings. The run-file scoring comparison also matched the notebook scores to within floating-point precision. These are local validation results only; they do not prove submission to or acceptance by the competition platform.

## 9. Output Location and Important Files

All generated files are written to:

```text
/content/outputs_1A/
```

Important outputs include:

| File or folder | Purpose |
|---|---|
| `evaluation_results.json` | Evaluation metrics and selected final system |
| `experiment_config.json` | Configuration, environment, package versions, and run metadata |
| `comparison_table.csv` | Comparison of retrieval systems |
| `findings.md` | Summary generated from measured results |
| `bootstrap_confidence_intervals.csv` | Bootstrap confidence intervals |
| `bootstrap_paired_comparisons.csv` | Paired system comparisons |
| `per_query_ndcg_train.csv` | Per-query Train nDCG values |
| `per_query_ndcg_dev.csv` | Per-query Dev nDCG values |
| `error_analysis_examples.md` | Selected qualitative error-analysis examples |
| `submission_readiness.csv` | Recorded readiness and validation status |
| `official_format_checker_results.csv` | TREC format-checker results |
| `official_run_file_scoring.csv` | Run-file scoring comparison |
| `official_runs/` | Organized TREC run files |
| `run_1a_dev.trec` | Final selected system's Dev predictions |

The notebook also creates:

```text
/content/outputs_1A/outputs_1A.zip
```

In Google Colab, it attempts to download this ZIP automatically. If the download does not start, open the Files panel and download `outputs_1A.zip` from `/content/outputs_1A/`.

The output archive contains reports, analysis tables, and TREC run files. It does not contain the original dataset or the large embedding/index caches.

## 10. Troubleshooting

- **No ZIP found:** make sure the dataset ZIP is uploaded to `/content/`, not just to the GitHub repository.
- **Wrong ZIP selected:** remove unrelated ZIP files from `/content/` and rerun the data-loading cell.
- **Duplicate required files inside the ZIP:** keep one copy of each required file, or ensure the intended copy is under a folder containing `history`.
- **GPU unavailable:** the notebook can fall back to CPU, but dense encoding may be much slower.
- **Colab disconnects:** rerun from the beginning. Cached embedding shards can be reused if they still exist in the current runtime.
- **Missing package:** rerun the first setup cell and check the installation output. Do not force-install a PyTorch wheel that does not match the Colab CUDA runtime.
- **Official BM25 says NOT RUN:** this is the recorded configuration; it is not a failure of the custom BM25 experiment.

## 11. Reproducing the Supplied Run

1. Start a fresh Google Colab session and select a GPU runtime.
2. Upload `NLP Project.ipynb`.
3. Upload the dataset ZIP into `/content/`.
4. Run all notebook cells in order.
5. Confirm that the input integrity checks pass.
6. Wait for dense encoding, hybrid retrieval, temporal reranking, and evaluation to finish.
7. Review `evaluation_results.json`, `comparison_table.csv`, and `submission_readiness.csv`.
8. Download `/content/outputs_1A/outputs_1A.zip` and retain it with the notebook and documentation.
