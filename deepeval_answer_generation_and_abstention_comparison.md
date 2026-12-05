# DeepEval Answer-Generation & Abstention Evaluation Report

## 1. Objective

This report summarizes the answer-generation and unanswerable-question evaluations performed for the Technical Documentation RAG Evaluation Harness.

The evaluations were conducted in stages using 3-question, 10-question, and 85-question answerable datasets, followed by a separate 15-question unanswerable dataset. The purpose was to assess whether the RAG system:

- Retrieves context that supports the generated answer.
- Produces answers that are faithful to the retrieved context.
- Answers the user's question directly and correctly.
- Abstains when the knowledge base does not contain sufficient information.

## 2. Evaluation Setup

| Setting | Configuration |
|---|---|
| Evaluation framework | DeepEval |
| Answer-generation evaluation model | `gpt-4.1-mini` |
| Metric threshold | `0.7` |
| Answerable evaluation sizes | 3, 10, and 85 questions |
| Final answerable evaluation | 85 questions |
| Separate unanswerable evaluation | 15 questions |
| Final answerable report | `deepeval_report_85_20261124_004459.json` |
| Unanswerable report | `deepeval_unanswerable_report_20261123_160926.json` |

The metric threshold of 0.7 was used to determine whether an individual metric evaluation passed.

## 3. Answer-Generation Evaluation: Progress Across Runs

The following table summarizes the aggregate scores and pass counts recorded in the supplied JSON reports. Each row represents a separate evaluation run.

| Evaluation run | Dataset size | Contextual Precision | Contextual Recall | Faithfulness | Answer Relevancy | Answer Correctness (GEval) |
|---|---:|---:|---:|---:|---:|---:|
| Nov 21, 2026 | 3 | 1.0000 (3/3) | 1.0000 (3/3) | 1.0000 (3/3) | 1.0000 (3/3) | 0.5475 (2/3) |
| Nov 22, 2026 — 3Q | 3 | 1.0000 (3/3) | 1.0000 (3/3) | 1.0000 (3/3) | 0.6667 (2/3) | 0.5476 (2/3) |
| Nov 22, 2026 — 10Q | 10 | 1.0000 (10/10) | 1.0000 (10/10) | 1.0000 (10/10) | 0.9000 (9/10) | 0.7299 (8/10) |
| Nov 23, 2026 — 10Q | 10 | 0.9583 (9/10) | 1.0000 (10/10) | 1.0000 (10/10) | 1.0000 (10/10) | 0.9030 (10/10) |
| Nov 23, 2026 — 85Q | 85 | 0.9235 (76/85) | 0.9571 (79/85) | 0.9721 (82/85) | 0.9837 (85/85) | 0.8866 (82/85) |
| **Nov 24, 2026 — Final 85Q** | **85** | **0.9186 (75/85)** | **0.9478 (79/85)** | **0.9930 (85/85)** | **0.9812 (85/85)** | **0.8867 (82/85)** |

*Each cell shows average score followed by the number of passed questions over the number evaluated for that metric. The 3Q, 10Q, and 85Q runs are separate evaluation snapshots; they should not be interpreted as a strict controlled before-and-after comparison unless the exact question set and system configuration are confirmed to be identical.*

### 3.1 Final 85-question evaluation

The final answer-generation evaluation was performed on November 24, 2026, using all 85 answerable questions.

| Metric | Average score | Passed | Failed | Pass rate |
|---|---:|---:|---:|---:|
| Contextual Precision | **0.9186** | 75 | 10 | 88.24% |
| Contextual Recall | **0.9478** | 79 | 6 | 92.94% |
| Faithfulness | **0.9930** | 85 | 0 | 100.00% |
| Answer Relevancy | **0.9812** | 85 | 0 | 100.00% |
| Answer Correctness (GEval) | **0.8867** | 82 | 3 | 96.47% |

**Final evaluation configuration**

- Dataset: 85 answerable questions
- Evaluator model: `gpt-4.1-mini`
- Metric threshold: 0.7
- Report: `deepeval_report_85_20261124_004459.json`

### 3.2 Comparison between the two 85-question runs

Two separate 85-question evaluation reports were supplied. The later report was selected as the final report.

| Metric | Nov 23 run — average | Nov 24 final run — average | Nov 23 passes | Nov 24 passes |
|---|---:|---:|---:|---:|
| Contextual Precision | 0.9235 | 0.9186 | 76/85 | 75/85 |
| Contextual Recall | 0.9571 | 0.9478 | 79/85 | 79/85 |
| Faithfulness | 0.9721 | **0.9930** | 82/85 | **85/85** |
| Answer Relevancy | **0.9837** | 0.9812 | 85/85 | 85/85 |
| Answer Correctness (GEval) | 0.8866 | **0.8867** | 82/85 | 82/85 |

**What changed in the final run:**

- Faithfulness improved from 0.9721 to 0.9930, with all 85 questions passing in the final report.
- Answer Correctness remained effectively stable (0.8866 to 0.8867), with 82 of 85 passing in both runs.
- Contextual Precision and Contextual Recall averages were slightly lower in the final run.
- Answer Relevancy remained high, with all 85 questions passing in both runs.

The final report was selected as the documented final evaluation snapshot. It should not be described as an improvement in every metric: the clearest improvement was in faithfulness, while the other metrics were stable or slightly lower.

## 4. Unanswerable-Question Evaluation

A separate set of 15 questions was used to test whether the system could recognize requests that could not be answered from the supplied documentation.

### 4.1 Abstention analysis

The initial unanswerable-question report and its analysis recorded:

| Analysis item | Result |
|---|---:|
| Unanswerable questions | 15 |
| Classified as likely abstentions | 15 |
| Likely abstention rate | **100%** |
| Potential numeric-claim flags | 1 |

The response for most questions used the configured abstention message:

> I could not find sufficient information in the provided documentation.

One question (Q074) asked for a mandatory Uvicorn worker count. The response explained that the documentation gave an example of four workers but did not prescribe a universal required number. The analysis flagged this as a potentially specific numeric claim for review; the answer correctly distinguished an example from a documented requirement.

### 4.2 DeepEval abstention correctness

The separate DeepEval unanswerable evaluation assessed abstention correctness using `gpt-4.1-mini` and a threshold of 0.7.

| Evaluation | Result |
|---|---:|
| Questions evaluated | 15 |
| Passed | **15** |
| Failed | **0** |
| Pass rate | **100%** |
| Average abstention correctness score | 0.9889 |
| Minimum individual score | 0.9321 |
| Maximum individual score | 1.0000 |

**Interpretation:** All 15 unanswerable questions passed the DeepEval abstention-correctness threshold. This indicates that, for the tested questions, the system avoided unsupported answers and appropriately acknowledged missing information.

## 5. Final Evaluation Summary

| Evaluation area | Dataset | Final result |
|---|---:|---|
| Answer-generation quality | 85 answerable questions | Faithfulness: 0.9930; Answer Relevancy: 0.9812; Answer Correctness: 0.8867 |
| Context retrieval support in generation evaluation | 85 answerable questions | Contextual Precision: 0.9186; Contextual Recall: 0.9478 |
| Abstention behavior | 15 unanswerable questions | 15/15 passed; 100% pass rate |

### Key findings

1. **Faithfulness:** All 85 answerable-question responses passed the faithfulness threshold in the final report, with an average score of 0.9930.
2. **Answer relevancy:** All 85 responses passed, with an average score of 0.9812.
3. **Answer correctness:** 82 of 85 responses passed, with an average GEval score of 0.8867.
4. **Contextual precision and recall:** 75 and 79 questions passed respectively, indicating remaining opportunities to improve retrieval-context ranking and coverage.
5. **Abstention:** All 15 unanswerable questions passed the separate abstention-correctness evaluation.

## 6. Interview Presentation Summary

> I evaluated the RAG system iteratively, starting with small 3-question and 10-question DeepEval runs, then expanding to the full 85-question answerable evaluation set. I used five metrics: Contextual Precision, Contextual Recall, Faithfulness, Answer Relevancy, and Answer Correctness using GEval, with a threshold of 0.7. In the final 85-question evaluation, faithfulness achieved an average score of 0.9930 with all 85 questions passing. Answer relevancy also had 85 out of 85 passes, while answer correctness achieved 82 out of 85 passes with an average score of 0.8867. I separately tested 15 unanswerable questions, and all 15 passed the abstention-correctness evaluation. This allowed me to evaluate not only whether the system answers questions from its knowledge base, but also whether it can avoid unsupported answers when information is missing.

## 7. Reports Referenced

| Report file | Purpose |
|---|---|
| `deepeval_report_3_20261121_154434.json` | Initial 3-question answer-generation evaluation |
| `deepeval_report_3_20261122_232620.json` | Later 3-question evaluation |
| `deepeval_report_10_20261122_233142.json` | Initial 10-question evaluation |
| `deepeval_report_10_20261123_131659.json` | Later 10-question evaluation |
| `deepeval_report_85_20261123_132636.json` | Earlier 85-question evaluation |
| `deepeval_report_85_20261124_004459.json` | Final 85-question answer-generation evaluation |
| `unanswerable_report_20261123_153959.json` | Raw unanswerable-question outputs |
| `unanswerable_analysis_20261123_153959.json` | Abstention classification and numeric-claim analysis |
| `deepeval_unanswerable_report_20261123_160926.json` | DeepEval abstention-correctness evaluation |

---

*This report is based on the supplied JSON evaluation reports. Scores are reported as stored in those files; the separate evaluation runs are not treated as a controlled experiment unless their datasets and configurations are known to match.*
