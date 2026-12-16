# MSEI weight comparison

Columns 1–2 are grid longitude (°E) and latitude (°N). Columns 3–15 are continuous dimensionless MSEI scores. The baseline weights are (0.20, 0.20, 0.40, 0.20) for velocity gradient, gravity/magnetic gradient, seismicity and azimuthal anisotropy. In each perturbation, one weight increases by 0.10, 0.20 or 0.30. The other weights are multiplied by (1 − updated target weight) / (1 − original target weight). The header identifies the perturbed component and increment.

The text files are whitespace-separated. Lines beginning with `#` are headers.

- `MSEI_weight_comparison.txt`: 8,010 rows
