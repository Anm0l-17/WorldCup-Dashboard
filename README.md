# WorldCup-Dashboard
# 🌍 World Cup 2026 Interactive Analytics Dashboard

**Real-time performance analytics dashboard** for 16 national teams competing in the FIFA World Cup 2026. Track player statistics, identify trends, and visualize competitive advantages using advanced data visualization.

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Data](https://img.shields.io/badge/Players-311-brightgreen)
![Teams](https://img.shields.io/badge/Teams-16-blue)
![Tools](https://img.shields.io/badge/Tools-Tableau%20%7C%20Python%20%7C%20PostgreSQL-orange)

---

## 🎯 Project Overview

This portfolio project demonstrates **end-to-end data analytics:** from raw data collection and cleaning to interactive business intelligence dashboards. It simulates a real-world scenario where you're tasked with building analytics for a major sporting event.

### What You'll See
✅ **Interactive Dashboards** — Filter by team, position, player performance metrics  
✅ **Trend Analysis** — Goals, xG (expected goals), assists, defensive stats  
✅ **Player Comparisons** — Compare players across teams and positions  
✅ **Team Performance Heatmaps** — Visual representation of squad strength  
✅ **Live Data Updates** — Dashboard refreshes as new player data is collected  

### Real-World Skills Demonstrated
- 📊 **Data Collection** — Web scraping & API integration
- 🧹 **Data Cleaning** — Handling messy, inconsistent data
- 🔍 **EDA (Exploratory Data Analysis)** — Finding patterns & anomalies
- 📈 **Data Visualization** — Designing intuitive, interactive dashboards
- 🗄️ **Database Management** — Structuring & maintaining data pipelines
- 🐍 **Python Automation** — Scripting data workflows

---

## 📊 Dashboard Features

### 1️⃣ Player Performance Overview
- **Metrics:** Goals, Assists, xG, Pass Accuracy, Tackles, Interceptions, Clean Sheets
- **Filters:** Team, Position, Nationality, Age Range, Minutes Played
- **Visualizations:** Scatter plots (xG vs Goals), bar charts, KPI cards

### 2️⃣ Team Strength Analysis
- **Offensive Power:** Avg goals/90, xG/game, assist rate
- **Defensive Solidity:** Goals against, xGA (expected goals against), tackles/game
- **Formation Heatmaps:** Visual representation of team tactical structure
- **Comparative Rankings:** Team stats ranked across 8+ metrics

### 3️⃣ Position-Specific Deep Dives

**Goalkeepers (GK)**
- Save %, xGOT (expected goals on target), Catches/Punches, Distribution Accuracy

**Defenders (DEF)**
- Tackle Success %, Interceptions, Clearances, Pass Accuracy, Aerial Win %

**Midfielders (MID)**
- Passes Completed, Pass Accuracy, Tackles, Interceptions, Assists, Key Passes

**Attackers (ATK)**
- Goals, xG, Assists, Shots on Target, Dribbles Completed, Key Passes

### 4️⃣ Trend Identification
- **Form Tracker** — Goals/assists over recent matches
- **Injury Impact** — Performance before/after key player absences
- **Head-to-Head** — Player/team matchup predictions based on historical data

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Data Collection** | Python, BeautifulSoup, Requests, Selenium | Scraping player stats from FotMob, SofaScore |
| **Data Processing** | Python (Pandas, NumPy) | Cleaning, transforming, aggregating data |
| **Database** | PostgreSQL | Persistent storage, structured queries |
| **BI/Visualization** | Tableau Public | Interactive dashboards & reporting |
| **Orchestration** | Python Scripts, Cron Jobs | Automated data refresh & pipeline |
| **Storage** | CSV, Google Sheets | Intermediate data staging |

---

## 📁 Project Structure

```
world-cup-2026-dashboard/
├── data/
│   ├── raw/
│   │   ├── gk_profiles.csv          # Goalkeeper data (37 rows)
│   │   ├── def_profiles.csv         # Defender data (in progress)
│   │   ├── mid_profiles.csv         # Midfielder data
│   │   └── atk_profiles.csv         # Attacker data
│   ├── processed/
│   │   └── world_cup_2026_clean.csv # Cleaned, merged dataset
│   └── team_rosters/
│       └── teams_16.csv             # Squad rosters for all teams
├── scripts/
│   ├── scraper.py                   # Web scraping logic (FotMob, SofaScore)
│   ├── data_cleaning.py             # Cleaning & validation
│   ├── data_pipeline.py             # ETL orchestration
│   └── database.py                  # PostgreSQL interactions
├── sql/
│   ├── schema.sql                   # Database schema
│   ├── queries.sql                  # Analytical queries
│   └── indexes.sql                  # Performance optimization
├── tableau/
│   ├── dashboard_1_overview.twbx    # Main overview dashboard
│   ├── dashboard_2_teams.twbx       # Team performance comparison
│   ├── dashboard_3_positions.twbx   # Position-specific analysis
│   └── data_source.tds              # Tableau data source (PostgreSQL)
├── docs/
│   ├── DATA_DICTIONARY.md           # Column definitions & metrics
│   ├── METRICS.md                   # How each stat is calculated
│   └── DATA_SOURCES.md              # Where data comes from
├── requirements.txt                 # Python dependencies
├── config.yaml                      # Database & API configs
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.9+
- PostgreSQL 12+
- Tableau Public (free) or Tableau Desktop
- Git

### Installation

```bash
# Clone repository
git clone https://github.com/Anm0l-17/world-cup-2026-dashboard.git
cd world-cup-2026-dashboard

# Create virtual environment
python -m venv venv
source venv/bin/activate  # macOS/Linux
# OR
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Configure database
cp config.yaml.example config.yaml
# Edit config.yaml with your PostgreSQL credentials

# Initialize database
psql -U postgres -f sql/schema.sql -d world_cup_2026

# Run data collection
python scripts/data_pipeline.py --collect gk def mid atk

# Verify data
python scripts/data_cleaning.py --validate
```

### Access Dashboard
1. Open Tableau Public: https://public.tableau.com
2. Import `tableau/dashboard_1_overview.twbx`
3. Connect to PostgreSQL data source
4. Interact with visualizations

---

## 📊 Data Collection Progress

| Position | Players | Status | Last Updated |
|----------|---------|--------|--------------|
| 🧤 Goalkeeper (GK) | 37/~48 | ✅ Complete batch 1 | June 24, 2026 |
| 🛡️ Defender (DEF) | 0/~120 | ⏳ In progress | — |
| 🎮 Midfielder (MID) | 0/~100 | 📋 Queued | — |
| ⚽ Attacker (ATK) | 0/~43 | 📋 Queued | — |
| **TOTAL** | **37/311** | **12% complete** | — |

### Data Quality Notes
- ⚠️ **Tournament vs League Stats:** Active tournament players' FotMob profiles show small World Cup samples. These are flagged & require manual review.
- ✅ **Deduplication:** Removed duplicate records (players appearing in multiple team lists)
- 🔄 **Standardization:** Normalized position names, stat column names across sources

---

## 🔍 Key Metrics & Calculations

### Offensive Metrics
| Metric | Definition | Example |
|--------|-----------|---------|
| **xG** | Expected Goals (quality of chances created) | 8.5 xG over 10 games |
| **Goals/90** | Goals per 90 minutes (normalized for playtime) | 0.85 goals/90 min |
| **Assist Rate** | Assists per 90 minutes | 0.12 assists/90 |
| **Key Passes** | Passes that directly lead to a shot | 45 key passes in season |

### Defensive Metrics
| Metric | Definition | Example |
|--------|-----------|---------|
| **xGA** | Expected Goals Against (quality of defending) | 6.2 xGA over 10 games |
| **Clean Sheets** | Games with 0 goals conceded | 4 clean sheets |
| **Tackle Success %** | Percentage of attempted tackles won | 72% tackle success |
| **Interceptions** | Successful defensive actions | 23 interceptions |

### Goalkeeper Metrics
| Metric | Definition | Example |
|--------|-----------|---------|
| **Save %** | Percentage of shots saved | 78% save rate |
| **xGOT** | Expected Goals on Target faced | 9.2 xGOT |
| **Crosses Stopped %** | Percentage of dangerous crosses dealt with | 68% |
| **Distribution Accuracy** | Pass accuracy on distribution | 82% accuracy |

---

## 🐍 Python Workflow Example

```python
# 1. Collect data from FotMob
from scripts.scraper import FotMobScraper

scraper = FotMobScraper()
players = scraper.get_team_squad(team_id='france')
stats = scraper.get_player_stats(player_id='kylian_mbappe')

# 2. Clean & validate
from scripts.data_cleaning import DataCleaner

cleaner = DataCleaner()
clean_data = cleaner.clean_stats(stats)
clean_data = cleaner.remove_duplicates(clean_data)
cleaner.validate(clean_data)

# 3. Load to database
from scripts.database import Database

db = Database(config='config.yaml')
db.insert_players(clean_data)
db.create_indexes()

# 4. Query for visualization
results = db.query("""
    SELECT player_name, position, goals, xg, assist_rate
    FROM players
    WHERE team = 'France'
    ORDER BY goals DESC
""")

# 5. Export to CSV for Tableau
results.to_csv('data/processed/france_players.csv', index=False)
```

---

## 📈 SQL Queries for Insights

```sql
-- Top 10 goal scorers
SELECT player_name, team, goals, games_played, (goals::float/games_played) AS goals_per_game
FROM players
WHERE position = 'ATK'
ORDER BY goals DESC
LIMIT 10;

-- Teams ranked by offensive power
SELECT team, AVG(xg) AS avg_xg, SUM(goals) AS total_goals, COUNT(*) AS squad_size
FROM players
GROUP BY team
ORDER BY avg_xg DESC;

-- Goalkeepers with best save percentage
SELECT player_name, team, save_percentage, xgot, games_played
FROM players
WHERE position = 'GK'
ORDER BY save_percentage DESC;
```

---

## 🎓 Learning Outcomes

By exploring this project, you'll learn:

✅ **Data Collection Strategies**
- Web scraping best practices (respecting robots.txt, rate limiting)
- Handling inconsistent data from multiple sources
- Data validation & quality checks

✅ **Data Cleaning Techniques**
- Dealing with missing values
- Outlier detection & handling
- Data standardization & normalization

✅ **EDA & Analysis**
- Statistical summaries & distributions
- Correlation analysis
- Identifying patterns & anomalies

✅ **Tableau Visualization**
- Dashboard design principles
- Interactive filters & drill-downs
- Telling stories with data

✅ **Database Management**
- Schema design for analytics
- Query optimization
- Indexing strategies

---

## 🔗 Live Dashboards

📊 **[Main Dashboard (Tableau Public)]** — Coming soon (once data collection complete)

---

## 🤝 Contributing

Want to help? Great! You can:

- 🔗 Add more data sources (ESPN, Opta, StatsBomb)
- 📊 Create new visualizations
- 🧹 Improve data cleaning logic
- 📝 Expand documentation
- 🐛 Report bugs & suggest features

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📚 Documentation

- **[DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md)** — What each column means
- **[METRICS.md](docs/METRICS.md)** — How stats are calculated
- **[DATA_SOURCES.md](docs/DATA_SOURCES.md)** — Where data comes from
- **[TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** — Common issues & fixes

---

## 📞 Contact & Feedback

- **Questions?** [GitHub Discussions](https://github.com/Anm0l-17/world-cup-2026-dashboard/discussions)
- **Found a bug?** [GitHub Issues](https://github.com/Anm0l-17/world-cup-2026-dashboard/issues)
- **Email:** Anmolkumar.cs24@bmsce.ac.in

---

## 📄 License

MIT License — Feel free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---

## 🎯 Future Roadmap

- [ ] Real-time data updates (live match integration)
- [ ] Predictive models (goal probability, match outcome)
- [ ] Advanced statistical analysis (t-tests, correlation matrices)
- [ ] Mobile-friendly Tableau views
- [ ] API endpoint for data queries
- [ ] Machine Learning player recommendations

---

**Made with ⚽ & 📊 for World Cup 2026 Analytics**

*Data tells stories. This dashboard tells the story of 16 nations competing for glory.*

---

**Last Updated:** June 2026 | **Status:** Data Collection in Progress | **Maintainer:** Anmol Kumar
