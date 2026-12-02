# Are Older Songs More Popular Today?

**ISA 401 Final Project · Fall 2026 · Team 25 · Section A**

## Project overview

We examine when older songs reappear on the Billboard Hot 100, how long they stay, how high they rank, and how U.S. search interest changes around their return.

An eligible **resurgence** is a stretch of consecutive weekly chart appearances that begins at least **10 years after the recording’s original release**. Our sample covers recordings originally released in **1990 or later**. A song–artist pair can contribute multiple resurgences. **Peak rank** is the best chart position reached during a resurgence, with No. 1 as the highest position.

We initially explored Matt Bailey’s Generational Music Theory. Because the available sources rarely identified which generations drove a resurgence, we focused on chart returns, chart performance, and search interest.

## Data sources and validation

| Source | How we used it |
| --- | --- |
| [Billboard Hot 100](https://www.billboard.com/charts/hot-100/) | Scraped weekly chart positions, identified candidates, and reconstructed stretches of consecutive chart appearances. The chart history contains 192,300 observations across 1,923 weeks, from January 6, 1990, through November 7, 2026. |
| [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) | Retrieved recording IDs and release metadata. We reviewed release dates to account for alternate versions, remixes, and reissues. |
| [Google Trends](https://trends.google.com/) | Collected monthly U.S. relative search interest. Month 0 is the calendar month in which a resurgence begins. |
| Published reporting | Provided context for selected resurgences where supporting articles were available. |

We reconstructed **73 candidate resurgences** from 274 weekly chart observations across 42 song–artist pairs. All 73 passed structural validation. The release-date screen retained **59 eligible resurgences across 36 song–artist pairs**. Recording-version verification remains provisional for 29 of those pairs.

The expanded Google Trends export contains **12,100 monthly observations across 44 song–artist pairs**, with 275 months per pair from January 2004 through November 2026. The latest knit of Step 05 reported zero validation issues, including zero duplicate song–month records.

The 36 eligible Billboard pairs account for **9,900 monthly observations** within the expanded export. The enriched dataset has one row per resurgence, with start-month search interest available for **58 of 59 resurgences**. The remaining resurgence began before Google Trends coverage.

## Findings

Our selected sample contains more eligible resurgences from 2020 through November 7, 2026, than during 2010–2019. The comparison between **2026 alone** and the full 2010s depends on which holiday titles are included.

| Resurgence start period | All eligible resurgences | Resurgences after four holiday-title exclusions | Distinct song–artist pairs after exclusions |
| --- | ---: | ---: | ---: |
| Before 2010 | 1 | 1 | 1 |
| 2010–2019 | 15 | 7 | 7 |
| 2020–November 7, 2026 | 43 | 27 | 24 |
| 2026 through November 7 (included above) | 10 | 10 | 10 |

Excluding “All I Want for Christmas Is You,” “Mistletoe,” “It’s Beginning to Look a Lot Like Christmas,” and “Santa Tell Me” from the eligible dataset reproduces the draft Power BI totals of **7 resurgences in 2010–2019** and **27 from 2020 through the cutoff**, along with the rounded performance averages. This comparison includes “Underneath the Tree.”

- **2026 versus the 2010s.** With the four titles excluded, 10 resurgences began in 2026 through November 7 and 7 began in 2010–2019. With all eligible titles included, the counts were 10 and 15, respectively.
- **Chart performance.** With the same exclusions, resurgences averaged 2.89 chart weeks and a peak rank of approximately No. 32 from 2020 through the cutoff. For 2010–2019, the averages were 1.86 weeks and approximately No. 31.
- **Search timing.** In the draft Power BI report, average relative search interest peaks around month 0 in both periods.

## Limitations

- The counts describe observed returns among selected candidates. Estimating older songs’ share of the entire Hot 100 would require release-date coverage across the full chart.
- The comparison periods differ in length. The 2026 data ends with the November 7 chart, and recurring holiday titles affect the totals.
- The chart history begins in 1990, so a recording’s first appearance in the dataset may occur after its original Billboard debut.
- Google Trends measures relative interest within each query series. These indices cannot establish absolute search volume across songs or identify what caused a resurgence.

## Reproduce the analysis

Clone the [team repository](https://github.com/wwalrath13/Team25SpotifyTeam), open `project.Rproj` in RStudio, and install the packages loaded by the R Markdown files. Use the saved Billboard chart data, MusicBrainz results, release-date review, and Google Trends export as inputs. Knit the numbered files in [`markdowns/`](markdowns) in order.

| Step | R Markdown file | Purpose |
| --- | --- | --- |
| 1 | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) | Documents source acquisition and retrieves MusicBrainz recording metadata. |
| 2 | [`02_clean.Rmd`](markdowns/02_clean.Rmd) | Standardizes inputs and prepares release-date candidates for review. |
| 3 | [`03_merge.Rmd`](markdowns/03_merge.Rmd) | Matches candidate weeks to the full chart history, reconstructs stretches of consecutive appearances, and applies the release-date screen. |
| 4 | [`04_validate.Rmd`](markdowns/04_validate.Rmd) | Checks dates, ranks, durations, and eligibility, then exports eligible resurgences. |
| 5 | [`05_google_trends.Rmd`](markdowns/05_google_trends.Rmd) | Validates the monthly Trends export, aligns search interest to resurgence start months, and writes the enriched dataset with one row per resurgence. |

Step 05 reads the committed **44-pair** `google_trends_combined.csv` and writes `billboard_resurgence_dashboard_with_trends.csv`. The monthly input stays intact.

### Power BI inputs

- [Eligible Billboard resurgences](data/processed/billboard_resurgence_dashboard.csv)
- [Billboard resurgences with Google Trends measures](data/processed/billboard_resurgence_dashboard_with_trends.csv)
- [Monthly Google Trends data](data/processed/google_trends_combined.csv)

## Team and deliverables

| Team member | Contributions | Portfolio project entry |
| --- | --- | --- |
| **Westin Walrath** | Billboard acquisition, candidate screening, historical comparisons, and Power BI report | Pending |
| **Zina Dupal** | MusicBrainz acquisition, release-date review, R cleaning and integration, validation, and project documentation | Pending |
| **Elizabeth Culbertson** | Google Trends collection, supporting research, and presentation slides | Pending |

- **Published Power BI report** · Link pending
- **Unlisted technical walkthrough** · Link pending