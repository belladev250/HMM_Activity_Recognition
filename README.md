# Human Activity Recognition using Hidden Markov Models

## Structure
- `HMM_Activity_Recognition.ipynb` — full pipeline: load, window, extract features, train HMM (Baum-Welch), decode (Viterbi), evaluate.
- `data_raw/` — training session raw exports, `data_raw/<activity>/clip_XX/`.
- `data_test/` — **genuinely unseen** test session (separate recording day/time), `data_test/<activity>/clip_01/`.
- `data_processed/` — cleaned, merged, labelled CSVs per training clip, for the GitHub repo dataset folder.
- `*.png` — exported figures.

## Final training dataset (all rubric minimums met)
| Activity | Clips | Total duration |
|---|---|---|
| Standing | 12 | 118.3s |
| Walking | 14 | 99.3s |
| Jumping | 14 | 97.3s |
| Still | 12 | 90.0s |

**Total: 52 training clips.** Plus 4 unseen test clips (1 per activity, separate session). Sampling rate: 50 Hz.

## Evaluation on truly unseen data (final result)
Overall accuracy: **50.0%** — notably lower than an earlier placeholder split (83%), which used held-out clips from the *same* training session.

| Activity | Sensitivity | Specificity | Accuracy |
|---|---|---|---|
| Standing | 29.2% | 97.2% | 80.2% |
| Walking | 0.0% | 91.8% | 69.8% |
| Jumping | 78.6% | 66.2% | 69.8% |
| Still | 90.5% | 77.3% | 80.2% |

**Key finding:** every unseen "walking" window was misclassified as "jumping" — the model did not generalize well to this activity, likely due to differences in phone position/pace between the training and test sessions. This gap between same-session and truly-unseen performance is itself an important result to discuss (see notebook Section 11 — Analysis & Reflection).

## Still needed
- Write the 4-5 page report (background, methodology, results, discussion) using the numbers above.
- Fill and export the linked assignment template as PDF.
- Push notebook + `data_processed/` + report PDF to a GitHub repo.
