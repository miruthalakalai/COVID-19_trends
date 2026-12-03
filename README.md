# COVID-19 Trends – A Data Visualization Project

### 📌 Project Overview
COVID-19 Trends is a Tableau-based data visualization project focused on exploring COVID-19 case statistics through time-based and state-wise analysis.

The project examines daily and weekly confirmed cases, recovered cases, deceased cases, and mortality rate. Different visualizations are used to understand changes in reported case statistics and compare data across states.

### 🎯 Project Objectives
- Analyze daily changes in COVID-19 cases.
- Visualize daily new confirmed cases.
- Understand weekly confirmed case trends.
- Compare confirmed, recovered, and deceased cases across states.
- Examine mortality rate over time.
- Create calculated fields for additional analysis.

### 📊 Visualizations Created
1. **Daily Changes in COVID Cases:** Displays changes in COVID-19 case measures over time.
2. **Daily New Confirmed COVID Cases:** Bar chart showing daily new confirmed cases.
3. **Mortality Rate Over Time:** Visualizes the change in mortality rate over time.
4. **State-wise Confirmed, Recovered & Deceased:** Compares three important case measures across states.
5. **Weekly New Confirmed Cases:** Shows weekly confirmed case patterns.

### 🧮 Calculated Fields

**1. Daily Change**
```tableau
SUM([Confirmed]) - (SUM([Deceased]) + SUM([Recovered]))
```
Calculates confirmed cases after subtracting recovered and deceased cases.

**2. Morality Rate**  
The original calculated field name in the workbook is `Morality Rate`.

```tableau
SUM([Deceased]) / SUM([Confirmed]) * 100
```
Calculates deceased cases as a percentage of confirmed cases.

### 🛠️ Tools & Technologies
- Tableau
- Data Visualization
- Data Analysis
- Calculated Fields
- Bar Charts and Trend Analysis

### 🔍 Key Analysis Areas
- Daily and weekly case trends.
- State-wise case comparison.
- Confirmed, recovered, and deceased case measures.
- Mortality rate analysis.

### 💡 Key Learning Outcomes
- Analyzing time-based data.
- Creating bar charts and trend visualizations.
- Comparing multiple measures.
- Creating calculated fields in Tableau.
- Presenting public-health data in a visual format.

### Tableau Workbook
Tableau Workbook Link: https://public.tableau.com/app/profile/miruthala.m.k/viz/TableauPracticeset-MiruthalaMK/DailyNewConfirmedCOVIDCases 

### 📁 Project Files
- Tableau packaged workbook (`.twbx`)
- Project documentation (`.docx`)

### 👩‍💻 Author
**Miruthala M K**

### 🏷️ Tags
`#Tableau` `#COVID19` `#DataAnalytics` `#DataVisualization` `#PublicHealthData`
