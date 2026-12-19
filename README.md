# What Makes a Movie a Hit?

**Sean Donovan**

A film with a devoted audience can earn an impressive IMDb rating from a few dozen votes. A blockbuster might attract thousands of votes and a middling score. How often do films manage both a high rating and a large voting audience? And how well can we identify them from their release year, runtime, genre and credits?

[Read the notebook](data_analysis/Movie_Analysis.ipynb) · [View the presentation](presentations/Decoding_Movie_Success.pdf) · [Explore the data guide](data/README.md)

## Data sources

IMDb publishes the [dataset descriptions and column definitions](https://data.imdb.com/non-commercial-datasets/) and the [daily download directory](https://datasets.imdbws.com/). The five inputs are listed below.

- [title.basics.tsv.gz](https://datasets.imdbws.com/title.basics.tsv.gz) — title type, release year, runtime and genres
- [title.ratings.tsv.gz](https://datasets.imdbws.com/title.ratings.tsv.gz) — user ratings and vote counts
- [title.crew.tsv.gz](https://datasets.imdbws.com/title.crew.tsv.gz) — director and writer IDs
- [title.principals.tsv.gz](https://datasets.imdbws.com/title.principals.tsv.gz) — billing order and cast roles
- [name.basics.tsv.gz](https://datasets.imdbws.com/name.basics.tsv.gz) — names and birth years

The [data guide](data/README.md) explains how the five tables become one row per movie. The repository links to the source files and includes the cleaning code. IMDb refreshes the downloads daily, so a fresh run may produce different counts from the class snapshot.

## What counts as a hit?

We use IMDb user ratings to measure how much voters liked a film and vote counts to measure participation. A hit reaches the 75th percentile on **both** measures. In this snapshot that means a rating of at least **7.0** and at least **410 votes**. The notebook uses the natural logarithm of one plus the vote count, so the second cutoff appears as 6.02.

Of 427,363 movies, **18,113** meet both cutoffs. That works out to 4.24% of the full table or 6.09% of the 297,667 movies with recorded outcomes. The distinction matters because the original binary label puts all 129,696 movies with missing outcomes in the “Flop” group. IMDb votes measure engagement. A film's profitability would require revenue and cost data.

## What did we learn?

### Can we spot a hit?

The baseline logistic regression achieved 95.75% accuracy while catching just 0.03% of hits. Predicting “Flop” for every film would have scored about as well. Giving the two classes equal weight raised hit recall to **72.65%**. The tradeoff was precision. Only **10.98%** of movies the balanced model flagged were hits, so someone using it to shortlist films would still review many misses.

### Are ratings and popularity equally predictable?

Release year and runtime appear prominently in both tree models. Genre also matters, with documentary standing out in the rating analysis and action in the popularity analysis. The models explained more of the variation in log votes than in ratings.

| Question | Model | Slides | Saved notebook run |
| --- | --- | ---: | ---: |
| How highly do viewers rate the film? | Linear regression, R² | 0.14 | 0.14 |
| | Tuned XGBoost, R² | 0.22 | 0.2220 |
| How many votes does it attract? | Linear regression, R² | 0.19 | 0.19 |
| | Tuned XGBoost, R² | 0.32 | 0.3931 |
| Which of three performance tiers fits? | Random forest, accuracy | 47.9% | 47.87% |
| | XGBoost, accuracy | 49.0% | 51.70% |
| | Voting ensemble, accuracy | 49.7% | 49.43% |

The notebook was rerun after the presentation. The tier analysis averages rescaled ratings and log votes and divides observed scores into thirds. The ensemble used a smaller sample with 16,000 test cases, compared with 59,534 for XGBoost. Those runs cannot establish which model wins on the same films.

### What can we infer about timing and careers?

The notebook compares success scores across release years, genres, directors and lead performers. These are associations. A film released decades ago has had longer to accumulate votes, and a person's average score can reflect the projects they joined. The models exclude the actor and director success averages. A stronger test of career effects would build a track record from earlier releases only and evaluate it on later movies.

## Reproduce the analysis

1. Install Python 3.11 or 3.12 and run `python -m pip install -r requirements.txt` from the project root.
2. Create `data/raw/` and download the five files above into it. Leave them compressed. If you have the class snapshot, place `imdb_movie_master_polars.parquet` in `data/clean/` to skip the downloads.
3. Run `jupyter lab`, open [Movie_Analysis.ipynb](data_analysis/Movie_Analysis.ipynb) in `data_analysis/` and run the cells in order. The setup detects the snapshot and skips the raw joins when it exists. In Google Colab, upload the Parquet file to the runtime's Files panel first.
4. Read the exploratory plots and baseline results before running the longer model searches. CPU is the default. Set `DEVICE = "cuda"` in setup for a compatible GPU.

The [13-slide deck](presentations/Decoding_Movie_Success.pdf) in `presentations/` preserves the original presentation. The notebook retains saved results so readers can examine the analysis without retraining.

## Limits of the estimates

The original analysis fills missing numeric values before the split, including regression targets. Several XGBoost runs use test outcomes for early stopping. These choices can affect reported scores. For a fresh evaluation, use observed targets only, fit imputation on training inputs, tune on validation data and evaluate once on a common held-out set.

Information courtesy of [IMDb](https://www.imdb.com). Used with permission.
