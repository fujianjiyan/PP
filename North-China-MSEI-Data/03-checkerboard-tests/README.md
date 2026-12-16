# Checkerboard tests

The four columns are longitude (°E), latitude (°N), depth (km, positive downward), and value. The initial, input and recovered velocity files contain reference, synthetic and recovered velocities in km/s. Kernel density files contain absolute kernel densities on the original output scale. Anisotropy files contain dimensionless xi and eta, strength in percent, or fast-axis azimuth in degrees clockwise from north, modulo 180°. NaN denotes an undefined azimuth.

The text files are whitespace-separated. Lines beginning with `#` are headers.

- `Vp_initial.txt`: 194,166 rows
- `Vp_input.txt`: 194,166 rows
- `Vp_recovered.txt`: 194,166 rows
- `Vs_initial.txt`: 194,166 rows
- `Vs_input.txt`: 194,166 rows
- `Vs_recovered.txt`: 194,166 rows
- `P_kernel_density.txt`: 194,166 rows
- `S_kernel_density.txt`: 194,166 rows
- `P_anisotropy_input_xi.txt`: 194,166 rows
- `P_anisotropy_input_eta.txt`: 194,166 rows
- `P_anisotropy_input_strength_percent.txt`: 194,166 rows
- `P_anisotropy_input_fast_axis_deg.txt`: 194,166 rows
- `P_anisotropy_recovered_xi.txt`: 194,166 rows
- `P_anisotropy_recovered_eta.txt`: 194,166 rows
- `P_anisotropy_recovered_strength_percent.txt`: 194,166 rows
- `P_anisotropy_recovered_fast_axis_deg.txt`: 194,166 rows
