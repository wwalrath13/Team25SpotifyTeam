# Are Older Songs More Popular Today?

**ISA 401 Final Project · Fall 2026 · Team 25 · Section A**

## Project overview

We examine when older songs appear on the Billboard Hot 100, how long they stay, how high they rank, and how U.S. Google search interest changes around those appearances.

A **resurgence** is a run of consecutive weekly Hot 100 appearances that begins at least 10 years after the recording’s original release. Our chart history begins in 1990 and includes appearances by recordings released earlier. A song–artist pair can have multiple qualifying runs. **Peak rank** is the best chart position reached during a run, with No. 1 as the highest position.

We initially explored Matt Bailey’s Generational Music Theory. Because the available sources rarely identified which generations drove a resurgence, we focused on chart appearances, chart performance, and search interest.

## Data sources and validation

| Source | How we used it |
| --- | --- |
| [Billboard Hot 100](https://www.billboard.com/charts/hot-100/) | Scraped weekly chart positions, identified candidates, and reconstructed consecutive chart runs. The chart history contains 192,300 weekly chart entries across 1,923 weeks, from January 6, 1990, through November 7, 2026. |
| [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) | Retrieved recording IDs and release information. We reviewed original release years and used more precise release information where available, accounting for alternate versions, remixes, and reissues. |
| [Google Trends](https://trends.google.com/) | Collected monthly U.S. relative search interest. Month 0 is the calendar month in which a resurgence begins. |
| Published reporting | Provided context for selected resurgences where supporting articles were available. |

We reconstructed **73 candidate runs** from 274 candidate chart weeks across 42 song–artist pairs. Under the updated eligibility rule, **71 runs across 42 distinct song–artist pairs qualify**. Their recorded release years range from **1958 to 2015**. Two runs remain pending because the available release information does not establish whether they began a full 10 years after the original release. The exact recording version remains provisional for 33 of the eligible pairs.

When only the release year or month is known, we check the earliest and latest possible release dates. A run qualifies if it began at least 10 years after the latest possible release date. A run stays pending when the available information leaves the 10-year threshold uncertain.

The Google Trends export contains **12,100 monthly observations across 44 song–artist pairs**, with 275 months per pair from January 2004 through November 2026. Step 05 found zero duplicate song–month records in the monthly input. Start-month search interest was available for **60 of the 71 qualifying chart runs**. The remaining 11 runs had no start-month value.

## Findings

In our selected sample, more qualifying chart runs began from 2020 through November 7, 2026, than during 2010–2019. The more recent period also had more distinct song–artist pairs. Both patterns held after applying the title exclusions. The periods differ in length.

| Resurgence start period | Runs, all eligible | Runs, six titles excluded | Distinct pairs, all eligible | Distinct pairs, six titles excluded |
| --- | ---: | ---: | ---: | ---: |
| Before 2010 | 1 | 0 | 1 | 0 |
| 2010–2019 | 17 | 9 | 10 | 9 |
| 2020–Nov. 7, 2026 | 53 | 35 | 32 | 27 |
| 2026 through Nov. 7 (included above) | 12 | 12 | 12 | 12 |

The filtered comparison excludes five Christmas titles: “All I Want for Christmas Is You,” “Mistletoe,” “It’s Beginning to Look a Lot Like Christmas,” “Santa Tell Me,” and “Underneath the Tree.” It also excludes Whitney Houston’s “The Star Spangled Banner.” The anthem’s 2001 run falls outside the two periods shown on slide 3. The distinct-pair columns count each song–artist pair once within the period shown.

- **2026 versus the 2010s.** Through November 7, 2026 had 12 runs across 12 distinct pairs with or without the exclusions. The full 2010s had 17 runs across 10 pairs before exclusions and 9 runs across 9 pairs after exclusions.
- **Chart performance.** After the same exclusions, qualifying runs averaged 3.26 chart weeks and an average peak rank of 26.86 from 2020 through the cutoff. For 2010–2019, the averages were 2.00 weeks and a peak rank of 31.00.
- **Search timing.** In the earlier draft Power BI report, average relative U.S. Google search interest peaked around month 0 in both periods. This pattern still needs to be checked against the updated sample.

Step 04 calculates the chart-run counts for slide 3 from the same 71 eligible runs it exports for Power BI. The dashboard counts and filters still need to be checked against that export.

## Limitations

- The counts describe selected candidates. Estimating older songs’ share of the entire Hot 100 would require original-release information across the full chart.
- The periods differ in length, and the 2026 data end with the November 7 chart. Recurring holiday titles affect the totals.
- The chart history begins in 1990, so a recording’s first appearance in the dataset may be later than its original Hot 100 debut.
- Google Trends measures relative interest within each query series. The index describes search timing. Absolute search volume and the causes of resurgences require additional evidence.

## Reproduce the analysis

Open `project.Rproj` in RStudio and install the packages used by the R Markdown files.

To regenerate the Billboard inputs, first run [the Billboard scraping notebook](markdowns/billboard_scrape.Rmd). If you’re using the saved Billboard files, start with [`01_acquire.Rmd`](markdowns/01_acquire.Rmd). Use the saved MusicBrainz results, original-release review, and Google Trends export as inputs, and knit the numbered notebooks in order.

| Step | R Markdown file | Purpose |
| --- | --- | --- |
| 1 | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) | Documents source acquisition and retrieves MusicBrainz recording metadata. |
| 2 | [`02_clean.Rmd`](markdowns/02_clean.Rmd) | Standardizes inputs and prepares original-release information for review. |
| 3 | [`03_merge.Rmd`](markdowns/03_merge.Rmd) | Matches candidate weeks to the full chart history, reconstructs consecutive chart runs, and applies the 10-year eligibility rule. |
| 4 | [`04_validate.Rmd`](markdowns/04_validate.Rmd) | Checks dates, ranks, durations, and eligibility, then exports eligible resurgences. |
| 5 | [`05_google_trends.Rmd`](markdowns/05_google_trends.Rmd) | Validates the monthly Trends export, aligns search interest to resurgence start months, and writes one row per resurgence. |

Confirm Step 04 writes `billboard_resurgence_dashboard.csv` before running Step 05. Step 05 reads that file and `google_trends_combined.csv`, which contains 44 song–artist pairs, and writes `billboard_resurgence_dashboard_with_trends.csv`.

### Power BI inputs

- [Eligible Billboard resurgences](data/processed/billboard_resurgence_dashboard.csv)
- [Billboard resurgences with Google Trends measures](data/processed/billboard_resurgence_dashboard_with_trends.csv)
- [Monthly Google Trends data](data/processed/google_trends_combined.csv)

## Team and deliverables

| Team member | Contributions | Portfolio project entry |
| --- | --- | --- |
| **Westin Walrath** | Billboard acquisition, candidate screening, historical comparisons, and Power BI report | Pending |
| **Zina Dupal** | MusicBrainz acquisition, original-release review, R cleaning and integration, validation, and project documentation | Pending |
| **Elizabeth Culbertson** | Google Trends collection, supporting research, and presentation slides | Pending |

- **Published Power BI report** · Link pending
- **Unlisted technical walkthrough** · Link pending