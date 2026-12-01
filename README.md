# Linear Algebra Project 2

Uses cross-country TIGER index data to fit least squares models with QR factorization and run a PCA with the SVD.

- **Least squares:** log industrial production on log imports, with linear, quadratic, and quadratic + exponential models
- **SVD / PCA:** standardized logs of credit (CRE), exports (EX), imports (IM), industrial production (IP) and the stock index (SI), shown in a biplot

## Run it

```
python3 -m pip install -r requirements.txt
jupyter lab Project_2.ipynb
```

Run all cells from top to bottom. Tested with Python 3.14.

## Data

`data/tiger_subset.csv` holds only the variables the notebook uses, for January 2015 and September 2026. The notebook rebases September 2026 to January 2015 = 100. The values come from a trial TIGER index update and some underlying series may be licensed, so please don't redistribute the data.
