# VADER vs. DistilBERT for YouTube Comment Sentiment Analysis in CSR and CSiR Events

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hammamjeunnes/sentiment-csr-csir/blob/main/sentiment_research_shippable.ipynb)

Supporting code and non-personal audit artifacts for the comparative sentiment analysis study evaluating lexicon-based **VADER** (`vaderSentiment`) and distilled transformer **DistilBERT** (`lxyuan/distilbert-base-multilingual-cased-sentiments-student`) on public YouTube comments across two CSR campaigns and two CSiR controversies.

## Repository Contents

| Path | Description |
|---|---|
| `sentiment_research_shippable.ipynb` | Complete end-to-end Python notebook: YouTube Data API v3 scraping (or local CSV loading), dual preprocessing, stratified equal-allocation sampling, VADER & DistilBERT inference, runtime/memory benchmarking, evaluation metrics, majority-class baseline, McNemar & paired bootstrap significance tests, 4-condition equal-input ablation, and CSR vs. CSiR statistical comparisons (χ², Cramér's V, two-proportion z-tests, Cohen's h, Odds Ratios). |
| `audit_data/comment_ids.csv` | All 3,082 clean `comment_id` values with `video_id`, `company_name`, and `event_type` for YouTube Data API v3 rehydration (no comment text or user identifiers). |
| `audit_data/eval_predictions_no_text.csv` | Text-free evaluation table (`n = 200`) containing `comment_id`, video metadata, human `ground_truth`, `vader_pred`, and `distilbert_pred` so reviewers can independently verify all metrics, confusion matrices, McNemar tests, and paired bootstrap CIs. |
| `audit_data/corpus_predictions_no_text.csv` | Text-free corpus prediction table (`n = 3,082`) containing `comment_id`, video metadata, `vader_pred`, and `distilbert_pred` for independent verification of inter-model agreement (3×3 matrix, Cohen's κ) and CSR vs. CSiR contingency tests. |
| `audit_data/aggregated_tables.md` | Human-readable summary of the aggregated 3×3 confusion matrices, 3×3 inter-model agreement matrix, and 2×3 CSR vs. CSiR contingency table (also provided as individual CSVs in `audit_data/`). |
| `LICENSE` | MIT License (covers the notebook code; third-party libraries/models remain under their respective licenses). |

> **Privacy & YouTube ToS:** Raw comment text and user identifiers are not published in this repository. Researchers wishing to reproduce the full text pipeline can rehydrate publicly available comments via the YouTube Data API v3 using `audit_data/comment_ids.csv`, or supply their own `raw_comments.csv` and `ground_truth_sample.csv` in `./data/`.

## Target Videos

| Event Type | Company | Video ID | Campaign / Video |
|---|---|---|---|
| CSR | Dove | `z2T-Rh838GA` | Reverse Selfie |
| CSR | Patagonia | `XdNJ0JAwT7I` | Artifishal |
| CSiR | Pepsi | `uwvAgDCOdU4` | Kendall Jenner Commercial (re-upload) |
| CSiR | Gillette | `UYaY2Kb_PKI` | We Believe: The Best Men Can Be (re-upload) |

## Operational Ground-Truth Labeling Guidelines

Labels represent **target-dependent sentiment (stance)** toward the brand or campaign rather than surface emotional valence toward the social issue:

- **Positive:** Supports, endorses, or appreciates the brand or campaign message (including expressions of sadness/concern aligned with a CSR campaign's social message).
- **Negative:** Criticizes, rejects, mocks (including clear sarcasm directed at the brand), or expresses disappointment toward the brand or campaign.
- **Neutral:** Factual questions, off-topic remarks, pop-culture/media references without a stance toward the brand, or ambiguous comments.

**Adjudication rules for ambiguous cases:**
1. Mostly positive with minor criticism → **Positive**.
2. Clear sarcasm directed against the brand → **Negative**.
3. References to other media without a brand stance → **Neutral**.
4. Long mixed-view comments → labeled by the **dominant** stance toward the brand/campaign.

## Reproducibility Environment

- **Platform:** Google Colab, Python `3.13.16` (`Linux-6.6.159+-x86_64-with-glibc2.39`), NVIDIA Tesla T4 (15.6 GB VRAM)
- **Random seeds:** `RANDOM_SEED = 42` (`random`, `numpy`, `pandas`), `DetectorFactory.seed = 0` (`langdetect`)
- **Hugging Face model:** `lxyuan/distilbert-base-multilingual-cased-sentiments-student` (`main` commit hash `cf991100d706c13c0a080c097134c05b7f436c45`)
- **Key library versions:** `torch 2.14.1+cu130`, `transformers 5.24.0`, `vaderSentiment 3.3.2`, `scikit-learn 1.6.1`, `emoji 2.16.0`, `langdetect 1.0.9`, `pandas 2.2.3`, `numpy 2.4.6`, `huggingface_hub 1.33.0`

## How to Run

1. Open `sentiment_research_shippable.ipynb` in Google Colab (T4 GPU recommended for Stage 5).
2. Create `./data/` and place your `raw_comments.csv` and labeled `ground_truth_sample.csv` there — or provide your own YouTube Data API v3 key via the `YOUTUBE_API_KEY` environment variable / Colab secret to scrape directly.
3. Run cells top to bottom. Set `RUN_BENCHMARK = False` in Stage 5 if you wish to skip the CPU/GPU latency benchmark.
