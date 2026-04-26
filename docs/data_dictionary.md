# Data Dictionary

Complete schema documentation for all datasets in this repository.

Dataset credit: **Adaptive Data by Adaption**

---

## Table of Contents

- [matches.csv](#matchescsv)
- [players.csv](#playerscsv)
- [tournaments.csv](#tournamentscsv)
- [rankings.csv](#rankingscsv)
- [reddit_posts.csv](#reddit_postscsv)
- [tiktok_videos.csv](#tiktok_videoscsv)
- [quora_questions.csv](#quora_questionscsv)
- [social_sentiment.csv](#social_sentimentcsv)

---

## matches.csv

One row per professional padel match.

| Column | Type | Description | Example |
|---|---|---|---|
| `match_id` | string | Unique match identifier | `pp_2024_rome_qf_01` |
| `tournament_id` | string | Links to tournaments.csv | `pp_2024_rome` |
| `round` | string | Tournament round | `Final`, `SF`, `QF`, `R16`, `R32` |
| `date` | date | Match date (YYYY-MM-DD) | `2024-04-14` |
| `pair_1_id` | string | ID of first pair, links to players.csv | `galan_lebron` |
| `pair_2_id` | string | ID of second pair | `tapia_coello` |
| `winner_pair_id` | string | ID of winning pair | `galan_lebron` |
| `score` | string | Full match score | `6-4 7-5` |
| `set_1` | string | First set score | `6-4` |
| `set_2` | string | Second set score | `7-5` |
| `set_3` | string | Third set score (if played) | `null` |
| `duration_mins` | integer | Match duration in minutes | `87` |
| `surface` | string | Court surface type | `indoor_blue`, `outdoor_green` |
| `circuit` | string | Professional circuit | `premier_padel`, `wpt`, `apt` |
| `source_url` | string | URL of original match record | `https://premierpadel.com/...` |

---

## players.csv

One row per professional padel player.

| Column | Type | Description | Example |
|---|---|---|---|
| `player_id` | string | Unique player identifier | `alejandro_galan` |
| `full_name` | string | Player's full name | `Alejandro Galán` |
| `nationality` | string | ISO 3166-1 alpha-2 country code | `ES` |
| `date_of_birth` | date | Date of birth (YYYY-MM-DD) | `1997-08-16` |
| `hand` | string | Playing hand | `right`, `left` |
| `side` | string | Preferred court side | `right`, `left` |
| `turned_pro` | integer | Year turned professional | `2015` |
| `current_partner_id` | string | Current doubles partner | `juan_lebron` |
| `career_titles` | integer | Total career titles | `42` |
| `source_url` | string | Official player profile URL | `https://premierpadel.com/...` |

---

## tournaments.csv

One row per professional tournament.

| Column | Type | Description | Example |
|---|---|---|---|
| `tournament_id` | string | Unique tournament identifier | `pp_2024_rome` |
| `name` | string | Full tournament name | `Rome Premier Padel P2` |
| `circuit` | string | Professional circuit | `premier_padel`, `wpt`, `apt` |
| `tier` | string | Tournament tier/category | `P1`, `P2`, `Major`, `Grand Final` |
| `year` | integer | Year held | `2024` |
| `start_date` | date | First day of play | `2024-04-08` |
| `end_date` | date | Last day of play | `2024-04-14` |
| `city` | string | Host city | `Rome` |
| `country` | string | ISO 3166-1 alpha-2 country code | `IT` |
| `surface` | string | Court surface | `indoor_blue` |
| `prize_money_eur` | integer | Total prize money in EUR | `200000` |
| `draw_size` | integer | Number of pairs in main draw | `32` |
| `source_url` | string | Official tournament page | `https://premierpadel.com/...` |

---

## rankings.csv

One row per player per ranking snapshot.

| Column | Type | Description | Example |
|---|---|---|---|
| `snapshot_date` | date | Date of ranking snapshot | `2024-04-15` |
| `player_id` | string | Links to players.csv | `alejandro_galan` |
| `rank` | integer | World ranking position | `1` |
| `points` | integer | Ranking points | `28450` |
| `circuit` | string | Circuit rankings belong to | `premier_padel` |
| `movement` | integer | Positions gained/lost vs prior week | `-1` |

---

## reddit_posts.csv

One row per Reddit post mentioning padel.

| Column | Type | Description | Example |
|---|---|---|---|
| `post_id` | string | Reddit post ID | `t3_1abc23` |
| `subreddit` | string | Subreddit name | `r/Padel` |
| `title` | string | Post title | `Galán and Lebrón take Rome title` |
| `body_preview` | string | First 300 characters of post body | `What a final...` |
| `author` | string | Username (anonymised) | `user_a1b2` |
| `created_utc` | datetime | Post creation time (UTC) | `2024-04-14T18:32:00` |
| `score` | integer | Net upvotes | `342` |
| `num_comments` | integer | Number of comments | `87` |
| `platform_mentioned` | string | Padel platform/circuit mentioned | `premier_padel`, `wpt`, `apt`, `none` |
| `sentiment` | string | Automated sentiment label | `positive`, `negative`, `neutral` |
| `sentiment_score` | float | Sentiment confidence (-1 to 1) | `0.72` |
| `url` | string | Full Reddit post URL | `https://reddit.com/r/Padel/...` |

---

## tiktok_videos.csv

One row per TikTok video mentioning padel.

| Column | Type | Description | Example |
|---|---|---|---|
| `video_id` | string | TikTok video ID | `7312849012345678901` |
| `creator_handle` | string | Creator's TikTok handle | `@padelworld` |
| `caption` | string | Video caption/description | `Best rally of the year 🎾` |
| `hashtags` | string | Comma-separated hashtags used | `#padel,#premierpadel,#sports` |
| `view_count` | integer | Total video views | `1240000` |
| `like_count` | integer | Total likes | `89400` |
| `comment_count` | integer | Total comments | `1203` |
| `share_count` | integer | Total shares | `4520` |
| `created_at` | date | Video upload date | `2024-04-15` |
| `platform_mentioned` | string | Padel circuit/brand mentioned | `premier_padel`, `wpt`, `none` |
| `sentiment` | string | Automated sentiment label | `positive`, `negative`, `neutral` |
| `video_url` | string | Public video URL | `https://tiktok.com/@...` |

---

## quora_questions.csv

One row per Quora question mentioning padel.

| Column | Type | Description | Example |
|---|---|---|---|
| `question_id` | string | Quora question ID | `q_abc123` |
| `title` | string | Full question title | `What is the best padel racket for beginners?` |
| `topic_tags` | string | Comma-separated Quora topics | `Padel,Racket Sports,Sports Equipment` |
| `follower_count` | integer | Number of question followers | `234` |
| `answer_count` | integer | Number of answers | `17` |
| `view_count` | integer | Estimated question views | `8900` |
| `created_at` | date | Question creation date | `2024-03-01` |
| `platform_mentioned` | string | Padel platform mentioned | `premier_padel`, `wpt`, `none` |
| `question_url` | string | Public Quora URL | `https://quora.com/...` |

---

## social_sentiment.csv

Unified cross-platform sentiment summary. One row per platform per week per entity mentioned.

| Column | Type | Description | Example |
|---|---|---|---|
| `week_start` | date | Monday of the week | `2024-04-08` |
| `platform` | string | Social platform | `reddit`, `tiktok`, `quora` |
| `entity` | string | Brand/circuit/player mentioned | `premier_padel`, `alejandro_galan` |
| `mention_count` | integer | Total mentions that week | `342` |
| `avg_sentiment` | float | Average sentiment score (-1 to 1) | `0.61` |
| `positive_pct` | float | % of positive mentions | `0.74` |
| `negative_pct` | float | % of negative mentions | `0.08` |
| `neutral_pct` | float | % of neutral mentions | `0.18` |
| `top_post_url` | string | URL of highest-engagement post that week | `https://reddit.com/...` |
