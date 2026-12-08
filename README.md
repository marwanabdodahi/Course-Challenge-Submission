# Space Weather & Satellite Solar Array Telemetry Analytics

We forecast the total solar power of a small satellite 10 minutes ahead from 1-minute panel telemetry
(1 to 27 May 2024), and we test if the May 2024 geomagnetic storm changed the panel output.

**Main results**
- On the test week (21 to 27 May) the MAE drops from 0.230 W (seasonal naive) to 0.166 W (28 % lower).
  LightGBM gets the same error as a simple table of 90 orbit-phase averages, so the gain comes from knowing the orbit phase.
- During the storm and the proton event, panel voltage, current and power changed by 0.16 % or less.
  No difference is significant after Holm correction, and all are within the 1 % margin (TOST).

Course Challenge: Data Analysis & Algorithm Engineering

## How to run

**Google Colab:** [Open in Colab](https://colab.research.google.com/github/marwanabdodahi/Course-Challenge-Submission/blob/main/Course_Challenge_Solution.ipynb) and choose *Runtime > Run all*. The first cell downloads the repository (with the data) and installs LightGBM.

**Locally (Python 3.15):**

```bash
pip install -r requirements.txt
jupyter notebook Course_Challenge_Solution.ipynb
```

Run the notebook from this folder. It reads `AD_Challenge/` and writes `figures/` and `outputs/` with relative paths.

## Files

| File / Folder | Content |
|---|---|
| `Course_Challenge_Solution.ipynb` | Full solution notebook (executable) |
| `Course_Challenge_Presentation.pdf` / `.pptx` | Final presentation |
| `AD_Challenge/` | Raw data: satellite power telemetry + space weather |
| `figures/` | Figures produced by the notebook |
| `outputs/` | Result tables (CSV): test metrics, significance tests, storm holdout, bonus tests, clock test, decision log |
| `requirements.txt` | Python packages (pinned versions) |
