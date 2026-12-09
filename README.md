# Tuning Race: Grid vs. Random vs. Optuna

> Project 10 of my ML roadmap, Part 4: Powerful Models & Tuning

Compare Grid Search, Random Search and Optuna on the same model with the same time budget, in a fair experiment.

## 🎯 Goals
- Same model, same data, same CV folds and the same time budget for every method.
- Grid Search vs. Random Search vs. Optuna (TPE).
- Compare best score, wall-clock time and score-over-time curves.
- Keep a final test set that no tuner ever sees, to detect overfitting the validation set.

## 🧠 Understanding Check
- Why can the best validation score overestimate real performance, and how do a held-out test set or nested CV help?

## 📂 Project Structure
- `plan.md`: problem, metric and predictions (written before any code)
- `src/`: scripts, added step by step
- `reports/`: generated charts
- `lessons.md`: what I learned

## 📊 Data
Reuse the dataset from project 9 (or 6) so that only the tuning method changes.

## 🚀 How to Run
```bash
pip install -r requirements.txt
```
_Run steps will be added as the project is built._

## 🚧 Status
Planning: `plan.md` must be completed before writing any code.
