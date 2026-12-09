# Are Older Songs More Popular Today?

**ISA 401 Final Project · Fall 2026 · Team 25 · Section A**

## Project overview

We examined when older songs appear on the Billboard Hot 100, how long they stay, how high they rank, and how U.S. Google search interest changes around those appearances.

We define a **resurgence** as a run of consecutive weekly Hot 100 appearances that begins at least 10 years after the recording’s original release. A song–artist pair can have multiple qualifying runs. **Peak rank** is the best position reached during a run, with No. 1 as the highest position.

We initially explored Matt Bailey’s Generational Music Theory. Because the available sources rarely identified which generations drove a resurgence, we focused on chart appearances, chart performance, and search interest.

## Data sources and validation

| Source | How we used it |
| --- | --- |
| [Billboard Hot 100](https://www.billboard.com/charts/hot-100/) | Collected 192,300 chart entries across 1,923 weekly charts from January 6, 1990, through November 7, 2026. We used the chart history to identify candidates and reconstruct consecutive runs. |
| [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) | Retrieved recording IDs and release information. We reviewed original release years and used more precise dates where available, accounting for alternate versions, remixes, and reissues. |
| [Google Trends](https://trends.google.com/) | Collected monthly U.S. relative search interest. Month 0 is the calendar month in which a qualifying run began. |
| Published reporting | Provided context for selected resurgences where supporting articles were available. |

We reconstructed 73 candidate runs from 274 chart weeks across 42 song–artist pairs. Of those runs, 71 met the 10-year eligibility rule and two remain pending because the available dates leave eligibility uncertain.

We reviewed release-date evidence for all 42 song–artist pairs and revised
five working dates. Some recording versions and exact release dates remain
provisional. The [release-date audit](data/raw/billboard_release_date_audit.csv)
documents the sources, review findings, and remaining discrepancies.

When only the release year or month is available, we check the earliest and latest possible release dates. A run qualifies if it began at least 10 years after the latest possible release date. If the possible dates leave eligibility uncertain, the run stays pending.

The Google Trends export contains **12,100 monthly observations across 44 song–artist pairs**, with 275 months per pair from January 2004 through November 2026. Step 05 found zero duplicate song–month records. Start-month search interest was available for **60 of the 71 eligible runs**.

## Findings

In our selected sample, more qualifying runs began from 2020 through November 7, 2026, than during 2010–2019. The periods differ in length.

| Run start period | All eligible runs | Runs after title exclusions | Average weeks after exclusions | Average peak rank after exclusions |
| --- | ---: | ---: | ---: | ---: |
| 2010–2019 | 17 | 9 | 2.00 | 31.00 |
| 2020–Nov. 7, 2026 | 53 | 29 | 2.66 | 31.31 |

Step 04 applies the eight-title exclusion list for the filtered comparison. The full export contains 71 eligible runs, including one that began before 2010.

In the Power BI report, average relative U.S. Google search interest peaked around the month the qualifying run began in both periods shown. Step 05 had enough data to compare search interest for 60 eligible runs. Of those 60, **51 (85%)** showed an increase.

## Limitations

- The counts describe selected candidates. Estimating older songs’ share of the full Hot 100 would require original-release information across the entire chart.
- The periods differ in length, the 2026 data end with the November 7 chart, and recurring holiday titles affect the totals.
- The chart history starts in 1990, so a recording’s first appearance in our data may be later than its Hot 100 debut.
- Google Trends measures relative interest within each query series. Assessing absolute search volume or explaining what caused a resurgence would require additional evidence.

## Reproduce the analysis

Open `project.Rproj` in RStudio. Install any missing R packages used for the analysis, optional scrape, and HTML rendering.

```r
install.packages(c(
  "dplyr", "httr", "jsonlite", "knitr", "readr",
  "rmarkdown", "rvest", "stringr", "tibble"
))
```

Knit [00 Rebuild Inputs](markdowns/00_rebuild_inputs.Rmd) in RStudio to rebuild
`billboard_older_song_candidates.csv` and `google_trends_combined.csv` from the
saved weekly Billboard chart history and the 44 raw Google Trends exports.
Then knit Steps 01–05 in order.

The Billboard rebuild screens for chart appearances at least 10 years after
the earliest observed appearance of the same title and artist in the saved
chart history, using 365.2425 days per year. Step 02 reads the working original-release dates from the
[release-date review](data/raw/billboard_release_date_review.csv) and joins
the [release-date audit](data/raw/billboard_release_date_audit.csv) by song
title and artist. The output includes date precision, source links, and
row-level review findings.
A source can corroborate a release year while the recording match remains
provisional.

To regenerate the weekly Billboard chart history itself, run the
[Billboard scraping notebook](markdowns/billboard_scrape.Rmd).

| Step | R Markdown file | Purpose |
| --- | --- | --- |
| 0 | [`00_rebuild_inputs.Rmd`](markdowns/00_rebuild_inputs.Rmd) | Rebuilds the Billboard candidate list and combined Google Trends export from saved inputs. |
| 1 | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) | Documents source acquisition and retrieves MusicBrainz recording metadata. |
| 2 | [`02_clean.Rmd`](markdowns/02_clean.Rmd) | Standardizes inputs and prepares original-release information for review. |
| 3 | [`03_merge.Rmd`](markdowns/03_merge.Rmd) | Reconstructs consecutive runs from the full chart history and applies the 10-year eligibility rule. |
| 4 | [`04_validate.Rmd`](markdowns/04_validate.Rmd) | Checks dates, ranks, durations, and eligibility, then exports eligible runs. |
| 5 | [`05_google_trends.Rmd`](markdowns/05_google_trends.Rmd) | Validates the monthly Trends export and aligns search interest to resurgence start months. |

Step 04 writes `billboard_resurgence_dashboard.csv`. Step 05 reads that file and `google_trends_combined.csv`, then writes `billboard_resurgence_dashboard_with_trends.csv` with one row per eligible run.

### Power BI inputs

- [Eligible Billboard resurgences](data/processed/billboard_resurgence_dashboard.csv)
- [Billboard resurgences with Google Trends measures](data/processed/billboard_resurgence_dashboard_with_trends.csv)
- [Monthly Google Trends data](data/processed/google_trends_combined.csv)

## Team and deliverables

| Team member | Contributions | Portfolio |
| --- | --- | --- |
| **Westin Walrath** | Billboard acquisition, candidate screening, historical comparisons, and Power BI report | [Portfolio](https://wwalrath13.github.io/portfolio/) |
| **Zina Dupal** | MusicBrainz acquisition, original-release review, R cleaning and integration, validation, and project documentation | [Portfolio project entry](https://zdupal.github.io/portfolio/#older-song-resurgences) |
| **Elizabeth Culbertson** | Google Trends collection, supporting research, and presentation slides | [Portfolio](https://elizabeth-culb.github.io/portfolio/) |

- **Published Power BI report** · [View the team’s report](https://app.powerbi.com/links/ph5C9yl6NQ?ctid=4605e262-b447-4aaa-aea7-f70112a6dda8&pbi_source=linkShare)
- **Unlisted technical walkthrough** · [Watch on YouTube](https://youtu.be/IsYzNKD9_G4)