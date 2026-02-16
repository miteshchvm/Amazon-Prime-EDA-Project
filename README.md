# Amazon Prime Video Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📋 Table of Contents
1.  [Project Overview](#project-overview)
2.  [Business Objective](#business-objective)
3.  [Dataset Description](#dataset-description)
4.  [Detailed Analysis of Visualizations](#detailed-analysis-of-visualizations)
5.  [Business Strategy & Recommendations](#business-strategy--recommendations)
6.  [Usage](#usage)

---

## <a name="project-overview"></a>Project Overview

This project provides a comprehensive Exploratory Data Analysis (EDA) of the Amazon Prime Video dataset, aiming to uncover strategic insights for content acquisition, production, and platform growth. By analyzing over **9,000 titles** and **120,000 cast/crew members**, we identify key trends in content composition, viewer preferences, and library evolution.

---

## <a name="business-objective"></a>Business Objective: Strategic Content Portfolio Optimization

The primary goal is to **maximize User Engagement** and **Retention** by optimizing the content library.

### Strategic Pillars

* **1. Content Acquisition Strategy (Buy vs. Build)**:
    * Determine the optimal mix of **Movies vs. TV Shows**.
    * Identify high-performing **Genres** for bulk licensing vs. premium original production.

* **2. Market Expansion & Localization**:
    * Analyze geographic distribution (e.g., USA, India) to guide Regional Investment.
    * Identify "content deserts" in high-growth markets.

* **3. Audience Targeting**:
    * Evaluate **Age Certification** spreads to serve diverse demographics (Kids vs. Adults).

* **4. Quality Assurance**:
    * Correlate **IMDb/TMDB Scores** with content attributes to define a "Quality Standard" for new acquisitions.

---

## <a name="dataset-description"></a>Dataset Description

The analysis is based on two datasets:
1.  **titles.csv**: Metadata for Movies/TV Shows (ID, Title, Type, Description, Release Year, Age Certification, Runtime, Genres, Production Countries, Seasons, IMDb ID, IMDb Score, IMDb Votes, TMDB Popularity, TMDB Score).
2.  **credits.csv**: Cast and crew details (Person ID, Name, Character, Role).

---

## <a name="detailed-analysis-of-visualizations"></a>Detailed Analysis of Visualizations

This project generated **25 detailed visualizations** to answer critical business questions. Based on strict data analysis:

### Content Composition & Demographics

#### 1. Distribution of Movies vs TV Shows
![Movies vs TV Shows](plots/chart_01_content_distribution.png)
* **Observation**: The library is overwhelmingly skewed towards movies (**86.3%**) compared to TV shows (**13.7%**).
* **Insight**: The platform is primarily a movie repository. If user retention data shows TV viewers stay longer, the business is under-invested in series. Marketing should position the service as a "Movie Buff's Paradise" rather than a balanced mix.

#### 2. Top 10 Genres
![Top 10 Genres](plots/chart_02_top_genres.png)
* **Observation**: **Drama** is the undisputed leader (approx 5,000 titles), followed by **Comedy** (~3,000). "European" appearing in the top 10 is a significant outlier.
* **Insight**: The library focuses on broad-appeal, narrative-driven content. The "European" presence suggests a competitive advantage in international markets that could be doubled down on.

#### 3. Content Distribution by Release Year
![Release Year Distribution](plots/chart_03_release_year.png)
* **Observation**: There is an exponential growth in content volume starting around 2000, with a massive spike between **2015 and 2021**. The library has very little content from the Golden Age (1950-1980).
* **Insight**: The platform targets Millennials/Gen Z who prefer modern production. It is not a "Cinema History" service. The high cost of modern content needs to be justified by subscriber growth.

#### 4. Runtime Distribution by Content Type
![Runtime Distribution](plots/chart_04_runtime_dist.png)
* **Observation**: Movies have a distinct, sharp peak around **90-100 minutes**. TV Shows are lower and flatter. There is very little content <20 mins or >150 mins.
* **Insight**: Recommendation algorithms should prioritize shorter TV shows late at night. Original movie productions should strictly target the 90-minute format to match standard consumption habits.

#### 5. Top 10 Production Countries
![Top Production Countries](plots/chart_05_top_countries.png)
* **Observation**: The USA is dominant, but **India** is the second largest contributor (~1,000 titles), far outpacing other markets.
* **Insight**: This signals a heavy Bollywood/Regional Indian focus. Pricing tiers or marketing campaigns specific to the Indian demographic (domestic and diaspora) are a proven opportunity.

#### 6. IMDb Score vs TMDB Score
![IMDb vs TMDB](plots/chart_06_imdb_vs_tmdb.png)
* **Observation**: There is a clear, dense positive linear trend. The vast majority of content falls in the "Mediocre to Good" range (Score 5.0 to 8.0).
* **Insight**: Since scores correlate well, the business can use either metric reliably. The density below 4.0 indicates a portion of the library is "low quality" and could be purged to save costs.

#### 7. IMDb Score Distribution by Type
![Score by Type](plots/chart_07_imdb_by_type.png)
* **Observation**: The median score for "SHOW" (~7.5) is significantly higher than for "MOVIE" (~6.0). The "MOVIE" box has a massive tail of low-rated outliers.
* **Insight**: TV Shows drive higher satisfaction. The business should shift budget from bulk low-quality movies to high-quality series. Culling movies with <4.0 rating would clean up the brand.

#### 8. Top 10 Actors
![Top 10 Actors](plots/chart_08_top_actors.png)
* **Observation**: The top names (e.g., George 'Gabby' Hayes, Roy Rogers) are from **Old Westerns** and B-movies, not modern A-listers.
* **Insight**: A high title count is driven by cheaper, older content. A curated "Classic Westerns" channel could monetize this specific niche asset without misleading users about the library's modernity.

#### 9. Top 10 Directors
![Top 10 Directors](plots/chart_09_top_directors.png)
* **Observation**: Directors like Joseph Kane (40+ titles) confirm the focus on bulk Westerns and B-movies from the mid-20th century.
* **Insight**: These prolific directors offer formulaic content perfect for a "Lean-back" linear streaming channel rather than premium on-demand viewing.

#### 10. Age Certification Distribution
![Age Certification](plots/chart_10_age_cert.png)
* **Observation**: The largest category is **"Not Rated"** (~6,500 titles). Among rated content, "R" is the highest bar. "G" and "TV-Y" are very low.
* **Insight**: The massive "Not Rated" bucket is a user experience risk that requires immediate tagging. The platform is not a "Family Hub" and needs robust parental controls for its heavy R-rated catalog.

#### 11. TMDB Popularity vs IMDb Score
![Popularity vs Score](plots/chart_11_popularity_vs_score.png)
* **Observation**: There is **no strong linear correlation** between Popularity and Score. A cluster of "Trashy Viral" movies exists (High Popularity, Low Score <5.0).
* **Insight**: "Popularity" equals "Trendiness," not "Quality." Algorithms should use a hybrid score. Identifying "Hidden Gems" (High Score / Low Pop) offers a low-cost marketing win.

#### 12. Top 10 High Rated Movies
![Top Rated Movies](plots/chart_12_top_movies.png)
* **Observation**: The list is dominated by **Indian Cinema** (e.g., *Pawankhind*, *Jai Bhim*, *Soorarai Pottru*). Mainstream Hollywood blockbusters are absent.
* **Insight**: The highest perception of quality on the platform comes from its Indian catalog. Marketing should target global cinephiles with "India's Best Rated" collections.

#### 13. Average IMDb Score Trend Over Years
![Avg Score Trend](plots/chart_13_avg_score_trend.png)
* **Observation**: Scores flattened to "mediocre" (6.0-6.2) between 1990-2015. There is a **sharp upward trend** in average score for releases after 2020.
* **Insight**: The 1990-2010 era contains a lot of "average filler" that could be pruned. The recent score spike justifies promoting "New Releases" as they are statistically better.

#### 14. Correlation Heatmap
![Correlation Heatmap](plots/chart_14_correlation.png)
* **Observation**: Strongest correlation (0.58) is between IMDb and TMDB scores. Popularity vs. Score is near zero (0.09). Runtime has no correlation with quality.
* **Insight**: Disproves the myth that "Longer movies are better." Content buying decisions should not use Popularity as a proxy for Quality; they are unrelated metrics.

#### 15. Top 15 Genres by Average IMDb Score
![Genre vs Score](plots/chart_15_genre_score.png)
* **Observation**: Niche genres like **"Documentation"** (Documentary), "History", and "Reality" score highest (near 7.0). Mainstream Action/Fantasy are at the bottom (~6.0).
* **Insight**: Documentaries are cheaper to license and yield higher satisfaction ("Happiness per Dollar"). Action/Fantasy acquisitions need stricter quality filters as they currently underperform.

### Advanced Insights

#### 16. Seasonal Distribution (TV Shows)
![Seasons Distribution](plots/chart_16_seasons_dist.png)
* **Observation**: The vast majority of shows (>700) have **only 1 season**. The tail of 5+ season shows is extremely thin.
* **Insight**: The library lacks "Comfort Food" franchises that prevent churn. The business must prioritize acquiring completed series (3+ seasons) to solve the "One-Season Cliff."

#### 17. Top Character Names
![Top Characters](plots/chart_17_top_characters.png)
* **Observation**: The top names include generic roles like **"Henchman" (242)** and **"Dancer" (221)**, indicating data quality issues. **"Self (archive footage)"** also appears frequently.
* **Insight**: The prevalence of generic roles suggests metadata cleanup is needed. The presence of "Self" confirms a significant Documentary footprint that could be branded as "Real Life Stories."

#### 18. Genre vs Age Certification Heatmap
![Genre Age Heatmap](plots/chart_18_genre_age_heatmap.png)
* **Observation**: "Not Rated" is the highest count across Drama and Comedy. "Family" ratings (G/PG) are alarmingly low compared to "Not Rated" Family content.
* **Insight**: It is unsafe to market "Family" content when most of it is unrated. An immediate project is needed to rate these titles.

#### 19. Runtime vs IMDb Score
![Runtime vs Score](plots/chart_19_runtime_vs_score.png)
* **Observation**: TV Shows (Blue) consistently rate higher than Movies (Orange) regardless of length. For movies, scores scatter and do not improve with length >100 mins.
* **Insight**: Extending movie runtime adds production cost without adding perceived user value. Short-form TV (20-30 mins) is a highly effective format.

#### 20. IMDb Votes vs IMDb Score
![Votes vs Score](plots/chart_20_votes_vs_score.png)
* **Observation**: As votes increase, the score variance narrows significantly to the "Good" range (6.0-8.0). It is rare for a massive-vote movie to be rated <4.0.
* **Insight**: Recommendations should ignore scores for titles with <500 votes as they are unreliable. High engagement (Votes) acts as a quality filter itself.

#### 21. Content Trend by Type
![Content Trend](plots/chart_21_content_trend.png)
* **Observation**: **Movie** acquisition (Blue) grew exponentially, peaking at >700 titles/year in 2021. **TV** (Orange) has remained a tiny fraction even at its peak.
* **Insight**: This proves an aggressive over-investment in movies. To fix the retention gap, the "Orange Line" (TV) needs to be artificially accelerated in the next fiscal year.

#### 22. Average Movie Runtime Trend
![Runtime Trend](plots/chart_22_runtime_trend.png)
* **Observation**: Runtimes dipped to ~92 mins in 2015 ("Shortening Phase") but have rebounded to **~108 mins in 2022**.
* **Insight**: Premium content is getting longer. The platform must budget for higher bandwidth/storage costs per title (approx 17% increase) as the industry shifts back to longer formats.

#### 23. Top Actors: Movies vs TV Shows
![Actors Split](plots/chart_23_actors_split.png)
* **Observation**: Movie actors are **1940s Western stars**. TV actors are **Japanese Anime Voice Actors** (e.g., Takahiro Sakurai).
* **Insight**: The "TV" category is secretly an **Anime Hub**. Marketing must pivot to target Anime communities directly, and localization teams must prioritize Japanese-to-English subtitling.

#### 24. Genre Trends (Last 10 Years)
![Genre Trends](plots/chart_24_genre_decade.png)
* **Observation**: **Drama** has skyrocketed into a bubble (~400 titles in 2021). **Thrillers** and **Action** have remained flat/stagnant.
* **Insight**: The platform is at risk of becoming "The Drama Channel." Acquiring Action movies is urgent to fix the supply/demand gap and differentiate from competitors.

#### 25. IMDb Score Distribution by Decade
![Score by Decade](plots/chart_25_score_distribution.png)
* **Observation**: The 2000s/2010s have a "fat bottom" shape, indicating a mass influx of average/poor content. The 1960s/70s are more consistently high-quality.
* **Insight**: The 2000s era is the prime candidate for a "Content Purge" of low-value titles. A "Golden Oldies" (60s/70s) collection would be a high-quality, safe bet for retention.

---

## <a name="business-strategy--recommendations"></a>Business Strategy & Recommendations

Based on this data, the following strategies are proposed:

1.  **Portfolio Hygiene**: Purge the bottom 15% of low-rated, low-vote movies from the 2000s to save costs. AI-tag the 5,000+ "Not Rated" titles.
2.  **The "Anime" Pivot**: Recognize the TV selection as an Anime Hub. Launch a dedicated marketing vertical for this instead of burying it in "International TV."
3.  **Regional Dominance**: Repackage the high-ranking Indian Regional catalog as "World Cinema Gems" for a global audience, not just a diaspora audience.
4.  **Format Rebalancing**: Freeze bulk movie acquisition. Aggressively acquire completed TV series (3+ seasons) to improve user retention ("stickiness").
5.  **Niche Monetization**: Bundle the massive Western/B-Movie archive into a low-cost Linear (FAST) Channel for older demographics.

---

## <a name="usage"></a>Usage

### Prerequisites
* Python 3.x
* Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `requests`, `os`, `ast`, `google.colab`

### Running the Project
1.  Clone the repository.
2.  Install dependencies: `pip install -r requirements.txt`
3.  Run the `Amazon_Prime_EDA.ipynb` notebook. (Data will load automatically from GitHub).

---
*Author: Mitesh Chavan*