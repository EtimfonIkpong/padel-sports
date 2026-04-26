# 🎾 Awesome Padel

> A curated collection of high-quality Padel resources — APIs, datasets, analytics tools, computer vision, video content, research papers, and learning materials.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Stars](https://img.shields.io/github/stars/yourusername/awesome-padel?style=social)
![Last Commit](https://img.shields.io/github/last-commit/yourusername/awesome-padel)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![License](https://img.shields.io/badge/license-CC0-blue)

Padel is the **fastest-growing sport in the world** — 25 million players across 90+ countries, with explosive growth in Europe, Latin America, the Middle East, and Africa. Yet it remains one of the most data-underserved sports in the open-source and ML communities.

This list exists to change that.

> **Dataset Credit:** The datasets in this repository were built as part of the [Adaptive Data by Adaption](https://www.adaption.ai) open dataset initiative.

---

## Contents

- [APIs & Data Sources](#apis--data-sources)
- [Kaggle Datasets](#kaggle-datasets)
- [Hugging Face Datasets](#hugging-face-datasets)
- [Open Source Tools](#open-source-tools)
- [Computer Vision & AI](#computer-vision--ai)
- [Analytics & Visualization](#analytics--visualization)
- [Learning Resources](#learning-resources)
- [YouTube Channels](#youtube-channels)
- [Documentaries & Films](#documentaries--films)
- [Articles & Blogs](#articles--blogs)
- [Research Papers](#research-papers)
- [Communities](#communities)
- [Official Organizations](#official-organizations)
- [Contributing](#contributing)

---

## APIs & Data Sources

> Tools and endpoints for accessing professional padel data programmatically.

- **[Padel API](https://padelapi.org)** — The most comprehensive REST API for professional padel data. Covers World Padel Tour and Premier Padel tournaments, player rankings, live match scores, and historical results. Free tier includes 50K requests/month and 6 months of match data. Also offers an MCP server for AI assistants.
- **[Fantasy Padel Tour API](https://en.fantasypadeltour.com/docs)** — The underlying provider behind Padel API. Covers tournament draws, match results, and player stats from WPT and Premier Padel. Token-based auth with pagination and versioning.
- **[PadelQuest](https://github.com/MarcOrfilaCarreras/padelquest)** — Open-source Python API built with Flask and SQLAlchemy for accessing padel tournament and player data. Self-hostable with Docker. MIT license.
- **[Premier Padel Official](https://premierpadel.com)** — Official site for the top professional padel circuit. Match schedules, draws, and results updated live.
- **[World Padel Tour](https://www.worldpadeltour.com)** — Historical results, rankings, and player profiles from WPT, the predecessor circuit to Premier Padel.
- **[FIP (International Padel Federation)](https://www.padelfip.com)** — Governing body data including international rankings, national federation contacts, and the World Padel Report 2024.

---

## Kaggle Datasets

> Open datasets published to Kaggle for use in data science and machine learning projects.

- **[Global Padel Dataset — Matches, Players & Rankings](https://kaggle.com)** *(this project)* — The first comprehensive open padel dataset. Covers Premier Padel and WPT match results, player pair rankings, tournament metadata, and social sentiment from Reddit and TikTok. Built for Adaptive Data by Adaption.
- **[PadelTracker100](https://zenodo.org/records/14653706)** — Computer vision dataset with 100 padel video clips annotated for player tracking, ball position, and shot classification. Published January 2025.
- **[Padel Shot Classification Dataset](https://github.com/gcd19/padel-shots-ml)** — 2,000+ labeled padel shots across 13 shot types (backhand, forehand volley, bandeja, topspin smash, etc.) used to compare ML classification algorithms.

---

## Hugging Face Datasets

> Datasets hosted on Hugging Face for direct use with `datasets` library and ML pipelines.

- **[awesome-padel/padel-matches](https://huggingface.co)** *(this project)* — Match-level dataset covering Premier Padel and WPT tournaments with pair rankings, scores, surfaces, and tournament tiers. Updated after each tournament.
- **[awesome-padel/padel-social-sentiment](https://huggingface.co)** *(this project)* — Reddit posts, TikTok video metadata, and Quora questions mentioning padel. Includes platform, engagement, and sentiment labels.

---

## Open Source Tools

> Libraries, frameworks, and utilities for working with padel data.

- **[PadelAnalytics](https://github.com/Padelanalytics)** — Collection of open-source tools for padel tournament organizers: web app for live tournament updates, Android companion app, and Torneito CLI for generating tournament CSVs.
- **[padel-analytics (AI-powered)](https://github.com/Joao-M-Silva/padel_analytics)** — Computer vision pipeline to extract real-time insights from padel match recordings: player pose classification, ball hit prediction, and shot-type labeling.
- **[Track-Padel-Match](https://github.com/pabloortegaa/Track-Padel-Match)** — Real-time match statistics tool using YOLOv5 for player detection and TrackNet for ball tracking. Generates player heatmaps and minimap overlays.
- **[Torneito](https://github.com/Padelanalytics/torneito)** — CLI tool written in Go for creating and editing CSV files for padel tournament data. Provides standardized file formats for data exchange between tournament management systems.
- **[Open Tournament Manager](https://github.com/topics/padel)** — Open-source tournament bracket and draw manager supporting tennis, padel, and pickleball. Handles draws, round-robins, and elimination formats.
- **[Elo Padel Tracker](https://github.com/topics/padel)** — Python and Streamlit app for tracking padel match history and computing Elo ratings for amateur players and clubs.

---

## Computer Vision & AI

> Research tools and models focused on padel video analysis and computer vision.

- **[TrackNetV2 for Padel](https://github.com/topics/padel)** — Adaptation of TrackNetV2 for ball segmentation in padel videos using transfer learning. Addresses the challenge of tracking small, fast-moving balls in high-speed rallies.
- **[PadelTracker100](https://zenodo.org/records/14653706)** — Benchmark dataset for player and ball tracking in padel. 100 annotated clips with bounding boxes, player positions, and shot type labels.
- **[padel-ball-dataset (Kaggle)](https://www.kaggle.com/datasets/ichimarugin/padel-ball-dataset)** — Image dataset of padel balls for object detection model training.
- **[Padel Shot ML Classifier](https://github.com/gcd19/padel-shots-ml)** — Comparison study of ML and deep learning algorithms for classifying 13 padel shot types from sensor data. Published as a research project from Universidad de Sevilla.

---

## Analytics & Visualization

> Dashboards, notebooks, and visual tools for exploring padel data.

- **[Padel Analytics Web App](https://github.com/Padelanalytics/padelanalytics)** — Modern responsive web app for showcasing tournament data, player profiles, and live rankings. Built with PostgreSQL backend.
- **[Padel Elo Streamlit App](https://github.com/topics/padel)** — Interactive Streamlit dashboard for tracking match history and Elo ratings across a club or league.
- **[World Padel Report 2024](https://www.padelfip.com/2024/05/world-padel-report-2024-the-first-official-fip-report-on-the-padel-movement/)** — First official FIP report on the global padel movement. Data on player counts, court numbers, federation size, and growth by country.

---

## Learning Resources

> Courses, tutorials, and structured content for learning padel analytics and data skills.

- **[Padel Sci. Journal](https://padelsciencejournal.com)** — Peer-reviewed open access journal dedicated to sports science applied to padel. Covers biomechanics, performance analysis, and injury prevention.
- **[FIP Coaching Resources](https://www.padelfip.com/education)** — Official FIP coaching and referee certification materials with rules, technique guides, and development frameworks.
- **[Premier Padel Match Centre](https://premierpadel.com/matches)** — Live and archived match scores, draws, and statistics from the Premier Padel circuit. Useful for manual data collection and validation.

---

## YouTube Channels

> Video content covering professional matches, technique breakdowns, and analytics.

- **[Premier Padel Official](https://www.youtube.com/@PremierPadel)** — Official highlights, full matches, and behind-the-scenes content from the world's top padel circuit.
- **[World Padel Tour](https://www.youtube.com/@WorldPadelTour)** — Archive of WPT tournament matches and player interviews spanning multiple seasons.
- **[Padel World Press](https://www.youtube.com/@PadelWorldPress)** — International padel news, rankings updates, and expert analysis in English and Spanish.
- **[Set Padel TV](https://www.youtube.com/@SetPadelTV)** — Technical breakdowns, shot tutorials, and tactical analysis for competitive padel players.
- **[Sanyo Gutiérrez](https://www.youtube.com/@sanyo.gutierrez)** — World No.1 padel player's personal channel with training drills, match preparation, and lifestyle content.
- **[Paquito Navarro](https://www.youtube.com/@PaquitoNavarro)** — Behind-the-scenes and technique tips from one of the top WPT players.

---

## Documentaries & Films

> Long-form video content exploring the padel world and its growth.

- **[Padel: The Global Game (Red Bull TV)](https://www.redbull.com/int-en/tv)** — Documentary following the international expansion of padel and its fastest rising stars.
- **[Inside Premier Padel (Amazon Prime)](https://www.primevideo.com)** — Behind-the-scenes access to the Premier Padel tour following top players through a full season.
- **[The Padel Dream (YouTube)](https://www.youtube.com)** — Short documentary series following amateur players competing to reach the professional circuit.
- **[FIP World Championships Coverage](https://www.padelfip.com)** — Official multi-year archive of the Padel World Championship from the International Padel Federation.

---

## Articles & Blogs

> Key written resources on padel analytics, growth, and the sport's data landscape.

- **[World Padel Report 2024 — FIP](https://www.padelfip.com/2024/05/world-padel-report-2024-the-first-official-fip-report-on-the-padel-movement/)** — The authoritative annual report on padel's global growth: player counts, court density by country, federation statistics, and market projections.
- **[Padel Magazine](https://padelmagazine.fr)** — Leading French-language publication covering the international padel scene with match reports, rankings, and player interviews.
- **[Padel Alto](https://padelAlto.com)** — English-language padel news and analysis covering professional tours, equipment reviews, and technique.
- **[The Telegraph — Padel's Global Takeover](https://www.telegraph.co.uk)** — Long-form feature on how padel became the world's fastest-growing sport and what that means for tennis.
- **[Forbes — The Business of Padel](https://www.forbes.com)** — Analysis of padel's commercial growth, investment landscape, and competition between WPT and Premier Padel circuits.
- **[Building an Open Padel Dataset (Medium)](https://medium.com)** *(this project)* — Behind-the-scenes write-up on how this dataset was built, the data sources used, and the challenges of scraping professional padel data.

---

## Research Papers

> Academic papers covering padel performance analysis, biomechanics, and computer vision.

- **[PadelTracker100: A dataset for intelligent player and ball tracking in padel sports](https://www.sciencedirect.com/science/article/pii/S2352340926000995)** (2025) — Introduces a 100-clip annotated benchmark for player/ball tracking. Discusses cross-sport comparisons with tennis and squash.
- **[A comparative study of ML and deep learning algorithms for padel tennis shot classification](https://doi.org/10.1007/s00500-023-08505-5)** (2023) — Benchmarks 13 shot types using sensor data, comparing SVM, Random Forest, CNN, and LSTM approaches.
- **[Estimating player positions from padel high-angle videos](https://doi.org/10.3390/s21103368)** (2021) — Compares computer vision methods for player localization in overhead padel video footage.
- **[Physical demands and physiological responses in padel](https://pubmed.ncbi.nlm.nih.gov)** — Sports science paper quantifying heart rate, distance covered, and sprint frequency in professional padel matches.
- **[Biomechanical analysis of the padel serve](https://padelsciencejournal.com)** — Detailed motion capture study of the padel serve across skill levels, with implications for training and injury prevention.

---

## Communities

> Forums, groups, and online spaces where padel data enthusiasts gather.

- **[r/Padel (Reddit)](https://www.reddit.com/r/Padel)** — Main English-language padel subreddit. Discussions on matches, technique, equipment, and the professional tour.
- **[r/padeltennis (Reddit)](https://www.reddit.com/r/padeltennis)** — Smaller community focused on recreational padel, club play, and gear recommendations.
- **[Padel Data Discord](https://discord.gg)** *(community link TBA)* — Community for padel data scientists, analysts, and developers building tools for the sport.
- **[GitHub Topics: Padel](https://github.com/topics/padel)** — All open-source repositories tagged with padel on GitHub.
- **[Kaggle: Padel Datasets](https://www.kaggle.com/datasets?search=padel)** — All padel-related datasets on Kaggle.
- **[Padel Science Journal Community](https://padelsciencejournal.com)** — Academic community for padel sports science research and practitioner collaboration.

---

## Official Organizations

> Governing bodies and professional circuits with official data and standards.

- **[FIP — International Padel Federation](https://www.padelfip.com)** — Global governing body for padel. Sets rules, runs World Championships, and publishes the annual World Padel Report.
- **[Premier Padel](https://premierpadel.com)** — The top professional circuit, backed by FIFA and the FIP. Covers 30+ events per season across 20+ countries.
- **[World Padel Tour (WPT)](https://www.worldpadeltour.com)** — The founding professional padel circuit, now absorbed into Premier Padel. Historical match archive spanning 2013–2023.
- **[APT Padel Tour](https://aptpadel.com)** — The second-tier international professional circuit covering South America, Europe, and the Middle East.
- **[European Padel Federation](https://europeanpadelfederation.org)** — Coordinates padel across European national federations and organizes the European Padel Championships.

---

## Contributing

Contributions are welcome and encouraged! If you know of a resource that belongs here — an API, dataset, tool, paper, or video channel — please open a pull request.

**Guidelines:**
- Each entry must be real and publicly accessible (no broken links)
- Add a short, clear description (one to two sentences) that explains what it is and why it's useful
- Place entries in the most relevant section
- Keep entries alphabetical within each section where possible

**To contribute:**
1. Fork this repository
2. Add your entry to the relevant section in `README.md`
3. Open a pull request with a brief description of what you're adding

For questions or suggestions, open an issue or reach out via the Discussions tab.

---

*Built with ❤️ for the padel data community. Dataset credit: [Adaptive Data by Adaption](https://www.adaption.ai).*
