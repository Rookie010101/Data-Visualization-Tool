# 📊 Data Analysis & Visualization Program

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![CSV](https://img.shields.io/badge/Dataset-Any%20CSV-green?style=for-the-badge)

**A powerful, interactive Python CLI application to load, explore, clean, analyze, and visualize any CSV dataset — demonstrated using 50,000 rows of car sales data.** 🔍🚗📈

</div>

---

## 📌 Table of Contents

- [✨ Overview](#-overview)
- [📂 Demo Dataset](#-demo-dataset)
- [🎯 Features](#-features)
- [🖥️ Program Menu](#️-program-menu)
- [📸 Screenshots Walkthrough](#-screenshots-walkthrough)
  - [🏠 Main Menu & Exit](#-main-menu--exit)
  - [🔍 Explore Data](#-explore-data)
  - [🧹 Handle Missing Data](#-handle-missing-data)
  - [🔧 DataFrame Operations](#-dataframe-operations)
  - [📐 Descriptive Statistics](#-descriptive-statistics)
  - [📊 Data Visualizations](#-data-visualizations)
- [📌 Key Insights from Demo Data](#-key-insights-from-demo-data)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Getting Started](#-getting-started)
- [📁 Project Structure](#-project-structure)

---

## ✨ Overview

This is a **universal, menu-driven data analysis tool** — bring **any CSV dataset** and it will let you explore, clean, manipulate, and visualize it interactively through a clean command-line interface.

> 🚗 *Demonstrated here using a **Car Sales Dataset** with 50,000 entries — but you can plug in any dataset you like!*

No need to write code. No complex setup. Just run, pick an option, and get instant insights. Perfect for students, analysts, and anyone who wants to understand their data fast. 🚀

---

## 📂 Demo Dataset

| Property | Details |
|----------|---------|
| 📄 File | `car_sales_data.csv` |
| 📏 Rows | 50,000 entries |
| 📐 Columns | 7 |
| 💾 Memory | ~2.7 MB |
| ❌ Missing Values | None |

### 📋 Columns

| # | Column | Data Type | Description |
|---|--------|-----------|-------------|
| 0 | `Manufacturer` | object | Car brand (BMW, Ford, Toyota, VW, Porsche) |
| 1 | `Model` | object | Specific model name |
| 2 | `Engine size` | float64 | Engine displacement in litres |
| 3 | `Fuel type` | object | Petrol / Diesel / Hybrid |
| 4 | `Year of manufacture` | int64 | Year the car was made |
| 5 | `Mileage` | int64 | Miles driven |
| 6 | `Price` | int64 | Selling price in GBP (£) |

---

## 🎯 Features

| # | Feature | What it Does |
|---|---------|-------------|
| 1️⃣ | 📥 **Load Dataset** | Import any CSV file as a Pandas DataFrame |
| 2️⃣ | 🔍 **Explore Data** | View first/last rows, column names, data types, and `.info()` |
| 3️⃣ | 🔧 **DataFrame Operations** | Filter, sort, search, split columns, rename, re-index, transform, pivot |
| 4️⃣ | 🧹 **Handle Missing Data** | Identify, drop, or fill null values |
| 5️⃣ | 📐 **Descriptive Statistics** | Mean, max, min, variance, standard deviation |
| 6️⃣ | 📊 **Data Visualization** | Pie chart, scatter plot, subplot (histogram + box plot) |
| 7️⃣ | 💾 **Save Visualization** | Export charts as image files |
| 8️⃣ | 🚪 **Exit** | Graceful exit with goodbye message |

---

## 🖥️ Program Menu

```
================ Data Analysis & Visualization Program================
Please select an option:
1. Load Dataset
2. Explore Data
3. Perform Dataframe operations.
4. Handle Missing Data
5. Generate Descriptive Statistics
6. Data Visualization
7. Save Visualization
8. Exit
======================================================================
Exiting the program. Goodbye!
```

---

## 📸 Screenshots Walkthrough

---

### 🏠 Main Menu & Exit

> The central hub of the program. All 8 options available from a single screen.

![Main Menu & Exit](exit.png)

---

### 🔍 Explore Data

The **Explore Data** sub-menu lets you inspect your dataset from multiple angles before diving into analysis.

#### 📄 First 5 Rows
> Quick peek at the start of the dataset — structure, columns, and sample values.

![First 5 Rows](expl_data_first5.png)

---

#### 📄 Last 5 Rows
> Inspect the tail of the dataset to ensure data is complete and consistent.

![Last 5 Rows](expl_data_last5.png)

---

#### 🏷️ Column Names
> Lists all column headers in the DataFrame.

![Column Names](expl_data_col_name.png)

---

#### 🔠 Data Types
> Shows the dtype of every column — essential for choosing the right analysis.

![Data Types](expl_data_dtype.png)

---

#### ℹ️ Basic Info
> Full `.info()` output: non-null counts, dtypes, and memory usage (~2.7 MB).

![Basic Info](expl_data_basic_info.png)

---

### 🧹 Handle Missing Data

> Scan for null values, drop rows with blanks, or fill them with a chosen value. In this demo dataset — **zero missing values found!** ✅

![Handle Missing Data](clean_data.png)

---

### 🔧 DataFrame Operations

A rich set of operations to manipulate your DataFrame without writing any code.

---

#### 🔎 Search / Filter Records
> Filter the DataFrame by a specific column value. Example: search for all **BMW** records — returns **4,965 rows**.

![Search Records](search.png)

---

#### ↕️ Sort Data
> Sort records in ascending or descending order by any column. Example: sorted by **Engine size** ascending.

![Sort Data](sort.png)

---

#### ✂️ Split Column
> Extract and display a single column independently. Example: isolating the **Mileage** column.

![Split Column](split.png)

---

#### 🔄 Rename Column
> Rename any column. Example: `Engine size` → `Engine_size` for cleaner processing.

![Rename Column](rename.png)

---

#### 📑 Re-Index DataFrame
> Set any column as the DataFrame's index. Example: using `Manufacturer` as the index.

![Re-Index](re_index.png)

---

#### 🔁 Transform Column
> Apply transformations to a column. Example: adding a computed `Price_count` column.

![Transform Column](transform.png)

---

#### 📊 Pivot Table
> Summarise data using a pivot table. Example: total `Price` grouped by `Manufacturer`.

| Manufacturer | Total Price (£) |
|---|---|
| 🚗 BMW | 121,292,265 |
| 🚗 Ford | 159,646,767 |
| 🚗 Porsche | 75,931,722 |
| 🚗 Toyota | 180,028,908 |
| 🚗 VW | 154,545,496 |

![Pivot Table](pivot_table.png)

---

### 📐 Descriptive Statistics

Quickly compute key statistical measures on any numeric column.

---

#### ➕ Mean
> Average price across all 50,000 entries → **£13,828.90**

![Mean](math_mean.png)

---

#### 🏆 Max
> Highest priced car → **BMW M5 (2022, 5.0L Petrol) at £168,081**

![Max](max.png)

---

#### 📉 Standard Deviation
> Spread of mileage across the dataset → **Std Dev of Mileage = 71,632.52**

![Standard Deviation](std_dev.png)

---

#### 📐 Variance
> Price variance across all records → **Variance of Price = 269,507,426.10**

![Variance](var.png)

---

### 📊 Data Visualizations

Generate insightful charts directly from the menu — no coding needed.

---

#### 🥧 Pie Chart — Fuel Type Distribution
> Instantly see the breakdown of fuel types across the entire dataset.

| Fuel Type | Share |
|-----------|-------|
| ⛽ Petrol | 50.98% |
| 🛢️ Diesel | 26.54% |
| 🌿 Hybrid | 22.49% |

![Pie Chart](pie_chart.png)

---

#### 🔵 Scatter Plot — Engine Size vs Price
> Reveals a **clear positive correlation** — larger engines command higher prices, with outliers visible at larger displacements.

![Scatter Plot](scatter_plot.png)

---

#### 📦 Subplot — Histogram + Box Plot (Year of Manufacture)
> Side-by-side view of **distribution** and **spread/outliers** for Year of Manufacture.
> - Histogram: production peaked between **1993–2020**
> - Box plot: median sits around **2003**, with a wide spread from 1985 to 2022

![Subplot](sub_plot.png)

---

## 📌 Key Insights from Demo Data

| 📊 Metric | 💡 Value |
|-----------|----------|
| 📦 Total Records | 50,000 |
| 💰 Mean Price | £13,828.90 |
| 🏆 Most Expensive Car | BMW M5 (2022) — £168,081 |
| 🔢 Engine Sizes > 2.0L | 8,441 records |
| 🏭 Highest Total Revenue | Toyota — £180,028,908 |
| ⛽ Most Common Fuel Type | Petrol — 50.98% |
| 📏 Mileage Std Deviation | 71,632.52 miles |
| 📐 Price Variance | £269,507,426.10 |
| 🔍 BMW Records in Dataset | 4,965 rows |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 🐍 Python 3.x | Core programming language |
| 🐼 Pandas | Data loading, manipulation & analysis |
| 📊 Matplotlib | Charts and visualizations |
| 📓 Jupyter Notebook | Interactive development (`.ipynb`) |
| 📁 CSV | Universal dataset format |

---

## 🚀 Getting Started

### 1️⃣ Install Dependencies

```bash
pip install pandas matplotlib jupyter
```

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/data-analysis-visualization.git
cd data-analysis-visualization
```

### 3️⃣ Run the Program

**As a Jupyter Notebook:**
```bash
jupyter notebook Visualizer_Tool.ipynb
```

**As a Python script:**
```bash
python main.py
```

### 4️⃣ Load Your Own Dataset

When prompted, enter the path to **any CSV file** — you're not limited to car sales data!

```
Enter the path to your CSV file: ./your_dataset.csv
```

Then follow the interactive menu and explore away! 🎉

---

## 📁 Project Structure

```
📦 data-analysis-visualization/
├── 📓 Visualizer_Tool.ipynb       # Main Jupyter Notebook
├── 📄 car_sales_data.csv          # Demo dataset (50,000 rows)
├── 📁 screenshots/                # All program output screenshots
│   ├── exit.png                   # Main menu & exit
│   ├── expl_data_first5.png       # First 5 rows
│   ├── expl_data_last5.png        # Last 5 rows
│   ├── expl_data_col_name.png     # Column names
│   ├── expl_data_dtype.png        # Data types
│   ├── expl_data_basic_info.png   # Basic info (.info())
│   ├── clean_data.png             # Missing data handler
│   ├── search.png                 # Search / filter records
│   ├── sort.png                   # Sort ascending/descending
│   ├── split.png                  # Split / extract column
│   ├── rename.png                 # Rename column
│   ├── re_index.png               # Re-index DataFrame
│   ├── transform.png              # Column transformation
│   ├── pivot_table.png            # Pivot table
│   ├── filter_eng_size_2_0.png    # Filter by engine size
│   ├── math_mean.png              # Mean calculation
│   ├── max.png                    # Max value lookup
│   ├── std_dev.png                # Standard deviation
│   ├── var.png                    # Variance
│   ├── pie_chart.png              # Pie chart (fuel types)
│   ├── scatter_plot.png           # Scatter plot (engine vs price)
│   └── sub_plot.png               # Histogram + Box plot
└── 📄 README.md                   # You are here! 👋
```

---

<div align="center">

### 💡 *"Data is the new oil — and this tool is your refinery."* ⚙️

---

Made with ❤️ using **Python**, **Pandas** & **Matplotlib**

⭐ *If this project helped you, consider giving it a star!* ⭐

</div>