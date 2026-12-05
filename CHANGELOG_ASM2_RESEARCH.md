# Changelog — Research validation revision

## 2026-12-03
- Regression target changed to next-session return, converted back to predicted Close.
- Chronological split now uses Target_Next_Date so train labels do not cross the holdout boundary.
- Added Naive Persistence, Naive Majority Class and Naive Last Direction baselines.
- Expanded Random Forest tuning grid with non-identical parameter combinations and date-blocked validation.
- Bounded KNN training sample to 3,500 observations for responsive execution on the 43-ticker panel.
- Added shared staging merge/clear helpers; validated data management uploads are now available to the other pages through load_processed().
- Short-history tickers no longer crash conditional clustering; they are explicitly excluded until a 20-session rolling feature is available.
- Corrected sensitivity handling so a large return jump excludes the return observation crossing that jump, not the unrelated preceding return.
- Added confusion matrix and ROC curve for classification, saved-artifact loading, cost-aware research backtest, and local Paper Trading signal journal.
- Added paper trading module and tests. No broker integration or live order routing.
- Added research validation and Paper Trading documentation.
- 41 unit tests pass; Python compileall passes.
- Streamlit AppTest could not be run in this build environment because Streamlit is not installed here. Please validate UI on Windows after installing requirements.
- Supervised artifacts from the previous feature definition were archived under artifacts/supervised/legacy_pre_revision; retrain both tasks to generate compatible current artifacts.
