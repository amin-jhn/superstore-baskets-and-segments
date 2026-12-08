# SuperStore Baskets and Segments

A two-phase data mining project on SuperStore transaction records. The first phase profiles and cleans the data. The second studies product co-purchases, customer segments, and seasonal and geographic sales patterns.

## Run

Use Python 3.11 for the K-medoids dependency. Place the original course file at `data/SuperStore.csv`. The notebooks expect fields such as `Order.ID`, `Customer.Name`, `Subcategory`, and `Ship.Mode`.

~~~sh
python -m pip install -r requirements.txt
jupyter lab
~~~

Run the notebooks in the order below. The third notebook saves `data/Clean.csv`, which both phase 2 notebooks read.

| Phase | Notebook | Focus |
| --- | --- | --- |
| Data preparation | [01 Understand the data](notebooks/01-understand-data.ipynb) | Schema, value distributions, and initial profiling |
| Data preparation | [02 Audit data quality](notebooks/02-audit-data-quality.ipynb) | Missing and inconsistent values |
| Data preparation | [03 Clean and transform](notebooks/03-clean-and-transform.ipynb) | Imputation, cleanup, and the shared clean dataset |
| Data mining | [04 Basket rules and segmentation](notebooks/04-basket-rules-and-segmentation.ipynb) | Apriori, FP-growth, and K-means customer segments |
| Data mining | [05 Sales patterns and cluster comparison](notebooks/05-sales-patterns-and-cluster-comparison.ipynb) | Seasonal and regional patterns, K-medoids, and Gaussian mixtures |

The original [phase 1 report](reports/01-data-quality-and-cleaning.pdf) and [phase 2 report](reports/02-market-baskets-and-segments.pdf) contain the recorded charts and findings.
