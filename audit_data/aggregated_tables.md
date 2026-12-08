# Aggregated Non-Personal Audit Tables

All tables below are derived directly from the study dataset without exposing raw comment text or user identities.

## 1. VADER Confusion Matrix (n = 200)

| Actual \\ Predicted | Positive | Neutral | Negative | Total |
|---|---:|---:|---:|---:|
| **Positive** | 44 | 9 | 11 | 64 |
| **Neutral** | 15 | 18 | 4 | 37 |
| **Negative** | 29 | 30 | 40 | 99 |
| **Total** | 88 | 57 | 55 | 200 |

## 2. DistilBERT Confusion Matrix (n = 200)

| Actual \\ Predicted | Positive | Neutral | Negative | Total |
|---|---:|---:|---:|---:|
| **Positive** | 36 | 3 | 25 | 64 |
| **Neutral** | 20 | 2 | 15 | 37 |
| **Negative** | 29 | 13 | 57 | 99 |
| **Total** | 85 | 18 | 97 | 200 |

## 3. Inter-Model Agreement Matrix (n = 3,082)

Agreement = 1,720 / 3,082 (55.81%), Cohen's kappa = 0.3144.

| VADER \\ DistilBERT | Positive | Neutral | Negative | Total |
|---|---:|---:|---:|---:|
| **Positive** | 822 | 75 | 509 | 1406 |
| **Neutral** | 259 | 107 | 378 | 744 |
| **Negative** | 79 | 62 | 791 | 932 |
| **Total** | 1160 | 244 | 1678 | 3082 |

## 4. CSR vs. CSiR Contingency Table (VADER Predictions, n = 3,082)

| Event Type | Positive | Neutral | Negative | Total |
|---|---:|---:|---:|---:|
| **CSR** | 661 | 231 | 342 | 1234 |
| **CSiR** | 745 | 513 | 590 | 1848 |
| **Total** | 1406 | 744 | 932 | 3082 |
