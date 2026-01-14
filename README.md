# Global Government Spending Analysis (2016–2021)

This repository contains a **Python-based data analysis project** examining **government spending trends** across the world’s leading countries by military expenditure. The project analyzes **military, education, and healthcare spending** using **absolute values**, **percentages of GDP**, **per capita metrics**, and **growth trends**.

The analysis focuses on the years **2016–2021** and generates **high-resolution visualizations** to support economic comparison and policy-level insights.

---

## Technologies Used
- **Python 3**
- **Pandas** – data manipulation and analysis
- **Matplotlib** – data visualization
- Excel datasets from **World Bank Open Data**
- Jupyter Notebook or Python script execution

---

## Dataset Overview

### Data Sources
All datasets are sourced from **World Bank indicators** and imported directly from Excel (`.xls`) files:

- **GDP (Current USD)**
- **Military Expenditure (Current USD)**
- **Education Expenditure (% of GDP)**
- **Healthcare Expenditure (% of GDP)**
- **Total Population**

All datasets are cleaned, aligned by year, and converted to numeric format to ensure consistency across countries.

---

## Countries Analyzed

The analysis focuses on the **top 10 countries by total military spending** between 2016 and 2021:

- United States  
- China  
- India  
- Saudi Arabia  
- Russian Federation  
- France  
- Germany  
- Japan  
- Korea, Rep.  
- Italy  

---

## Analysis Overview

### Absolute Spending Analysis
- Total military spending by country
- Education and healthcare spending converted from **percent of GDP to absolute USD**
- Average spending values calculated across all years for cleaner comparisons

---

### Percentage of GDP Analysis
- Military spending as a percentage of GDP
- Education spending as a percentage of GDP
- Healthcare spending as a percentage of GDP
- Multi-country time-series comparisons using line charts

---

### Per Capita Analysis
The project calculates per-person economic metrics using population data:
- GDP per person
- Military spending per person
- Education spending per person
- Healthcare spending per person

Each spending category is also analyzed as a **percentage of per capita GDP**.

---

### Growth Analysis
Spending growth trends are analyzed using both **fixed growth** and **percentage growth** calculations:

#### Education Spending
- Fixed growth from 2016 to 2021
- Percentage growth over the same period

#### Healthcare Spending
- Fixed growth from 2016 to 2021
- Percentage growth over the same period

Growth trends are visualized using both **line graphs** and **bar charts**.

---

## Visualizations Generated

This project generates multiple **high-resolution PNG visualizations**, including:

- Military spending vs GDP (%)
- Education spending vs GDP (%)
- Healthcare spending vs GDP (%)
- Average absolute spending comparisons
- Average percentage-of-GDP comparisons
- Per capita GDP vs spending comparisons
- Fixed and percentage growth trend charts

All figures are saved using:
- `dpi=300`
- Tight bounding boxes
- Minimal white space for publication-quality output

---

## How to Run the Project

This project is implemented as a Jupyter Notebook for step-by-step exploratory data analysis and visualization. Follow the steps below to run it successfully.

### Launch Jupyter Notebook
From the project root directory, start Jupyter Notebook:
```bash
jupyter notebook
```

### Open the Notebook File
In the Jupyter interface, open the notebook file:
```bash
gov_spending_analysis.ipynb
```
Make sure the notebook file is in the same directory as you `/data` folder containing the Excel datasets.

### Run All Cells
- Click Cell: Run All(or `Shift + Enter` on each cell)
- The notebook will execute all analysis steps, generate plots, and save high-resolution PNG graphs automatically in the working directory.

### Verify Output
The notebook will produce:
- Line plots for military, education, and healthcare spending (% of GDP)
- Absolute spending bar charts
- Per capita spending visualizations
- Growth trend line plots (fixed & percentage)
All output graphs are saved automatically as `.png` files with high resolution (dpi=300)
