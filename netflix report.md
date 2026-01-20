# Netflix Movies and TV Shows – Exploratory Data Analysis (EDA) Report

## Dataset Overview
This dataset contains information about movies and TV shows available on Netflix.

### Key Attributes
- Type (Movie / TV Show)
- Title
- Country
- Release Year
- Rating
- Duration
- Listed Genres

---

## Data Cleaning
- Column names were standardized.
- Missing values handled by ignoring or grouping as "Unknown".
- Duration was split into numeric values for analysis.
- Parsing issues were handled using Python error-handling options.

---

## Exploratory Analysis

### 1. Content Type Distribution
- Movies significantly outnumber TV Shows.
- Netflix focuses more on movie content.

### 2. Release Year Trend
- Rapid growth in content after 2015.
- Peak content additions between 2017–2020.

### 3. Ratings Analysis
- Most common ratings:
  - TV-MA
  - TV-14
  - R
- Indicates focus on mature audiences.

### 4. Country Analysis
- United States produces the most content.
- India is among the top contributors.

### 5. Duration Analysis
- Movies mostly range between 80–120 minutes.
- TV Shows typically have 1–3 seasons.

### 6. Genre Analysis
- Popular genres include:
  - Drama
  - Comedy
  - International Movies

---

## Correlation Analysis
- Numerical correlations are weak due to categorical dominance.
- Release year moderately correlates with content volume.

---

## Important Features for Prediction
- Type
- Release Year
- Rating
- Duration
- Country

---

## Key Insights
- Netflix prioritizes movies over TV shows.
- Recent years show aggressive content expansion.
- Strong focus on mature and international content.

---

## Conclusion
Netflix’s content strategy emphasizes diversity, maturity, and global reach.  
The dataset is suitable for recommendation systems and trend analysis.
