# A Graph-Based Movie Recommendation System

    Team Leviathan

- Aman Pasi 22034
- Ashish Raj 22061
- Jay Bharambe 22159

Files used by the notebook

- `users.csv`
- `movies.csv` (the notebook uses a `genre_primary` column and `imdb_rating`)
- `reviews.csv` (the notebook uses `user_id`, `movie_id`, `rating`, and a `sentiment` field)
- `watch_history.csv` (the notebook filters `action == 'completed'`)

Notebook contents (implemented sections)

- Data loading
   - Loads `users.csv`, `movies.csv`, `reviews.csv`, and `watch_history.csv`.
   - Filters `watch_history_df` for rows where `action == 'completed'`.

- Basic statistics
   - Extracts genres from `movies_df['genre_primary']` and reports counts (users, genres, movies, reviews, watch relations).

- EDA visualizations
   - Prints top 20 movies by `imdb_rating`.
   - Prints top 20 most active users by watch count (merges `first_name`/`last_name` from `users.csv`).
   - Plots a histogram of rating distribution from `reviews.csv`.

- Graph visualizations (NetworkX)
   - User–movie bipartite graph (sample of up to 50 rated relationships from `reviews_df`).
   - Movie–genre bipartite graph (sample of up to 100 movies using `genre_primary`).
   - Full bipartite user–movie layout (sample of up to 100 watch interactions from `watch_history_df`).

- User-stats exploration
   - Lists movies rated by a specific user (`target_user_id = 'user_07071'`) with ratings.
   - Lists users who rated a specific movie (`target_movie = 'An Legend'`) with their ratings.

- Recommendation methods implemented in the notebook
   - Collaborative Filtering (User–User neighborhood via co-watch frequency): finds users who watched the same movies and recommends movies they watched that the target user has not.
   - Content-Based Filtering (genre-based): for a target user, finds genres from positively labeled reviews (`sentiment` in `['positive','neutral']`) and recommends top unrated/unwatched movies in those genres by `imdb_rating`.
   - Graph-based techniques:
      - Jaccard similarity (user–user and movie–movie set-based similarities).
      - User-specific similarity recommendations (top similar users and aggregated ratings from them).
      - Movie–movie similarity for a user's watched movies (Jaccard on user sets).
      - PageRank on the bipartite user–movie graph to identify globally influential movies.
      - Community detection using Louvain on a sampled projected movie graph (requires `python-louvain`; the notebook checks for availability and skips if not installed).

- Reporting / Conclusion
   - The notebook prints summaries and final conclusion text describing built artifacts (graphs, PageRank, Jaccard-based recommendations, community detection, and visualizations).

Dependencies (as imported in the notebook)

- `pandas`
- `networkx`
- `matplotlib` (`pyplot`)
- `numpy`
- `collections` (`defaultdict`, `Counter`)
- `python-louvain` (optional; notebook checks and suggests install if missing)

How to run

- Open `code.ipynb` in JupyterLab or Jupyter Notebook and run cells sequentially. The notebook contains the Python code cells that perform the operations listed above.


**Environment & Setup**

We used a Python environment. Recommended (example) steps to reproduce locally:

1. Create and activate a virtual environment (if you don't already have one):

```bash
python3 -m venv venv
source venv/bin/activate
```

2. Install dependencies. If a `requirements.txt` is present, run:

```bash
pip install -r requirements.txt
```

Otherwise install common packages used in the notebook:

```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn jupyter jupyterlab surprise implicit lightfm
```

3. Start Jupyter and open the notebook:

```bash
jupyter lab    # or `jupyter notebook`
```

Open `code.ipynb` and run cells top-to-bottom. The notebook contains comments describing each step.

Note: We detected a `venv` in the project path; if it exists, activate it with `source venv/bin/activate` before installing packages.

**How to run experiments**

- Open `code.ipynb` and follow the provided sections. The notebook is arranged so you can re-run individual sections for iterative experimentation.
- For reproducibility, set random seeds (numpy, random, and scikit-learn) as shown in the notebook.
- When trying new models, keep a consistent train/validation/test split and log hyperparameters and metrics (the notebook includes example split code and metric functions).

**Evaluation metrics explained**

- RMSE: Root Mean Squared Error for rating-prediction models (lower is better).
- Precision@K: Fraction of top-K recommendations that are relevant.
- Recall@K: Fraction of relevant items retrieved in top-K.
- MAP@K: Mean Average Precision at K; balances precision across ranks.
- NDCG@K: Normalized Discounted Cumulative Gain; accounts for position of relevant items.

Use implicit-feedback-aware metrics when using `watch_history.csv` (e.g., treat a watch event with percent_watched > threshold as an implicit positive).

**Using logs for offline A/B-style analysis**

- Use `recommendation_logs.csv` to reconstruct delivered candidate lists and compute estimated CTR or candidate acceptance rate per algorithm.
- Use `search_logs.csv` to analyze intent, query-to-click behavior, and how recommendations and search results complement each other.

**Reproducibility & best practices**

- Pin dependency versions in `requirements.txt` if you plan to reproduce results later.
- Save model artifacts and seeds for any reported results.
- Keep evaluation splits, metric code, and preprocessing in the notebook or small scripts so results can be re-run by others.

**Contributing & Roles**

This is a group project for DSE423. Suggested contribution areas:

- Data wrangling & EDA — explore and prepare datasets.
- Modeling — develop collaborative, content, and hybrid recommenders.
- Evaluation & analysis — define metrics, run experiments, interpret results.
- Notebook & reporting — document workflows and produce final slides/report.

To contribute, create a branch, add changes, and open a pull request describing your experiments.

