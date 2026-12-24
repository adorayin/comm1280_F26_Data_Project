## Data Analysis Notebooks for COMM1280 Final Data Project

This document describes how the raw Billboard Hot 100 data (`hot100_original.csv`) was cleaned to create the final dataset (`hot100_features.csv`).
 
---

## Data Cleaning & Handling  `1_data_handling.ipynb`

- **Input:** `data/final_data/hot100_original.csv` (data from source)
- **Output:** `data/final_data/hot100_final.csv`

| Step | What Happens | Description |
|---|---|---|
| 1 | Restrict the time window | Delete rows before 2010 and after 2025 |
| 2 | Keep the most recent entry | Collapse the data to one row per song, since each song appears every week it charts |
| 3 | Delete unnecessary columns | `Rank` and `Image URL` are not relevant to the data analysis, so they were removed |
| 4 |Standardize artist names for collab songs | Strip wrapping quotation marks; extract artists from rows with raw HTML; identify how collab songs appear; split the artists into `primary_artist` and `featured_artist`; create `collaboration` column for total artists on the track; protect band names that contain separators |
| 5 | Convert column types | Columns were converted to appropriate string or integer data types |
| 6 | Save data file | Save the cleaned file as a new data file under the data folder |

---

## Feature Engineering  `2_feature_engineering.ipynb`

- **Input:** `data/final_data/hot100_final.csv` (output of the data cleaning notebook)
- **Output:** `data/final_data/hot100_features.csv`

| Step | What happens | Tool |
|---|---|---|
| 1 | Get the full lyrics for each song (`lyrics`) | Genius API |
| 2 | Keep only songs whose lyrics are English | `langdetect` Python module |
| 3 | Add **track** features (`track_duration`, `album_type`, `explicit`, `tempo`) | Spotify API, OpenAI API |
| 4 | Add **artist** features (`artist_genres`, `artist_instagram_followers`, `label`)  | Spotify API, OpenAI API |
| 5 | Identify the main lyric theme (additional **track** feature `theme`) + validate | OpenAI API |

### New Dataset Columns
| Feature type | Column | Data type | Description | Source |
|--|---|---|---|---|
| Track | `lyrics` | string | Full song lyrics | Genius |
| Track | `track_duration` | integer | Song length in seconds | Spotify |
| Track | `album_type` | string | Whether the song came out as a `single`, an `album`, or a `compilation` | Spotify |
| Track | `explicit` | boolean | Whether the song is flagged explicit | Spotify |
| Track | `tempo` | integer | Estimated beats per minute | OpenAI |
| Track | `theme` | string | Main lyric theme: heartbreak, romance, partying, etc. | OpenAI |
| Artist | `artist_genres` | list of strings | Spotify genre tags (e.g. pop, hip hop, country) | Spotify |
| Artist | `artist_instagram_followers` | integer | Estimated follower count of the artist's main Instagram account | OpenAI |
| Artist | `label` | string | Record label when the song was released, `independent`, or `unknown` | OpenAI |

### APIs Used

| API | Used for | Documentation |
|---|---|---|
| Spotify Web API | Track duration, explicit flag, album type, release date, artist genres | https://developer.spotify.com/documentation/web-api |
| Genius API | Finding songs and their lyrics pages | https://docs.genius.com/ |
| OpenAI API | Lyric themes, tempo, Instagram followers, record labels | Notebook used in class |

### Python Modules Used

| Module | Used for | Documentation |
|---|---|---|
| `spotipy` | Python wrapper for the Spotify Web API | https://spotipy.readthedocs.io/ |
| `lyricsgenius` | Python wrapper for the Genius API (fetches lyrics) | https://lyricsgenius.readthedocs.io/ |
| `openai` | Official OpenAI Python library | https://github.com/openai/openai-python |
| `langdetect` | Detecting the language of lyrics | https://pypi.org/project/langdetect/ |
| `rapidfuzz` | Fuzzy matching song and artist names between sources | https://rapidfuzz.github.io/RapidFuzz/ |
| `pandas` | Loading, joining, and saving the data | https://pandas.pydata.org/docs/ |
| `tqdm` | Progress bars for the long-running loops | https://tqdm.github.io/ |

---

## Data Analysis & Exploration  `3_data_exploration.ipynb`
