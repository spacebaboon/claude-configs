# Claude Data Science Configuration

Extends CLAUDE.md. Rules here apply to data science and analysis projects (Python, Jupyter, ML/analytics workflows).

---

## Tooling

### Ruff for Formatting and Linting
Same as backend: use Ruff for all Python files, including `.py` files extracted from notebooks. See backend.md for the recommended config.

### Type Hints for Library Code
Type-hint all reusable functions and classes. Exploratory notebook cells do not need to be fully typed, but any function worth keeping should be extracted to a `.py` module and typed properly.

---

## Notebook Discipline

### Notebooks Are for Exploration, Not Production
Jupyter notebooks are a scratchpad for exploration, visualisation, and communication. Business logic, data processing pipelines, and reusable transformations belong in `.py` modules that are imported into the notebook.

**Why:** Notebooks have hidden state (cells run out of order), are hard to test, and are a poor unit of code review. The notebook should be thin — mostly calls to library functions plus visualisation.

### Restart and Run All Before Committing
Before committing a notebook, restart the kernel and run all cells top to bottom. A notebook that cannot be reproduced from a clean state is broken.

### Name Notebooks Meaningfully
Use `YYYY-MM-DD_description.ipynb` for exploratory notebooks. This makes the history navigable without opening each file.

### Clear Output Before Committing (or Use nbstripout)
Configure `nbstripout` as a git filter to strip cell outputs automatically. Large embedded outputs bloat the repository and create noisy diffs.

---

## Testing Data Science Code

### Test Pure Functions, Not Notebooks
Extract transformation logic, feature engineering, and business rules into pure functions in `.py` modules. These are straightforward to test with pytest.

```python
# In src/features/revenue.py
def calculate_monthly_revenue(transactions: pd.DataFrame) -> pd.Series:
    ...

# In tests/test_revenue.py
def test_sums_transactions_within_calendar_month():
    df = pd.DataFrame({...})  # minimal fixture
    result = calculate_monthly_revenue(df)
    assert result["2024-01"] == 1500.0
```

### Test on Minimal Fixtures
Create the smallest DataFrame that exercises the behaviour under test. Do not use production data or large CSVs in unit tests.

### Validate Data Shapes and Types Explicitly
Assert on DataFrame shape, column names, and dtypes in tests where these are part of the contract. Silent schema drift is a common source of downstream errors.

---

## Data Handling

### Prefer Explicit Column Selection
Do not rely on column order. Always select columns by name.

```python
# Good
df[["user_id", "revenue", "date"]]

# Bad
df.iloc[:, :3]
```

### Avoid In-Place Mutations
Prefer returning new DataFrames over mutating in place (`inplace=True`). In-place mutations make it harder to reason about data flow and are a common source of hidden bugs in notebooks.

### Document Data Contracts
For any function that accepts or returns a DataFrame, document the expected columns and types in the docstring. Consider using Pandera schemas for critical pipelines.

```python
def aggregate_by_cohort(df: pd.DataFrame) -> pd.DataFrame:
    """
    Args:
        df: Must contain columns: user_id (int), cohort_date (datetime), revenue (float)
    Returns:
        DataFrame with columns: cohort_date (datetime), total_revenue (float), user_count (int)
    """
```

---

## Reproducibility

### Pin the Random Seed
Any code involving randomness (train/test splits, sampling, model initialisation) must set an explicit random seed. Put the seed in a config constant, not hardcoded inline.

```python
RANDOM_SEED = 42

X_train, X_test = train_test_split(X, y, random_state=RANDOM_SEED)
```

### Environment Lockfiles
Use `uv` or `conda` with a lockfile. "It works on my machine" is not reproducibility. The environment spec goes in the repo.

### Data Versioning
Do not commit raw data files to git. Document where data lives (S3 path, database query, DVC pointer) in the README or a dedicated `data/README.md`.

---

## Visualisation

### Label Everything
Every plot must have a title, axis labels, and units. A plot without units is incomplete.

### Use Consistent Colour Conventions
If a colour represents a category (e.g. treatment vs control), use that colour consistently across all plots in a notebook or report. Do not let matplotlib choose randomly.

### Save Figures Explicitly
Do not rely on notebook inline display for figures that will be used in reports. Save to a `figures/` directory with a descriptive filename and a fixed DPI.
