# ECG CNN Artefact — Run Instructions

**Module:** 6CM511 CW2 technical artefact
**File:** `ecg_cnn_artefact.ipynb`

---

## Option A — Kaggle (recommended for reproducibility)

1. Go to <https://www.kaggle.com/code> → **New Notebook**.
2. **File → Import Notebook** → upload `ecg_cnn_artefact.ipynb`.
3. Right sidebar → **Add Input** → search **"ECG Heartbeat Categorization Dataset"** (by `shayanfazeli`) → Add.
4. **Settings → Accelerator → GPU T4 x1**.
5. Run all cells. Total runtime ≈ 5–10 minutes.

Output files saved by the notebook:
- `ecg_cnn_best.pt` — trained model weights
- `results_summary.json` — all headline metrics
- `fig_*.png` — five figures (class distribution, sample waveforms, training curves, confusion matrices)

Mark the notebook as **Public** when you submit so it's reproducible by the marker, or share as a Kaggle dataset alongside your report.

---

## Option B — Local (WSL2 + RTX 4060 Ti)

```bash
# 1. Create env
python -m venv .venv
source .venv/bin/activate
pip install torch torchvision pandas numpy matplotlib seaborn scikit-learn jupyter

# 2. Get the dataset
mkdir -p data/heartbeat
# Download via Kaggle CLI (after `kaggle datasets ...` auth):
kaggle datasets download -d shayanfazeli/heartbeat -p data/heartbeat --unzip
# Or download the zip manually from kaggle.com and extract into data/heartbeat/

# 3. Run
jupyter notebook ecg_cnn_artefact.ipynb
# Run all cells. On a 4060 Ti this takes ~2 minutes.
```

The notebook auto-detects the path: it tries `/kaggle/input/heartbeat` first and falls back to `./data/heartbeat`.

---

## What the notebook produces (for the report)

The four metrics the brief asks for:

| Metric | Where in notebook | Used in report section |
|---|---|---|
| Detection accuracy | §9.1 (multi-class), §10 (binary) | Findings & Analysis |
| Latency | §11 | Technical feasibility |
| False alarm rate | §10 | Clinical reliability / alarm fatigue |
| Privacy/security | §13 (model size → on-device viability) | Legal & ethical considerations |

The discussion section (§13) of the notebook is deliberately written to be quotable in the report — limitations, deployment readiness, dataset caveats, etc.

---

## Demo video tips (2–3 min)

A clean recording flow:
1. Open the notebook, narrate the task in one sentence.
2. Scroll through the EDA plots (class imbalance + sample waveforms).
3. Show the model architecture cell, run training (or skip to pre-run output for time).
4. Walk through the confusion matrix and binary metrics — emphasise FAR and sensitivity.
5. Show the latency numbers and tie back to "real-time on a wearable is feasible".
6. Close with the limitations slide / discussion section.

OBS Studio or even the built-in Xbox Game Bar on Windows 11 will record fine. Keep it under 3 minutes; the marker has many to watch.
