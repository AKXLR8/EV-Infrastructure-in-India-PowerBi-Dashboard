
# ⚡ India EV Readiness Dashboard — Power BI Project

## Overview

The **India EV Readiness Dashboard** is an interactive Power BI report that provides a comprehensive analysis of India’s **Electric Vehicle (EV) ecosystem** and its supporting **charging infrastructure**.
It integrates state-level datasets on **EV registrations, FAME-II charger installations, energization progress**, and **Oil Marketing Companies (OMC) charging networks** to evaluate the nation’s EV readiness.

---

## 🚀 Key Insights

* **Total EVs:** 2 Million
* **Total Chargers Installed:** 23,000
* **Energization Rate:** 5.8% (operational chargers out of total installed)
* **EVs per 10k Chargers:** 5.06 Million
* **Total FAME-II Chargers:** 4,000
* **Total OMC Stations:** 19,000 (81.6% share of total public infrastructure)

---

## 🔍 Dashboard Highlights

### **Page A – Overview**

* **KPIs:** Total EVs, Chargers, Energization Rate, EVs per 10k Chargers
* **Map Visualization:** State-wise EV concentration & readiness
* **Bar Chart:** Top 10 States by Registered EVs
* **Donut Chart:** FAME-II vs OMC Infrastructure Share

### **Page B – Infrastructure Balance**

* **Dual-Axis Chart:** Installed vs Energized FAME-II Chargers by State
* **Donut Chart:** Top 10 States by OMC Charging Stations
* **Energization Rate by State:** Measures operational readiness
* **Gauge Chart:** Target vs Actual OMC Charging Stations (Goal: 1000, Achieved: 933)

### **Page C – Opportunity Analysis**

* **Opportunity Score:** Highlights states needing urgent charger deployment
* **Correlation Plots:** EV density vs Charger count for infrastructure prioritization

---

## ⚙️ Data Model

| Table                     | Description                                             |
| ------------------------- | ------------------------------------------------------- |
| `India_EV_Readiness_2025` | State-wise EV adoption and charging station data        |
| `OMC_Stations`            | Oil Marketing Companies’ public charging station counts |
| `FAMEII_Chargers`         | Installed vs Energized FAME-II chargers                 |
| `EV_Population`           | State-wise registered EV count                          |
| `Opportunity_Score`       | Derived metric evaluating infrastructure imbalance      |

---

## 🧮 Key DAX Measures

```DAX
Energization Rate % =
DIVIDE(
    SUM(India_EV_Readiness_2025[fameii_stations_energized]),
    SUM(India_EV_Readiness_2025[fameii_chargers_installed]),
    0
) * 100

OMC Share % =
DIVIDE(
    SUM(India_EV_Readiness_2025[omc_stations]),
    SUM(India_EV_Readiness_2025[fameii_chargers_installed]) + SUM(India_EV_Readiness_2025[omc_stations]),
    0
) * 100

EVs per 10k Chargers =
DIVIDE(
    SUM(India_EV_Readiness_2025[ev_count]),
    SUM(India_EV_Readiness_2025[fameii_chargers_installed]),
    0
) * 10000
```

---

## 🧭 Insights Summary

* **Uttar Pradesh** and **Maharashtra** lead in both EV adoption and OMC charging station deployment.
* **Maharashtra**, **Tamil Nadu**, and **Karnataka** show strong FAME-II charger installations but moderate energization rates.
* **Gujarat**, **Delhi**, and **Puducherry** show higher energization efficiency (over 25%).
* **OMCs** (IOCL, BPCL, HPCL) contribute over **80%** of India’s public charging infrastructure.

---

## 🛠️ Tools & Technologies

* **Power BI Desktop** — Dashboard design & DAX analytics
* **Excel / CSV (Govt datasets)** — Data preparation
* **Power Query (M Language)** — Data transformation
* **DAX (Data Analysis Expressions)** — KPI & calculated metrics

---

## 📁 Repository Structure

```
EV_Dashboard/
├── data/
│   ├── India_EV_Readiness_2025.csv
│   ├── FAMEII_Chargers.csv
│   ├── OMC_Stations.csv
├── EV_Dashboard.pbix
├── EV Dashboard.pdf
├── README.md
```

---

## 🎯 Objective

To enable **data-driven planning** for India’s EV infrastructure by identifying:

* High EV states with low charger density
* Regions with delayed charger energization
* OMC contributions toward public EV charging network growth

---

