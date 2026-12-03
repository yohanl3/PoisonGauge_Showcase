# PoisonGauge

**Learned Decision Calibration for Tabular Data Poisoning Detection**

An ongoing Computer Science Final Year Project investigating how to turn an existing detector's row scores into a useful alert budget. PoisonGauge combines Python data processing, a compact PyTorch model, controlled experiments and reproducible evaluation.

## Problem and approach

A poisoning detector can rank suspicious dataset rows without knowing how many should be flagged. Flagging too few misses poisoned rows; flagging too many creates unnecessary alerts on clean data.

My research component, **`pg_recall`**, learns an **alert fraction** from **21 score-derived input features**, using a **1,249-parameter PyTorch neural network**. That fraction determines the number of highest-ranked rows to flag. It changes the alerting decision, while preserving the original detector's scores and ranking. The output is a decision budget, not a guaranteed estimate of the true poisoning rate.

## Prior work and contribution boundary

The underlying **RPFNet** detection system was developed by **Lakshan Costa**. Its existing 61-feature row-fingerprint extractor, poisoning scorer and original heuristic are prior work. I do not claim authorship of those components.

My contribution is the learned decision-calibration component and its empirical evaluation: feature preparation, model training, objective refinement, matched ablation, baseline comparisons and reproducibility checks. The original implementation is credited at its [pinned RPFNet revision](https://github.com/Lakshan-Costa/RPFNet/tree/1bde10186501947ed4e203c4d480b2f332ae7dec). Costa's dissertation/code is prior student research; no peer-reviewed status is implied.

## Architecture

![PoisonGauge workflow and contribution boundary](architecture/overview.svg)

The existing detector supplies row scores. My component summarizes those scores, predicts an alert fraction and selects rows using the unchanged ranking. Evaluation compares that decision with heuristic, fitted-threshold, linear and earlier learned alternatives using the same frozen scores.

## Engineering and research work

- Implemented score-feature preparation and training-only feature scaling.
- Developed and trained the compact PyTorch alert-budget model.
- Investigated a recall-sensitive objective against a matched ablation: the same model refitted without that refinement.
- Built comparisons with fitted thresholds, a cost-matched threshold, Ridge and a fit-only prior.
- Held out one benchmark source at a time during development, with fixed seeds, paired case metrics and clean controls.
- Preserved frozen artifacts, hashes and experiment receipts; inspected synthetic tests for objective behavior, numerical stability and score-only inference.

| Area | Technologies and practices |
| --- | --- |
| Data processing | Python, NumPy, pandas |
| Model development | PyTorch; scikit-learn preprocessing and linear controls |
| Evaluation | Precision, recall, F1, clean-control false-positive rate; matched comparisons |
| Reproducibility | Git, fixed seeds, manifests, checksums, saved test receipts |
| Showcase figures | Matplotlib; regenerated from verified aggregate results |

## Experimental design

The completed development study uses **Banknote, QSAR and Concrete**, three frozen-scorer seeds and 100-row batches, called bags. It contains **1,344 fitting cases** from 16 underlying bags and **1,176 reused assessment cases** from 14 bags, spanning clean controls and synthetic poisoning at 5%, 15% and 25%.

These case counts include repeated attack/scorer views of shared bags; they are not independent datasets or independent samples. Development folds help select training duration. The assessment partition was previously examined during development and is **not an independent test set**.

Precision, recall and F1 below are averaged over poisoned cases within each source, then equally across the three sources. Clean false-positive rates use separate entirely clean control cases.

Precision measures how many flagged rows are actually poisoned; recall measures how many poisoned rows are caught. F1 balances precision and recall.

## Verified development findings

| Decision policy | Precision | Recall | F1 | Clean false alerts |
| --- | ---: | ---: | ---: | ---: |
| Original RPFNet heuristic | 0.5266 | 0.8188 | 0.6036 | 20.09% |
| Fitted F1 threshold | 0.6192 | 0.7222 | **0.6399** | 9.06% |
| Cost-matched threshold | 0.6468 | 0.6845 | 0.6377 | 7.81% |
| **pg_recall** | 0.6001 | 0.7133 | **0.6245** | **8.58%** |
| Matched objective ablation | 0.6810 | 0.6180 | 0.6199 | 6.07% |

The learned candidate recovered recall relative to its matched ablation, with a small F1 increase and higher clean false-alert cost. The fitted threshold achieved higher development F1 than the learned candidate. The cost-matched threshold also achieved higher F1 with fewer clean false alerts.

The current frozen practical policy is the **fitted threshold**, selected by the predeclared fitting-data rule. It remains a baseline, not a renamed neural contribution. The research outcome is a measured comparison of decision trade-offs, without a claim of neural superiority.

### F1 comparison

![F1 comparison on reused development assessment](figures/model-comparison.png)

### Precision and recall

![Precision and recall at each frozen policy](figures/precision-recall.png)

### False alerts on clean controls

![False alerts on clean development controls](figures/alert-analysis.png)

All three figures show the nine deployable policies in the saved comparison. Two truth-informed diagnostic policies are excluded because they require hidden poisoning labels. The precision/recall figure compares policy operating points; it is not a precision-recall curve.

## Current status and limits

The learned-model experiment, controlled comparisons and artifact freeze are complete. Independent confirmation remains pending. The figures describe development evidence only; they do not establish statistical significance, broad transfer, improved ranking or production readiness.

The study has three development sources, one regression source, correlated synthetic views and a requirement for separate clean reference examples. The implemented reference setup uses 100 clean reference rows per source. Real entity independence and performance under adaptive real attacks remain unverified.

For this showcase, saved case metrics and source-equal aggregates were checked independently. No training, new scoring, model replacement or reserved-confirmation evaluation was performed.

## Research privacy and ownership

This showcase contains high-level documentation and newly prepared aggregate figures only. Source code, original detector implementation, datasets, row-level predictions, checkpoints, trained models and confidential experiment artifacts remain private.

The [upstream RPFNet code licence](https://github.com/Lakshan-Costa/RPFNet/blob/1bde10186501947ed4e203c4d480b2f332ae7dec/LICENSE) is MIT. That does not establish redistribution rights for dissertations or third-party datasets. Public release of unpublished research materials remains subject to applicable institutional, attribution and permission requirements.
