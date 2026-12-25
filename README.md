
# *🏏 📊 IPL Data Analysis (2008–2025) — Power BI Dashboard*

> ⚡ **End-to-end Power BI analytics project** covering **17+ seasons** of the Indian Premier League (2008–2025), featuring dynamic team & player visuals, season KPIs, award trackers (Orange & Purple Cap), boundary leaders, and a season-wise Points Table.

👤 **Author:** Dhanya Nagaraj (`1RVU22BSC026`)  


---

## ✨ Key Highlights & Features

* 🔄 **End-to-End BI Workflow:** Data import, Power Query cleaning & shaping, relational modeling, DAX measures, and interactive report design.
* 🏆 **Primary Season Insights:** Season Winner & Runner-Up with dynamic team logos, 🧡 **Orange Cap** (runs, team, player image), and 💜 **Purple Cap** (wickets, team, player image).
* 📊 **Secondary Season KPIs:** Total matches, participating teams, venues used, total fours, total sixes, centuries, and half-centuries.
* 🎯 **Player Leaderboards:** Most fours and most sixes in a selected season (with team & player image).
* 📋 **Dynamic Points Table:** Matches played, won, lost, ties, no results, team logos, and points calculated under IPL rules: **`Total Points = (Wins × 2) + (Ties × 1) + (No Results × 1)`**
* 🧭 **Interactive UX:** Slicers, drillthrough pages for team/player deep-dives, bookmark navigation, and tooltips.

---

## 🗄️ Data Model & Schema

The Power BI model connects **four core tables** 🔗:

*  🛡️ **`teams_data`** — Team metadata & branding (`team_id`, `team_name`, `team_name_short`, `image_url`).
* 🧑‍🏏 **`players-data-updated`** — Player profiles & imagery (`player_id`, `player_name`, `player_full_name`, `player_name2`, `player_image`, `bat_style`, `bowl_style`, `field_pos`).
* 📅 **`ipl_matches_data`** — Match metadata (season, venue, teams, toss, winner, result, player of the match) plus report-level DAX measures.
* ⚾ **`ball_by_ball_data`** — Delivery-level records (`match_id`, `season_id`, `innings`, `over_number`, `ball_number`, `batter`, `bowler`, `batter_runs`, `extras`, `total_runs`, `is_wicket`, `wicket_kind`, `player_out`, `team_batting`, `team_bowling`).

> 📌 **Note on Schema Consistency:** The current Power BI fields use `batter`, `bowler`, `batter_runs`, and `season` / `season_id` rather than the earlier draft dictionary names (`batsman_id`, `bowler_id`, `is_four`, `is_six`, `season_year`).

---

## 🧮 DAX Measures Overview

Key calculated measures implemented in the model:

* 🏆 **Season Outcomes:** `Season Winner`, `SeasonWinnerLogo`, `Runner Up`, `RunnerUpLogo`
* 🧢 **Caps & Awards:** `Orange Player`, `Orange Cap Runs`, `Orange Cap Team`, `Orange Cap Image`, `Purple Player`, `Purple Cap Wicket`, `Purple Cap Team`, `Purple Cap Image` *(check for the `Puple Cap Image` typo in the fields pane)*
* 💥 **Boundaries & Milestones:** `Total 4's`, `Total 6's`, `Four's Player`, `Four's Team`, `Four's Player Image`, `Six's Player`, `Six's Team`, `Six's Player Image`, `Centuries`, `Half Centuries`
* 📈 **Match & Points Table Metrics:** `Total Matches`, `Total Teams`, `Total Venue`, `Matches Played`, `Matches Won`, `Matches Lost`, `Tie Played`, `No Result Played`, `Total Points`



<img width="684" height="342" alt="Screenshot 2026-12-25 010132" src="https://github.com/user-attachments/assets/73155da4-c4a1-4238-80fe-3b0e0f6e1c90" />
