# Gold Recovery Efficiency Prediction

Machine learning model to predict gold recovery at two stages of an ore processing plant, using only process parameters available before downstream refinement.

## Business Problem

Gold extraction is a multi-stage industrial process (flotation followed by several cleaning stages). Being able to estimate how much gold will be recovered from process inputs alone helps operators spot inefficient settings early and avoid running parameters that waste valuable material.

The goal is to predict two targets:

- `rougher.output.recovery`: recovery after rougher flotation
- `final.output.recovery`: recovery in the final concentrate

Performance is measured with a weighted **sMAPE**:

```
final sMAPE = 0.25 * sMAPE(rougher) + 0.75 * sMAPE(final)
```

## Dataset

Hourly process data from a gold recovery plant, split into three files:

| File | Rows | Columns | Description |
|---|---|---|---|
| `gold_recovery_train.csv` | 16,860 | 86 | Training data, including stage outputs and targets |
| `gold_recovery_test.csv` | 5,856 | 52 | Test data, input parameters only |
| `gold_recovery_full.csv` | 22,716 | 86 | Train + test, used to map test targets by timestamp |

## Approach

1. **Data validation:** Recomputed `rougher.output.recovery` from the concentrate, feed and tail gold content. The mean absolute error versus the recorded values is practically zero, so the recorded recovery is reliable.
2. **Leakage prevention:** 34 columns present in train are absent in test (post-process outputs and derived calculations). Models are trained only on the 52 features available in the test set.
3. **Missing values:** Rows without targets were dropped. Remaining gaps in features were forward-filled, since consecutive timestamps in a continuous process have similar values.
4. **Exploratory analysis:**
   - Tracked Au, Ag and Pb concentrations across processing stages. Gold is enriched from about 8% in the feed to about 44% in the final concentrate, while silver is progressively removed.
   - Compared feed particle size distributions between train and test. The shapes are very similar, with a small shift in