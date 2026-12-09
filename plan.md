# Project 10: Tuning Race: Grid vs. Random vs. Optuna — Plan

> ✍️ Write sections 1, 3 and 4 **by hand** before any code is written.

## 1. The Problem
<!-- What question are we answering? Who uses the result, and what decision does it drive? -->

## 2. Required Implementations
- Same model, same data, same CV folds and the same time budget for every method.
- Grid Search vs. Random Search vs. Optuna (TPE).
- Compare best score, wall-clock time and score-over-time curves.
- Keep a final test set that no tuner ever sees, to detect overfitting the validation set.

## 3. Success Metrics
<!-- Which metric will judge the result, and why that one? Set a target number. -->
<!-- Hint: besides the model metric, how will you measure the cost (time / trials) of each tuner? -->

## 4. Pre-Data Predictions
<!-- What do you expect to happen before seeing the data? Be specific so you can be wrong. -->

## 5. Data
- **Dataset:** Reuse the dataset from project 9 (or 6) so that only the tuning method changes.
- ⚠️ Verify the dataset is available before starting.

## 6. Understanding Check
- [ ] Why can the best validation score overestimate real performance, and how do a held-out test set or nested CV help?
