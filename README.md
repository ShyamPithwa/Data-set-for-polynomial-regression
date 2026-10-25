# Dataset for Polynomial Regression / Approximation

Deterministic 200-point datasets for testing polynomial approximation methods
(Householder QR, Gradient Descent, Arnoldi, Chebyshev).

**File format:** two space-separated columns `x y`, no header, 6 significant
digits, 200 lines per file. In C++: `while (file >> x >> y)`.

## Structure

| Folder | File | Description |
|---|---|---|
| `gaussian/clean/` | `gaussian_200.csv` | y = (1/sqrt(2*pi)) * exp(-x^2/2), x in [-4, 4], `linspace`, 200 points |
| `gaussian/noisy_homoscedastic/` | `gaussian_200_noisy_var0.0001.csv` | clean Gaussian + N(0, sigma^2), sigma = 0.01 (variance 0.0001) |
| | `gaussian_200_noisy_var0.01.csv` | variance 0.01 (sigma = 0.1) |
| | `gaussian_200_noisy_var0.1.csv` | variance 0.1 |
| | `gaussian_200_noisy_var0.5.csv` | variance 0.5 |
| | `gaussian_200_noisy_var1.csv` | variance 1.0 |
| | `gaussian_200_noisy_var2.csv` | variance 2.0 |
| `gaussian/noisy_heteroscedastic/` | `gaussian_200_hetero.csv` | clean Gaussian + N(0, sigma_i^2), sigma_i^2 = sigma_min^2 + (sigma_max^2 - sigma_min^2) * (x_i - x_min)/(x_max - x_min), sigma_min = 0.005, sigma_max = 0.05 |
| `sine/clean/` | `sine_200.csv` | y = sin(x), x in [-pi, pi], 200 points |
| `sine/noisy_homoscedastic/` | `sine_200_noisy_var{0.01,0.1,0.5,1,2}.csv` | clean sine + N(0, sigma^2) at variances 0.01, 0.1, 0.5, 1.0, 2.0 |
| `exponential/clean/` | `exp_200.csv` | y = e^x, x in [-1, 1], 200 points |

## Notes

- All noisy files keep the x-values of their clean file exactly; only y changes.
- Noise is generated with NumPy `default_rng(42)`. For the homoscedastic sets,
  one draw z of 200 standard-normal values is scaled by sigma (noise = sigma * z),
  so datasets of the same function differ only in noise scale.
- Empirical noise variance of that single draw is about 0.78 of the nominal variance.
- The two sine endpoints in the clean file are `+-1.22465e-16` (floating-point `sin(pi)`).
- Clean datasets are the ground truth and are never modified.
