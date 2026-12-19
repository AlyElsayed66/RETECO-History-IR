# RETECO – SemEval-2027 Task 1 – Track 1 – Sub-task 1A (History)

## Project Overview

This project investigates **temporal information retrieval** for the History domain of RETECO Sub-task 1A. Given a historical query, the system retrieves and ranks relevant passages from the provided document collection.

The notebook compares lexical retrieval, semantic retrieval, and hybrid retrieval. It also evaluates whether temporal reranking improves the ranking of relevant passages.

## Repository Contents

```text
RETECO-History-IR/
├── NLP Project.ipynb
├── NLP Project Output.zip
├── README.md
├── requirements.txt
└── RUNNING_INSTRUCTIONS.md
```

- **`NLP Project.ipynb`** – the executable Google Colab/Jupyter notebook containing the complete retrieval and evaluation workflow.
- **`NLP Project Output.zip`** – saved experiment reports, evaluation tables, validation results, and TREC run files from the recorded run.
- **`requirements.txt`** – Python dependencies and the versions recorded for the experiment.
- **`RUNNING_INSTRUCTIONS.md`** – step-by-step instructions for running the notebook and regenerating the outputs.

The original RETECO dataset is not included in this repository. It must be obtained separately and uploaded to Colab as described below.

## Dataset

The notebook expects one ZIP archive containing these five files:

| File | Description |
|---|---|
| `documents.jsonl` | Historical document collection |
| `examples_train.jsonl` | Training queries |
| `examples_dev.jsonl` | Development queries |
| `qrels_train.txt` | Relevance judgments for training queries |
| `qrels_dev.txt` | Relevance judgments for development queries |

The recorded run processed **200,252 documents**, **561 training queries**, and **240 development queries**. The notebook validates the required files and extracts them to `/content/reteco_data`.

## Retrieval Methods

The notebook implements and evaluates the following systems:

1. **Custom BM25** – lexical retrieval based on query–document term matching. This is the BM25 implementation used in the recorded experiment.
2. **Dense Retrieval** – semantic retrieval using the pretrained `BAAI/bge-small-en-v1.5` sentence-transformer model.
3. **Hybrid Retrieval (RRF)** – combines the BM25 and dense rankings using Reciprocal Rank Fusion.
4. **Score-based Fusion** – combines normalized BM25 and dense retrieval scores.
5. **Temporal Reranking** – adjusts the order of top-ranked candidates using temporal information.
6. **Hybrid + Temporal Reranking** – applies temporal reranking to the hybrid RRF results.

The recorded configuration uses BGE Small. The optional BGE Base and E5 Base models are disabled. The TF-IDF baseline and the additional temporal-token ablation are also disabled.

## Evaluation

The primary metric is **nDCG@10**. The notebook also reports Recall@10 and Recall@100. Retrieval and reranking parameters, as well as the final system, are selected using the training split; development results are then reported separately.

### Recorded Development Results

| System | nDCG@10 |
|---|---:|
| Custom BM25 | 0.07552 |
| Dense Retrieval (BGE Small) | 0.26648 |
| Hybrid (RRF) | 0.26363 |
| Hybrid (Score Fusion) | 0.26972 |
| Custom BM25 + Temporal Reranking | 0.07719 |
| **Hybrid (RRF) + Temporal Reranking** | **0.27185** |

The selected system was **Hybrid + Temporal Reranking**, selected using training performance:

- Train nDCG@10: **0.24981**
- Dev nDCG@10: **0.27185**

These values are the results recorded in the supplied output archive. They are not official test-set or leaderboard results.

## Validation and Reproducibility

The supplied output archive records the following checks:

- All five input files passed the notebook's integrity checks with zero warnings.
- The evaluation metric was checked against the available `pytrec_eval` and RETECO scorer implementations.
- All **13 generated TREC run files** passed the RETECO Starter Kit format checker with zero errors and zero warnings.
- The scores recalculated from the generated run files matched the notebook's scores (maximum recorded absolute difference below `1e-6`).
- The final system was selected using training performance only.

These checks validate the local run files using the available Starter Kit tools. They do **not** prove that a file was submitted to or accepted by the competition platform.

## Important Experimental Status and Limitations

- **Official BM25 reproduction was not executed in the recorded run.** The notebook's BM25 experiment is the custom implementation. Cell 45 explicitly skips the official BM25 run to protect Colab RAM. The saved metadata and readiness report contain inconsistent wording about whether the official stack was available; therefore, the safe and accurate status is **NOT RUN**, not “official baseline reproduced” and not a confirmed failure to install the stack.
- **The Dev run is not an official Test submission.** `run_1a_dev.trec` contains predictions for local development evaluation only.
- **Competition-platform acceptance was not verified.** Passing the local format checker does not guarantee acceptance by the competition submission platform.
- Results may vary if the dataset, runtime, package versions, model revision, or hardware changes.
- The notebook's recorded environment used a Tesla T4 GPU. A GPU is strongly recommended for encoding the full document collection.

## Output Files

The notebook writes generated files to:

```text
/content/outputs_1A/
```

The outputs include:

- `evaluation_results.json` – metrics and selected final system.
- `experiment_config.json` – experiment configuration, runtime environment, and package versions.
- `comparison_table.csv` – retrieval-system comparison.
- `findings.md` – summary generated from measured results.
- `bootstrap_confidence_intervals.csv` and `bootstrap_paired_comparisons.csv` – statistical comparison outputs.
- `per_query_ndcg_train.csv` and `per_query_ndcg_dev.csv` – per-query evaluation results.
- `error_analysis_examples.md` and related files – qualitative and quantitative error analysis.
- `submission_readiness.csv` – recorded readiness checks.
- `official_format_checker_results.csv` and `official_run_file_scoring.csv` – local TREC validation and scoring comparisons.
- `run_*.trec` and `official_runs/` – generated TREC run files.

The notebook also creates `/content/outputs_1A/outputs_1A.zip`. The uploaded `NLP Project Output.zip` is the archived output package from the recorded run. The output archive does not contain the original dataset or the large embedding/index caches.

## Team Contributions

| Team member | Student ID | Assigned responsibility |
|---|---:|---|
| Aly Elsayed Nagy | 2305424 | GitHub Repository + Code |
| Mohamed Hamed Kamal | 2305376 | GitHub Repository + Code |
| Mohamed Essam | 2305468 | Report |
| Ahmed Alaa | 2305445 | Report |
| Mahmoud Amir Abdlhady | 2205148 | Presentation + Scientific Paper |

This table records the team's assigned responsibilities. The final submitted report/paper should accurately describe each member's actual contributions.

## How to Run

For the full setup, dataset upload procedure, execution order, and output instructions, see **[RUNNING_INSTRUCTIONS.md](RUNNING_INSTRUCTIONS.md)**.

## References and Tools

- RETECO Starter Kit: https://github.com/DataScienceUIBK/RETECO
- Dense encoder: `BAAI/bge-small-en-v1.5` (Hugging Face model repository).

Generative AI assistance was used during project development for code-related explanations, debugging support, and documentation preparation. The team is responsible for reviewing the code, verifying the reported results, and understanding the submitted work. Any final AI-use disclosure should be checked against the course's policy and the team's actual use of AI tools.
