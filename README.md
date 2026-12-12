# Bank Marketing Campaign Prediction

Which customers should a bank call for a term deposit campaign? This project compares three models by the campaign value they would deliver, not by accuracy alone.

**Tools:** Python, pandas, scikit-learn

[View the report](https://cameron-batts.github.io/bank_marketing_prediction.html) · [Notebook](Notebooks/bank_marketing_prediction.ipynb)

## Approach

- 45,211 customer records from a Portuguese bank's phone campaigns, split 75/25 into training and test sets.
- Dropped call date, call duration and previous-campaign fields, then one-hot encoded the categorical fields. Call duration is only known after the call, so keeping it would leak the answer.
- Compared AdaBoost, a decision tree and a random forest. The random forest was tuned with five-fold cross-validation.
- Scored each model with a payoff rule: +€100 for each contacted customer who subscribes and −€10 for each one who doesn't.

## Results

| Model | Campaign value on the test set |
| --- | ---: |
| AdaBoost | €13,700 |
| Decision tree | €24,000 |
| **Tuned random forest** | **€57,190** |

The tuned random forest (max depth 5, 200 trees) delivered more than twice the value of the next best model. These are simulated values on the test set under the assumed payoffs.

## Notes

- Cross-validation tuned on a slightly different payoff rule (it also scored correct and missed non-contacts), so the tuning and final scoring are not identical.
- The encoder was fit before the train/test split. Fitting it on training data only would be stricter.

## Run

```bash
python -m pip install -r requirements-validation.txt jupyterlab
jupyter lab
```

Then open `Notebooks/bank_marketing_prediction.ipynb` and run the cells in order. [Rerun metrics](Reports/rerun_metrics.json) · [PDF report](Reports/bank_marketing_prediction.pdf)

**Author:** Cameron Batts · [Portfolio](https://cameron-batts.github.io)
