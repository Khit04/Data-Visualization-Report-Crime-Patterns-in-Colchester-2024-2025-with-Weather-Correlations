## Khit Si Thu
## Date: 14 July 2025


# Project Title
Data Visualization Report: Crime Patterns in Colchester (2024–2025) with Weather Correlations

---

# 🔍 Overview
This project explores street-level crime patterns in Colchester, UK (2024–2025) and examines how weather conditions influence crime frequency. The analysis focuses on temporal trends, spatial distribution, and crime categories using R and its packages.

---

# 📁 Datasets Used
- **crime2024-25.csv** – Street-level crime data  
- **temp2023-24.csv** – Daily weather data  
- **temp2024-25.csv** – Daily weather data  

---

# 🛠️ Methods & Tools
- Data cleaning and preprocessing in **R**
- Monthly aggregation of climate data
- Data merging by month
- Exploratory data analysis and visualization

**Libraries used:**

- **dplyr** – Data manipulation and transformation (filtering, grouping, summarising)
- **ggplot2** – Static data visualisation using the Grammar of Graphics
- **leaflet** – Interactive maps for spatial crime visualisation
- **plotly** – Interactive charts and plots
- **corrplot** – Visualisation of correlation matrices
- **lubridate** – Handling and manipulating date and time data
- **zoo** – Working with time-series and rolling statistics
- **GGally** – Extended `ggplot2` features, including pairwise plots

---

# 📈 Key Findings
- 🚨 Violent crime is the most frequent and concentrated in urban areas  
- 🌡️ Warmer temperatures (11–15°C) are associated with higher crime rates  
- 🌧️ Light rainfall (1–2.5 mm) does not significantly deter crime  
- 🌬️ Higher wind speeds are linked to lower crime frequency  
- ☀️ Sunshine and visibility show weak positive relationships with crime  

---

# Conclusion
Weather factors especially temperature and precipitation—show meaningful relationships with crime patterns in Colchester. However, the use of monthly aggregated data limits detail. Future studies using daily-level data could provide deeper insights.

This project demonstrates how data visualization can reveal environmental influences on crime patterns.
