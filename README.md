# foundation-explore

The companion repository to
[foundation-forecast](https://github.com/vrraiv/foundation-forecast). That project evaluates open
time-series foundation models (Chronos-2, TimesFM 2.5, TiRex, TiRex-2, Moirai 2.0) as macro
forecasters under a frozen pre-registration. This repository asks the open questions it
deliberately leaves out:

1. **What else can each model do?** For example gap-filling, anomaly detection, embeddings,
   classification, covariates, multivariate input, or long horizons. Each claim is checked
   against the model's own documentation and code, then tried.
2. **Can the open weights be adjusted, and how?** For example full fine-tuning, adapters (such as
   LoRA), or partial freezing, and what each model's licence and tooling allow.
3. **Does adjusting them help on macro data?** Any such test uses data and origins kept out of
   the evaluation sample of foundation-forecast.

## Separation from foundation-forecast

- Nothing here changes foundation-forecast's lockfiles, configs or model pins. It is used as a
  dependency pinned by commit.
- Adapted weights stay in this repository (`checkpoints/`, git-ignored) and are never loaded by
  the registry or the backtest.
- Results here are exploratory and not pre-registered. They are reported as such.

## Layout

- `docs/capabilities.md`: one row per model for capability, adaptation route and licence, each
  with a source.
- `envs/<model>/`: one environment per model when needed (their torch requirements conflict),
  as in foundation-forecast.
- `notebooks/`: experiments, each with a short note on what it found.
