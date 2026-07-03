# California Housing — Exploratory Data Analysis

Exploratory data analysis of the California Housing dataset (20,640 census block groups),
covering location, housing characteristics, and median house value.

## Project Structure

```
.
├── data/
│   └── housing.csv         # dataset (not tracked in git, see .gitignore)
├── housing_eda.ipynb        # main EDA notebook
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

`housing.csv` contains 20,640 rows and 10 columns:

| Column | Description |
|---|---|
| longitude, latitude | Geographic coordinates |
| housing_median_age | Median age of houses in the block |
| total_rooms, total_bedrooms | Total rooms / bedrooms in the block |
| population, households | Population and number of households in the block |
| median_income | Median income of households (in tens of thousands of USD) |
| median_house_value | Median house value (target variable, USD) |
| ocean_proximity | Categorical: proximity to the ocean |

Place `housing.csv` in a `data/` folder (or update the `DATA_PATH` variable in the notebook).

## Setup

```bash
python3 -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook housing_eda.ipynb
```

## Notebook Contents

1. Load & inspect data
2. Missing values & duplicates
3. Descriptive statistics
4. Distributions (histograms)
5. Correlation analysis
6. Geographic patterns
7. Categorical analysis (`ocean_proximity`)
8. Feature engineering (rooms per household, bedrooms per room, population per household)

## Key Findings

- Only `total_bedrooms` has missing values (207 rows, ~1%); no duplicate rows.
- `median_house_value` is capped at $500,001 and `housing_median_age` is capped at 52 —
  both show a spike of rows at the maximum, indicating censored/truncated data.
- `median_income` is the strongest correlate of `median_house_value` (r ≈ 0.69).
- Room/population/household count features are highly collinear with one another.
- Coastal proximity matters: `INLAND` blocks have lower median house values than coastal categories.
- Engineered ratio features (rooms per household, bedrooms per room, population per household)
  reduce collinearity and may be more useful than raw counts for modeling.

## Suggested Next Steps

- Impute or drop missing `total_bedrooms` values.
- Decide how to handle the capped/censored `median_house_value` and `housing_median_age` values.
- Investigate and potentially cap outliers in the engineered ratio features before modeling.
