# United Kingdom Road Safety/Accidents

##  Project Overview
This repository contains a comprehensive data analysis project focused on public road safety. Utilizing the **United Kingdom Road Safety Dataset** sourced from Kaggle, this project uncovers critical insights into the underlying patterns, environmental factors, and temporal trends that contribute to traffic accidents and casualties. 

The primary objective is to transform over 300,000 rows of raw vehicular data into actionable insight for urban planning, emergency response optimization, and targeted road safety campaigns.


##  Data Source & Structure
* Dataset: United Kingdom Road Safety Dataset(Kaggle)
* Core Atteibutes:
* **Temporal Analysis:** Year, Month, and Days of the week.
* **Environmental & KPI Correlation:** Weather, Lighting, Speed limits, and Road surface conditions.
* **Geospatial & Demographics Insights:**  Urban and Rural sectors.
* **Severity Modeling:** Vehicle types, Junction layouts (controls/details), and Resulting casualties.

##  Tools & Key Features Used
* **Data Cleansing & ETL:** Excel Power Query (for data transformation, text normalization, and handling missing data).
* **Analysis & Aggregation:** Advanced Excel Formulas (`XLOOKUP`, `IF`, `IFS`), Pivot Tables, and Calculated Fields.
* **Data Visualization:** Interactive Excel Dashboard featuring dynamic KPI cards, Pivot Charts (Bar, Line, and Pie charts), and interactive Slicers/Timelines for user-driven filtering.
* **Key Features Monitored:** `Severity`, `Number_of_Casualties`, `Speed_limit`, `Urban_or_Rural_Area`, `Junction_Control`, and `Weather_Conditions`.

##  Data Cleaning & Feature Engineering 
To ensure analytical accuracy and dashboard performance, the raw dataset underwent a rigorous pipeline using Excel's data tools:
* **Handling Missing Values:** Used Power Query to identify null, blank, or missing values in critical structural fields like `Junction_Control` and `Road_Surface_Conditions`, replacing them with *"Unknown/Unspecified"* to prevent skewed metrics.
* **Data Type Standardization:** Cleaned and formatted `Accident Date` into a standardized Short Date format and ensured coordinates (`Latitude`/`Longitude`) were explicitly formatted as decimal numbers.
* **Text Normalization:** Utilized Power Query text transformations (Trim and Clean functions) to remove trailing whitespaces and standardize text inconsistencies across categorical rows (e.g., standardizing `Weather_Conditions`).
* **Feature Engineering:** * Extracted and isolated calendar attributes using Excel date formulas to establish dedicated `MONTH`, `YEAR`, and `Day_of_Week` columns for deep temporal trend analysis.


##  Key Insights
* **Peak Risk Windows:** Accident frequencies spike significantly during weekday rush hours (7:00 AM – 9:00 AM and 4:00 PM – 6:30 PM), with Fridays recording the highest overall volume of weekly incidents.
* **The Urban-Rural Paradox:** While **Urban** areas account for the highest *volume* of total accidents (nearly 70%), **Rural** areas experience a disproportionately higher rate of *Fatal* outcomes due to higher speed limits and delayed emergency response times.
* **Environmental Catalysts:** Contrary to expectations, the vast majority of accidents occur during "Fine without high winds" weather conditions. However, when "Rain/Snow" is paired with "No lighting" on unlit rural roads, the severity index of the crashes increases by over 25%.
* **Infrastructure Danger Zones:** Junctions operating under *Give Way* controls or single-carriageway intersections account for the highest clusters of multi-vehicle collisions.

## Strategic Recommendations

* **Targeted Speed Enforcement:** Deploy automated speed cameras and increased highway patrols on high-speed Rural routes, specifically focusing on corridors with historic severe casualty rates.
* **Infrastructure Upgrades:** Upgrade street lighting infrastructure on high-risk rural routes and convert high-accident "Give Way" intersections into roundabouts or smart-signal junctions.
* **Public Awareness Campaigns:** Launch targeted road safety campaigns focusing on commuter alertness during Friday afternoon rush hours and driving safety tips during seasonal weather shifts.
* **Emergency Response Optimization:** Use geospatial accident cluster mapping (`Latitude`/`Longitude` hot spots) to strategically station emergency medical services closer to high-risk zones, reducing response times in rural sectors.

## Interractive Dashboard
please click on the next flie named "United_Kingdom_Road_Safety.png"
