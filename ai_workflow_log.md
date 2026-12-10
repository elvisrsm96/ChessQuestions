# AI-Assisted Development & Decision Log

This log documents how AI collaboration was used throughout the **Chess.com Personal Performance Analysis (2015–2026)** project—focusing on architectural choices, debugging, data validation, and analytical takeaways rather than blind code generation.

---

## Phase 1: Project Architecture & Strategic Pivot
* **Objective:** Structure a reproducible GitHub portfolio repository and define clear analytical questions.
* **AI Assistance:** Designed a modular folder layout (`data/raw`, `data/processed`, `notebooks/`, `docs/`, `images/`) and proposed separating data extraction, cleaning, and exploratory analysis into sequential notebooks (`01`, `02`, `03`).
* **Human Validation & Adjustments:** Pivoted away from a generic public Kaggle dataset to analyze my own complete **Chess.com** history (`8,531` games), turning the project into a personal performance diagnostic with stronger storytelling value.
* **Key Takeaway:** Separating raw snapshots from processed datasets prevents repeated API calls and keeps exploratory notebooks clean and reproducible.

---

## Phase 2: Data Collection via Chess.com Public API (`01_data_collection.ipynb`)
* **Objective:** Extract my complete historical game archive programmatically.
* **AI Assistance:** Generated a Python extraction pipeline querying the `/pub/player/{username}/games/archives` endpoint and iterating through all available monthly archives with polite rate-limiting (`time.sleep`).
* **Human Validation & Adjustments:**
  * Fixed an initial `NameError` caused by passing an unquoted username identifier and hardcoded f-string variable in the request function.
  * Resolved an `HTTP 403 Forbidden` response by updating the HTTP `User-Agent` header with a descriptive project identifier as expected by Chess.com's public API.
  * Scaled from a single test month (`82` games) to the entire **139-month archive (`8,531` games)** and saved a static snapshot to `data/raw/chesscom_full_history.csv`.
* **Key Takeaway:** Public APIs require proper `User-Agent` headers and defensive status handling (`404`/`403`), and saving a raw local snapshot is essential for offline reproducibility.

---

## Phase 3: Data Unpacking & Feature Engineering (`02_data_cleaning_features.ipynb`)
* **Objective:** Transform nested JSON structures from the raw CSV into clean, player-centric analytical features.
* **AI Assistance:** Provided `ast.literal_eval` parsing logic to unpack stringified `white` and `black` dictionaries and extract `user_color`, `user_rating`, `opponent_rating`, `rating_diff`, `played_at`, and `raw_user_outcome`.
* **Human Validation & Adjustments:**
  * Verified `rules` value counts across all `8,531` rows (`100%` standard `chess`, zero variants to filter out).
  * Audited `raw_user_outcome` frequencies and mapped `11` granular Chess.com termination codes into three standardized categories (`win`: `48.19%`, `loss`: `49.35%`, `draw`: `2.46%`).
  * Confirmed game volume distribution across time controls (`6,582` Blitz, `1,091` Bullet, `571` Rapid, `287` Daily) before exporting `data/processed/chesscom_clean.csv`[cite: 4].
* **Key Takeaway:** Converting perspective-neutral fields (`white`/`black`) into player-centric features (`user_result`, `rating_diff`) simplifies downstream aggregation and prevents color-logic errors.

---

## Phase 4: Exploratory Analysis, Debugging & Storytelling (`03_eda_and_insights.ipynb`)
* **Objective:** Answer the three core research questions and generate publication-ready visuals for GitHub and LinkedIn.
* **AI Assistance:** Generated cross-tabulations, summary aggregations, and `matplotlib`/`seaborn` chart code saved at `300 DPI` in `images/`.
* **Human Validation & Adjustments:**
  * **Time-Series Plotting Bug Catch:** Noticed diagonal zig-zag artifacts in the first monthly rating progression chart caused by string-formatted `year_month` indexing across inactive months[cite: 8]. Fixed the chart by sorting chronologically on `played_at` and converting monthly periods to true sorted `datetime` timestamps (`month_dt`)[cite: 9].
  * **Analytical Validation:** Confirmed three consistent patterns across the dataset:
    1. Slower formats yield substantially higher win rates (`58.19%` Daily, `51.84%` Rapid vs. `47.51%` Blitz, `47.75%` Bullet)[cite: 5].
    2. Loss mechanisms shift from strategic resignations in Daily/Rapid/Blitz (`61.8%–80.2%`) to clock timeouts in Bullet (`52.96%`)[cite: 5].
    3. White's first-move advantage holds in structured time controls (`+4.45%` in Blitz, `+4.83%` in Rapid) but disappears in Bullet (`-4.34%`)[cite: 7].
* **Key Takeaway:** Visual inspection of charts is critical—even clean code can produce misleading time-series plots if date indices are treated as strings rather than sorted timestamps.
