# Which Source Language Works Best for Danish?

Ahmed Hassan (ahmh@itu.dk)

Richard Kentoš (rike@itu.dk)

Sander Engel Thilo (saet@itu.dk)

Code and results for our Advanced Natural Language Processing exam project at the IT University of Copenhagen. We fine-tune XLM-R base on each of MASSIVE's 51 non-Danish languages, test every model on Danish intent detection and slot filling, and relate the results to seven language distance measures and XLM-R's pre-training data size.

## Repository Structure

```
notebooks/
  intent_transfer.ipynb   intent detection: training, distances, analysis, continued fine-tuning
  slot_filling.ipynb      slot filling: training and analysis
  failed_runs.ipynb       investigate failed runs
results/                  CSV outputs of all notebooks (the notebooks read and write here)
  figures/                figures as PDF and PNG
data/                     MASSIVE (downloaded on first run, not committed)
```

## Running the Code

We ran everythin in Google Colab, but the notebooks also run locally:

```
python3 -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Then run the notebooks from top to bottom. 
MASSIVE 1.1 is downloaded automatically on the first run and saved in data/ (not committed).
Versions in `requirements.txt` use Python 3.13, as on Colab (December 2026).

On Colab, the notebooks mount Google Drive and use `MyDrive/danish_transfer/` instead of `results/` and `data/`. Copy the contents of `results/` there first.

**Compute.** Training needs a GPU; one fine-tuning run takes about 5 minutes on an NVIDIA T4. Finished runs are recorded in the CSVs and skipped, so the analysis sections (intent notebook sections 10–12) run on a CPU from the committed results without retraining. GPU nondeterminism means retrained numbers may differ slightly from ours.

## Where the Report's Results Come From

| Report | Notebook section | Files |
|---|---|---|
| Table 1 | intent, 10 | `results.csv`, `summary.csv` |
| Table 2 (intent) | intent, 12 | `correlations.csv`, `correlations_partial.csv` |
| Table 2 (slot) | slot, 9 | |
| Table 3 | intent, 13 | `fewshot_results.csv` |
| Table 4 | intent, 9; failed_runs | `results.csv`, `stability_runs.csv` |
| Table 5 | intent, 12; slot, 9 | `correlations.csv` |
| Table 6 | slot, 8 | `slot_summary.csv` |
| Figure 1 | intent, 12 | `figures/fig2a_lexical_vs_accuracy.pdf` |
| Figure 2 | intent, 12 | `figures/fig1_danish_accuracy.pdf` |
| Figure 3 | intent, 12 | `figures/fig2b_tree_vs_accuracy.pdf` |
| Figure 4 | intent, 12 | `figures/fig3_variance_explained.pdf` |

`fewshot_tuning_*.csv` hold the hyperparameter searches for continued fine-tuning (report Appendix F). `fewshot_tuning.csv` is an earlier search on a balanced Danish development sample that we replaced (see the report's Limitations).