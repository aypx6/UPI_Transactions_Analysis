# UPI Transactions Analytics Dashboard (Power BI)

An interactive Power BI dashboard analyzing **20,000 UPI transactions** across **2024**, featuring dynamic bookmark-driven chart switching, multi-dimensional slicers, and a conditional-formatted city-by-currency matrix breakdown.

---

## Repository Contents

| File / Folder | Description |
| :--- | :--- |
| [`DRAFT.pbix`](./DRAFT.pbix) | Power BI Desktop report file containing the data model, slicer layout, bookmark navigator, and visuals. |
| [`UPI+Transactions.xlsx`](./UPI+Transactions.xlsx) | Source Excel workbook (`Sheet1`) containing 20,000 synthetic UPI transaction records across 20 fields. |
| [`assets/`](./assets) | Dashboard preview screenshots embedded in this README. |

---

## Dashboard Previews

### Monthly Trend & Bookmark Switcher (`Line Chart` Page)
![Monthly Transaction Column Chart View](./assets/line-chart-view.png)

### City & Currency Matrix (`Matrix Table` Page)
![City and Currency Matrix Table View](./assets/matrix-table.png)

---

## Dashboard Pages & Features

### 1. `Line Chart` — Monthly Trend & Bookmark Switcher
- **Bookmark Navigator** to switch seamlessly between four monthly views for **Year 2024** (`January` – `December`):
  - **Transaction by Month [Line] (Year 2024)** — Monthly trend of total `Amount`
  - **Transaction by Month [Column] (Year 2024)** — Monthly bar comparison of total `Amount` (ranging from **1.60M** in August to **1.71M** in May)
  - **Balance by Month [Line] (Year 2024)** — Monthly trend of total `RemainingBalance`
  - **Balance by Month [Column] (Year 2024)** — Monthly bar comparison of total `RemainingBalance` *(currently labeled `Column Chart Amounts` in the PBIX bookmark navigator)*

### 2. `Matrix Table` — City & Currency Monthly Matrix
- Interactive **Matrix (`pivotTable`)** organized by:
  - **Rows:** `Month` (`January` – `December`)
  - **Columns:** `City` (`Bangalore`, `Delhi`, `Hyderabad`, `Mumbai`) nested with `Currency` (`EUR`, `USD`, `GBP`, `INR`)
  - **Values:** Sum of `Amount` and Sum of `RemainingBalance`
- **Conditional Formatting:** Pink gradient shading highlights higher transaction amounts and remaining balances across months and cities.

### 3. Global Slicer Panel (Available on Both Pages)
Both pages share **10 dropdown slicers** for granular filtering:
- `BankNameSent` & `BankNameReceived`
- `City`
- `Purpose`
- `DeviceType`
- `Gender`
- `Age Group` (grouped from `CustomerAge`)
- `BankNameSent` & `MerchantName` (hierarchical slicer)
- `PaymentMethod`
- `TransactionType`

---

## Dataset Overview (`UPI+Transactions.xlsx`)

- **Sheet:** `Sheet1`
- **Records:** `20,000` transactions (`20` columns)
- **Date Range:** `2024-01-01` to `2024-12-30`
- **Total Transaction Amount:** `19,872,274.03`
- **Total Remaining Balance:** `100,410,817.42`
- **Customer Age Range:** `20` – `59`

### Schema & Dimensions

| Category | Columns | Distinct Values / Details |
| :--- | :--- | :--- |
| **Identifiers & Time** | `TransactionID`, `TransactionDate`, `TransactionTime` | `TXN00001` – `TXN20000` across 2024 |
| **Financials** | `Amount`, `RemainingBalance`, `Currency` | `EUR`, `GBP`, `INR`, `USD` |
| **Banks & Accounts** | `BankNameSent`, `BankNameReceived`, `CustomerAccountNumber`, `MerchantAccountNumber` | `Axis Bank`, `HDFC Bank`, `ICICI Bank`, `SBI Bank` |
| **Geography & Demographics** | `City`, `Gender`, `CustomerAge` | Cities: `Bangalore`, `Delhi`, `Hyderabad`, `Mumbai`; Gender: `Female`, `Male` |
| **Merchant & Purpose** | `MerchantName`, `Purpose` | Merchants: `Amazon`, `Flipkart`, `IRCTC`, `Swiggy`, `Zomato`<br>Purposes: `Bill Payment`, `Food`, `Others`, `Shopping`, `Travel` |
| **Channel & Status** | `TransactionType`, `PaymentMethod`, `PaymentMode`, `DeviceType`, `Status` | Type: `Payment`, `Transfer`<br>Method: `Phone Number`, `QR Code`, `UPI ID`<br>Mode: `Instant`, `Scheduled`<br>Device: `Laptop`, `Mobile`, `Tablet`<br>Status: `Success`, `Failed` |

---

## Tech Stack

- **BI & Visualization:** Microsoft Power BI Desktop
- **Data Source:** Microsoft Excel (`.xlsx`)
