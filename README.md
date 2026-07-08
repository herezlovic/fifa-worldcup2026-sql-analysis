# fifa-worldcup2026-sql-analysis

🚀 A step-by-step SQL analytics journey processing the FIFA World Cup 2026 Player Performance Dataset using Amazon Athena. Features 100 progressive queries ranging from data exploration to advanced window functions.

---

# ⚽ FIFA World Cup 2026: 100-Query SQL Analytics Journey

Welcome to my SQL practice and data exploration repository! This project documents a structured, step-by-step roadmap designed to master complex data querying using **Amazon Athena (Presto/Trino SQL dialect)**. 

The analysis is performed on the match-by-match [FIFA World Cup 2026 Player Performance Dataset](https://www.kaggle.com/datasets/rauffauzanrambe/fifa-world-cup-2026-player-performance-dataset), which captures tactical, biographical, and physical metrics of tournament athletes.

## 📋 Project Architecture
The curriculum is organized into **20 thematic blocks (5 queries each)** that systematically scale from core foundational syntax to advanced data engineering and analytics patterns:

1. **Phase 1: Foundations (Blocks 1-5)** — Data exploration, precise filtering (`WHERE`, logical operators), text matching (`LIKE`), and sorting workflows.
2. **Phase 2: Aggregations & Grouping (Blocks 6-10)** — Metric summarization, data segmentation (`GROUP BY`), and post-aggregation filtering (`HAVING`).
3. **Phase 3: Intermediate Analytics (Blocks 11-15)** — String manipulation, mathematical transformations (such as computing BMIs), conditional masking (`CASE WHEN`), and nested/correlated subqueries.
4. **Phase 4: Advanced SQL (Blocks 16-20)** — Common Table Expressions (CTEs), window functions (`ROW_NUMBER`, `RANK`, running averages), and duplicate tracking profiles.

## ⚙️ Tech Stack & Environment
* **Query Engine:** Amazon Athena (AWS Data Catalog)
* **Storage Layer:** Amazon S3
* **SQL Dialect:** Presto / ANSI SQL
* **Data Source:** [Kaggle FIFA 2026 Performance Logs](https://www.kaggle.com/datasets/rauffauzanrambe/fifa-world-cup-2026-player-performance-dataset)

## 📈 Key Insights Uncovered So Far...
* **Physical Outliers:** Isolated teams like England and Chile as holding the tallest overall average squad profiles (>183 cm).
* **Granular Tracking:** Crafted precise multi-conditional filtering scripts to profile unique match logs for tactical positions across specific squads (e.g., Cape Verde and Turkey).

---

## 🛠️ Completed Queries Log

### Phase 1: Foundations

#### Block 1: Basic Selection & Exploration
* **Query 1:** Inspect full structure (`SELECT *`)
* **Query 2:** Target specific columns (`player_name`, `team`, `position`)
* **Query 3:** Find unique nationalities (`DISTINCT`)
* **Query 4:** Identify unique tactical positions
* **Query 5:** Basic mapping profile (`player_name`, `jersey_number`, `team`)

#### Block 2: Filtering with Basic Conditions
* **Query 6:** Filter by exact text role (`position = 'Goalkeeper'`)
* **Query 7:** Filter by exact numeric value (`age = 20`)
* **Query 8:** Filter by specific team country (`team = 'Turkey'`)
* **Query 9:** Filter using numeric greater than (`height_cm > 190`)
* **Query 10:** Filter using numeric less than (`weight_kg < 70`)

#### Block 3: Combining Conditions
* **Query 11:** High-precision dual filter (`AND`)
* **Query 12:** Matching multiple distinct options (`OR`)
* **Query 13:** Mixing strings and ranges
* **Query 14:** Explicit logical exclusion (`NOT`)
* **Query 15:** Triple-conditional logic chains

#### Block 4: Sorting Results
* **Query 16:** Sorting numbers ascending (`ORDER BY age ASC`)
* **Query 17:** Sorting numbers descending (`ORDER BY height_cm DESC`)
* **Query 18:** Sorting text strings alphabetically (`ORDER BY player_name ASC`)
* **Query 19:** Multi-column tiered sorting combinations
* **Query 20:** Top-N record filtering with boundary constraints (`LIMIT 10`)

#### Block 5: Special Operators
* **Query 21:** Text wildcard string searches (`LIKE 'M%'`)
* **Query 22:** Clean numeric range selections (`BETWEEN`)
* **Query 23:** Matching elements inside defined sets (`IN`)
* **Query 24:** Deep substring inclusions (`LIKE '%Gavi%'`)
* **Query 25:** Checking for incomplete log fields (`IS NULL`)

### Phase 2: Aggregations & Grouping

#### Block 6: Basic Aggregations
* **Query 26:** Total record evaluation count (`COUNT(*)`)
* **Query 27:** Global tournament metrics average (`AVG(age)`)
* **Query 28:** Finding database extremes (`MIN` / `MAX` height)
* **Query 29:** Calculating volumetric weights (`SUM`)
* **Query 30:** Tracking down isolated high ceiling benchmarks

#### Block 7: Basic Grouping
* **Query 31:** Record counting distribution per team country
* **Query 32:** Average age profiles across tactical slots
* **Query 33:** Average physical tracking by dominant preferred foot
* **Query 34:** Unique individual player entry counts
* **Query 35:** Maximum longevity markers grouped by squad

#### Block 8: Filtering Groups
* **Query 36:** Filtering aggregate counts (`HAVING COUNT(*) > 30`)
* **Query 37:** Positional filtering on collective averages
* **Query 38:** Tracking exact duplication profiles via value frequencies
* **Query 39:** Squad physical grouping benchmarks (`HAVING AVG(height_cm) > 180`)
* **Query 40:** Multi-tiered post-aggregation threshold filters
