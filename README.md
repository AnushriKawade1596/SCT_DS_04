# SCT_DS_04 — Traffic Accident Data Analysis

## Objective
The objective of this project is to analyze traffic accident data to identify patterns related to:
- Time of day
- Weather conditions
- Road-related contributing factors
- Geographic accident hotspots

The analysis focuses on exploratory data analysis (EDA) and visualization, not prediction.

---

## Dataset
- **Source:** US Accidents Dataset (Kaggle)
- **Description:** Real-world traffic accident records containing temporal, weather, road, and location information.
- **Key Columns Used:**
  - Start_Time
  - Severity
  - Weather_Condition
  - Visibility(mi)
  - Traffic_Signal
  - Junction
  - Crossing
  - Start_Lat
  - Start_Lng

---

## Project Workflow
1. Loaded and inspected the accident dataset
2. Selected only task-relevant columns to reduce noise
3. Converted time data and extracted hour of day
4. Analyzed accident patterns by time of day
5. Analyzed accidents under different weather conditions
6. Visualized geographic accident hotspots using latitude and longitude
7. Examined road-related contributing factors such as traffic signals, junctions, and crossings
8. Interpreted results using data-driven reasoning

---

## Key Insights
- Accidents peak during morning and evening commuting hours
- Most accidents occur under clear or fair weather conditions, likely due to higher traffic exposure
- Accident locations show strong geographic clustering, indicating hotspots in high-traffic regions
- A majority of accidents occur away from traffic signals, junctions, and crossings, suggesting accidents are distributed across regular road segments as well

---

## Visualizations
Saved visualizations include:
- Accidents by Time of Day
- Weather Conditions vs Accidents
- Traffic Accident Hotspots
- Accidents near Traffic Signals
- Accidents at Junctions
- Accidents near Crossings

---

## Dataset Access
Due to file size limitations, the dataset is not included in this repository.

You can download the dataset from:
- US Accidents Dataset (Kaggle)

After downloading, place the CSV file in a local `data/` directory before running the notebook.

## Conclusion
This project demonstrates how exploratory data analysis and visualization can uncover meaningful patterns in traffic accident data. The insights highlight the influence of traffic volume, environmental conditions, and road infrastructure on accident occurrence, emphasizing the importance of data-driven approaches to traffic safety and planning.

---

## Task Code
**SCT_DS_04**
