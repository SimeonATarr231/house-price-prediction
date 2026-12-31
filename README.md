# House Price Prediction

Predicts median house value in California blocks using Scikit-learn.

## Data
California Housing dataset (1990 census): 20,640 blocks, 8 features.
Added features: BedroomRatio and RoomsPerPerson.

## Results (test set)
| Model | MAE | R² |
|---|---|---|
| Linear Regression (original 8 features) | 0.533 | 0.58 |
| Random Forest (with added features) | 0.329 | 0.81 |

MAE is in units of $100,000, so 0.329 is about $32,900.

## Limitations
- The data is from 1990, so it can't price houses today.
- House values are capped at about $500,000.
- Each row is a block, not a single house.

## How to run
Open the notebook in Google Colab and choose Runtime → Run all.

## What I learned
- How to load and explore data, separate features from the target, and keep test data hidden until the end.
- Adding useful features (BedroomRatio and RoomsPerPerson) lowered Linear Regression's cross-validation error from 0.529 to 0.485.
- Random Forest beat Linear Regression in cross-validation (0.336 vs 0.485 MAE), so I chose it for the final test.
