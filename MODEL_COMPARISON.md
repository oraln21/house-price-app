# Week 11 — Model Comparison

## California Housing Price Estimator

### Test Input
Berkeley, California sample features:

- Median income: 8.3
- House age: 41
- Average rooms: 6.9
- Average bedrooms: 1
- Population: 322
- Average occupancy: 2.5
- Latitude: 37.88
- Longitude: -122.23

### Results

| Model | Version | Predicted Price (USD) |
|---|---|---:|
| RandomForestRegressor | v1 | $422,249.06 |
| GradientBoostingRegressor | v2 | $421,756.81 |

Absolute prediction difference: $492.25

The v2 prediction was approximately 0.12% lower than v1.

### Verification

- Docker container ran successfully.
- All 9 automated API tests passed on v1.
- Invalid input returned HTTP 422.
- The container ran as the non-root user `appuser`.
- Both v1 and v2 Docker images were published.
- The v2 deployment succeeded on Render.

### Conclusion

Both models generated valid price predictions for the same input data. The difference in predictions does not establish which model is more accurate. A fair accuracy comparison requires evaluation against held-out test targets using metrics such as MAE and R2.
