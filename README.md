# Quality Without Usefulness

Code and data for the paper **"Quality Without Usefulness: LLM-Generated XAI Narratives as Trust Heuristics Rather Than Decision Aids"** (under review at EMNLP 2026 / ACL Rolling Review).

We test whether high-quality LLM-generated Natural Language Explanations (NLEs) of XAI outputs translate to practical usefulness across five decision-making tasks in a household energy forecasting domain. Across 2,730 LLM-judge judgments on 60 test instances, NLEs do not improve task accuracy on any of the five tasks while inflating self-reported confidence; in an out-of-distribution detection task, NLEs reduce the judge's ability to flag unreliable predictions. We characterise this pattern as the **Quality-Usefulness Gap**.

This work builds on a recent factorial study of the same pipeline, which established that the pipeline is feasible and produces high-quality NLEs (4--5/5 on G-Eval rubrics). The prior-study citation is anonymised for the review version.

---

## Repository contents

```
.
├── code/
│   ├── data_preprocessing/        # EDA of the shared dataset
│   ├── experiments/               # Five usefulness experiments (Jupyter notebooks)
│   └── statistical_analysis/      # GLMM/CLMM/Bayesian analyses in R
├── data/
│   ├── processed/                 # Weekly aggregated data (200 obs)
│   ├── serialized_models/         # Trained XGBoost (Paper 2 fixes XGBoost only)
│   ├── nle/                       # Cached zero-shot NLEs (GPT-4o, DeepSeek-R1)
│   └── model_predictions/         # XGBoost test-set predictions + 4-model metrics summary
└── results/                       # Raw experiment outputs (CSV) and plots
    ├── E1/, E2/, E3/, E4/, E5/    # Per-experiment results
    └── nle/                       # NLE caches used across experiments
```

Paper 2 fixes XGBoost + SHAP TreeExplainer + zero-shot prompting based on the prior factorial findings, so this repo includes only those artifacts. The full factorial pipeline (SARIMAX, Random Forest, MLP, LIME, alternative prompting strategies, Llama-3-8B) lives in a separate repository; link anonymised for review.

The **raw UCI dataset is not included** (127 MB). Download it from <https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption> and place `household_power_consumption.txt` in `data/raw/`, or skip preprocessing and use the processed CSVs already provided.

---

## Experiment numbering

The paper uses the following experiment numbering:

| # | Experiment | Construct | Notebook | Results dir | R script |
|---|---|---|---|---|---|
| **E1** | Closeness task | Forward simulatability | `E1_closeness_task.ipynb` | `results/E1/` | `01_E1_closeness.R` |
| **E2** | Placebic NLE control | Content vs presence | `E2_placebic_control.ipynb` | `results/E2/` | `02_E2_placebo.R` |
| **E3** | Counterfactual simulatability | Directional reasoning | `E3_counterfactual_simulatability.ipynb` | `results/E3/` | `03_E3_counterfactual.R` |
| **E4** | Mental model transfer | Learning across instances | `E4_mental_model_transfer.ipynb` | `results/E4/` | `04_E4_transfer.R` |
| **E5** | Selective reliance / OOD | Adversarial detection | `E5_selective_reliance.ipynb` | `results/E5/` | `05_E5_anomaly.R` |

---

## Setup

### Python
```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set API credentials:
```bash
export AZURE_OPENAI_ENDPOINT=...
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
export OPENROUTER_API_KEY=...
```

### R
```r
install.packages(c("dplyr", "tidyr", "ggplot2", "lme4", "ordinal",
                   "emmeans", "performance", "DHARMa", "broom.mixed",
                   "brms", "Hmisc"))
```

---

## Reproducing the experiments

The experiments are designed to run from cached intermediates -- you do not need to re-train models or re-generate NLEs to reproduce the analyses, since the cached outputs are included in `data/` and `results/`.

1. **Re-run statistical analyses** (fastest path -- uses cached `results/E*/full_results.csv`):
   ```bash
   cd code/statistical_analysis
   Rscript 01_E1_closeness.R
   Rscript 02_E2_placebo.R
   Rscript 03_E3_counterfactual.R
   Rscript 04_E4_transfer.R
   Rscript 05_E5_anomaly.R
   ```
   Outputs go to `code/statistical_analysis/output/`. Bayesian analyses (`brms`) take a few minutes per experiment.

2. **Re-run individual experiments** (requires API credentials, costs a few USD per experiment):
   Open the corresponding notebook in `code/experiments/` and run all cells. Results are cached, so re-runs use cached LLM responses when available.

3. **Re-train models or regenerate NLEs** (rarely needed):
   Run notebooks in `code/data_preprocessing/` first, then `00_generate_nles.ipynb`, then the experiment notebooks.

---

## Hardcoded paths

Some notebook cells contain absolute paths from the original development machine (e.g. `/home/fabian/Desktop/Master_thesis/...`). Before re-running notebooks, search-and-replace these to point at your local repo root. The R scripts resolve `REPO_ROOT` automatically when sourced from the repo root, or you can set it explicitly:
```bash
REPO_ROOT=$(pwd) Rscript code/statistical_analysis/01_E1_closeness.R
```

---

## Citation

Citation details (authors, affiliations, BibTeX entry, prior-study arXiv link) are withheld for the anonymous review version and will be added on acceptance.

---

## License

MIT (see `LICENSE`).
