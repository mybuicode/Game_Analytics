## Executive Summary

### Overview of Findings
From the perspective of a **Product & LiveOps Manager**, player sentiment and match stability represent the most urgent threats to long-term retention in *Liên Quân Mobile*. While core engagement remains strong—with **37.31 minutes** per session and steady daily activity—**62% of player reviews are negative** (averaging **2.42/5.00**), driven largely by **toxicity**, **matchmaking friction**, and **performance issues**. Furthermore, high early engagement does not automatically translate into sticky cohorts: **Referral** users play the most yet post the lowest **D7 retention (44.81%)**, while high network latency (**≥ 150ms**) drags match completion down from **~77% to 70.83%**.

---

## Insights Deep Dive

### Player Feedback & Sentiment Trends
- **Highly polarized sentiment skewed negative:** Out of **5,000** Google Play reviews, **62%** were rated Negative (1–2 stars), driving the average rating down to **2.42/5.00**. Notably, **1-star reviews accounted for 57.28% (~2.86K)**, while 5-star reviews represented **28.2% (~1.41K)**, leaving very little middle ground.
- **Top three actionable pain points:** Excluding unmatched records, player complaints concentrated around **Toxicity (842 mentions)**, **Matchmaking (765 mentions)**, and **Performance (643 mentions)**—well ahead of general (**432**), content (**287**), support (**237**), and connectivity (**149**).
- **Version concentration risk:** Roughly **4.6K of the 5.0K** collected reviews belong to a single build (**`1.62.1.6`**), making it the primary version to audit for regressions, crashes, and matchmaking feedback.
- **High-impact negative feedback:** The most upvoted reviews (**1,598**, **703**, and **624** likes) all carried **1-star ratings**, specifically calling out game freezes, age/toxicity moderation, and unfair reporting/matchmaking mechanics.

### Engagement, Cohort & Retention Trends
- **Stable top-line activity with modest D1–D7 decay:** Across **2,987 active players** and **30,000 sessions**, **D1 Retention Proxy** averaged **49.83%** and **D7 Retention Proxy** held at **46.98%**, reflecting a narrow **2.85 percentage-point drop** between day 1 and day 7.
- **The Referral engagement–retention paradox:** Players acquired via **Referral (`n = 401`)** recorded the highest engagement across every volume metric (**10.41 sessions**, **405.49 playtime minutes**, and **14.30 matches per player**), yet delivered the **lowest D7 retention (44.81%)**. Conversely, **Social Ads (`n = 755`)** posted the **highest D7 retention (48.44%)** despite lower session volume (**9.93 sessions**).
- **Sharp session-length gap by skill tier:** Average session duration scaled monotonically with competitive rank, rising from **23 minutes (Bronze)** to **29 (Silver)**, **37 (Gold)**, **44 (Platinum)**, **49 (Diamond)**, and **55 minutes (Master)**—a **2.4x gap** between entry-level and top-tier players.
- **Age cohort consistency:** The **18–24** segment led both volume (**1,194 players**) and D7 retention (**47.47%**), while **25–34 (`n = 893`)** achieved the highest **D1 retention (50.93%)** and total playtime (**376.95 minutes**).

### Match Experience & Technical Stability Trends
- **More than 1 in 5 matches end abnormally:** Overall **Match Completion Rate** stood at **77.35%** (~30K completed out of **39,365** total matches). The remaining **22.65%** ended prematurely due to **Abandoned (17.23%, ~7K)** and **Disconnected (5.42%, ~2K)** outcomes.
- **Friction points inside the match loop:** Average queue time reached **31.43 seconds**, average AFK duration sat at **4.81 seconds**, and the recorded **App closed rate** hit **40.87%**—signaling notable session interruption risk.
- **Latency threshold directly impacts completion:** Completion rates stayed resilient between **76.83% and 77.78%** for matches under **150ms** ping, but dropped sharply to **70.83%** once latency hit **≥ 150ms** (a **~7 percentage-point decline**).
- **Queue time anomaly at `5+ min`:** Completion rates remained tightly banded between **75.6% and 77.4%** across queue buckets under 5 minutes, before spiking to **100.0%** at **`5+ min`**, likely driven by a very small sample size (`n`) in that tail bucket.

---

## Caveats and Assumptions
- **Synthetic gameplay data vs. real review data:** While `AOV_reviews_clean` (**5,000 rows**) contains real Vietnamese reviews scraped from the Google Play Store (`com.garena.game.kgvn`), the five behavioral tables (**330,067 rows**) are **structured synthetic data** created for analytical modeling and do not represent internal publisher telemetry. Consequently, retention metrics are explicitly labeled as **D1/D7 Retention Proxy**.
- **Missing `game_version` imputation:** Reviews missing a `game_version` tag were imputed using the **same-day mode** (`only_date`). Where no valid version existed for a given date, missing values were preserved under the label **`"Không xác định"`** (Unknown) rather than dropped.
- **Rule-based sentiment labeling:** Sentiment labels were assigned strictly by star rating (**4–5 = Positive**, **3 = Neutral**, **1–2 = Negative**). This rule does not capture sarcastic or mixed reviews where the text sentiment contradicts the numerical rating.
- **Regex keyword limitations & small-sample effects:** Because issue tagging relies on predefined Regex keyword dictionaries, **2,548 mentions** fell into `issue_other` (unmatched). Additionally, the **100.0%** completion rate observed in the **`5+ min`** queue time bucket should be interpreted alongside its underlying match count (`n`) before drawing operational conclusions.
```[cite: 2, 3, 4, 5, 6]

Nếu bạn muốn mình **cập nhật trực tiếp file `README.md`** với phiên bản mới này (tiếng Anh hoặc song ngữ Anh–Việt), cứ nhắn mình nhé.