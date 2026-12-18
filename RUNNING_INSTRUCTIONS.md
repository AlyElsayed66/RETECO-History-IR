# Running Instructions – RETECO Sub-task 1A (History)

This guide describes how to run `RETECO_1A_History_V6.ipynb` in Google Colab and regenerate the retrieval experiments, evaluation reports, and TREC run files.

## 1. Recommended Environment

Use Google Colab with a GPU runtime. A GPU is strongly recommended because the notebook encodes the full document collection with a sentence-transformer model. CPU execution may be substantially slower.

The supplied recorded run reports this environment:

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

These are the versions recorded for the supplied run, not a guarantee that every future Colab session will provide identical versions or hardware.

## 2. Open the Notebook

1. Open https://colab.research.google.com/.
2. Upload `RETECO_1A_History_V6.ipynb` or open it from Google Drive.
3. Select **Runtime → Change runtime type**.
4. Choose **GPU** if available (the recorded run used a Tesla T4).
5. Run the notebook from the first cell, in order.

The notebook checks and installs its core Python packages (`sentence-transformers`, `nltk`, and `tqdm`). It also attempts to install `pytrec-eval-terrier`; if unavailable, the notebook can use its built-in nDCG implementation.

## 3. Upload the Dataset ZIP

Upload one ZIP archive containing these five files:

```text
documents.jsonl
examples_train.jsonl
examples_dev.jsonl
qrels_train.txt
qrels_dev.txt
```

Recommended procedure:

1. Open the **Files** panel on the left side of Colab.
2. Upload or drag the dataset ZIP into `/content/`.
3. Start or continue running the notebook.

The notebook searches `/content` for ZIP archives. If it does not find a ZIP, it opens the Colab upload dialog. It can also use the five files directly if they are already present as loose files in `/content`.

### Automatic extraction behavior

- The five required files may be in the ZIP root or inside subfolders.
- Other ZIP contents are ignored.
- If duplicate copies are found, the notebook prefers a copy whose containing folder name includes `history`.
- If the selection is still ambiguous, the notebook stops and reports the conflicting paths.
- Files are streamed individually into `/content/reteco_data`; the complete ZIP is not loaded into RAM.
- An already extracted file is reused only when both its size and CRC-32 checksum match the ZIP member.

If more than one ZIP is present in `/content`, the notebook tries the newest usable archive first and reports that multiple archives were found. Remove unrelated ZIP files before running if necessary.

## 4. Run All Cells in Order

Run the notebook from top to bottom. Do not skip setup, data-loading, or validation cells.

The major stages are:

| Stage | Purpose |
|---|---|
| Package setup and imports | Check/install required Python packages and import libraries |
| Configuration and diagnostics | Set experiment parameters, random seed, device, and memory monitoring |
| Starter Kit setup | Attempt to prepare Java 21, Gensim, Pyserini, and RETECO Starter Kit tools |
| Dataset loading | Find the ZIP, extract the five required files, and validate inputs |
| Preprocessing and BM25 | Prepare document/query data and run custom BM25 retrieval |
| Dense Retrieval | Encode documents and queries using `BAAI/bge-small-en-v1.5` |
| Hybrid experiments | Run RRF and score-based fusion |
| Temporal experiments | Tune and apply temporal reranking |
| Evaluation and analysis | Calculate metrics, compare systems, bootstrap results, and inspect errors |
| TREC generation and validation | Write run files and run available format/scoring checks |
| Packaging | Save reports and TREC files into the output ZIP |

The recorded configuration uses BGE Small only. Optional BGE Base and E5 Base models are disabled. The TF-IDF baseline and the additional temporal-token ablation are also disabled.

## 5. Retrieval Configuration

The recorded configuration includes:

- Dense model: `BAAI/bge-small-en-v1.5`
- Document maximum sequence length: 256 tokens
- Query maximum sequence length: 512 tokens
- Dense batch size: 32
- Embedding shard size: 20,000 documents
- Retrieval depth: 1,000
- TREC run depth: 100
- Primary random seed: 42
- Additional configured seeds: 1337 and 2027
- Bootstrap resamples: 1,000

Document embeddings are generated in shards and cached under `/content/outputs_1A/cache`, allowing completed shards to be reused if execution is interrupted and the cache remains available.

## 6. Official BM25 Dependency Note

The notebook attempts to prepare the official RETECO baseline stack using:

- Java 21 JDK
- Gensim (`LuceneBM25Model`)
- Pyserini's Lucene analyzer
- RETECO Starter Kit code

If the official baseline stack cannot be prepared, the notebook continues with its custom BM25 implementation and labels it accordingly.

**In the supplied recorded run, official BM25 reproduction was `NOT RUN` because the official stack was unavailable.** The reported BM25 scores are custom BM25 results. Do not report them as official-baseline reproduction.

The Starter Kit repository used by the notebook is:
https://github.com/DataScienceUIBK/RETECO

## 7. Evaluation and Expected Recorded Results

The main metric is nDCG@10. Recall@10 and Recall@100 are also calculated. The notebook selects the final system using training performance and then reports development performance separately.

The supplied output archive records these Dev results:

| System | nDCG@10 |
|---|---:|
| Custom BM25 | 0.07552 |
| Dense Retrieval | 0.26648 |
| Hybrid (RRF) | 0.26363 |
| Hybrid (Score Fusion) | 0.26972 |
| Custom BM25 + Temporal Reranking | 0.07719 |
| **Hybrid + Temporal Reranking** | **0.27185** |

The selected system was Hybrid + Temporal Reranking:

- Train nDCG@10: 0.24981
- Dev nDCG@10: 0.27185

These are the results in the supplied output archive. A new run may differ if the dataset, software environment, model revision, or hardware changes.

## 8. Output Location and Files

All notebook outputs are written to:

```text
/content/outputs_1A/
```

Important generated files include:

| File | Purpose |
|---|---|
| `evaluation_results.json` | Evaluation metrics and selected final system |
| `experiment_config.json` | Configuration, environment, package versions, and run metadata |
| `comparison_table.csv` | Comparison of retrieval systems |
| `findings.md` | Automatically generated summary of measured findings |
| `bootstrap_confidence_intervals.csv` | Bootstrap confidence intervals |
| `bootstrap_paired_comparisons.csv` | Paired system comparisons |
| `per_query_ndcg_train.csv` | Per-query Train nDCG values |
| `per_query_ndcg_dev.csv` | Per-query Dev nDCG values |
| `error_analysis_examples.md` | Selected qualitative error-analysis examples |
| `submission_readiness.csv` | Run readiness and validation status |
| `official_format_checker_results.csv` | TREC format-checker results |
| `official_run_file_scoring.csv` | Comparison of run-file and notebook scores |
| `official_runs/` | Organized TREC run files |

The notebook creates:

```text
/content/outputs_1A/outputs_1A.zip
```

In Google Colab, it attempts to download this ZIP automatically. If the automatic download does not start, open the Files panel and download `outputs_1A.zip` from `/content/outputs_1A/`.

The output ZIP contains reports, analysis tables, and TREC run files. It does not contain the original dataset or large embedding/index caches.

## 9. Validation Recorded in the Supplied Run

The supplied `submission_readiness.csv` and validation reports record:

- Input integrity checks: PASS, zero warnings.
- Metric verification: PASS, 12 comparisons.
- Official BM25 baseline: NOT RUN.
- Official format checker: PASS, all 13 run files.
- Official run-file scoring comparison: PASS, all 13 files.
- Internal prediction-file validation: PASS.
- Final system selection based on Train: PASS.
- Dev run is an official Test submission: NO.

The format checker reported zero errors and zero warnings for each of the 13 TREC files. The recorded run-file scores matched the notebook scores to within floating-point precision.

Passing the available Starter Kit checks does not guarantee acceptance by the competition platform. The Dev run is for local evaluation and is not an official Test submission.

## 10. Reproducing the Supplied Run

For a fresh execution:

1. Start a new Colab session and select a GPU runtime.
2. Upload the dataset ZIP into `/content/`.
3. Open `RETECO_1A_History_V6.ipynb`.
4. Run all cells in order.
5. Confirm that data-integrity checks pass.
6. Wait for Dense Retrieval, hybrid experiments, temporal reranking, and evaluation to finish.
7. Review `evaluation_results.json`, `comparison_table.csv`, and `submission_readiness.csv`.
8. Download and archive `/content/outputs_1A/outputs_1A.zip`.

Keep the notebook, original dataset ZIP, and generated output ZIP together when archiving the project.
