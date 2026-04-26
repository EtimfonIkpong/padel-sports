# Dataset Card — Global Padel Dataset

**Dataset credit: Adaptive Data by Adaption**

---

## Dataset Summary

The Global Padel Dataset is the first comprehensive open-source dataset for professional padel — the world's fastest-growing sport with 25 million players across 90+ countries.

It covers three layers:

1. **Match & Player Data** — Professional match results, player profiles, tournament metadata, and weekly rankings from Premier Padel and the World Padel Tour (WPT)
2. **Social Sentiment** — Reddit posts, TikTok video metadata, and Quora questions mentioning padel, labelled by platform, entity, and sentiment
3. **Rankings History** — Weekly ranking snapshots enabling time-series analysis of player and pair progression

The dataset is designed for machine learning tasks including outcome prediction, player ranking models, sentiment analysis, and sports analytics research.

---

## Supported Tasks

- **Match outcome prediction** — binary classification: which pair wins given pre-match features
- **Player ranking modelling** — regression/ranking: predict ranking point changes after a tournament
- **Sentiment analysis** — multi-class: classify social posts as positive, negative, or neutral toward padel entities
- **Social trend detection** — time-series: track which circuits, players, or brands are gaining/losing conversation share
- **EDA and sports analytics** — general statistical analysis of professional padel

---

## Languages

- English (social data)
- Spanish (some player names and tournament names; translated/transliterated in all key columns)

---

## Dataset Structure

```
data/
├── processed/
│   ├── matches.csv          # One row per professional match
│   ├── players.csv          # One row per professional player
│   ├── tournaments.csv      # One row per tournament
│   ├── rankings.csv         # Weekly ranking snapshots
│   ├── reddit_posts.csv     # Reddit posts mentioning padel
│   ├── tiktok_videos.csv    # TikTok videos mentioning padel
│   ├── quora_questions.csv  # Quora questions mentioning padel
│   └── social_sentiment.csv # Weekly cross-platform sentiment summary
└── raw/
    ├── reddit/              # Raw Reddit API responses
    ├── tiktok/              # Raw TikTok metadata
    └── quora/               # Raw Quora scrape
```

See [`docs/data_dictionary.md`](docs/data_dictionary.md) for full column definitions.

---

## Data Sources

| Source | Data Collected | Method |
|---|---|---|
| Premier Padel | Match results, draws, player profiles | Padel API / web scrape |
| World Padel Tour | Historical matches 2013–2023 | Web scrape |
| FIP | Rankings, international results | Web scrape |
| Reddit | Posts and engagement from r/Padel, r/padeltennis | Reddit API (PRAW) |
| TikTok | Video metadata for #padel, #premierpadel | Public data collection |
| Quora | Questions and follower counts | Web scrape |

---

## Data Splits

| Split | Description |
|---|---|
| `train` | Matches before 2024 |
| `validation` | Matches from January–June 2024 |
| `test` | Matches from July 2024 onward |

---

## Citation

If you use this dataset in your research or projects, please cite:

```bibtex
@dataset{awesome_padel_2024,
  author    = {Adaptive Data by Adaption},
  title     = {Global Padel Dataset — Matches, Players, Rankings \& Social Sentiment},
  year      = {2024},
  publisher = {Kaggle / Hugging Face},
  url       = {https://github.com/yourusername/awesome-padel}
}
```

---

## License

CC0 1.0 Universal — Public Domain Dedication.
You can copy, modify, distribute and use the data, even for commercial purposes, without asking permission.

---

## Contributions and Corrections

Found an error? Have additional data? See [CONTRIBUTING.md](../CONTRIBUTING.md).
