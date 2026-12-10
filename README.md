# ChessQuestions
First repository to work in, asking some questions about chess. I'm going to use all the aknowledge adquire during the course Data Science IBM Fundations by Coursera. Also I'm going to be helped but AI due that is a great tool to help and save time.


# Chess.com Personal Performance Analysis (2015–2026)

An end-to-end exploratory data analysis of **8,531 personal chess games** across **139 monthly archives** pulled from the public Chess.com API, investigating how time controls, piece color, and long-term practice shape win rates and loss mechanisms.

## Key Findings

* **Slower Time Controls Unlock Higher Win Rates:** Win rate rises from **47.51%** in Blitz (`6,582` games) and **47.75%** in Bullet (`1,091` games) to **51.84%** in Rapid (`571` games) and **58.19%** in Daily (`287` games).
* **Clock Pressure Flips Loss Mechanisms:** In Bullet, **52.96%** of losses occur by `timeout`, whereas in Blitz (**61.76%**), Rapid (**73.38%**), and Daily (**80.18%**), `resigned` is the primary loss reason.
* **First-Move Advantage Appears in Structured Formats:** Playing White yields a **+4.45%** win-rate edge in Blitz (`49.74%` vs. `45.29%`) and **+4.83%** in Rapid (`54.32%` vs. `49.49%`), while Bullet (`-4.34%`) and Daily (`-0.29%`) show no White advantage.
* **11-Year Rating Progression:** Grew from initial ratings below `1,000` ELO in 2015–2016 to peaks of **1,647** in Rapid (`1,634` current), **1,534** in Blitz (`1,288` current), and **1,365** in Bullet (`991` current).

* Tech Stack & AI-Assisted Workflow
Tools: Python, pandas, requests, matplotlib, seaborn, Jupyter Notebook.

AI Collaboration & Quality Control: AI assistance was used to accelerate API pagination, data transformation boilerplate, and visualization styling, while every step was validated against raw outputs—including catching and fixing a monthly string-index ordering artifact in the time-series rating chart (documented in docs/ai_workflow_log.md).

## Visual Highlights

![Loss Reasons by Time Control](images/loss_reasons_by_time_control.png)

![Monthly Rating Progression](images/rating_progression_over_time.png)

## Project Structure

```text
chess-performance-analysis/
├── data/
│   ├── raw/                  # Raw API snapshot (chesscom_full_history.csv)
│   └── processed/            # Cleaned & feature-engineered dataset (chesscom_clean.csv)
├── notebooks/
│   ├── 01_data_collection.ipynb        # Chess.com public API extraction
│   ├── 02_data_cleaning_features.ipynb # JSON unpacking, outcome mapping & feature engineering
│   └── 03_eda_and_insights.ipynb       # Exploratory analysis, charts & statistical summaries
├── docs/
│   └── ai_workflow_log.md    # Development log tracking AI collaboration, validation & debugging
├── images/                   # High-resolution charts for README & LinkedIn
└── README.md
