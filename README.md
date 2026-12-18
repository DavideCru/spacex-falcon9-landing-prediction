# SpaceX Falcon 9 First-Stage Landing Prediction

IBM Data Science Professional Certificate — Applied Data Science Capstone · Davide Cruciani

SpaceX prices a Falcon 9 launch at about $62M, against $165M+ for competitors, largely because the first stage is reused.
Predicting whether the first stage lands lets a competitor ("SpaceY") estimate the cost of a launch.

| # | Notebook | What it does | Output |
|---|----------|--------------|--------|
| 1 | `01_data_collection_api.ipynb` | SpaceX REST API → Falcon 9 records | `data/dataset_part_1.csv` |
| 2 | `02_data_collection_webscraping.ipynb` | Wikipedia launch tables with BeautifulSoup | `data/spacex_web_scraped.csv` |
| 3 | `03_data_wrangling.ipynb` | Outcome analysis, `Class` label | `data/dataset_part_2.csv` |
| 4 | `04_eda_sql.ipynb` | 10 SQL queries (SQLite) | — |
| 5 | `05_eda_visualization.ipynb` | Seaborn EDA + one-hot features | `data/dataset_part_3.csv` |
| 6 | `06_launch_site_folium.ipynb` | Folium maps: sites, outcomes, proximities | `figs/map_*.html` |
| 7 | `07_machine_learning_prediction.ipynb` | LR, SVM, Decision Tree, KNN with GridSearchCV | `figs/cm_*.png` |
| – | `spacex_dash_app.py` | Plotly Dash dashboard | http://127.0.0.1:8050 |

```bash
pip install -r requirements.txt
jupyter lab                 # run the notebooks in order
python spacex_dash_app.py   # dashboard
```

**Result:** all four classifiers reach 83% test accuracy except KNN (78%); SVM has the best cross-validation accuracy (84.8%).
