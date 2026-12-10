# 🍽️ Restaurant Health Inspection Analysis  (Power BI/EXCEL)

An interactive Power BI dashboard that analyzes restaurant food-safety inspections across New York City boroughs, cuisines, violation types and years. It answers four business questions and ends with recommendations on where the city should focus inspections, policies and education.

---

## 📑 Table of Contents

- [Project Workflow](#-project-workflow)
- [Business Questions](#-business-questions)
- [Dashboard Pages](#-dashboard-pages)
  - [1. Home (Dashboard Menu)](#1-home-dashboard-menu)
  - [2. Overall Insights](#2-overall-insights)
  - [3. Violation Analysis](#3-violation-analysis)
  - [4. Cuisine Analysis](#4-cuisine-analysis)
  - [5. Geographic & Time Trends](#5-geographic--time-trends)
- [Recommendations](#-recommendations)
- [Tools Used](#-tools-used)
- [Repository Contents](#-repository-contents)

---

## ⚙️ Project Workflow

To improve processing power and shorten refresh/load time, the data preparation was split between two tools:

1. **Excel – Power Query (first stage):** I performed the initial cleaning and transformation steps in Excel's Power Query so the heavy, repetitive work was done once up front.
2. **Power BI – Power Query (second stage):** I continued the remaining transformation steps in Power BI, then built the data model, measures and visuals.

Splitting the Power Query steps this way reduced the amount of processing Power BI had to do on load and made the whole pipeline faster.

---

## ❓ Business Questions

| # | Question |
|---|----------|
| 1 | Which violations are most common, and where do they occur most frequently? |
| 2 | Which cuisines and neighbourhoods have the lowest food safety performance? |
| 3 | How do restaurant grades and violations vary across boroughs and over time? |
| 4 | Where should the city focus inspections, policies, or education to improve food safety? |

---

## 📊 Dashboard Pages

### 1. Home (Dashboard Menu)

![Home](Home.png)

**Purpose:** The landing page and navigation hub. It has buttons that jump to each analysis page (Overall Insights, Violation Analysis, Cuisine Analysis, Geographic & Time Trends). Every other page has a back arrow button that returns here.

> 💡 In Power BI Desktop, press **Ctrl + Right mouse click** on a button to use it.

---

### 2. Overall Insights

![Overall Insights](Overall_Insights.png)

**Purpose:** A high-level overview of the inspection data: where inspections happen, how grades are distributed and which inspection types are most common.

**Visuals:**
- **Which borough has the most inspections?**
- **What is the distribution of the grades?**
- **What is the most common inspection type?**

**Analysis results:**
- **Manhattan** has the most inspections (**34.7K**), followed by **Brooklyn** (23.8K), **Queens** (21.3K), **Bronx** (8.3K) and **Staten Island** (3.3K).
- Most records are **Not Graded** (**148K**), followed by grade **A** (**96K**). Grades B (18K), C (12K), N (8K), Z (7K) and P (1K) are much less frequent.
- The most common inspection type is **Cycle Inspection / Initial Inspection** (**152K**), followed by Cycle Inspection / Re-inspection (59K) and Pre-permit (Operational) / Initial Inspection (38K).

---

### 3. Violation Analysis

![Violation Analysis](Violation_Analysis.png)

**Purpose:** Identifies which violations occur most often and how serious they are. A **BORO slicer** at the top lets you break every visual down by borough.

**Visuals:**
- **Top 10 most frequent violations**
- **Critical vs. non-critical violations**
- **Which neighborhoods have the highest rate of critical violations?**

**Analysis results:**
- The three most common violations are:
  1. **Non-food surface unclean/poorly maintained** (36K)
  2. **Facility not vermin-proof** (24K)
  3. **Food contact surface not sanitized** (19K)
- Using the borough slicer, these violations occur most frequently in **Manhattan**.
- **54%** of violations are **critical** and **46%** are non-critical.
- The critical-violation rate is highest in **Staten Island, Queens and Brooklyn (0.55)**, ahead of Manhattan and the Bronx (0.53).

---

### 4. Cuisine Analysis

![Cuisine Analysis](Cuisine_Analysis.png)

**Purpose:** Shows how food-safety performance differs by cuisine type.

**Visuals:**
- **Which cuisine gets better grades?** (stacked bar of grades per cuisine)
- **Top 5 cuisines with the lowest average scores**
- **Top 10 cuisines with the highest proportion of "Critical" violations**

**Analysis results:**
- **American** has by far the most graded inspections, followed by Chinese, Coffee/Tea and Pizza; most cuisines receive predominantly **A** grades.
- **Bangladeshi** and **African** cuisines have the highest average inspection scores of the group (**29.84** and **24.94**), followed by Pakistani, Filipino and Indian. In NYC inspections a higher score means more violation points, so these are the weakest performers.
- **Chinese**, **Japanese** and **Italian** have the highest proportion of critical violations (all above ~0.55).

---

### 5. Geographic & Time Trends

![Geographic & Time Trends](Geographic_&_Time_Trends.png)

**Purpose:** Compares boroughs and tracks whether food-safety performance is improving or getting worse over the years.

**Visuals:**
- **Restaurant Grades Across Boroughs** (100% stacked bar)
- **Borough × Year heatmap matrix** of the average inspection score
- **Does violations improve or worsen over time?** (line chart with trend line)

**Analysis results:**
- Grade **A** is the majority in every borough, which is a good sign. However, the **Bronx** has the highest share of **B** grades (**9.95%**) and **Queens** has the highest share of **C** grades (**4.47%**).
- The heatmap shows the average inspection score rising in every borough over time. In 2025, **Queens** has the highest value (**21.30**), with Brooklyn, Manhattan, Bronx and Staten Island all between about 18.5 and 19.
- The trend line is upward: the average inspection score reached **19.40** in 2025, so **violations have worsened over time**, with a noticeable spike around 2020.

---

## ✅ Recommendations

Based on the results above, the city should focus on:

**🔍 Inspections – prioritize high-volume, high-risk corridors**
Concentrate inspector capacity in **Manhattan** (34,676 inspections) and **Brooklyn** (23,811 inspections), which together account for over **64%** of citywide inspection volume. Within those boroughs, and in outer-borough commercial hubs such as Flushing, Jamaica and the South Bronx, run unannounced follow-up sweeps in ZIP codes with both a high average inspection score and a high critical-violation rate.

**📜 Policies – standardize high-point critical-violation triggers**
Where a single critical failure (for example unsafe hot/cold holding temperatures or cross-contamination) pushes an inspection above 13 points, require a targeted **30-day spot check** on that critical control point instead of waiting for the full annual cycle.

**🎓 Education – consultative "pre-grade" walk-throughs for new operators**
Offer optional, non-punitive mock inspections to first-time restaurant owners, especially in neighborhoods with persistently elevated scores, so they can fix critical layout and food-storage gaps *before* their first graded DOHMH visit.

---

## 🛠️ Tools Used

- **Microsoft Excel** – Power Query (initial data cleaning and transformation)
- **Microsoft Power BI** – Power Query, data modeling, DAX measures and report design

---

## 📁 Repository Contents

```
├── Project_Dashboard.pbix     # Power BI report file
├── Project_Q_and_A.pdf        # Questions and written answers
├── images/                    # Dashboard screenshots used in this README
│   ├── home.png
│   ├── overall-insights.png
│   ├── violation-analysis.png
│   ├── cuisine-analysis.png
│   └── geographic-time-trends.png
└── README.md
```
