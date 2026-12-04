# Finding the Best Cities for Recent College Graduates

ISA 401 Final Project, Fall 2026, Team 12, Section A

## Submission

| Item | Link |
|---|---|
| Dashboard (**Tableau Public** or Power BI) | [https://public.tableau.com:9443/views/401FinalProj/FinalStoryboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link] |
| Recorded technical presentation (YouTube, unlisted) | [https://youtu.be/I7Gt4BPD5XI] |
| This repository | [https://github.com/ellaoneall/graduate_city_analysis.git] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| [Lauren Rudek] | [Built all four R Markdown files (acquiring Census and BLS data through APIs and scraping Wikipedia, cleaning, merging, and validation), designed and built the Tableau visualizations and storyboard, and wrote the script for the recorded technical presentation.] | [https://github.com/rudeklm/portfolio] |
| [Natalie McGrath] | [Collaborated on presentation slides and a Tableau storyboard, analyzed relocation insights for recent graduates, presented technical findings via Zoom, and updated my GitHub portfolio.] | [https://github.com/nataliemcgrath14/portfolio] |
| [Ella O'Neall] | [Built the Github repository, constructed Canva Presentation, transferred all code into repository template, did zoom presentation, outlined and planned everything we built.] | [https://github.com/ellaoneall/portfolio] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

Which U.S. metropolitan areas offer the best balance of affordability, career opportunities, and quality of life for recent college graduates? 

Graduating seniors are choosing where to start their careers, but a high salary doesn't mean much if rent takes most of it. Most "best cities" lists rely on a single number, like salary, or on opinion. This project compares 109 U.S. metro areas on pay, affordability, job opportunities and lifestyle together, so new grads can see where their paycheck goes furthest and what they get for it. What makes it new is that this dataset didn't exist before: instead of analyzing a ready-made file, we pulled data from two government APIs (the Census Bureau and the Bureau of Labor Statistics), scraped a Wikipedia table, matched the sources on metro codes and city names, and built our own measures and scores, such as rent share of pay and an overall rank.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| [U.S. Census Bureau] | [https://www.census.gov/] | [API] | [one metro area] | `markdowns/01_acquire.Rmd` |
| [Bureau of Labor Statistics] | [https://www.bls.gov/] | [API ] | [the median pay for all jobs in one metro] | [`markdowns/01_acquire.Rmd`] |
| [List of American Sports Within Metropolitan Areas] | [https://en.wikipedia.org/wiki/List_of_American_and_Canadian_cities_by_number_of_major_professional_sports_teams] | [Web Scraping ] | [one metro area and its pro sports teams] | [`markdowns/01_acquire.Rmd`] |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Pulls rent, earnings, unemployment, commute time, population and ages 25–29 for every U.S. metro area from the Census API (`tidycensus`), keeping metros with 500,000+ people and removing Puerto Rico. Builds a BLS series ID for each metro and gets 2025 median pay from the BLS API in batches of 50. Scrapes the Wikipedia table of pro sports teams per city with `rvest`. Saves all three raw files to `data/raw/`. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Census: renames columns, changes "missing" codes (negative numbers) to NA, turns counts into rates (unemployment rate, average commute, share aged 25–29), and creates a main city name for matching. BLS: pulls the metro code out of the series ID, removes commas from numbers, and keeps the latest year. Wikipedia: keeps U.S. cities, uses the Big Four team count (NFL, MLB, NBA, NHL), removes footnotes, and standardizes city names to match Census (e.g. "New York City" to "New York"). Saves cleaned files to `data/processed/`. |
| 3. Merge | `markdowns/03_merge.Rmd` | Joins Census and BLS on the CBSA metro code and Wikipedia on city name, using left joins so every metro is kept; cities not on the sports list get 0 teams. Checks the row count before and after joining and lists unmatched metros. Creates rent share and money left after rent, four 0–100 scores (pay, affordability, career, lifestyle), an overall score and a rank. Saves `final_metros.csv`, the dataset used in Tableau. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Checks the final dataset against six rules: duplicate metros, missing rent or earnings, unrealistic rent, impossible unemployment rates, failed BLS joins, and big metros with 0 teams (failed name matches). Saves the rows that break any rule to `validation_table.csv`. Produces summary statistics, a scatter plot of earnings vs. rent, and a top-15 chart. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.6.1].  Packages: `tidyverse`, `tidycensus`, `httr2`, `rvest` (loaded in the setup chunk of `01_acquire.Rmd`; files 02–04 use only `tidyverse`). Install them once with:
   `install.packages(c("tidyverse", "tidycensus", "httr2", "rvest"))`
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `CENSUS_API_KEY=` (free at https://api.census.gov/data/key_signup.html)
   - `BLS_API_KEY=` (free at https://data.bls.gov/registrationEngine/)

   Restart R after saving the file. The Wikipedia scraping does not need a key.
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/final_metros.csv`
- One row is: one U.S. metro area with 500,000+ people
- Rows and columns: 109 rows, 19 columns

| Column | Type | Description | Source |
|---|---|---|---|
| `cbsa` | text | 5-digit Census metro code (join key) | Census |
| `metro` | text | Full metro area name | Census |
| `city` | text | Main city name, used to match Wikipedia | Census (derived) |
| `pop` | number | Total population | Census |
| `rent_1br` | number | Median monthly rent, one-bedroom | Census |
| `earnings_ba` | number | Median yearly earnings, bachelor's degree holders 25+ | Census |
| `unemployment` | number | Unemployment rate (unemployed ÷ labor force) | Census (derived) |
| `commute_min` | number | Average commute time in minutes | Census (derived) |
| `pct_25_29` | number | Share of population aged 25–29 | Census (derived) |
| `median_pay` | number | Median yearly pay across all jobs, 2025 | BLS |
| `pro_teams` | number | Teams in the NFL, MLB, NBA and NHL (0 if not listed) | Wikipedia |
| `rent_share` | number | Yearly rent ÷ yearly earnings | Calculated |
| `left_after_rent` | number | Yearly earnings minus yearly rent | Calculated |
| `pay_score` | number | 0–100 score for earnings | Calculated |
| `afford_score` | number | 0–100 score for affordability (lower rent share is better) | Calculated |
| `career_score` | number | 0–100 score from low unemployment and high median pay | Calculated |
| `lifestyle_score` | number | 0–100 score from young adults, pro teams and short commutes | Calculated |
| `overall_score` | number | Average of the four scores | Calculated |
| `rank` | number | Overall rank (1 = best) | Calculated |

## Data Issues and How We Handled Them

- **Missing values:** The Census uses large negative numbers (e.g. -666666666) as codes for "not available." We changed any negative number to NA so it wasn't treated as real data. In the Wikipedia table, cities not listed have no major pro teams, so after joining we set their missing team count to 0.
- **Inconsistent formats:** BLS returned numbers as text with commas (e.g. "51,340"), so we removed the commas and converted them to numbers. The Wikipedia league columns held team names instead of counts. Our first attempt pulled stray numbers from footnotes (Milwaukee showed 222 teams), so we switched to the table's "B4" column, which counts teams in the NFL, MLB, NBA and NHL. We also removed footnote markers like "[a]".
- **Duplicate records:** Each source has one row per metro. After merging we checked that the row count was the same before and after joining (109), and validation rule 1 confirms there are no duplicate metro codes. In the Wikipedia data we kept only the first row for each city name.
- **Mismatched keys:** Census and BLS were joined on the 5-digit CBSA metro code, which BLS includes inside its series IDs, so every metro matched. Wikipedia has no metro code, so we joined on city name. Names were written differently across sources (e.g. "New York City" vs. "New York", "Dallas–Fort Worth" vs. "Dallas"), so we shortened names to the first city and fixed some by hand. Validation rule 6 catches any big cities that still didn't match.
- **Out-of-scope areas:** We kept only metro areas with 500,000+ people and removed Puerto Rico, because its cost and pay data aren't comparable to the 50 states.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| 1. Each metro appears only once | 0 | None needed |
| 2. Rent and earnings are not missing | 0 | None needed |
| 3. Rent is between $1 and $4,000 a month | 0 | None needed |
| 4. Unemployment is between 0% and 100% | 0 | None needed |
| 5. Every metro matched BLS data (failed join) | 0 | Our first pull missed 50 metros because one API request failed; we re-ran it and confirmed all metros returned |
| 6. Metros with 2M+ people have at least 1 pro team (failed name match) | 4: Austin, Baltimore, Riverside, Tampa | Austin has no team in the four major leagues, so 0 is correct. Riverside shares the Los Angeles teams, so 0 is correct for its own metro. Baltimore is grouped with Washington on Wikipedia, so its teams are counted under Washington (a known limitation). Tampa is spelled differently on Wikipedia, so it didn't match |

## Limitations

- **Earnings aren't starting salaries.** Census earnings cover all bachelor's-degree holders aged 25 and older, so new grads will earn less. The data is best for comparing cities with each other, not for predicting a paycheck.
- **Data is a few years old.** The Census figures are 2020–2024 five-year averages, so rents lag today's market. BLS pay is from 2025.
- **Pay is before taxes.** We don't account for state income tax or other costs of living like groceries, transportation or student loans.
- **Rent is one-bedroom only.** Grads with roommates would pay less.
- **Matching on city names is imperfect.** Some metros share teams with a neighbor, or are combined with one on Wikipedia (e.g. Baltimore with Washington).
- **Lifestyle is measured simply.** Pro sports teams, the share of residents aged 25–29 and commute time capture only part of social life and quality of life. They don't include nightlife, climate, safety or outdoor activities.
- **Scores are a judgment call.** The overall score weights pay, affordability, career and lifestyle equally. Different priorities would produce a different ranking.
- **What it can't answer:** whether a specific person will find a job in their field, or how cities will change in the future.