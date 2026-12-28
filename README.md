# 7CKIMCML Machine Learning: Summative

**Combined Cycle Power Plant: predicting net hourly electrical output (PE)**

**Dataset:** [UCI Machine Learning Repository: Combined Cycle Power Plant](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant)

## About the project

**The dataset.** 9,568 hourly averages from one combined cycle power plant running at full load (2006 to 2011). There are four ambient inputs: temperature (AT, °C), exhaust vacuum (V, cm Hg), ambient pressure (AP, mbar) and relative humidity (RH, %). The target is net hourly electrical output (PE, MW).

**The question.** How well can net hourly output be predicted from these four measurements? Does a random forest beat a linear model, and does a small neural network (MLP) add anything over the forest, including on hours hotter than any seen in training?

**The approach.** We set the targets in advance: a test-set MAE of at most 5 MW counts as useful, and a gain of at least 1 MW counts as worthwhile. We compare a mean baseline, linear regression, Ridge, a random forest and an MLP with 5-fold cross-validation on the training set, choose a model, and then score it once on a locked 20% test set. A second check trains on the coolest 80% of hours and tests on the hottest 20%.

**The answer.** The random forest has a test MAE of **2.41 MW** (0.5% of average output), which meets the 5 MW target. It beats linear regression by 1.21 MW (95% interval 1.10 to 1.32), and the MLP adds nothing. On hotter hours the forest still meets the target (4.27 MW), but its gain over linear regression falls to 0.75 MW, which is below the 1 MW rule.

**Students:** Yameen Munir and Syed Afnan Alam

## Run the notebook

Needs Python 3.13 or newer. From the project folder:

```powershell
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m notebook CCPP_summative.ipynb
```

```bash
# macOS / Linux
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook CCPP_summative.ipynb
```

Then choose **Kernel → Restart Kernel and Run All Cells**. To read the results without running anything, open [`report/CCPP_summative.pdf`](report/CCPP_summative.pdf).

The saved outputs were produced on Python 3.13.7 with the versions pinned in [`requirements.txt`](requirements.txt). Other versions may give slightly different numbers.

## Project layout

```
.
├── CCPP_summative.ipynb   The notebook (start here)
├── requirements.txt       Pinned package versions
├── data/                  Dataset the notebook reads
├── pseudocode/            Pseudocode: LaTeX source and PDF
└── report/                Insights summary, HTML and PDF exports, contribution and AI statement
```

## Data source

Tüfekci, P. & Kaya, H. (2014). *Combined Cycle Power Plant* [dataset]. UCI Machine Learning Repository. [https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant) (DOI: 10.24432/C5002N). Licence: CC BY 4.0.
