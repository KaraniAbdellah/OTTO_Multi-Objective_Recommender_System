# OTTO Multi-Objective Recommender System

[![Watch the video](https://img.youtube.com/vi/YOUR_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_VIDEO_ID)

> 🎥 **Video walkthrough:** https://www.youtube.com/watch?v=YOUR_VIDEO_ID
> *(Replace `YOUR_VIDEO_ID` with the ID of your YouTube video.)*

---

## 1. Project Overview

This project is my solution attempt for the Kaggle competition
[OTTO – Multi-Objective Recommender System](https://www.kaggle.com/competitions/otto-recommender-system).

OTTO is a German online shop. The dataset contains real user sessions, where each
session is a sequence of events. The goal is to **predict what a user will do next**
in a session.

For every test session, we predict up to **20 article IDs** for each of three actions:

| Action | Meaning |
|--------|---------|
| `clicks` | Articles the user will click next |
| `carts` | Articles the user will add to the cart |
| `orders` | Articles the user will buy |

## 2. Dataset

Each session is a JSON line with a session ID and a list of events:

```json
{"session": 0, "events": [{"aid": 1517085, "ts": 1659304800025, "type": "clicks"}]}
```

| Field | Description |
|-------|-------------|
| `session` | Unique session ID |
| `aid` | Article (product) ID |
| `ts` | Timestamp of the event |
| `type` | `clicks`, `carts` or `orders` |

Files used: `train.jsonl`, `test.jsonl`, `sample_submission.csv`.

## 3. Evaluation Metric

Weighted **Recall@20** over the three action types:

```
Score = 0.10 * Recall(clicks) + 0.30 * Recall(carts) + 0.60 * Recall(orders)
```

Orders count the most, then carts, then clicks.

## 4. Approach

### Step 1: Data loading and exploration
- Load a sample of the sessions (10,000 train / 1,000 test) for fast experiments.
- Inspect session length and event structure.

### Step 2: Data encoding
- Map article IDs to consecutive integers (`0` is reserved for padding).
- Encode event types: `clicks = 0`, `carts = 1`, `orders = 2`.
- Build two aligned sequences per session (encoded articles and encoded types).

### Step 3: Baseline
- Recommend the **20 most recent unique articles** viewed in the session.
- Fill any remaining slots with the **most popular articles** in the training data.
- Evaluate quickly with a local "hide the last event" recall@20 check.

### Step 4: Submission
- Run the baseline on the **full** `test.jsonl`, streaming line by line.
- Write `submission.csv` with 3 rows per session (`_clicks`, `_carts`, `_orders`).

### Step 5: Next steps (planned)
- Train a sequential model such as **SASRec** (via RecBole or PyTorch).
- Try co-visitation matrices and candidate re-ranking.
- Compare each model against the baseline score.

## 5. Project Structure

```
.
├── otto-challenge.ipynb   # Main notebook (loading, encoding, baseline, submission)
├── submission.csv         # Generated predictions (not committed if large)
└── README.md              # This file
```

## 6. How to Run

1. Open the notebook on [Kaggle](https://www.kaggle.com/) and join the competition
   to get access to the data.
2. Run all cells from top to bottom.
3. The last cell writes `/kaggle/working/submission.csv`.

Requirements:

```
pandas
kagglehub
```

Optional (for the SASRec experiments): `recbole`, `torch`.

## 7. Submitting to Kaggle

1. Click **Save Version** and choose **Save & Run All (Commit)**.
2. Open the version's **Output** tab.
3. Click **Submit to Competition** next to `submission.csv`.

> The full submission must contain every test session (about 1.67 million sessions,
> roughly 5 million rows), otherwise Kaggle will reject it.

## 8. Results

| Model | Public score | Notes |
|-------|--------------|-------|
| Recent + popular baseline | _TBD_ | First submission |
| SASRec | _TBD_ | Planned |

## 9. Author

**Your Name**
- Kaggle: https://www.kaggle.com/your-username
- GitHub: https://github.com/your-username
- YouTube: https://www.youtube.com/watch?v=YOUR_VIDEO_ID

## 10. Acknowledgements

- [OTTO](https://www.otto.de/) and Kaggle for the dataset and competition.
- Public notebooks and write-ups from the Kaggle community.