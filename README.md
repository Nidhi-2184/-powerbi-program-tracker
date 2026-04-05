# 📊 IoT Program Tracker – Power BI Dashboard

A ready-to-use Power BI dashboard template for Technical Program Managers handling multi-program delivery.

## 🎯 What This Solves

Managing 5+ concurrent programs means data is scattered across spreadsheets, emails, and Jira boards. This dashboard centralises everything into one view — status, risks, velocity, and milestones.

## 📸 Dashboard Sections

| Page | What It Shows |
|------|--------------|
| **Executive Summary** | RAG status across all programs, milestone health, open risks |
| **Program Deep Dive** | Per-program burndown, sprint velocity, blockers |
| **Team Tracker** | Capacity vs. allocation, delivery efficiency per team |
| **MIS Report** | Weekly auto-generated management report view |

## 🛠️ Built With

- **Power BI Desktop** (free)
- **Power Query** – data transformation & cleanup
- **DAX** – calculated KPIs and dynamic measures
- **Excel / CSV** – data source (plug in your own data)

## 🚀 How to Use

1. Download `IoT_Program_Tracker.pbix`
2. Open in Power BI Desktop (free download from Microsoft)
3. Replace sample data with your own Excel/CSV files
4. Publish to Power BI Service for team sharing

## 📁 Files

```
📂 powerbi-dashboard
 ┣ 📊 IoT_Program_Tracker.pbix       ← Main dashboard file
 ┣ 📄 sample_data.xlsx               ← Sample dataset to get started
 ┣ 📄 data_dictionary.md             ← Column definitions & KPI formulas
 ┗ 📄 README.md
```

## 💡 Key KPIs Tracked

- **Delivery Efficiency %** = Tasks Completed / Tasks Planned × 100
- **Program Health Score** = Weighted avg of scope, schedule, budget RAG
- **Sprint Velocity** = Story points completed per sprint (rolling 4-week avg)
- **Risk Exposure Index** = Open risks × Impact score

## 🤝 Use Case

Originally built to manage IoT hardware + firmware delivery programs at VVDN Technologies. Adapted for any multi-program tech environment.

---

*Built by [Nidhi Singh](https://linkedin.com/in/nidhi-bhuker) · TPM @ VVDN Technologies*
