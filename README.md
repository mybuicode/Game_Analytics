# Liên Quân Mobile (Arena of Valor) – Player Experience & Retention Analysis

## Project Background

Liên Quân Mobile (Arena of Valor) is a leading 5v5 mobile MOBA game in Vietnam within the mobile gaming and esports industry, published by Garena. Operating on a free-to-play business model, long-term performance relies on maintaining an active player base, delivering stable match experiences, and sustaining community satisfaction—key drivers behind retention and in-game monetization.

This project combines real-world player reviews from the Google Play Store with structured synthetic gameplay data to identify experience bottlenecks, evaluate cohort retention, and uncover actionable opportunities to improve player engagement and lifecycle value.

Insights and recommendations are provided across four key areas:
- Player Overview: Player volume, session activity, average session duration, and overall match completion rates.
- Player Feedback: Sentiment distribution, star ratings, and recurring player complaint themes.
- Player Engagement & Retention: Interaction depth, D1/D7 retention proxies, and cohort comparisons across acquisition channels, age bands, and skill tiers.
- Match Experience: Queue duration, network latency, AFK duration, disconnects, and match end reasons.

Python scripts for data collection and cleaning (google-play-scraper, pandas, regex) can be found <p><a href="Python/Data Processing.ipynb">here</a></p>
- Targeted queries and DAX measures used for business analysis: [link]
- Interactive Power BI dashboard (4 analytical pages): [link]

## Data Structure & Initial Checks

The project database consists of 6 tables with a total row count of 335,067 records, combining structured synthetic gameplay data with real Vietnamese user reviews scraped from the Google Play Store (com.garena.game.kgvn). A description of each table is as follows:
- players (3,000 rows): Player profiles, install date, skill_tier, age_band, platform, and acquisition_channel.
- sessions (30,000 rows): Individual play sessions and session duration metrics.
- matches (39,365 rows): Match-level records, queue_duration, match_status, and end_reason.
- match_participants (39,365 rows): Player-level match outcomes and in-game metrics (including afk_seconds and completion flags).
- player_events (218,337 rows): Event logs generated during gameplay sessions.
- AOV_reviews_clean (5,000 rows): Real Vietnamese player reviews collected from the Google Play Store, cleaned (clean_text), labeled by sentiment, measured for text_length, and tagged by issue category using regex.
<p align="center">
  <img src="images/table/Table.png" width="800">
</p>

## Executive Summary

### Overview of Findings
Player sentiment and match stability represent the most urgent threats to long-term retention in Liên Quân Mobile. While core engagement remains strong—with 37.31 minutes per session and steady daily activity—62% of player reviews are negative (averaging 2.42/5.00), driven largely by toxicity, matchmaking friction, and performance issues. Furthermore, high early engagement does not automatically translate into sticky cohorts: Referral users play the most yet post the lowest D7 retention (44.81%), while high network latency (>= 150ms) drags match completion down from roughly 77% to 70.83%.
<p align="center">
  <img src="images/dashboard/Overview.png" width="800">
</p>

## Insights Deep Dive

### Player Feedback & Sentiment Trends
- Highly polarized sentiment skewed negative: Out of 5,000 Google Play reviews, 62% were rated Negative (1–2 stars), driving the average rating down to 2.42/5.00. Notably, 1-star reviews accounted for 57.28% (~2.86K), while 5-star reviews represented 28.2% (~1.41K), leaving very little middle ground.
- Top three actionable pain points: Excluding unmatched records, player complaints concentrated around Toxicity (842 mentions), Matchmaking (765 mentions), and Performance (643 mentions)—well ahead of general (432), content (287), support (237), and connectivity (149).
- Version concentration risk: Roughly 4.6K of the 5.0K collected reviews belong to a single build (1.62.1.6), making it the primary version to audit for regressions, crashes, and matchmaking feedback.
- High-impact negative feedback: The most upvoted reviews (1,598, 703, and 624 likes) all carried 1-star ratings, specifically calling out game freezes, age/toxicity moderation, and unfair reporting/matchmaking mechanics.
<p align="center">
  <img src="images/dashboard/Player feedback.png" width="800">
</p>

### Engagement, Cohort & Retention Trends
- Stable top-line activity with modest D1–D7 decay: Across 2,987 active players and 30,000 sessions, D1 Retention Proxy averaged 49.83% and D7 Retention Proxy held at 46.98%, reflecting a narrow 2.85 percentage-point drop between day 1 and day 7.
- The Referral engagement–retention paradox: Players acquired via Referral (n = 401) recorded the highest engagement across every volume metric (10.41 sessions, 405.49 playtime minutes, and 14.30 matches per player), yet delivered the lowest D7 retention (44.81%). Conversely, Social Ads (n = 755) posted the highest D7 retention (48.44%) despite lower session volume (9.93 sessions).
- Sharp session-length gap by skill tier: Average session duration scaled monotonically with competitive rank, rising from 23 minutes (Bronze) to 29 (Silver), 37 (Gold), 44 (Platinum), 49 (Diamond), and 55 minutes (Master)—a 2.4x gap between entry-level and top-tier players.
- Age cohort consistency: The 18–24 segment led both volume (1,194 players) and D7 retention (47.47%), while 25–34 (n = 893) achieved the highest D1 retention (50.93%) and total playtime (376.95 minutes).
<p align="center">
  <img src="images/dashboard/Engagement.png" width="800">
</p>

### Match Experience & Technical Stability Trends
- More than 1 in 5 matches end abnormally: Overall Match Completion Rate stood at 77.35% (~30K completed out of 39,365 total matches). The remaining 22.65% ended prematurely due to Abandoned (17.23%, ~7K) and Disconnected (5.42%, ~2K) outcomes.
- Friction points inside the match loop: Average queue time reached 31.43 seconds, average AFK duration sat at 4.81 seconds, and the recorded App closed rate hit 40.87%—signaling notable session interruption risk.
- Latency threshold directly impacts completion: Completion rates stayed resilient between 76.83% and 77.78% for matches under 150ms ping, but dropped sharply to 70.83% once latency hit >= 150ms (a roughly 7 percentage-point decline).
- Queue time anomaly at 5+ min: Completion rates remained tightly banded between 75.6% and 77.4% across queue buckets under 5 minutes, before spiking to 100.0% at 5+ min, likely driven by a very small sample size (n) in that tail bucket.
<p align="center">
  <img src="images/dashboard/Match Experience.png" width="800">
</p>

## Recommendations
Based on the insights and findings above, consider the following actions:
- Strengthen toxicity moderation and reporting feedback loops: Given that Toxicity leads identified complaints (842 mentions) and dominates top-upvoted 1-star reviews, tighten automated chat/behavior filters, enforce clearer AFK/griefing penalties, and surface transparent post-report outcomes to players.
- Audit performance and stability on version 1.62.1.6: With Performance generating 643 mentions and ~4.6K of 5.0K reviews concentrated on build 1.62.1.6, prioritize bug triage for freezes, lag spikes, and unexpected app closures (40.87% App closed rate).
- Improve network resilience for high-latency players (>= 150ms): Since completion drops from roughly 77% to 70.83% at >= 150ms ping, optimize server routing and faster reconnect flows to reduce Disconnected match outcomes (5.42%).
- Re-examine early-lifecycle onboarding for Referral cohorts and lower skill tiers: Because Referral users play the most yet show the lowest D7 retention (44.81%) and Bronze players average only 23 minutes per session, review matchmaking fairness (765 mentions) and tailor early progression incentives to convert initial activity into sustained retention.
- Upgrade automated feedback classification: With 2,548 mentions currently falling into issue_other under regex rules, expand the Vietnamese keyword dictionary or adopt an NLP topic-classification model to capture emerging pain points earlier.

## Caveats and Assumptions
- Synthetic gameplay data vs. real review data: While AOV_reviews_clean (5,000 rows) contains real Vietnamese reviews scraped from the Google Play Store (com.garena.game.kgvn), the five behavioral tables (330,067 rows) are structured synthetic data created for analytical modeling and do not represent internal publisher telemetry. Consequently, retention metrics are explicitly labeled as D1/D7 Retention Proxy.
- Missing game_version imputation: Reviews missing a game_version tag were imputed using the same-day mode (only_date). Where no valid version existed for a given date, missing values were preserved under the label "Không xác định" (Unknown) rather than dropped.
- Rule-based sentiment labeling: Sentiment labels were assigned strictly by star rating (4–5 = Positive, 3 = Neutral, 1–2 = Negative). This rule does not capture sarcastic or mixed reviews where the text sentiment contradicts the numerical rating.
- Regex keyword limitations & small-sample effects: Because issue tagging relies on predefined regex keyword dictionaries, 2,548 mentions fell into issue_other (unmatched). Additionally, the 100.0% completion rate observed in the 5+ min queue time bucket should be interpreted alongside its underlying match count (n) before drawing operational conclusions.
