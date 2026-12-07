# ZARA Sales Statistical Analysis

This project explores a Kaggle ZARA product dataset and compares linear regression approaches for predicting estimated total revenue. The analysis includes data validation, distribution plots, categorical summaries, feature encoding and scaling, Ridge regression, and a closed-form linear regression solution.

## Contents

- `zara-sales-analysis.ipynb`: Main analysis and machine-learning notebook
- `data/zara.csv`: ZARA product dataset
- `ZARA-Sales-Analysis.pdf`: Statistical analysis report
- `README.md`: Project overview and instructions

## Dataset

The 252-row dataset contains 16 columns describing ZARA products, their store placement, promotion status, seasonality, price, sales volume, and product category. The notebook uses semicolon-separated CSV values.

| Column | Description |
|---|---|
| `Product ID` | Unique product identifier |
| `Product Position` | Store placement, such as aisle or end cap |
| `Promotion` | Whether the product is promoted |
| `Product Category` | Broad product category |
| `Seasonal` | Whether the product belongs to a seasonal collection |
| `Sales Volume` | Units sold |
| `brand` | Product brand |
| `url` | Product web page |
| `sku` | Stock keeping unit |
| `name` | Product name |
| `description` | Product description |
| `price` | Product price in USD |
| `currency` | Price currency |
| `scraped_at` | Data scrape timestamp |
| `terms` | Product type, such as jackets or shoes |
| `section` | Store section, such as `MAN` or `WOMAN` |

The data has no duplicate rows. It contains one missing product name and two missing descriptions.

## Analysis

The notebook:

1. Loads and inspects the dataset.
2. Checks for missing values and duplicate rows.
3. Visualizes price and sales-volume distributions.
4. Fits a Gaussian probability density function to price.
5. Compares categorical averages and revenue totals.
6. Encodes categorical features and scales numerical features.
7. Trains Ridge and closed-form linear regression models.
8. Predicts revenue for ten reproducibly selected items.

## Results

Both models were trained on an estimated `Total Revenue` target calculated as `price * Sales Volume`.

| Model | Mean Squared Error | R² |
|---|---:|---:|
| Ridge regression | 0.0124 | 0.5458 |
| Closed-form linear regression | 0.0116 | 0.5726 |

The closed-form model was selected because it had the lower MSE and higher R² on the training data.

Key modeled relationships include:

- Price had the largest positive coefficient.
- Aisle placement had a positive coefficient relative to the reference placement categories.
- Promotion and seasonal status had small positive coefficients.
- The women's section had a positive coefficient relative to the men's section.
- Jackets had a more positive coefficient than jeans, shoes, sweaters, and t-shirts.

These results describe associations in this dataset rather than causal effects. The model is also evaluated in-sample, so the reported R² and MSE do not measure performance on unseen products.

## Requirements

The notebook requires:

- Python 3
- NumPy
- pandas
- Matplotlib
- SciPy
- Seaborn
- scikit-learn
- Jupyter Notebook or JupyterLab

Install the dependencies with:

```bash
python3 -m pip install numpy pandas matplotlib scipy seaborn scikit-learn jupyter
```

## Run the Notebook

From the project directory:

```bash
jupyter notebook zara-sales-analysis.ipynb
```

The notebook loads `data/zara.csv` using a relative path, so keep the notebook and `data/` directory in the same project structure. Run all cells from top to bottom for a complete analysis.
