# Smart Meter / AMI Analytics Dashboard

## 📌 Project Overview
This project presents an interactive **Smart Meter / Advanced Metering Infrastructure (AMI) Analytics Dashboard** designed to monitor electricity consumption, track peak load demand, evaluate meter communication health, and identify billing or usage anomalies across feeders, zones, and consumer segments.

By transforming cleaned smart meter datasets into visual KPIs and trend charts, this dashboard helps utility teams and operations analysts make faster, data-driven decisions around load management, revenue protection, and meter reliability.

---

## 🎯 Key Objectives
- Track overall energy consumption (`kWh`), active vs. non-communicating smart meters, and billing/collection status at a glance.
- Analyze daily, hourly, and monthly consumption patterns to pinpoint peak and off-peak demand windows.
- Compare usage and meter performance across feeders, regions/circles, and consumer categories (domestic, commercial, industrial).
- Highlight operational exceptions such as non-communicating meters, zero-consumption streaks, sudden load spikes, and unpaid billing alerts.
- Provide interactive filters/slicers so users can drill down by date range, feeder/zone, meter ID, or consumer segment.

---

## 🛠️ Tools & Technologies Used
*(Adjust based on the tool(s) used to build your dashboard)*
- **BI & Visualization:** Power BI / Tableau / Google Looker Studio / Microsoft Excel Dashboard
- **Data Preparation & Querying:** SQL (MySQL), Python (`pandas`, `numpy`), or Power Query / Excel formulas
- **Data Source:** Cleaned Smart Meter / AMI consumption, meter master, and billing logs

---

## 📊 Dashboard Pages / Key Visuals
1. **Executive KPI Summary:**
   - Total Energy Consumed (`kWh`), Total Active Meters, Communication Success Rate (`%`), Non-Communicating Meters, and Pending Billing Alerts.
2. **Consumption & Peak Load Trends:**
   - Time-series line/area charts showing daily/monthly consumption and hourly peak demand distribution.
3. **Feeder & Consumer Segment Breakdown:**
   - Bar/column charts comparing consumption, top-consuming meters, and feeder-wise load concentration.
4. **AMI Health & Exception Monitoring:**
   - Tables and status cards flagging non-communicating meters, zero-usage anomalies, and unpaid consumer accounts for field/audit action.

---

## 📂 Repository Structure
```text
├── dashboard_file/
│   └── smart_meter_ami_dashboard.*    # Dashboard file (.pbix / .twbx / .xlsx / app script)
├── screenshots/
│   ├── 01_executive_overview.png      # Main dashboard overview screenshot
│   └── 02_feeder_anomaly_view.png     # Detailed drill-down & alerts screenshot
├── data_or_queries/
│   └── ami_cleaned_data.*             # Cleaned dataset or SQL/Python source scripts (optional)
└── README.md                          # Project documentation
