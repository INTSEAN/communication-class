# From five IMDb tables to one row per film

The project snapshot, `clean/imdb_movie_master_polars.parquet`, contains **427,363 distinct title IDs and 12 columns**. Recorded start years range from 1894 to 2032. Future years can refer to planned releases. The table includes movies without audience ratings.

## Raw inputs

Create `data/raw/` in the project root. Download the five files below from the [official IMDb directory](https://datasets.imdbws.com/) into `data/raw/` with their original names. Leave them compressed. IMDb refreshes the files daily, so a new download can change counts and thresholds. The original download date is unknown.

| Source file | What a row describes | Fields used |
| --- | --- | --- |
| [title.basics.tsv.gz](https://datasets.imdbws.com/title.basics.tsv.gz) | One title across all formats | ID, title, type, year, runtime, genres |
| [title.ratings.tsv.gz](https://datasets.imdbws.com/title.ratings.tsv.gz) | A title with audience feedback | ID, weighted rating, vote count |
| [title.crew.tsv.gz](https://datasets.imdbws.com/title.crew.tsv.gz) | A title's writing and directing credits | ID, director and writer lists |
| [title.principals.tsv.gz](https://datasets.imdbws.com/title.principals.tsv.gz) | One principal credit | Title and person IDs, ordering, category |
| [name.basics.tsv.gz](https://datasets.imdbws.com/name.basics.tsv.gz) | One person | Person ID, name and birth year |

## How the notebook builds the table

1. Polars scans tab-separated files with `\N` as missing. Invalid numeric years and runtimes become null.
2. Keep movies with a start year, runtime and genres. Filter the person lookup to known birth years.
3. Left join ratings and crew using the title ID. For the lead, use billing position one only if its category is actor or actress. Take the first listed director. Look up both people by person ID. A missing birth year can remove the name from this lookup too.
4. Save the selected columns as Parquet. To rebuild from fresh inputs, move any existing snapshot out of the clean folder first and rerun from setup.

## Snapshot dictionary

| Fields | Meaning | Missing per field |
| --- | --- | ---: |
| `tconst`, `primaryTitle` | Unique title key and display title | 0 |
| `startYear`, `runtimeMinutes`, `genres` | Year, duration and comma-separated genres | 0 |
| `averageRating`, `numVotes` | IMDb user rating and vote count | 129,696 |
| `lead_actor_name`, `lead_actor_birthYear` | First-billed performer and birth year | 223,007 |
| `director_name`, `director_birthYear` | First director and birth year | 228,534 |
| `writers` | Comma-separated writer IDs | 67,610 |

The public repository provides the rebuilding code. Keep the movie-level files local under IMDb's [non-commercial terms](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX). See the [source schema](https://data.imdb.com/non-commercial-datasets/) for full definitions.

Information courtesy of [IMDb](https://www.imdb.com). Used with permission.
