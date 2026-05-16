# Website Traffic Analysis — Project 2
**SyntecxHub | Created with Python + Matplotlib**

---

## Folder Structure

```
website_traffic_analysis/
│
├── data/
│   └── traffic_data.csv          ← Raw dataset (75 rows, 15 columns)
│
├── scripts/
│   ├── 01_data_cleaning.py       ← Data clean & preprocess
│   ├── 02_eda.py                 ← Overall KPIs & daily trends
│   ├── 03_traffic_sources.py     ← Organic/Paid/Referral analysis
│   ├── 04_engagement_metrics.py  ← Device, session duration, bounce rate
│   ├── 05_conversion_pages.py    ← Conversion rate & page performance
│   └── 06_dashboard.py           ← HTML dashboard generator
│
├── outputs/
│   ├── cleaned_data.csv          ← Cleaned & enriched dataset
│   └── charts/
│       ├── 02_daily_overview.png
│       ├── 03_traffic_sources.png
│       ├── 04_engagement.png
│       └── 05_conversion_pages.png
│
├── dashboard/
│   └── index.html                ←  Open in browser for full dashboard
│
└── README.md                     ← This file
```

---

## Key Findings

| Metric              | Value       |
|---------------------|-------------|
| Total Sessions      | 41,177      |
| Total Users         | 34,730      |
| Total Revenue       | ₹6,43,100   |
| Avg Bounce Rate     | 50.1%       |
| Overall Conv. Rate  | 5.99%       |
| Avg Session Time    | 165 seconds |

### Traffic Sources
-  **Organic** — maximum sessions (18,560)
-  **Email** — maximum conversion rate (14.92%)
-  **Paid** — maximum revenue (₹3,11,100)

### Top Pages
- `/home` — Most visited
- `/products` — 8% conversion rate
- `/pricing` — Highest conv rate (14.92%)

### Devices
-  Mobile — 50% traffic (best engagement)
-  Desktop — 47% traffic
-  Tablet — High bounce rate (60.58%) ← Optimized!

---

##  Tech Stack
- **Python 3.x**
- **Pandas** — Data manipulation
- **Matplotlib** — Charts & visualizations
- **HTML/CSS** — Dashboard
