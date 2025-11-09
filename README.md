# 🩰 Dancing with the Stars – Judge Scoring Analysis (Seasons 31–34)

**Author:** Avi Maslow  
**Project Type:** Data Analysis | Visualization | Regression Modeling  
**Tools:** Python, Pandas, Matplotlib, Seaborn, StatsModels, Google Colab

---

##  Overview

This project explores the **judging behavior and scoring consistency** across multiple seasons of *Dancing with the Stars* (DWTS), focusing especially on **Season 34 (Episodes 1–8)**.  
It uses data directly pulled from a shared Google Sheet containing individual scores from the three core judges:

- **Carrie Ann Inaba**  
- **Derek Hough**  
- **Bruno Tonioli**

By combining data visualization and regression modeling, the analysis investigates:
- How similarly the judges score contestants.  
- Which judges are more lenient or stricter.  
- Whether Season 34 shows any noticeable shift in scoring style.  

---

## Key Insights

| Aspect | Finding |
|--------|----------|
| **Judge Alignment (R² ≈ 0.88)** | The judges’ scores are highly correlated, moving almost in sync across performances. |
| **Carrie Ann’s Role** | Serves as the *technical anchor*—her scores are slightly lower and more consistent, emphasizing form and technique. |
| **Derek vs Bruno** | Derek’s scores align tightly with Carrie Ann’s; Bruno’s show a small expressive bias (slightly higher averages). |
| **Season 34 Trend** | Minor score inflation (~+0.1 per week) as contestants improve, but no significant deviation from long-term judging norms. |

---

## Methods Used

- **Data Import & Cleaning**  
  - Pulled live CSV from Google Sheets via public export link  
  - Converted numeric columns and filtered Season 34 to Episodes 1–8  

- **Descriptive Analysis**  
  - Computed mean, range, and variability per judge  
  - Built correlation matrices and seasonal averages  

- **Visualization**  
  - Histograms of scoring distributions  
  - Correlation heatmaps  
  - Weekly trend lines and bar comparisons  

- **Regression Modeling**  
  - Linear regressions between judges (e.g., Bruno ~ Carrie Ann + Derek)  
  - Multiple regression predicting Carrie Ann from Derek + Bruno  
  - Residual analysis by season to detect bias shifts  

---

## Example Visuals

**Judge Score Correlation Heatmap**  
Shows strong agreement across all three judges (darker = higher correlation).

**Residual Boxplot (Carrie Ann)**  
Illustrates how much stricter or more generous she is compared to model predictions per season.

---

## 📂 Repository Structure

