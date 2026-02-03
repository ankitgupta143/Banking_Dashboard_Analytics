# 📊 Banking Risk Analytics Dashboard (Power BI)

## 📌 Project Overview
This project focuses on **risk analytics in the banking and financial services domain**.  
The goal is to understand how banks use customer data to **minimize loan default risk** and make better lending decisions.

The dashboard is built using **Microsoft Power BI** and provides insights into client profiles, loans, deposits, fees, and engagement behavior.

---

## 🎯 Problem Statement
Banks face significant risk while lending money to customers.  
This project aims to:
- Analyze customer financial behavior
- Identify risk factors before loan approval
- Support data-driven decision-making in banking

---

## 💡 Solution
An interactive **Power BI dashboard** was developed to help banks:
- Evaluate whether a customer is likely to repay a loan
- Analyze loans, deposits, fees, and engagement duration
- Compare performance across gender, income band, nationality, and banking relationship

---

## 🗂️ Dataset Description
The dataset contains **multiple interlinked tables**, connected using primary and foreign keys:

- Banking Relationship  
- Clients – Banking  
- Gender  
- Investment Advisor  
- Period  

These tables collectively represent customer demographics, financial activity, and banking engagement.

---

## 🧹 Data Cleaning & Feature Engineering
The following transformations were applied:

- **Engagement Days**  
  → Number of days a client has been associated with the bank  
- **Engagement Timeframe**  
  → Categorized engagement duration (e.g., `<5 Years`, `<10 Years`, `>20 Years`)
- **Income Band**  
  - Low: `< 100,000`
  - Mid: `< 300,000`
  - High: `> 300,000`
- **Processing Fees**  
  - High Fee Structure → `0.05`
  - Mid Fee Structure → `0.03`
  - Low Fee Structure → `0.01`

---

## 🧮 Key DAX Functions Used
- `SUM`
- `SUMX`
- `DISTINCTCOUNT`
- `SWITCH`
- `DATEDIFF`

Example:
```DAX
Total Clients = DISTINCTCOUNT('Clients - Banking'[Client ID])
