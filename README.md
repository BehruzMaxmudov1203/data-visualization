# Data Visualization with Python

Explore data visualization in 13 English-language Jupyter notebooks. The lessons cover how to choose and build charts with Matplotlib and Seaborn. The practice notebooks apply those techniques to time series, distributions, comparisons, and relationships between variables.

## Getting started

Use Python 3.12 and run these commands from the repository directory.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy "pandas>=2.2,<3" matplotlib "seaborn==0.13.2" scipy lxml
jupyter lab
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`. Open a notebook in JupyterLab. Run the imports and data-loading cells before the plotting cells.

## Lessons

| Notebook | What you will practice |
|---|---|
| [Line plots with Matplotlib](04_VISUALIZATION_01_matplotlib.ipynb) | Style lines and markers, label axes, add legends, and save plots. |
| [Line plots with Seaborn](04_VISUALIZATION_02_seaborn.ipynb) | Compare museum visitor counts over time. |
| [Bar charts and heatmaps](04_VISUALIZATION_03_bar_heatmap.ipynb) | Compare categories, reshape data for grouped bars, and visualize data in a matrix. |
| [Scatter plots](04_VISUALIZATION_04_scatter.ipynb) | Explore vehicle prices with regression, color, and marker shape. |
| [Distributions](04_VISUALIZATION_05_distribution.ipynb) | Compare histograms, kernel density estimates, and empirical cumulative distributions. |
| [Subplots](04_VISUALIZATION_06_subplots.ipynb) | Combine related charts in one figure. |
| [Bonus: Lux](04_VISUALIZATION_07_bonus.ipynb) | See an optional example of automated visualization with a legacy Colab widget setup. |

## Practice

| Notebook | Exercise |
|---|---|
| [Matplotlib weather practice](04_VISUAL_AMALIYOT_01_matplotlib.ipynb) | Prepare Tashkent weather data and plot annual temperatures. |
| [Seaborn weather practice](04_VISUAL_AMALIYOT_02_seaborn.ipynb) | Load the CSV from the preceding exercise and compare weather measures. |
| [Housing scatter plots](04_VISUAL_AMALIYOT_03_scatterplot_JAVOBLAR.ipynb) | Explore price, floor area, room count, and district. |
| [Housing distributions](04_VISUAL_AMALIYOT_04_distribution_JAVOBLAR.ipynb) | Compare listing prices and floor areas across groups. |
| [Housing subplots](Copy_of_04_VISUAL_AMALIYOT_04_distribution_JAVOBLAR.ipynb) | Build a four-panel summary of housing metrics. |
| [Final practice: World Happiness Report](13_VIZUALIZATSIYA_13_27_YAKUNIY_AMALIY_VAZIFA.ipynb) | Complete 12 exercises using the 2017 dataset and the included example charts. |

## Data and execution

- Several notebooks load data from upstream URLs in their source cells. Their availability and versions depend on the upstream sources.
- The original housing workbook is excluded. The housing notebooks require a separately obtained, cleared local CSV. See the [housing data instructions](data/README.md).
- Practice notebooks include cells for your own work. The bar-chart lesson contains an incomplete grouped-bar cell, and the optional Lux example requires its own compatible environment.
