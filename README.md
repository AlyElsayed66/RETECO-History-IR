# RETECO – SemEval-2027 Task 1 – Track 1 – Sub-task 1A (History)

## Project Overview

This project studies temporal information retrieval for the **History** domain of RETECO Sub-task 1A. Given a query, the system retrieves and ranks relevant historical passages from the provided document collection.

The notebook compares lexical retrieval, semantic retrieval, and hybrid retrieval. It also investigates whether temporal reranking improves the ranking of relevant passages.

## Dataset

The notebook expects one ZIP archive containing these five files:

| File | Description |
|---|---|
| `documents.jsonl` | Historical document collection |
| `examples_train.jsonl` | Training queries |
| `examples_dev.jsonl` | Development queries |
| `qrels_train.txt` | Relevance judgments for training queries |
| `qrels_dev.txt` | Relevance judgments for development queries |

The recorded run loaded **200,252 documents**, **561 training queries**, and **240 development queries**. The notebook checks the required files and extracts them to `/content/reteco_data`.

## Methods

The experiments implemented in the notebook are:

1. **Custom BM25:** lexical retrieval based on query–document term matching. This is the BM25 implementation actually used in the recorded run.
2. **Dense Retrieval:** semantic retrieval using the pretrained `BAAI/bge-small-en-v1.5` sentence-transformer model.
3. **Hybrid Retrieval (RRF):** combines the BM25 and dense rankings using Reciprocal Rank Fusion.
4. **Score-based Fusion:** combines the BM25 and dense retrieval scores.
5. **Temporal Reranking:** adjusts the ranking of the top retrieved candidates using temporal information.
6. **Hybrid + Temporal Reranking:** applies temporal reranking to the hybrid RRF results.

The optional dense models (`BAAI/bge-base-en-v1.5` and `intfloat/e5-base-v2`) are disabled in the recorded configuration. The TF-IDF baseline and the additional temporal-token ablation are also disabled.

## Evaluation

The primary metric is **nDCG@10**. Recall@10 and Recall@100 are also reported. Parameters and the final system are selected using the training split; development results are reported separately.

### Recorded Development Results

| System | nDCG@10 |
|---|---:|
| Custom BM25 | 0.07552 |
| Dense Retrieval (BGE Small) | 0.26648 |
| Hybrid (RRF) | 0.26363 |
| Hybrid (Score Fusion) | 0.26972 |
| Custom BM25 + Temporal Reranking | 0.07719 |
| **Hybrid (RRF) + Temporal Reranking** | **0.27185** |

The final system was selected using training performance. Its recorded scores were **0.24981 nDCG@10 on Train** and **0.27185 nDCG@10 on Dev**.

## Validation and Reproducibility

The saved output archive records the following checks:

- All five input files passed the notebook's input-integrity checks (zero warnings).
- The evaluation metric was verified against the available `pytrec_eval` and RETECO scorer implementations.
- All **13 generated TREC run files** passed the RETECO Starter Kit format checker, with zero errors and zero warnings.
- The official run-file scores matched the notebook's scores (maximum recorded absolute difference below `1e-6`).
- The final system was selected using training performance only.

These checks validate the generated run files with the available Starter Kit tools. They do **not** establish acceptance by the competition submission platform.

## Project Files

```text
RETECO-Project/
├── RETECO_1A_History_V6.ipynb
├── README.md
├── requirements.txt
├── RUNNING_INSTRUCTIONS.md
└── outputs_1A.zip
```

The generated `outputs_1A.zip` contains evaluation reports, configuration and analysis files, TREC run files, and the `official_runs/` directory. It does not include the original dataset or the large embedding/index caches.

## Team Contributions

| Team member | Student ID | Assigned responsibility |
|---|---:|---|
| Aly Elsayed Nagy | 2305424 | GitHub Repository |
| Mohamed Hamed Kamal | 2305376 | GitHub Repository |
| Mohamed Essam | 2305468 | Scientific Paper |
| Ahmed Alaa | 2305445 | Scientific Paper |
| Mahmoud Amir Abdlhady | 2205148 | Presentation |

The table lists the team's agreed task allocation.

## Important Limitations

- **Official BM25 reproduction was not run.** The saved `submission_readiness.csv` reports `NOT RUN` because the official BM25 stack was unavailable in that execution. The reported BM25 results are from the notebook's custom implementation; they must not be described as a reproduction of the published official baseline.
- **The Dev run is not a Test submission.** `run_1a_dev.trec` contains predictions for local development evaluation and is explicitly marked as not being an official test submission.
- **Competition-platform acceptance was not verified.** The available Starter Kit format checker passed all 13 run files, but this does not guarantee acceptance by the competition platform.
- Results can vary if the dataset, runtime, package versions, model revision, or hardware changes.

## External Resources and AI Assistance

- RETECO Starter Kit: https://github.com/DataScienceUIBK/RETECO
- Dense encoder: `BAAI/bge-small-en-v1.5` (Hugging Face model repository).

Generative AI assistance was used during project development for code-related explanations, debugging support, and documentation preparation. The team remains responsible for reviewing the code, verifying the reported results, and understanding the submitted work. Any final submission disclosure should be checked against the course's exact AI-use policy and the team's actual use of AI tools.
