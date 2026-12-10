# Global Energy Transition & Carbon Footprint Monitor (2000–2024)

Interactive Tableau BI dashboard analyzing 25 years of global electricity generation, fuel-mix shifts, and grid carbon intensity across 220 countries (2000–2024). Features dynamic clean-target scenario parameters, multi-source power breakdowns, and cross-filtered geographic benchmarks using Our World in Data.

[![Live Interactive Dashboard](img_dashboard_global_energy_transition.png)](https://public.tableau.com/views/GlobalEnergyTransition_17968611580450/GlobalEnergyTransition?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

**[Explore the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/views/GlobalEnergyTransition_17968611580450/GlobalEnergyTransition?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

## Executive Summary

Global electricity demand has doubled since 2000—surpassing **30,000 TWh** annually—creating a dual challenge for energy systems: scaling power generation to support economic growth while rapidly cutting grid carbon intensity. 

This interactive Business Intelligence dashboard evaluates **25 years of global electricity generation, clean energy adoption, and carbon intensity across 220 countries (2000–2024)** using data from *Our World in Data (OWID)*. Designed for energy analysts, sustainability teams, and policy stakeholders, the tool enables users to benchmark national grids, track historical fuel-mix shifts, and run dynamic target-gap scenarios.

---

## Key Analytical Insights

* **Renewables Are Scaling Rapidly, Yet Fossil Fuels Still Dominate Total Volume:** Wind and solar generation grew exponentially after 2010, pushing global average renewable electricity share past **34%**, while coal and natural gas remain the largest sources of total generation capacity.
* **Grid Decarbonization Accelerates as Clean Share Crosses ~35%:** Global average carbon intensity remained relatively flat near **~470–480 gCO₂eq/kWh** through 2017 before declining steadily toward **~420 gCO₂eq/kWh** as wind and solar displaced coal in major power markets.
* **Wide Target Gaps Among Top Power Producers (2024):** Under a 50% renewable electricity benchmark, hydro- and wind-leading economies like Brazil (+37 pp), Canada (+14 pp), and Germany (+9 pp) exceed the target, whereas major industrial producers—including China (-16 pp), the United States (-26 pp), and India (-30 pp)—still face substantial grid transformation to close the gap.

---

## Dashboard Architecture & Interactive Features

1. **Executive KPI Strip:** Summarizes single-year headline metrics—Carbon Intensity (`gCO₂eq/kWh`), Total Generation (`TWh`), Fossil Share (`%`), Low-Carbon Share (`%`), Renewables Share (`%`), and Energy per Capita (`kWh`).
2. **Geographic Clean Share Map:** Choropleth map visualizing renewable electricity share across 220 ISO-verified countries with interactive country cross-filtering and detailed grid tooltips.
3. **Clean Electricity Target Gap (Top Economies):** Diverging horizontal bar chart ranking top electricity-producing nations against a dynamic **`Target Clean Share` parameter** (`0%–100%`), highlighting leaders and shortfalls in percentage points.
4. **Power Mix Trend (2000–2024):** Stacked area visualization tracking 9 distinct generation sources (`Coal`, `Gas`, `Oil`, `Nuclear`, `Hydro`, `Wind`, `Solar`, `Bioenergy`, and `Other Renewables`).
5. **Decarbonization Trajectory (2000–2024):** Dual-axis time-series comparing rising renewable electricity share against falling grid carbon intensity.

---

## Data Preparation & Technical Implementation

* **Data Source:** *Our World in Data (OWID) Energy Dataset* (`owid-energy-data.csv`), filtered to valid country ISO codes (`220` nations) to eliminate regional and income-group double-counting, and scoped to complete annual records (`2000–2024`).
* **Data Modeling & Pivoting:** Pivoted 9 electricity generation columns into a unified `Energy Sources` dimension and `Generation (TWh)` measure, while applying `AVG()` aggregations and context filters on unpivoted country-year fields to prevent row-multiplication distortion.
* **Custom Calculated Fields & Parameters:**
  * `Target Clean Share` *(Float Parameter, 0%–100%)* for interactive scenario testing.
  * `Gap to Clean Target`: `[Renewables Electricity Share Pct] - ([Target Clean Share] * 100)`
  * `YoY Renewables Share Change`: `AVG([Renewables Electricity Share Pct]) - LOOKUP(AVG([Renewables Electricity Share Pct]), -1)`

---

## Tools Used
* **Tableau Public** (Data modeling, pivoting, LOD/table calculations, interactive parameters, cross-filtering actions, executive dashboard design)
* **Our World in Data (OWID)** (Open-source global energy & emissions data)
