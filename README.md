<div align="center">
  <h1>⚡ Electric Vehicle Analytics Dashboard</h1>

  <p>
    <b>An interactive Power BI dashboard analysing 280,833 registered electric vehicles: who makes them, where they are adopted, how adoption has grown, and how many qualify as clean alternative fuel vehicles.</b>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
    <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge" alt="DAX" />
    <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge" alt="Power Query" />
    <img src="https://img.shields.io/badge/Data%20Visualization-5C6BC0?style=for-the-badge" alt="Data Visualization" />
  </p>

  <img src="screenshots/overview.jpg" width="800" alt="Dashboard overview" />
</div>

---

## 📖 About The Project

**Electric Vehicle Analytics Dashboard** is a university group project (Data Representation and Reporting Techniques, Universiti Teknologi MARA) that turns the public **Electric Vehicle Population** dataset into a four-page interactive Power BI report.

The dataset lists every battery electric (BEV) and plug-in hybrid (PHEV) vehicle registered with the Washington State Department of Licensing: make, model, model year, location, electric range and Clean Alternative Fuel Vehicle (CAFV) eligibility.

---

## 📊 Key Insights

| Metric | Value |
| :--- | :--- |
| Total EVs | **280,833** |
| Battery Electric (BEV) | 225,124 (80.16%) |
| Plug-in Hybrid (PHEV) | 55,709 (19.84%) |
| Most popular manufacturer | **Tesla** (114.8K vehicles) |
| Most popular model | **Tesla Model Y** |
| City with the most EVs | Seattle, WA |
| CAFV eligible | 76,933 (27.39%) |

---

## ✨ Dashboard Pages

1. **Overview:** total EV, BEV and PHEV population, the top 10 manufacturers and a slicer for every make.
2. **Where Are EVs Most Adopted?:** EVs by city, the most popular models, a map of model preference, a county → make → model → city decomposition tree, and average electric range against total EVs by make.
3. **EV Adoption Trend & Vehicle Type Analysis:** registrations by model year, BEV vs PHEV trends and year-on-year adoption growth.
4. **CAFV Eligibility:** a waterfall breakdown of clean vehicle eligibility, the eligibility trend and eligibility by model year.

Every page has a navigation sidebar and a **Reset** button that clears all filters.

---

## 🖼️ Gallery

- **Overview:** <br> <img src="screenshots/overview.jpg" width="700" />
- **Geographic Adoption:** <br> <img src="screenshots/geographic.jpg" width="700" />
- **Adoption Trend:** <br> <img src="screenshots/adoption-trend.jpg" width="700" />
- **CAFV Eligibility:** <br> <img src="screenshots/cafv-eligibility.jpg" width="700" />

---

## 🚀 How To Open

1. Install **Power BI Desktop** (free, Windows).
2. Download `Electric Vehicle Analysis Dashboard.pbix` from this repository and open it.
3. No Power BI? Open `Electric Vehicle Analysis Dashboard.pdf` for a static export of all four pages.

**Dataset:** *Electric Vehicle Population Data*, Washington State Department of Licensing, published on [data.wa.gov](https://data.wa.gov/). The raw CSV (~68 MB) is not included; download it from the source if you want to refresh the report.

---

## 📁 Project Structure

```text
Electric-Vehicle-Analytics-Dashboard/
├── Electric Vehicle Analysis Dashboard.pbix   # Power BI report
├── Electric Vehicle Analysis Dashboard.pdf    # Static export of the four pages
├── screenshots/
└── README.md
```

---

## 👤 Author

**Muhamad Haziq Iqmal bin Mohd Izani** (group project, Group 4)<br>
Universiti Teknologi MARA (UiTM)
