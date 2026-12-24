## Final Data Project for COMM1280 _Data Science for Communication_ (Fall 2026)

# What Makes a Song Last on the Billboard Hot 100?
 
### Project by Adora Yin
 
---
 
## Project Overview

Every week, hundreds of songs compete for a spot on the Billboard Hot 100, but only a few stay for long. Some songs vanish after a week or two, while others stay on the chart for a year or more.
 
This project explores what drives a song's staying power on the chart. Using Hot 100 data from 2010 to 2026, I combine chart performance with track details, artist information, and lyric themes to understand which factors best predict how many weeks a song stays on the chart. I use the OpenAI API to read each song's lyrics and identify its main theme, and then test whether the theme adds anything beyond what we already know about the track and the artist.
 
I aim to show whether a hit is mostly about the music, the artist, or what the song is about.

---
 
## Research Questions
 
**Main question:** What factors contribute to a song's success on the Billboard Hot 100?
 
- Do lyric themes add predictive power beyond audio and artist features?
- How do the predictors of success change across eras?
- What do the longest-charting songs have in common?
  
**Hypotheses**
 
- An artist's track record (prior Hot 100 hits) matters more than any musical feature.
- _Collaborations_ and _major-label_ releases chart longer.

  
**How "popularity" is defined in this project:** weeks on chart (the number of weeks a song appears on the Hot 100).

---
 
## Datasets Used
 
### Billboard Hot 100 (main dataset)
Weekly Billboard Hot 100 rankings from [Kaggle](https://www.kaggle.com/datasets/ludmin/billboard?select=hot100.csv), updated weekly (last updated 11/11/2026). Existing columns: `date`, `song`, `artist`, `weeks_in_chart`, `peak_position`.
 
### Track and Artist Data
Additional features collected from external sources such as Spotify:
 
- Track: `track_duration`, `tempo`, `album_type`, `explicit`, `label`
- Artist: `artist_followers`, `artist_genres` (grouped into 6 to 10 broad genres)
  
### Lyrics Data
Full song lyrics from Genius, used to identify each song's main theme with the OpenAI API.
 
### Features Created in Jupyter
 
- `featured_artist`: featured artists extracted by stripping the "feat." tag
- `collaboration`: number of artists on the track
- `theme`: main lyric theme chosen by the OpenAI API from a fixed list of themes

---
 
## Data Preparation

1. Keep songs from 2010 to 2026
2. Collapse the weekly data to one row per song
3. Standardize names and separate primary and featured artists
4. Add lyrics from Genius
5. Keep English-language songs only (90%+ English lyrics)
6. Add track and artist features

---
 
## Repository Structure
 
| Folder / File | Description |
|---|---|
| `data/` | Raw and cleaned datasets used throughout the project |
| `data_analysis/` | Jupyter notebooks for cleaning, feature building, theme tagging, visualization, and modeling |
| `presentations/` | Slide decks and progress presentations |
| `README.md` | Main project overview and documentation |
 
---
 
## Planned Analyses
 
- Explore weeks on chart by year, genre, label, and collaboration
- Tag lyric themes with the OpenAI API and spot-check the results against a small hand-labeled sample
- Run regressions of weeks on chart against each variable to find the best predictors
- Compare feature groups (track, artist, lyric theme) to see whether theme adds predictive power
- Compare predictors across eras
- Build visualizations that tell the story of my findings

---
 
## Limitations
 
- Only songs that actually charted are included, so what is studied is *how long hits last*, not whether a song will be a hit or a complete flop.
- Artist followers are a current snapshot of an artist's popularity (rather than what it was when a given track was released), so a hit may have inflated the follower count since release.
- Theme labels come from an AI model and may not always match human judgment.
