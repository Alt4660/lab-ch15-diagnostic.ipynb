# Bias, Variance and an Unbiased Cross-Validation Score

## Objective

I studied how well cross-validation estimates the true error of a polynomial model when the same data are also used to choose its degree.

## Methodology

- I cross-validated polynomials of degree 1 to 12 on 80 simulated points and chose degree 5.
- I scored the chosen fit on 20,000 new points from the same simulation to measure its true error.
- I ran nested cross-validation, which keeps the choice of degree separate from the data used to score it.
- I used simulation to split the expected error into bias squared, variance and noise.
- I wrote my own k-fold cross-validation function for scikit-learn models and checked it against the lab using degree 5 and 10 folds.

## Key Findings

| Quantity | Error |
|---|---|
| Cross-validation error of the chosen degree 5 fit | 0.1853 |
| Nested cross-validation estimate | 0.1910 |
| True error of the fit on new points | 0.2330 |
| Noise alone | 0.2025 |

- The cross-validation score I used to choose degree 5 was optimistic: 0.1853, against a true error of 0.2330.
- It was also below the noise of 0.2025, which no model can beat in expected error on new data.
- Nested cross-validation gave 0.1910. This was closer to the true error but still below it, and also below the noise.
- My own function gave 0.1921 for degree 5 with 10 folds.
