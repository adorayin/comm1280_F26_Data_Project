## Presentations for COMM1280 Final Data Project
---

## 1. Initial Presentation

- Introduced the question and the data: Kaggle's Billboard Hot 100 weekly charts (1958–2026)
- Planned the cleaning steps: one row per song, keep 2010 onward, separate artist names, English-only songs (90%+ English lyrics), and add new features
- Listed the planned features: **audio/track features**, **artist features** and **lyric themes**
- Planned the analysis in four steps: explore and clean, find what top songs have in common, find the best predictors, and interpret and visualize

---

## 2. Final Presentation

- Showed the finished data handling (from `1_data_handling.ipynb`): the 356K-row weekly file reduced to about 8K songs, with artist names standardized and collaborations identified (band names that contain separators were protected)
- Showed the feature table color-coded by source: **Spotify**, **OpenAI** and **Genius**
- Presented first results for sample data (before the OpenAI API error was fixed): how long songs stay on the chart, how lyric themes shift across eras, simple regressions (for example tempo), and the effect of collaborations and major labels
- Listed next steps

---

## What changed between the two

After more research into what could be collected reliably and used validly, the project changed in these ways:
- **Artist audience is measured with Instagram followers**: the initial plan used Spotify followers, but this was no longer provided by the Spotify API
- **Clearer, sourced features**: each feature in the final table is tied to its source (Spotify, OpenAI or Genius), so readers can see which values are collected and which are estimated (this is also in `data_analysis/README.md`)
- **Analysis became more realistic**: the final version moved to simple regressions, comparisons by group and effects of collaborations and labels
- **Scope was tightened**: the final data covers 2010–2024 in the finished analysis, rather than running to 2026 (unfinished cycles of songs)
