# Game_Analytics
<h1>Project Background</h1>
Liên Quân Mobile (Arena of Valor) is a free-to-play mobile MOBA published in Vietnam by Garena. Free-to-play titles depend on a simple loop: acquire players efficiently, activate them quickly, retain them through core gameplay, and monetize a fraction of the base. As a product analyst, my objective was to diagnose where that loop leaks for a cohort of new players installed during May 2026.<br>

The analysis focuses on four key business areas:<br>
Player Overview: Understand player activity, acquisition channel distribution, session behavior, and retention performance.<br>
Player Feedback: Identify common complaints, sentiment patterns, and issues affecting player satisfaction.<br>
Player Engagement & Retention: Evaluate engagement metrics, daily active users, session frequency, and retention across player segments.<br>
Match Experience: Investigate match completion, queue time, AFK behavior, and match termination patterns.<br>

Insights and recommendations are provided on the following key areas:<br>
Category 1: Player Overview
<ul>
<li>Player activity and session behavior.</li>
<li>Match completion performance.</li>
<li>Player distribution by acquisition channel.</li>
<li>Engagement and retention performance across acquisition channels.</li>
</ul>

Category 2: Player Feedback Analysis
<ul>
<li>Overall review sentiment and rating distribution.</li>
<li>Most frequently mentioned player issues.</li>
<li>Feedback patterns across game versions.</li>
<li>Potential areas for improving player satisfaction.</li>
</ul>

Category 3: Player Engagement & Retention
<ul>
<li>D1 and D7 retention performance.</li>
<li>Retention differences across age groups.</li>
<li>Engagement by skill tier.</li>
<li>DAU trends and daily session frequency.</li>
</ul>

Category 4: Match Experience Analysis
<ul>
<li>Match completion across queue time groups.</li>
<li>AFK behavior across match statuses.</li>
<li>Match completion by game mode.</li>
<li>Match termination and app closure patterns.</li>
</ul>

<h2>Data Structure & Initial Checks</h2>
The project database consists of six tables, including five gameplay analytics tables and one player review table, with approximately 335,067 records in total.<br>

The gameplay dataset is synthetically generated for portfolio analysis, while the player review dataset is based on collected public review data. These two data sources are analyzed separately and are not linked at the individual-player level.<br>

<h1>Executive Summary</h1>
<h2>Overview of Findings</h2>
Referral players showed the highest engagement but the lowest Rolling 7-Day Retention (44.8%), suggesting an opportunity to improve long-term retention among this segment. Player feedback revealed significant dissatisfaction, with approximately 62% negative reviews and toxicity, matchmaking, and performance emerging as the most frequently mentioned issues. Match completion remained around 77%, indicating an opportunity to investigate incomplete matches and session termination patterns to improve the overall gameplay experience.<br>

<h1>Insights Deep Dive</h1>
<br>
Category 1: Player Feedback 
<ul>
<li>Sentiment is highly polarized. Of 5,000 reviews in May, 62% were negative with an average rating of 2.42 out of 5. One-star reviews account for 57.3% and five-star reviews for 28.2%, leaving very little in the middle.</li>
<li>Three issue categories dominate the feedback: toxicity (842 reviews, 16.8%), matchmaking (765, 15.3%) and performance (643, 12.9%). Matchmaking is the most damaging, with an average rating of 1.35 and 89.8% negative sentiment, followed by toxicity (1.58, 83.5%) and performance (1.93, 72.2%).</li>
<li>Common themes in matchmaking and toxicity reviews include unbalanced teams, disruptive teammates, and a reputation score system that players perceive as unfair or ineffective.</li>
<li>Feedback is concentrated on the current build. Version 1.62.1.6 generated 92.9% of reviews (about 4.6K), and the daily negative share stayed within a stable 58–66% band, so there is no sign of a post-release spike or recovery.</li>
<li>The single most-liked review (1,598 thumbs-up) reports a freezing issue in one game mode, and it accounts for 60% of all thumbs-up in the performance category. This indicates a concentrated bug rather than broad performance dissatisfaction.</li>
</ul>

Category 2: Engagement & Retention
<ul>
<li>D1 retention is 49.83% and D7 retention is 46.98%. A drop of under 3 points between D1 and D7 is unusually flat for a mobile game, so the "Returned" definition should be validated before benchmarking.</li>
<li>Experience segment is the strongest predictor of retention. D7 retention is 66.4% for Veterans, 51.0% for Regular, 46.2% for New and 34.0% for Casual players. In a logistic regression controlling for experience, rank, platform, channel and first-session length, Veterans have 2.39x the odds of returning by D7 versus New players (p < 0.001), while Casual players have 0.59x the odds (p < 0.001).</li>
<li>Rank has no independent effect on retention (p > 0.3). Raw numbers make Bronze and Silver players look weaker than Master and Diamond players by roughly 20 points, but rank and experience are highly correlated, so rank alone is a confounded view.</li>
<li>Early activation lifts D1 retention. Players who started 2 or more matches in their first session returned on D1 at 54.7% vs. 47.8% (p = 0.0006). Currently 36% of players start no match in session one. The effect on D7 is not statistically significant after controlling for experience (OR 1.14, p = 0.31), so this is a lever to A/B test rather than a proven causal driver.</li>
<li>Engagement frequency is stable. Sessions per active player fluctuate between 1.24 and 1.37 per day with no sustained trend, peaking around day 10. Average session length is 37 minutes, and Master-rank players have the longest sessions at about 55 minutes.</li>
<li>DAU growth is a cohort effect. DAU rises from 38 to 1,526 across May only because all 3,000 players installed progressively between May 1 and May 30. Weekly install cohorts show stable quality, with D1 between 47.6% and 50.9% and D7 between 44.3% and 48.9%.</li>
<li>Players aged 18–24 are the largest age group and show the highest D7 at 47.47%, but differences between age bands are small, so age is a weak segmentation variable.</li>
</ul>

Category 3: Match Experience
<ul>
<li>Match completion is 77.4%. The rest splits into 17.2% abandoned and 5.4% disconnected. The largest single cause is session end before match completion at 13.27% of all matches, which accounts for about 59% of unfinished matches.</li>
<li>Matchmaking speed is not a driver. Average queue time is 31 seconds and 93% of matches start within one minute. Completion rate stays around 76–77% across queue-time buckets.</li>
<li>Latency has a limited effect. Completion is 77.5% for players under 40 ms and 76.6% for those between 100 and 150 ms, while disconnect rate only moves from 5.0% to 6.0%.</li>
<li>Game mode barely changes completion. AI matches complete at 78.2% (3,155 of 4,037 matches) vs. 77.47% for Ranked, the most-played mode. The gap is under one point.</li>
<li>New players are the exception, and they quit even against AI. New players complete only 61.8% of matches, and abandon around 38% in every mode (AI 38.0%, Ranked 38.1%, Casual 38.6%). Because bots cannot be toxic, this weakens the hypothesis that teammate behavior drives early abandonment and points to onboarding friction instead, such as match length, controls complexity or app exits mid-match.</li>
<li>Pre-match drop-off is also concentrated in new players. Overall, 33.8% of sessions contain no match and 8.9% end in a queue abandon. For New players these rise to 50.0% and 13.2%.</li>
<li>Balance and AFK are not issues. Win rate by hero role stays within 50.0–52.4%, and AFK time is nearly identical across completed, abandoned and disconnected matches (about 4.81 seconds).</li>
</ul>
