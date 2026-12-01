# YouTube Data Analysis

A group project from my Executive Master's in Business Analytics at IIM Calcutta (2019). We studied how YouTube channels grow views and revenue, and what separates videos that perform from those that don't.

## Questions we asked

- Are likes and comment counts better engagement signals than views, and how do views, likes, dislikes, comments and title length relate to each other?
- Is a video's length related to how many views it gets, and does the typical length differ by category?
- Which categories get the most views and the most engagement?
- When are the most-viewed videos published, by day of the week and time of day?
- What are the most common words in the titles, descriptions and tags of most-viewed videos?
- What is the sentiment of video titles, across languages?

## Data

Channel rankings, daily channel statistics, and video-level data for each channel's most-viewed, highest-rated and most recent videos, collected through the YouTube API into CSV files and loaded into a MySQL database (`Queries` holds the table definitions).

## What's in the repository

| File | Purpose |
|---|---|
| `api.py`, `json_program.py`, `combine_csv.py` | Collect API responses, flatten the JSON into tables and combine the CSV extracts |
| `play_time.py`, `Video_Play_Time.ipynb` | Convert ISO 8601 durations to seconds and compare average play time by category and by list type |
| `Sentiment_analysis.ipynb` | Detect each title's language, translate non-English titles, then score sentiment |
| `Queries` | MySQL table definitions |
| `*.csv` | The extracted data sets |
| `YouTube Videos Analysis - Group 7 EPBA08.pptx` | Final presentation of findings |

## Tools

Python (pandas, matplotlib, langdetect), YouTube Data API, MySQL.
