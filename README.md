# Group-the-TV-Shows-for-a-Streaming-Catalogue
Task 1 · Prepare the TV shows
import numpy as np
import pandas as pd
from pathlib import Path
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
from scipy.cluster.hierarchy import linkage, dendrogram, fcluster
from sklearn.cluster import AgglomerativeClustering
import matplotlib.pyplot as plt

SEED = 42
FEATURES = ["seasons", "release_year", "maturity", "n_genres", "n_countries"]
level = {"TV-Y":0, "TV-Y7":0, "TV-Y7-FV":0, "G":0, "TV-G":0,
         "PG":1, "TV-PG":1, "PG-13":2, "TV-14":2,
         "R":3, "TV-MA":3, "NC-17":3, "UR":3, "NR":3}

def by_size(labels):
    order = pd.Series(labels).value_counts().index
    return pd.Series(labels).map({old:new for new,old in enumerate(order)}).values

csv_path = Path("netflix_titles.csv")
if not csv_path.exists():
    try:
        from google.colab import files
        uploaded = files.upload()
        # If the user uploaded a file but named it differently, find the first uploaded CSV file
        csv_files = [Path(f) for f in uploaded.keys() if f.endswith('.csv')]
        if csv_files:
            csv_path = csv_files[0]
        else:
            raise FileNotFoundError("Please upload netflix_titles.csv or another CSV dataset.")
    except ImportError as exc:
        raise FileNotFoundError("Place netflix_titles.csv beside this notebook, or open it in Colab and upload the file.") from exc

catalogue = pd.read_csv(csv_path)
shows = catalogue.loc[catalogue["type"].eq("TV Show")].copy().reset_index(drop=True)
shows["seasons"] = shows["duration"].str.extract(r"(\d+)", expand=False).astype(float)
shows["maturity"] = shows["rating"].map(level)
shows["n_genres"] = shows["listed_in"].str.count(",").add(1)
shows["n_countries"] = shows["country"].str.count(",").add(1).fillna(1)
shows = shows.dropna(subset=["maturity"]).reset_index(drop=True)
features = shows[FEATURES].copy()
print("TV shows in catalogue:", len(catalogue.loc[catalogue['type'].eq('TV Show')]))
print("Shows retained after missing ratings:", len(shows))
print("Missing feature values:", int(features.isna().sum().sum()))
print("Median and maximum seasons:", float(features.seasons.median()), float(features.seasons.max()))
features.head()

Netflix Titles.csv(text/csv) - 3000491 bytes, last modified: 02/12/2026 - 100% done
Saving Netflix Titles.csv to Netflix Titles.csv
TV shows in catalogue: 2410
Shows retained after missing ratings: 2408
Missing feature values: 0
Median and maximum seasons: 1.0 16.0
seasons	release_year	maturity	n_genres	n_countries
0	4.0	2020	3.0	3	1.0
1	1.0	2016	3.0	3	1.0
2	1.0	2018	3.0	3	2.0
3	1.0	2019	3.0	3	1.0
4	1.0	2018	2.0	2	1.0
