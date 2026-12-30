# Week 04 – Evaluation and Decision Tree

## Files
- `Week_04_Evaluation_and_Decision_Tree.ipynb` – complete notebook with Wine classification, stratified splits, cross-validation, depth/leaf-size grid search, held-out test evaluation, confusion matrix, per-class scores, regression metrics, walkthrough reproduction and boundary tests.

## Run the project
1. Install Python 3.9 or newer.
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```
3. Start Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `Week_04_Evaluation_and_Decision_Tree.ipynb`.
5. Select **Kernel → Restart & Run All**.
6. Save the notebook after all cells finish so outputs are included.

## Dataset and provenance
- Classification uses scikit-learn's built-in `load_wine()` dataset (178 rows, 13 numeric features, 3 classes).
- Regression uses a small synthetic study-hours/exam-score example written in the notebook.
- The walkthrough reproduces the small two-feature/two-class sample inputs from the Week 03 notebook in this project history.

## Method
- Stratified split: 60% training, 20% development, 20% held-out test.
- Five-fold `StratifiedKFold` cross-validation on the training split.
- Initial comparison: decision-tree maximum depths 1, 3 and 5.
- Shallow (`max_depth=1`) and unrestricted (`max_depth=None`) trees compared on training and development scores.
- Grid search candidates: `max_depth` in `[1, 2, 3, 4, 5, None]` and `min_samples_leaf` in `[1, 2, 4]`.
- The selected model is refitted on training + development data and evaluated once on the held-out test set.
- No feature scaling is required for decision trees because they use feature thresholds rather than distance calculations.

## Why the test set is not used for tuning
The test set must represent unseen data. If model choices are repeatedly changed based on test results, information from the test set leaks into the model-selection process and the final score becomes overly optimistic. Use training folds and development data for selection; reserve test data for the final evaluation.

## Expected observations
- A shallow tree may underfit, while an unrestricted tree may fit training data very closely and perform worse on development data.
- Macro F1 averages class-level F1 scores equally.
- The confusion matrix identifies class-level mistakes. The notebook prints a real misclassified test row when one exists; describe that row rather than inventing an error.
- Regression metrics MAE, MSE and R² are calculated separately from classification metrics.

## Boundary tests
The notebook checks empty input, a single row, zero/negative values and duplicate rows. Empty and single-row training inputs are rejected; valid numeric values and duplicates are accepted by the simple validator.

## Suggested GitHub structure
```text
your-repository/
└── week-04/
    ├── Week_04_Evaluation_and_Decision_Tree.ipynb
    └── README.md
```

## GitHub submission
Create a repository or a `week-04` folder in your existing repository. Upload both files and commit. Open the notebook on GitHub to verify that code, explanations and saved outputs are visible. Submit the repository URL.
