# Banking Customer Analysis — SQL · Python · Power BI

End-to-end analysis of **3,000 bank clients** to understand how loans and deposits are distributed across banking relationships, nationalities, income bands and client demographics. Data is stored in **MySQL**, explored in **Python (Jupyter)**, and presented in an interactive **Power BI** dashboard.

![Total loan vs total deposit by banking relationship](images/loan_deposit_by_relationship.png)

---

## Key numbers

| KPI | Value |
|---|---|
| Total clients | 3,000 |
| Total Loan (Bank Loans + Business Lending + Credit Card Balance) | 4.38 B |
| Total Deposit (Bank Deposits + Savings + Checking + Foreign Currency) | 3.77 B |
| Loan-to-deposit ratio | 1.16 |
| Bank Loans / Business Lending | 1.77 B / 2.60 B |
| Bank Deposits / Checking / Savings / Foreign Currency | 2.02 B / 0.96 B / 0.70 B / 0.09 B |
| Client age range (average) | 17–85 (51) |
| Joining years covered | 1995–2021 |

---

## Project workflow

```
Banking.csv / Banking.xlsx
        │
        ▼
MySQL  (database: banking_case, table: customer)
        │
        ├──► Python / Jupyter  →  data checks, income bands, EDA, correlation
        │
        └──► Power BI  →  Power Query cleaning, DAX measures, 4-page dashboard
```

1. **Load** – the client dataset is imported into MySQL (`banking_case.customer`).
2. **Explore** – the notebook connects to MySQL with `mysql-connector-python`, loads the table into pandas, and runs univariate, bivariate and correlation analysis.
3. **Model** – Power BI connects to the same MySQL table, cleans it in Power Query and adds DAX measures.
4. **Visualise** – a navigable dashboard with Home, Loan Analysis, Deposit Analysis and Summary pages.

---

## Repository structure

| File | Description |
|---|---|
| `Banking.csv` | Raw client data — 3,000 rows × 25 columns |
| `Banking.xlsx` | Same data plus lookup sheets: Gender, Banking Relationship, Investment Advisor |
| `banking-analysis-sql.sql` | Creates the `banking_case` database and queries the `customer` table |
| `banking-analysis.ipynb` | Python EDA: MySQL connection, descriptive stats, income banding, count plots, histograms, correlation heatmap |
| `banking-dashboard.pbix` | Power BI dashboard (Home, Loan Analysis, Deposit Analysis, Summary) |
| `bank-logo.png` | Logo used in the dashboard |
| `images/` | Charts used in this README |

---

## Dataset

Each row is one client. Main fields:

- **Profile:** Client ID, Name, Age, Location ID, Joined Bank, Nationality, Occupation, Banking Contact
- **Classification:** Fee Structure (High/Mid/Low), Loyalty Classification (Jade/Silver/Gold/Platinum), Risk Weighting (1–5), Properties Owned
- **Financials:** Estimated Income, Superannuation Savings, Amount of Credit Cards, Credit Card Balance, Bank Loans, Business Lending, Bank Deposits, Checking Accounts, Saving Accounts, Foreign Currency Account
- **Lookup keys:** `BRId` (Banking Relationship), `GenderId`, `IAId` (Investment Advisor)

| Lookup | Values |
|---|---|
| BRId | 1 Retail · 2 Institutional · 3 Private Bank · 4 Commercial |
| GenderId | 1 Male · 2 Female |
| IAId | 22 investment advisors |

---

## Data preparation

**Python (notebook)**
- Checked shape, data types and nulls — 3,000 rows, 25 columns, no missing values.
- Created **Income Band**: Low (< 100K), Mid (100K–300K), High (≥ 300K).
- Value counts for all categorical columns.

**Power BI (Power Query)**
- Replaced `GenderId` with Male/Female and `BRId` with relationship names.
- Added `Investment Advisor` (from `IAId`) and `Income Band` conditional columns.
- Set financial columns to Currency type.

**DAX**

```DAX
Total Loan =
    SUM(customer[Bank Loans]) + SUM(customer[Business Lending]) + SUM(customer[Credit Card Balance])

Total Deposit =
    SUM(customer[Bank Deposits]) + SUM(customer[Saving Accounts])
  + SUM(customer[Checking Accounts]) + SUM(customer[Foreign Currency Account])

Year of Joining = YEAR(customer[Joined Bank])
```

---

## Power BI dashboard

| Page | Contents |
|---|---|
| **Home** | Total Clients, Total Loan, Total Deposit, Checking, Savings, Business Lending cards; navigation buttons |
| **Loan Analysis** | Total Loan, Bank Loan, Business Lending, CC Balance cards; Bank Loan by Banking Relationship, Nationality, Occupation; Bank Loan by Income Band (donut) |
| **Deposit Analysis** | Total Deposit, Bank Deposit, Checking, Savings cards; Bank Deposit by Banking Relationship, Nationality, Occupation; Bank Deposit by Income Band (donut) |
| **Summary** | All headline KPIs incl. Estimated Income, Superannuation Savings, Foreign Currency, Credit Card balance |

**Slicers on every page:** Joining Year, Gender, Banking Relationship, Investment Advisor.

---

## Insights

**1. Private Bank clients drive the business.** 45% of clients (1,352) are Private Bank, holding about 45% of total loans (1.99 B) and 46% of total deposits (1.73 B).

**2. European and Asian clients make up two-thirds of the book.** Europeans account for 44% of loans and deposits; Asians about 25%.

![By nationality](images/loan_deposit_by_nationality.png)

**3. Mid-income clients are the core segment.** The 100K–300K band holds 51% of clients and about 53–54% of both loans and deposits.

![By income band](images/loan_deposit_by_income_band.png)

**4. Lending exceeds deposits.** Total Loan (4.38 B) is 16% higher than Total Deposit (3.77 B). Business Lending (2.60 B) is the largest single product.

**5. Deposit products move together.** Bank Deposits correlate strongly with Checking Accounts (0.84) and Saving Accounts (0.75). Clients with high balances in one account tend to hold high balances in the others. Income correlates only weakly (≈ 0.3) with any balance.

![Correlation heatmap](images/correlation_heatmap.png)

**6. Client acquisition rose sharply after 2018.** Yearly joiners averaged about 108 from 1995–2018, then jumped to 187 (2019), 248 (2020) and 194 (2021).

![Clients by joining year](images/clients_by_joining_year.png)

**7. Gender split is balanced.** 1,512 female and 1,488 male clients, each holding about 50% of loans and deposits.

---

## Tech stack

- **MySQL** — data storage and querying
- **Python** — pandas, NumPy, Matplotlib, Seaborn, mysql-connector-python (Jupyter Notebook)
- **Power BI** — Power Query, DAX, interactive dashboard
- **Excel** — source data and lookup tables

---

## How to run

1. Clone the repository
   ```bash
   git clone https://github.com/arunprakash432/banking-analysis.git
   cd banking-analysis
   ```
2. **MySQL:** run `banking-analysis-sql.sql` to create the `banking_case` database, then import `Banking.csv` into a table named `customer` (MySQL Workbench → Table Data Import Wizard).
3. **Python:**
   ```bash
   pip install pandas numpy matplotlib seaborn mysql-connector-python
   jupyter notebook banking-analysis.ipynb
   ```
   Update the MySQL host, user and password in the connection cell. The notebook can also read `Banking.csv` directly.
4. **Power BI:** open `banking-dashboard.pbix` in Power BI Desktop. To refresh, point the MySQL source to your server (`localhost:3306`, database `banking_case`).

---

## Author

**Arunprakash K** — [GitHub](https://github.com/arunprakash432)
