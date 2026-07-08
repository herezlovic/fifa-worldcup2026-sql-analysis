# Block 1: Basic Selection & Exploration

## ❓ Query 1: Inspect the full structure

**Goal:** Grab a quick snapshot of every column available in the table for the first 10 rows.

```sql
SELECT * 
FROM default.fifa_player_performance 
LIMIT 10;
```

**Insight:**
Successfully verified the table contains biographical columns (`player_name`, `team`, `position`) along with physical metrics like `height_cm` and `weight_kg`.

---

## ❓ Query 2: Column Selection

**Goal:** Practice selecting specific biographical features instead of pulling the whole dataset.

```sql
SELECT player_name, team, position 
FROM default.fifa_player_performance;
```

**Insight:**
Demonstrates the ability to select only relevant columns for targeted analysis, reducing data transfer and improving query performance.

---

## ❓ Query 3: Find all unique nationalities

**Goal:** Identify the distinct national teams represented in the dataset.

```sql
SELECT DISTINCT nationality 
FROM default.fifa_player_performance;
```

**Insight:**
Use `DISTINCT` to eliminate duplicate values and discover the breadth of team representation in the tournament.

---

## ❓ Query 4: Get a list of all distinct tactical positions

**Goal:** List every unique tactical position available in the dataset.

```sql
SELECT DISTINCT position 
FROM default.fifa_player_performance;
```

**Insight:**
Understanding available position categories helps structure downstream grouping and filtering logic.

---

## ❓ Query 5: Display the name, jersey number, and team of all players

**Goal:** Select specific player identifiers and their team affiliation.

```sql
SELECT player_name, jersey_number, team 
FROM default.fifa_player_performance;
```

**Insight:**
Combining name, jersey number, and team creates a unique player profile, useful for identifying individual records across the dataset.

---

## 📊 Key Takeaways

✅ Learned basic `SELECT` syntax and column selection
✅ Practiced using `LIMIT` to control result set size
✅ Used `DISTINCT` to identify unique values
✅ Explored the structure and breadth of the FIFA dataset
