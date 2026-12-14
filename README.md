# Zindi UmojaHack India: income estimator

My entries for the UmojaHack India hackathon on Zindi. The task: predict an income class for a person from survey-style records (age, hours worked, industry code and similar). I ranked 43rd.

## What is in here

Five notebooks, each a different way to handle the same problem:

| Notebook | What changes |
|---|---|
| `Zindi Umoja Project-CleaningRule` and `...-CleaningRule-Catboost` | Cleaning rules applied before modelling; the second adds a CatBoost model. |
| `Zindi Umoja Project-Near miss` | Balances the classes by removing majority examples with NearMiss. |
| `Zindi Umoja Project-Tomek` and `...-Tomek-Catboost` | Balances with Tomek links; the second adds CatBoost. |

Common steps: one-hot encoding, scaling to 0-1, filling gaps with a 10-neighbour imputer, then a tuned CatBoost model (settings searched with hyperopt). In the Tomek-CatBoost notebook the accuracy on my own validation split was 0.957. The leaderboard score came from Zindi's hidden test set and may differ.

## Honest notes

- Accuracy can flatter a model when one group is much bigger than the others; that is why I tried balancing.
- The data belongs to Zindi and is not included. Download it from the competition page.
- The notebooks contain saved plot output, so they are large.
