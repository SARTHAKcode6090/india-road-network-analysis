# India Road Network Analysis (BRS 2021)

Exploratory data analysis and visualization of surfaced vs. unsurfaced road lengths across Indian States and Union Territories using cleaned data from **BRS 2021 (Annexure 6.2)**.

## Files in This Repository
* **`dataset_1.ipynb`** — Jupyter Notebook containing the data loading and plotting code.
* **`BRS_2021_Annexure_6.2_cleaned.csv`** — Cleaned dataset with columns: `State_UT`, `Total_Road_Length`, `Surfaced_WBM_WMM`, `Surfaced_BT_CC`, `Total_Surfaced`, and `Unsurfaced`.
* **`all_states_road_length.png`** & **`top10_states_breakdown.png`** — Exported high-resolution charts.

## Key Findings
* **Total Road Length:** 542,264.33 km
* **Total Surfaced:** 435,606.50 km (~80.3%)
* **Total Unsurfaced:** 106,657.90 km (~19.7%)
* **Top 3 States:** West Bengal (92,963.00 km), Uttar Pradesh (68,313.01 km), and Karnataka (44,064.05 km)

## Visualizations

### Surfaced vs. Unsurfaced Road Length (All States/UTs)
![All States Road Length](all_states_road_length.png)

### Top 10 States Breakdown by Surface Type
![Top 10 States Breakdown](top10_states_breakdown.png)

## Tools Used
* Python 3
* Pandas
* Matplotlib
* Jupyter Notebook
