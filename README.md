<!--
PANDUAN CEPAT (komen ini tidak muncul di GitHub)

TUKAR ANGKA/TEKS : edit teks antara tag, contohnya <li>teks anda</li>
TAMBAH POINT     : salin satu baris <li>...</li> dan tukar teksnya
TAMBAH BADGE     : salin satu baris <img ...> dalam bahagian badge dan tukar nama/warna
FORMAT BADGE     : https://img.shields.io/badge/NAMA-KODWARNA?style=flat&logo=NAMA_LOGO&logoColor=white
SPASI DALAM NAMA : %20
-->

<!-- ===================== TAJUK (di tengah) ===================== -->
<h1 align="center">Financial Transactions Analysis</h1>

<p align="center">
  Analysis of 100,000 financial transactions to uncover trends, segment customers, and detect high-value anomalies.
</p>

<!-- Badge tools dan maklumat ringkas -->
<p align="center">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoft-excel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Power%20Query-742774?style=flat&logo=microsoftexcel&logoColor=white" alt="Power Query">
  <img src="https://img.shields.io/badge/Records-100%2C000-4B5563?style=flat" alt="100,000 records">
  <img src="https://img.shields.io/badge/Period-2018%E2%80%932023-4B5563?style=flat" alt="Period 2018 to 2023">
</p>

<!-- Gambar dashboard -->
<p align="center">
  <img width="900" alt="Excel dashboard" src="https://github.com/user-attachments/assets/9fd15509-fa06-4e98-a902-e510f3ed4fda" />
</p>

<!-- ===================== OVERVIEW ===================== -->
## 📌 Overview

Analysed 100,000 financial transaction records spanning 6 years (2018–2023) to uncover trends, segment customers, and detect high-value anomalies using Excel and Power Query.

<!-- Kad ringkas (KPI). Setiap <td> ialah satu kad. -->
<table align="center">
  <tr>
    <td align="center"><b>100,000</b><br>Transactions</td>
    <td align="center"><b>6 years</b><br>2018 – 2023</td>
    <td align="center"><b>1,000+</b><br>Unique customers</td>
    <td align="center"><b>10.1%</b><br>High-value transactions</td>
  </tr>
</table>

<!-- ===================== TOOLS ===================== -->
## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Excel** | PivotTables, PivotCharts, and dashboard |
| **Power Query** | Data cleaning, transformation, and date formatting |

<!-- ===================== DATASET ===================== -->
## 📂 Dataset

| Detail | Description |
|---|---|
| **Source** | `financial_transactions.csv` |
| **Size** | 100,000 rows |
| **Columns** | Transaction ID, Date, Customer ID, Amount, Type, Description |
| **Period** | 2018 – 2023 |

<!-- ===================== DATA CLEANING ===================== -->
## 🔧 Data Cleaning

<ul>
  <li>Fixed date format using locale settings (DD/MM/YYYY).</li>
  <li>Verified zero duplicates across 100,000 transaction IDs.</li>
  <li>Corrected column data types (date, number, text).</li>
  <li>Checked and resolved null and blank values.</li>
</ul>

<!-- ===================== ANALYSIS ===================== -->
## 📊 Analysis & Findings

### 1. Transaction Type Breakdown

<ul>
  <li>Credit, debit, and transfer are evenly distributed (~33,300 each).</li>
  <li>Average transaction value is consistent at ~$4,993 across all types.</li>
  <li>No single type dominates, indicating a balanced and healthy distribution.</li>
</ul>

### 2. Yearly Trend

<ul>
  <li>Transaction volume is stable from 2019 to 2022.</li>
  <li>2018 and 2023 show lower volume due to partial-year data.</li>
  <li>There is no real decline: this is a data artifact, not a reflection of business performance.</li>
</ul>

<!-- Kotak nota (GitHub memaparkannya sebagai kotak biru) -->
> [!NOTE]
> Partial-year data (2018 and 2023) is excluded from trend analysis to avoid misleading conclusions.

### 3. Customer Segmentation

<ul>
  <li>Analysed 1,000+ unique customers.</li>
  <li>Top customer (ID: 853): $672,413 across 129 transactions.</li>
  <li>Top 10 customers show consistent activity (115–129 transactions each).</li>
  <li>No single customer dominates revenue, indicating a diversified customer base.</li>
</ul>

### 4. Anomaly Detection

<ul>
  <li>Flagged 10,066 transactions (10.1%) exceeding $9,000.</li>
  <li>No concentration of high-value activity in any single type.</li>
</ul>

| Type | High-value transactions |
|---|---|
| Credit | 3,282 |
| Debit | 3,366 |
| Transfer | 3,418 |
| **Total** | **10,066** |

<!-- ===================== DASHBOARD ===================== -->
## 📈 Dashboard

Built a professional Excel dashboard featuring:

<ul>
  <li><b>4 KPI cards:</b> total transactions, total amount, average transaction, and high-value count.</li>
  <li><b>Summary tables:</b> transaction type summary and top 10 customer ranking.</li>
  <li><b>3 charts:</b> bar, line, and pie.</li>
  <li><b>Year slicer:</b> filtered to 2019–2022 (excluding partial years).</li>
  <li><b>Key insights:</b> 4 analytical conclusions.</li>
</ul>

<!-- ===================== KEY TAKEAWAYS ===================== -->
## 💡 Key Takeaways

<ul>
  <li>Balanced transaction distribution indicates stable business operations.</li>
  <li>No anomalies by customer or transaction type, which means low concentration risk.</li>
  <li>Partial-year data (2018 and 2023) must be excluded for accurate trend analysis.</li>
  <li>A 10.1% high-value transaction rate warrants periodic monitoring.</li>
</ul>
