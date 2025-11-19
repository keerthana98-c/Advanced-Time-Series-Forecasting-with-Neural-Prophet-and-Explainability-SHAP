
# PJM Hourly Load Forecasting — Project Report

**Dataset**: `PJM_Load_hourly.csv`  
**Rows (after FE)**: 32728  
**Train / Test split**: 26182 / 6546

## Model
- Model used: EBM (ExplainableBoostingRegressor)
- Train MAE: 264.728, RMSE: 365.561, R2: 0.996
- Test MAE: 336.415, RMSE: 593.063, R2: 0.991

## Top features (global importance)
See artifact: `/content/artifacts/ebm_feature_importances.csv`

## Global shape functions
- EBM: extracted shape plots saved as `ebm_shape_<feature>.png`  
- Fallback: partial dependence plots saved as `pdp_<feature>.png`

## Local explanations
- `local_explanations.json` contains context for the 3 highest-error test timestamps.

## Files / Artifacts
- model: `/content/artifacts/model.joblib`
- test predictions: `/content/artifacts/predictions_test.csv`
- feature importances: `/content/artifacts/ebm_feature_importances.csv`
- partial dependence / ebm shapes: files beginning with `pdp_` or `ebm_shape_`
- local explanations: `/content/artifacts/local_explanations.json`

## Next steps (recommended to reach "world-class")
1. Merge high-quality hourly weather (temperature, humidity) from NOAA and rerun EBM. Temperature usually increases skill significantly.
2. Add holiday & event flags (grid-impacting events).
3. Hyperparameter tuning with time-series CV and potentially calibrate quantiles for probabilistic forecasts.
4. Use the EBM model as main explainable model; consider ensemble with a tuned gradient boosting model for accuracy if you need top leaderboard performance.

