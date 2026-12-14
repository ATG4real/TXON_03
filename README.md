# Exploratory Data Analysis (EDA) of Retail Sales with Python

**TXON Data Analyst Internship | Task 03**
**Author:** Ayotomide Gbadamosi
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

📓 **Main file:** [`EDA_Retail_Sales.ipynb`](EDA_Retail_Sales.ipynb) (GitHub shows every table and chart without running anything)
🎥 **Video walkthrough:** [Add your LinkedIn post link here]

---

## Project goal

Take a deliberately messy retail (Superstore-style) sales file and turn it into insight:

1. **Inspect** the dataset: columns, row counts, data types and summary statistics.
2. **Clean** it: remove duplicates, fix text, numbers and dates, and handle missing values.
3. **Create calculated columns**: Profit Ratio, Order Year, Order Month and Days to Ship.
4. **Visualise** the data with six charts (bar, line, histogram, box plot and heatmap), each with a short note on the pattern it reveals.

## Dataset

[`data/Retail_Sales_Raw_MESSY.csv`](Data/Retail_Sales_Raw_MESSY.csv) holds one row per product line sold between **2015 and 2018**: order and ship dates, customer, location, product category, quantity, sales and profit. It has **3,060 rows and 20 columns**.

## 1. Inspect: problems found

| Problem | Where |
|---|---|
| 60 exact duplicate rows | Whole rows |
| Money stored as text (`$140.74`, `35.04 USD`) | `Sales`, `Profit` |
| Three date formats mixed together | `Order Date`, `Ship Date` |
| Inconsistent capital letters and spacing (39 spellings of 3 segments) | `Segment`, `Category`, `Region` and others |
| Missing values | `Sales` (17), `Region` (12), `Customer Name` (10), `Postal Code` (5) |

## 2. Clean: what I did

| Step | Action | Result |
|---|---|---|
| Duplicates | Dropped exact repeats | 3,060 → 3,000 rows |
| Text | Trimmed spaces, applied Proper Case | `Segment` now has 3 clean groups |
| Numbers | Stripped `$`, `USD` and commas, converted to float | `Sales`, `Profit` are numeric |
| Dates | Parsed each format separately (slash format is day/month/year, checked against ship dates) | 0 unreadable dates, 0 orders shipped before ordered |
| Region | Filled from the row's State | Every state belongs to one region |
| Customer Name | Filled from Customer ID | Each ID belongs to one person |
| Postal Code | Labelled `Unknown`, stored as 5-digit text | Real code cannot be known |
| Sales | Dropped rows with no value | **2,985 clean rows × 20 columns** |

## 3. Calculated columns

| Column | Formula | Why it is useful |
|---|---|---|
| `Profit Ratio` | Profit / Sales | Compares products of different prices fairly |
| `Order Year` | Year of Order Date | Compare years |
| `Order Month` | Month of Order Date | Spot seasonality |
| `Days to Ship` | Ship Date − Order Date | Measures delivery speed |

**Headline numbers (clean data):** Total sales **$795,066** · Total profit **$104,313** · Profit margin **13.1%** · Orders **2,290** · Customers **745** · Units sold **22,449**

## 4. Charts and key insights

### Chart 1: Sales and profit by category
[Sales and profit by category] ([Images/01 bar sales profit by category.jpeg](https://github.com/ATG4real/TXON_03/blob/213976b65a34ffb18d3dcfc1c3fff7aeb95387dc/Images/01%20bar%20sales%20profit%20by%20category.jpeg))

- **Technology** leads in both sales ($325,984) and profit ($59,024).
- **Furniture** is the second-biggest seller ($247,276) but earns only $11,527 profit.
- **Office Supplies** sells the least ($221,806) yet makes about three times Furniture's profit ($33,762).

### Chart 2: Profit margin by sub-category
![Profit margin by sub-category] ([Images/02 bar profit margin by subcategory.jpeg](https://github.com/ATG4real/TXON_03/blob/9d6fcbd39b65d8640172c87de586905da79261a4/Images/02%20bar%20profit%20margin%20by%20subcategory.jpeg))

- Three sub-categories lose money: **Supplies (-7.6%)**, **Tables (-5.9%)** and **Bookcases (-0.3%)**.
- The most profitable lines are small, simple items: **Paper (35.0%)**, **Labels (32.3%)** and **Envelopes (28.6%)**.
- Fixing pricing or discounts on Tables and Bookcases is the quickest way to lift overall profit.

### Chart 3: Monthly sales trend, 2015 to 2018
![Monthly sales trend]([Images/03 line monthly sales trend.jpeg](https://github.com/ATG4real/TXON_03/blob/ffd4e202bd44b6508ac05e0d594bc81c1689c963/Images/03%20line%20monthly%20sales%20trend.jpeg))

- Sales peak between **September and December** every year, with November the strongest month.
- **2018 was the best year**, up about 33% on the previous year.

### Chart 4: Distribution of sales and profit ratio
![Histograms of sales and profit ratio]([Images/04 histogram sales and profit ratio.jpeg](https://github.com/ATG4real/TXON_03/blob/ffd4e202bd44b6508ac05e0d594bc81c1689c963/Images/04%20histogram%20sales%20and%20profit%20ratio.jpeg))

- Sales per order line are heavily skewed: the **median is $58** but the **mean is $266**, because a few very large orders pull the average up.
- Profit ratio is bell-shaped, centred around a **median of 18.8%**, with a tail of loss-making lines below 0%.

### Chart 5: Profit ratio by category (box plot)
![Box plot of profit ratio by category]([Images/05  box profit ratio by category.jpeg](https://github.com/ATG4real/TXON_03/blob/ffd4e202bd44b6508ac05e0d594bc81c1689c963/Images/05%20%20box%20profit%20ratio%20by%20category.jpeg))

- **Furniture** has the lowest typical profit ratio and the widest spread into losses.
- **Technology** is the most consistent category.
- **Office Supplies** has the highest typical ratio, but also the most extreme outliers.

### Chart 6: Profit margin by region and category (heatmap)
[Heatmap of margin by region and category]([Images/06 heatmap margin region category.jpeg](https://github.com/ATG4real/TXON_03/blob/ffd4e202bd44b6508ac05e0d594bc81c1689c963/Images/06%20heatmap%20margin%20region%20category.jpeg))

- **Furniture is weak in every region** (3.8% to 5.8%).
- The **East** has the lowest margins for Technology (14.2%) and Office Supplies (12.7%).
- Technology is strongest in the Central (21.6%) and South (20.8%) regions.

## 5. Key findings

1. **Technology drives profit.** Highest sales and highest profit.
2. **Furniture is the weak spot.** High sales, very little profit, and weak in every region.
3. **Sales volume alone is misleading.** The second-biggest category is the weakest earner.
4. **Tables, Bookcases and Supplies lose money.** These are the first places to review pricing and discounts.
5. **Sales peak at the end of the year.** Plan stock and promotions around September to December.

## Repository structure

```
TXON_03/
├── EDA_Retail_Sales.ipynb          # Main notebook (inspect, clean, calculate, visualise)
├── README.md                       # This file
├── data/
│   └── Retail_Sales_Raw_MESSY.csv  # Raw, messy dataset
├── images/                         # The six charts as image files
└── notebook_screenshots/           # Screenshots of each notebook section
```

## How to run it

```bash
git clone https://github.com/<your-username>/TXON_03.git
cd TXON_03
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook EDA_Retail_Sales.ipynb
```

The notebook reads `data/Retail_Sales_Raw_MESSY.csv`, so keep the folder structure as shown.

---

*Submitted as Week 3 of the TXON Data Analyst Internship.*
