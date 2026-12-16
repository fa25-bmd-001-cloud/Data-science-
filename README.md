# DSC293 Assignment - Applied Financial Data Analysis Using Python

- **Name:** Chaman
- **Registration No:** FA25-BMD-001
- **Course:** DSC293 - Data Science Fundamentals
- **University:** COMSATS University Islamabad, Sahiwal Campus
- **Scenarios covered:** Supermarket, Cafeteria, E-commerce, Stocks, Households (tasks A-I for each)

All monetary values are in PKR except returns and other percentages. The stock data are fictional and this is not investment advice.

## Repository structure

| Folder | Contents |
|---|---|
| `Datasets/` | Original CSV files (`01_supermarket.csv` to `05_households.csv`) |
| `All codes/` | Python code for each scenario (`Python_Code_Supermarket.py`, `Python_Code_Cafeteria.py`, `Python_Code_Ecommerce.py`, `Python_Code_Stocks.py`, `Python_Code_Households.py`), with tasks labelled A-I |
| `Clean_datasets/` | Cleaned CSV for each scenario (`Cleaned_Data_*.csv`) |
| `Analysis_Results/` | Result tables for each scenario (`Analysis_Results_*.xlsx`) |
| `Final_reports/` | Final report with figures and interpretation for each scenario (`Final_Report_*.docx`) |

In terms of the required items: original and cleaned data are in `Datasets/` and `Clean_datasets/`; executable code is in `All codes/`; tables, figures and the written report are in `Analysis_Results/` and `Final_reports/`.

## Dataset description

| Scenario | File | Records | Description |
|---|---|---|---|
| Supermarket sales and profitability | `01_supermarket.csv` | 92 daily records | Customers, units sold, gross sales, discounts, costs, promotion flag, payment method |
| University cafeteria | `02_cafeteria.csv` | 92 operating days | Customers, meals prepared and sold, price, ingredient/staff/utility costs, academic activity |
| E-commerce and digital marketing | `03_ecommerce.csv` | 92 daily records | Visitors, orders received/returned, order value, advertising/product/delivery/operating costs, platform, campaign |
| Stock market returns and risk | `04_stocks.csv` | 92 trading days | Bank, Tech and Energy open/close/volume and a market index (fictional) |
| Household budgets and savings | `05_households.csv` | 122 household records | Income, family size, eight expense categories, income category, residential area (simulated) |

## Data cleaning (Task A)
Each dataset was checked for missing values, exact duplicates, inconsistent category labels and logical constraints.
In every file the exact duplicate rows were removed, inconsistent labels (for example extra spaces or different capitalisation) were standardised,
and the few missing values in a cost/expense column were filled using the group median. Genuine extreme values were kept.
Before/after record counts are given in each final report.

## How to run
1. Install Python 3.10 or newer.
2. Install the libraries:
   ```bash
   pip install pandas numpy scipy statsmodels matplotlib openpyxl python-docx
   ```
   (`openpyxl` and `python-docx` are only needed if the code writes the Excel and Word outputs.)
3. Clone the repository and open the folder:
   ```bash
   git clone https://github.com/fa25-bmd-001-cloud/DSC293-Assignment-FA25-BMD-001.git
   cd DSC293-Assignment-FA25-BMD-001
   ```
4. Run a scenario from the repository root so the relative paths to `Datasets/` work:
   ```bash
   python "All codes/Python_Code_Supermarket.py"
   ```
   The other scenarios use the matching file names in `All codes/`.

In Google Colab, clone the repository in a cell with `!git clone ...`, then `%cd` into it and run the same commands with `!python`.

## Key findings and recommendations
(Check every number below against your own final reports before submitting.)

**Supermarket.** Promotion days earn lower profit than non-promotion days because discounts and marketing grow faster than extra revenue, and higher operating expenses quickly reduce profit.
*Recommendation:* prioritise cost control (discounts, marketing and operating-expense spikes), then grow customers selectively (larger baskets), and run promotions only as tested pilots.

**Cafeteria.** Waste and profit differ by academic activity: examination days show the highest waste and weakest profit, event days the highest demand and lowest waste.
*Recommendation:* set meal preparation by activity type rather than one flat target, cutting most on examination days and keeping a buffer on event days.

**E-commerce.** Platform differences in profit and advertising cost per retained order are modest, and returns and delivery costs erode profit.
*Recommendation:* investigate the best-performing platform before moving budget, confirm with a controlled test, and work on reducing returns.

**Stocks (fictional).** Tech has the highest volatility; allocations with a lower Tech weight show a better historical risk-return trade-off in this short sample.
*Recommendation:* choose the allocation with the best balance of return and risk, but re-test with longer history and trading costs.

**Households.** Low-income households face the largest financial pressure, with the highest share in deficit, and rising food and electricity costs push more households into deficit.
*Recommendation:* protect essentials, trim discretionary spending and target support at the Low-income category.

Detailed numbers (descriptive statistics, probabilities, regressions, forecasts and what-if results) are in each scenario's final report and result file.

## Disclosure of AI assistance
I used Claude (Anthropic's AI assistant) to help plan the analysis, write and debug Python code, and draft report text.
I ran the code,  checked the outputs against the data and take responsibility for all results. No other external code was copied.
No passwords, tokens or identifiable private data are included in this repository.
