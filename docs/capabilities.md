# Capabilities, adaptation and licences per model

Status: **skeleton, nothing verified yet.** Every cell needs a source (model card, paper, repo
file at a pinned commit, or licence text) before it counts. Until then "?" means unknown.

| Model (pinned in foundation-forecast) | Licence of weights | Tasks other than point/quantile forecasting | Covariates / multivariate | Official fine-tuning route | Adapter (LoRA etc.) feasible | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Chronos-2 (`amazon/chronos-2`) | ? | ? | ? | ? | ? | |
| TimesFM 2.5 (`google/timesfm-2.5-200m-pytorch`) | ? | ? | ? | ? | ? | |
| TiRex (`NX-AI/TiRex`) | ? | ? | ? | ? | ? | |
| TiRex-2 (`NX-AI/TiRex-2`) | ? | ? | ? | ? | ? | |
| Moirai 2.0 (`Salesforce/moirai-2.0-R-small`) | ? | ? | ? | ? | ? | |
| TimesFM 3.0 (retired in foundation-forecast) | ? | ? | ? | ? | ? | Retired over licence wording about end-user interactions; check before any use. |

## Questions per model

- Which tasks does the model's code actually expose (not just the paper)?
- Does the licence allow modification and redistribution of adapted weights? Does it allow
  publishing results from them?
- What compute does adaptation need (GPU, memory)? Is it feasible on a 32 GB CPU machine?
