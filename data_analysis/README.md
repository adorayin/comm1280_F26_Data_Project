## Data Analysis Notebooks for COMM1280 Final Data Project

This document describes how the raw Billboard Hot 100 data (`hot100_original.csv`) was cleaned to create the final dataset (`hot100_final.csv`).
 
---

## Data Cleaning & Handling  `1_data_handling.ipynb`
 
### 1. Restrict the time window
Delete rows before 2010 and after 2025
 
**Why delete rows before 2010?**
- I am interested in the most recent data.
- This streaming era is when audio features, artist followers, and labels are consistently available.
**Why delete rows after 2025?**
- Songs that have not finished their charting cycle would have a weeks-on-chart value that does not represent their actual popularity.
- The longest-charting song so far was on the chart for 112 weeks. I counted back 112 weeks from when the dataset was downloaded (which is December 2024) to delete the rows after that point.
 
### 2. Keep the most recent entry
Collapse the data to one row per song, since each song appears every week it charts. Only the most recent entry of each song is kept.

### 3. Delete unnecessary columns
`Rank` and `Image URL` are not relevant to the data analysis, so they were removed.
 
### 4. Standardize artist names for collab songs
#### A) Strip wrapping quotation marks
Some artist names are wrapped in quotation marks because the names contain commas.
- Example: `"Jay-Z, Rihanna & Kanye West"`

#### B) Extract artists from rows with raw HTML
One row contains raw HTML, which is a data collection error. The HTML tag was removed to keep the artist names.
- Example: `<a href="https://www.billboard.com/artist/lil-Nas-x/">Lil Nas X & Cardi B Or Nas`

#### C) Identify how collab songs appear (AI-assisted)
AI was used to identify the ways collab songs (2+ artists) are written in the `Artist` column.
- **AI model:** Claude Sonnet 5.5 (Anthropic)
- **Prompt given:**
  > Look through the "Artist" column in the "hot100.csv" data file and identify ways in which collab songs (2+ artists) are mentioned. Ways I've identified: 1) "Featuring" then followed by a single artist OR 2 artists (which are separated by "&") OR 3+ artists (which are separated by ","-s and "&"); 2) No "Featuring", just "&" or "+". Give me a list of these.
- **Response:** the table below

| # | Pattern | Example |
|---|---|---|
| 1 | `Featuring` + one artist | `Beyonce Featuring Lady Gaga` |
| 2 | `Featuring` + two artists with `&` | `Drake Featuring Lil Wayne & Young Jeezy` |
| 3 | `Featuring` + 3+ artists with `,` and `&` | `DJ Khaled Featuring T-Pain, Ludacris, Snoop Dogg & Rick Ross` |
| 4 | Plain `&` | `Lil Baby & Gunna` |
| 5 | Plain `+` | `Jay-Z + Alicia Keys` |
| 6 | Comma-separated list (no `Featuring`) | `Jay-Z, Rihanna & Kanye West` |
| 7 | ` x ` or ` X ` | `Mike Will Made-It x Rihanna`, `Major Lazer X DJ Snake` |
| 8 | `With` | `Jason Aldean With Kelly Clarkson` |
| 9 | `Duet With` | `Brad Paisley Duet With Carrie Underwood` |
| 10 | `Or` (alternate artists on one track) | `Rick Ross Featuring Lil Wayne Or T.I.` |
| 11 | `And` | `Keith Urban And Miranda Lambert` |
| 12 | `vs` / `Vs.` | `Lana Del Rey vs. Cedric Gervais` |
| 14 | `/` | `ZAYN / Taylor Swift` |
| 15 | `Feat.` or `Ft.` | `Ariana Grande Feat. Doja Cat & Megan Thee Stallion` |
| 16 | Mixed (several separators in one name) | `Enrique Iglesias With Usher Featuring Lil Wayne` |
 
#### D) Split the artists
The artist field was separated into a primary artist and featured artists by splitting on the patterns above. This created:
- `primary_artist`: the first artist listed
- `featured_artist`: a list of the remaining artists
- `collaboration`: the total number of artists on the track

#### E) Protect band names that contain separators
Some artist names contain a separator but are a single act (for example `Florence + The Machine` or `Lil Nas X`). I kept a list of these known names to protect them from being split. AI (Model: Claude Sonnet 5.5) was used to help create this list of protected names.
 
## 5. Convert column types
Columns were converted to appropriate string or integer data types.
 
| Column | Type |
|---|---|
| `Date` | datetime64 |
| `Song`, `Artist`, `primary_artist` | string |
| `Last Week`, `Weeks in Charts` | Int64 (whole numbers, can be blank) |
| `Peak Position`, `collaboration` | int64 |
| `featured_artist` | list of strings |

## 6. Save Data File
Save the cleaned filie as a new data file under the data folder

---

## Data Cleaning & Handling  `2_feature_engineering.ipynb`
