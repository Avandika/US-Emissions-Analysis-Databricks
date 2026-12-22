# US Emissions Analysis – Databricks

## Project Overview

This project explores greenhouse gas (GHG) emissions across the United States using the 2023 emissions dataset from the Environmental Protection Agency (EPA).

The analysis focuses on geographical emission distribution, emissions per person, state-level emission totals, and counties with the highest emissions. 

The project uses Databricks SQL to analyse the dataset and create an interactive dashboard with multiple visualizations.

## Dashboard Preview

![US Emissions Dashboard](Dashboard/US_Emissions_Dashboard.png)

## Dataset

- **Dataset:** Emissions_Data_2023.csv
- **Source:** US Environmental Protection Agency (EPA)
- **Year:** 2023
- **Coverage:** US states and counties
- **Emission Unit:** Metric tons of CO₂ equivalent (CO₂e)

## Tools & Technologies

- Databricks
- Databricks SQL
- SQL
- CSV
- Databricks Dashboards

## SQL Analysis

Four SQL queries were developed for the dashboard.

### 1. Location Data
Retrieves latitude, longitude, and GHG emissions to support geographical visualization of emissions across the United States.

### 2. Emissions per Person
Calculates emissions per person by dividing total GHG emissions by population. This helps examine emissions relative to population size.

### 3. Total Emissions per State
Calculates total GHG emissions for each state using aggregation and identifies the top 10 states by emissions.

### 4. County Shaming
Identifies the top 10 counties with the highest GHG emissions, along with their population and total emissions.

## Dashboard Visualizations

The Databricks dashboard includes:

- **Geographical Map:** Displays the geographical distribution of GHG emissions across US locations.
- **Scatter Plot:** Explores the relationship between population and emissions.
- **Donut Chart:** Shows the distribution of emissions by state.
- **Horizontal Bar Chart:** Highlights the top 10 counties with the highest emissions.

## Key Highlights

- Explores GHG emissions across US states and counties.
- Examines emissions relative to population.
- Identifies states with the highest total emissions.
- Highlights counties with the highest emission levels.
- Presents findings through interactive visualizations.

## Project Structure

```text
US-Emissions-Analysis-Databricks/
│
├── Dataset/
│   └── Emissions_Data_2023.csv
│
├── SQL_Queries/
│   ├── Location_Data.sql
│   ├── Emissions_per_person.sql
│   ├── Total_Emissions_per_State.sql
│   └── County_Shaming.sql
│
├── Dashboard/
│   └── US_Emissions_Dashboard.png
│
└── README.md
```

## Project Purpose

The objective of this project is to gain practical experience in working with Databricks, writing SQL queries, analysing real-world environmental data, and building interactive dashboards.
