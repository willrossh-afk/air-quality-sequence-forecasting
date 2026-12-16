# Air Quality Sequence Forecasting

This project compares recurrent architectures for forecasting hourly PM2.5 up to 24 hours ahead. The sequence of experiments examines what a GRU adds over persistence, how an encoder–decoder changes the setup, and whether weather variables help under the recorded protocol.

## Data and evaluation

The archival methodology uses historical air-quality and weather features. Competition-specific inputs, integration and results are withheld.

## Method

The preserved functions cover chronological windows, direct and encoder–decoder GRUs, weather ablation, model selection and Optuna objectives.

## Historical results

Historical measurements and figures are withheld from this release.

## Interpretation

The excerpts compare direct and encoder–decoder strategies, distinguish historical from future covariates, and illustrate validation-only hyperparameter selection.

## Repository contents

- [Direct GRU and persistence comparison](notebooks/01-direct-gru.ipynb)
- [Encoder–decoder implementation reference](notebooks/02-gru-encoder-decoder.ipynb)
- [Weather ablation implementation reference](notebooks/03-weather-ablation.ipynb)
- [Optuna search design, pruning and trial logging](notebooks/04-optuna-encoder-decoder.ipynb)

## Technical environment and access

Python dependencies were identified from the archived code and documented in [requirements.txt](requirements.txt). Historical package versions and runtime compatibility were not verified.

Input datasets are excluded. The experiments were not rerun during preparation. Reproduction would require access to the original inputs and environment.

Collaborative academic work. The four notebooks present archive excerpts covering direct GRU, encoder–decoder, weather ablation, and Optuna. Competition retrieval and submission, competition-specific inputs and historical scores are withheld while the applicable rules are unverified.

