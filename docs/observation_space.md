# Observation space

Indices are zero-based and ranges are inclusive. Pure and PN residual use the same vector.

| Indices | Features | Count | Scaling |
|---|---|---:|---|
| 0 | Goal distance | 1 | / scale |
| 1 | Goal radial range rate | 1 | / 400 |
| 2-4 | Goal LOS unit vector | 3 | Unit vector |
| 5-7 | Goal LOS-rate vector | 3 | / 0.1 |
| 8 | Pursuer 1 distance | 1 | / scale |
| 9 | Pursuer 1 radial range rate | 1 | / 400 |
| 10-12 | Pursuer 1 LOS unit vector | 3 | Unit vector |
| 13-15 | Pursuer 1 LOS-rate vector | 3 | / 0.1 |
| 16 | Pursuer 2 distance | 1 | / scale |
| 17 | Pursuer 2 radial range rate | 1 | / 400 |
| 18-20 | Pursuer 2 LOS unit vector | 3 | Unit vector |
| 21-23 | Pursuer 2 LOS-rate vector | 3 | / 0.1 |
| 24-25 | Evader pitch and yaw | 2 | / pi |
| 26-27 | Actual evader Y/Z acceleration | 2 | / corresponding acceleration limit |

Radial range rate is dot(relative_position, relative_velocity) / distance: positive values indicate increasing separation. LOS rate is transverse relative velocity / max(distance, 20). These are scaled observations, not running-standardized inputs.

Entries 26-27 are divided by a_max_ey and a_max_ez. Total: 28 entries. The kinematic convention uses Y for altitude.
