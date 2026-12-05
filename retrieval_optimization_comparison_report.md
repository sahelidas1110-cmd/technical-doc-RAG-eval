# Retrieval Optimization & Final Configuration Selection

## 1. Purpose

This report documents the retrieval experiments performed for the Technical Documentation RAG Evaluation Harness and explains the evidence behind the final retrieval configuration.

The experiments covered chunk size and overlap, embedding models, query rewriting, dense versus hybrid retrieval, reranking, Top-K selection, and retrieval-distance thresholding.

## 2. Final Retrieval Configuration

| Parameter | Final selection |
|---|---|
| Chunk size | **400** |
| Chunk overlap | **80** |
| Embedding model | **`text-embedding-3-large`** |
| Retrieval strategy | **Dense retrieval** |
| Top-K | **3** |
| Retrieval distance threshold | **1.15** |

### Final aggregate retrieval metrics

| Metric | Final result |
|---|---:|
| Precision@3 | **0.8725** |
| Recall@3 | **0.9941** |
| Hit Rate@3 | **1.0000** |
| MRR | **0.9765** |

These are the final aggregate retrieval results supplied for the project. A Hit Rate@3 of 1.0000 means that at least one relevant result was retrieved within the top three for every evaluated answerable query.

## 3. Experiment-by-Experiment Comparison

### 3.1 Chunk size and overlap

The initial reference configuration used a chunk size of 800 and an overlap of 120.

| Configuration | Chunk size / overlap | Precision@3 | Recall@3 | Hit Rate@3 | MRR |
|---|---:|---:|---:|---:|---:|
| Reference | 800 / 120 | 0.8098 | **0.9882** | 0.9882 | 0.9412 |
| C1 | **400 / 80** | **0.8431** | 0.9765 | 0.9882 | 0.9471 |
| C2 | 600 / 100 | 0.8275 | 0.9706 | 0.9882 | 0.9412 |
| C3 | 1000 / 150 | 0.8098 | 0.9706 | 0.9882 | **0.9569** |

**Decision: 400 / 80 was selected.**

- 400/80 achieved the highest Precision@3 among the chunking configurations.
- It improved MRR over the 800/120 reference.
- Its Recall@3 was slightly lower than the reference.
- 1000/150 achieved the highest MRR in this comparison, but had lower precision and recall than 400/80.

**Rationale:** 400/80 was selected as a balanced configuration, particularly considering precision and ranking quality. It did not lead every individual metric.

### 3.2 Embedding model

Both embedding models were compared with chunk size 400 and overlap 80.

| Embedding model | Chunk size / overlap | Precision@3 | Recall@3 | Hit Rate@3 | MRR |
|---|---:|---:|---:|---:|---:|
| `text-embedding-3-small` | 400 / 80 | 0.8431 | 0.9765 | 0.9882 | 0.9471 |
| **`text-embedding-3-large`** | **400 / 80** | **0.8725** | **0.9941** | **1.0000** | **0.9765** |

**Decision: `text-embedding-3-large` was selected.**

It outperformed `text-embedding-3-small` on all four reported metrics:

| Metric | `text-embedding-3-small` | `text-embedding-3-large` | Change |
|---|---:|---:|---:|
| Precision@3 | 0.8431 | 0.8725 | +0.0294 |
| Recall@3 | 0.9765 | 0.9941 | +0.0176 |
| Hit Rate@3 | 0.9882 | 1.0000 | +0.0118 |
| MRR | 0.9471 | 0.9765 | +0.0294 |

**Rationale:** With chunking held constant at 400/80, `text-embedding-3-large` improved every reported retrieval metric. This is the strongest direct evidence supporting the final embedding-model choice.

### 3.3 Query rewriting

The initial query-rewriting prompt was compared with a revised prompt.

| Metric | Initial Prompt | Revised Prompt |
|---|---:|---:|
| Precision@3 | 0.8275 | **0.8333** |
| Recall@3 | **0.9824** | **0.9824** |
| Hit Rate@3 | **1.0000** | 0.9882 |
| MRR | **0.9588** | 0.9471 |

**Decision: The initial query-rewriting prompt was selected as preferred.**

- The revised prompt produced a small improvement in Precision@3 (0.8333 versus 0.8275).
- Recall@3 was identical for both prompts.
- The initial prompt achieved a higher Hit Rate@3 (1.0000 versus 0.9882).
- The initial prompt also achieved a higher MRR (0.9588 versus 0.9471).

**Rationale:** Although the revised prompt had slightly higher precision, the initial prompt was preferred because it retained perfect hit rate and ranked relevant results better overall, as reflected by its higher MRR. This was a trade-off-based selection rather than a claim that the initial prompt led every metric.

### 3.4 Dense retrieval versus hybrid retrieval

The hybrid configuration combined dense retrieval, BM25, and Reciprocal Rank Fusion (RRF).

| Retrieval strategy | Precision@3 | Recall@3 | Hit Rate@3 | MRR |
|---|---:|---:|---:|---:|
| Dense retrieval | **0.8431** | **0.9765** | **0.9882** | 0.9471 |
| Hybrid retrieval (Dense + BM25 + RRF) | 0.8255 | 0.9647 | 0.9647 | **0.9529** |

**Decision: Dense retrieval was retained.**

| Metric | Better result | Difference |
|---|---|---:|
| Precision@3 | Dense retrieval | +0.0176 |
| Recall@3 | Dense retrieval | +0.0118 |
| Hit Rate@3 | Dense retrieval | +0.0235 |
| MRR | Hybrid retrieval | +0.0058 |

**Rationale:** Dense retrieval achieved stronger precision, recall, and hit rate. Hybrid retrieval had a small MRR advantage, but did not provide a consistent improvement across the metrics.

### 3.5 Reranking

| Metric | Dense baseline | Dense + reranking |
|---|---:|---:|
| Precision@3 | **0.8431** | 0.7784 |
| Recall@3 | 0.9765 | **0.9941** |
| Hit Rate@3 | 0.9882 | **1.0000** |
| MRR | 0.9471 | 0.9471 |

**Interpretation:**

- Reranking improved Recall@3 and Hit Rate@3.
- Precision@3 decreased from 0.8431 to 0.7784.
- MRR remained unchanged.

Reranking increased retrieval coverage but reduced precision and did not improve MRR. Based on these results, reranking was not retained in the final configuration.

### 3.6 Top-K selection

| K | Precision@K | Recall@K | Hit Rate@K | MRR |
|---:|---:|---:|---:|---:|
| 1 | **0.9529** | 0.9294 | 0.9529 | 0.9529 |
| **3** | 0.8725 | 0.9941 | **1.0000** | **0.9765** |
| 5 | 0.7739 | 0.9941 | 1.0000 | 0.9765 |
| 8 | 0.6882 | **1.0000** | 1.0000 | 0.9765 |
| 10 | 0.6302 | **1.0000** | 1.0000 | 0.9765 |

**Decision: Top-K = 3 was selected.**

| K value | Observation |
|---:|---|
| 1 | Highest precision, but lower recall and hit rate |
| 3 | High recall, perfect hit rate, and the best MRR reported in the sweep |
| 5 | Same recall, hit rate, and MRR as K=3, but lower precision |
| 8 | Full recall, but substantially lower precision |
| 10 | Full recall, but the lowest precision in the sweep |

**Rationale:** K=3 provided a strong balance between retrieval coverage and precision. Increasing K beyond 3 did not improve hit rate or MRR in this experiment, while precision declined.

### 3.7 Retrieval-distance threshold

| Threshold | Precision@3 | Recall@3 | Hit Rate@3 | MRR | Average accepted chunks |
|---:|---:|---:|---:|---:|---:|
| 1.00 | 0.8000 | 0.9529 | 0.9529 | 0.9118 | 2.66 |
| **1.05** | **0.8294** | 0.9882 | 0.9882 | 0.9412 | 2.81 |
| 1.10 | 0.8235 | 0.9882 | 0.9882 | 0.9412 | 2.87 |
| 1.20 | 0.8157 | 0.9882 | 0.9882 | 0.9412 | 2.98 |

**What the supplied sweep shows:**

- Threshold 1.05 achieved the highest Precision@3 in the supplied sweep.
- Thresholds 1.05, 1.10, and 1.20 had the same Recall@3, Hit Rate@3, and MRR.
- The average number of accepted chunks increased as the threshold increased across the tested values.
- Threshold 1.00 had lower recall, hit rate, and MRR.

**Final selected threshold: 1.15.**

The final deployed threshold was later set to 1.15 after additional testing. The numerical result for that additional 1.15 test was not included in the supplied threshold table. Therefore, 1.15 is documented here as the final selected value, but the available sweep alone does not prove that it was the best-performing threshold.

## 4. Consolidated Decision Matrix

| Component | Alternatives evaluated | Evidence supporting the decision | Final decision |
|---|---|---|---|
| Chunking | 800/120, 400/80, 600/100, 1000/150 | 400/80 achieved the highest Precision@3 in the chunking comparison and improved MRR over the reference | **400 / 80** |
| Embedding model | `text-embedding-3-small`, `text-embedding-3-large` | Large outperformed small on all four metrics with chunking held at 400/80 | **`text-embedding-3-large`** |
| Retrieval strategy | Dense, hybrid (Dense + BM25 + RRF) | Dense had higher precision, recall, and hit rate; hybrid had a small MRR advantage | **Dense retrieval** |
| Reranking | Dense baseline, dense + reranking | Reranking improved recall and hit rate but reduced precision and did not change MRR | **No reranking** |
| Top-K | 1, 3, 5, 8, 10 | K=3 achieved high recall, perfect hit rate, and the same MRR as larger K values, with better precision than K=5/8/10 | **3** |
| Distance threshold | 1.00, 1.05, 1.10, 1.20; final 1.15 after additional testing | 1.05 led the supplied sweep on precision; the 1.15 test result was not supplied | **1.15** |
| Query rewriting | Initial prompt, revised prompt | Initial prompt had higher Hit Rate@3 and MRR; revised prompt had slightly higher Precision@3; Recall@3 was equal | **Initial prompt preferred** |

## 5. Why This Final Configuration?

The final configuration was:

**400/80 chunking + `text-embedding-3-large` + dense retrieval + Top-K 3 + distance threshold 1.15.**

The engineering rationale was:

1. **Chunking:** 400/80 provided the strongest precision in the chunking comparison and improved MRR over the initial 800/120 reference.
2. **Embedding model:** `text-embedding-3-large` outperformed `text-embedding-3-small` across all four retrieval metrics when both used 400/80 chunking.
3. **Retrieval strategy:** Dense retrieval achieved stronger precision, recall, and hit rate than the tested hybrid approach.
4. **Reranking:** Reranking increased recall and hit rate but reduced precision and did not improve MRR.
5. **Top-K:** K=3 achieved high recall, perfect hit rate, and strong MRR without the precision reduction observed at larger K values.
6. **Threshold:** 1.15 was the final value selected after additional testing. Its specific test result should be added when available to make this choice fully auditable.

## 6. Final Retrieval Performance

| Metric | Final result | Interpretation |
|---|---:|---|
| Precision@3 | **0.8725** | Strong relevance among the retrieved top-three results |
| Recall@3 | **0.9941** | Nearly all relevant evidence was retrieved within the top three |
| Hit Rate@3 | **1.0000** | At least one relevant result was retrieved for every evaluated query |
| MRR | **0.9765** | The first relevant result was generally ranked near the top |

These are retrieval metrics, not answer-generation accuracy metrics. Answer quality is evaluated separately by the project's RAG evaluation framework.

## 7. Notes on Experimental Comparability

- The supplied experiments do not all use the same baseline values. For example, the chunking, query-rewriting, hybrid, and reranking comparisons include a dense baseline with Precision@3 of 0.8431, while the initial reference and query-rewriting comparison use 0.8098. The reported values have been preserved as supplied rather than combined into a single artificial comparison.
- The embedding-model comparison is explicitly aligned on chunk size and overlap: both models were tested with 400/80.
- The final aggregate metrics (0.8725 Precision@3, 0.9941 Recall@3, 1.0000 Hit Rate@3, and 0.9765 MRR) match the supplied `text-embedding-3-large`, 400/80, Top-K 3 result.
- The numerical result for the final threshold of 1.15 was not supplied.
- No single configuration won every metric in every experiment. The final configuration reflects a balance across retrieval quality measures.

## 8. Interview Presentation Summary

> I optimized the retrieval pipeline through experiments rather than choosing parameters arbitrarily. I compared chunk sizes and overlaps, embedding models, dense and hybrid retrieval, reranking, Top-K values, query rewriting, and distance thresholds. The 400/80 chunking configuration provided a strong precision and ranking balance. With that chunking setup, `text-embedding-3-large` outperformed `text-embedding-3-small` across all four retrieval metrics. Dense retrieval was retained because it achieved stronger precision, recall, and hit rate than the tested hybrid approach. Reranking improved coverage but reduced precision, while Top-K 3 provided high recall and a perfect hit rate without the precision loss seen at larger K values. The final reported retrieval metrics were 0.8725 Precision@3, 0.9941 Recall@3, 1.0000 Hit Rate@3, and 0.9765 MRR.

---

*Prepared from the experiment results supplied for this project. Update the threshold section if the separate 1.15 experiment report becomes available.*
