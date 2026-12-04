# [Project Title]

ISA 401 Final Project, Fall 2026, Team [number], Section [A or B]

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [link] |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| [First Last] | [for example: the API pulls and the merge] | [https://USERNAME.github.io/portfolio/#...] |
| Natalie McGrath | [ ] | https://github.com/nataliemcgrath14/portfolio |
| [First Last] | [ ] | [ ] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

Which U.S. metropolitan areas offer the best balance of pay, affordability, career opportunities, and quality of life for recent college graduates? Our project evaluates and ranks 109 metropolitan areas to identify the most attractive locations for graduates entering the workforce.

Why it matters:  Deciding where to live after graduation is an important decision that can influence financial independence, career development, and overall quality of life. A higher salary does not necessarily translate into greater financial stability if a significant portion of income is spent on housing and living expenses.

What makes our project unique is that, rather than analyzing an existing dataset, we created our own comprehensive dataset by combining information from the U.S. Census Bureau, the Bureau of Labor Statistics, and Wikipedia using API requests and web scraping. We developed a customized scoring system to evaluate and rank metropolitan areas across four categories: pay, affordability, career opportunities, and lifestyle. This provides recent college graduates with a data-driven resource to make more informed relocation decisions based on their financial, professional, and personal priorities.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text). 


## Data Sources

Our project combines three real-world data sources using two collection methods: API requests and web scraping.

| Source | Link | Method | One row is | Code |
| --- | --- | --- | --- | --- |
| U.S. Census Bureau (2024 ACS 5-Year Estimates) | [Census](https://www.census.gov/programs-surveys/acs) | API | One metropolitan area with demographic, housing, earnings, and employment data | `markdowns/01_acquire.Rmd` |
| Bureau of Labor Statistics (BLS) | [BLS](https://www.bls.gov/) | API | One metropolitan area with median pay data for a given year | `markdowns/01_acquire.Rmd` |
| Wikipedia – Major Professional Sports Franchises | [Wikipedia](https://en.wikipedia.org/wiki/List_of_American_and_Canadian_cities_by_number_of_major_professional_sports_franchises) | Web scraping | One city or metropolitan area with professional sports team information | `markdowns/01_acquire.Rmd` |

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| [name] | [url] | [web scraping / API / LLM extraction] | [one listing on one date] | `markdowns/01_acquire.Rmd` |
| [name] | [url] | [ ] | [ ] | [ ] |
| [name] | [url] | [ ] | [ ] | [ ] |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Collects Census and BLS data through APIs and scrapes professional sports team data from Wikipedia. Saves raw datasets |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Handles missing values, standardizes city names, converts data types, and calculates unemployment rates and average commute times. |
| 3. Merge | `markdowns/03_merge.Rmd` | Combines the three datasets, calculates affordability, pay, career, lifestyle, and overall scores, and ranks 109 metropolitan areas.  |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Checks for duplicates, missing values, invalid measurements, and unsuccessful joins. Generates summary statistics and visualizations. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

## Data Issues and How We Handled Them

Missing values: The Census dataset contained negative numerical codes representing missing data. We converted these values to NA to prevent inaccurate calculations.

Inconsistent formats: BLS salary data was stored as text containing commas. We removed the commas and converted the values into numeric data types.

Inconsistent city names: City names differed across data sources. We standardized names, removed footnotes, and manually corrected naming inconsistencies to improve matching accuracy.

Incorrect sports team counts: Our initial web scraping method produced inaccurate team counts, including 222 teams for Milwaukee. We corrected this by using the B4 column, which represents the total number of NFL, NBA, MLB, and NHL teams.

Mismatched keys: We merged Census and BLS data using official CBSA codes and matched Wikipedia data using standardized city names. Left joins ensured that all 109 metropolitan areas were retained.

Duplicate records: We compared row counts before and after merging and validated that no metropolitan areas were duplicated or lost.



## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
| --- | --- | --- |
| Duplicate metropolitan areas | 0 | Verified that all metropolitan areas were unique. |
| Missing rent or earnings | 0 | Confirmed that required financial data was present. |
| Rent outside $1–$4,000 | 0 | Verified that rent values fell within the expected range. |
| Impossible unemployment rate | 0 | Confirmed unemployment rates were between 0% and 100%. |
| Missing BLS salary match | 0 | Verified successful BLS data matches. |
| Large metropolitan areas with zero professional sports teams | Austin and Baltimore (examples) | Investigated team counts and geographic grouping differences. |





## Limitations

- **Earnings data:** Median earnings represent college graduates aged 25 and older rather than recent college graduates specifically. This may overestimate entry-level salaries.

- **Data timeliness:** Census data is based on five-year estimates from 2020–2024 and may not fully reflect current economic conditions.

- **Pre-tax income:** Earnings and affordability calculations do not account for federal, state, or local income taxes.

- **Geographic matching:** Wikipedia sports team data was matched using city names rather than official CBSA codes, which may result in geographic inconsistencies.

- **Equal weighting:** Pay, affordability, career opportunities, and lifestyle each contribute 25% to the overall score. Recent graduates may prioritize these categories differently.

- **Quality of life measurements:** Lifestyle scores are based on commute times, the proportion of young adults aged 25–29, and professional sports teams. These factors do not capture every aspect of quality of life.

- **Population restrictions:** Our dataset only includes metropolitan areas with populations of at least 500,000, excluding smaller cities that may also offer attractive opportunities.

- **Career opportunities:** Our career scores are based on overall unemployment rates and median pay rather than industry-specific job opportunities.

Although our analysis provides a data-driven starting point for post-graduation relocation decisions, it cannot determine the ideal metropolitan area for every individual. Personal preferences, career interests, and financial circumstances should also be considered.
