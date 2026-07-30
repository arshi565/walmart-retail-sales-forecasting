# Advanced Retail Sales Forecasting & Predictive Store Tiering

**Author:** Arshi Verma  
**Education:** Master of Commerce (Extension) in Business Analytics, UNSW Sydney, Australia  
**Deliverables:** Executive PDF Report (`Arshi_Verma_Advanced_Retail_Report.pdf`) & Dashboard-Ready Dataset (`walmart_advanced_dashboard_ready.csv`)

---

## 📌 Executive Summary
This project addresses retail demand volatility, inventory holding risks, and supply chain inefficiencies by implementing an advanced multi-tier analytical framework. Moving beyond basic descriptive reporting, this project introduces **Store Performance Tiering (High, Medium, Low volume segmentation)** and integrates external macroeconomic indicators (CPI, fuel prices, unemployment, and temperature) to optimize regional stocking strategies.

---

## 🛠️ Key Technical Steps & Methodology
1. **Data Integration & Cleaning:** Merged historical weekly sales, store characteristics, and external features using Python (`pandas`).
2. **Feature Engineering & Store Tiering:** Segmented stores into performance tiers (`Tier 1 High`, `Tier 2 Balanced`, `Tier 3 Low`) using aggregate revenue quantiles.
3. **Macroeconomic Analysis:** Evaluated the impact of CPI, local weather, and unemployment on consumer purchasing behavior.
4. **Automated Executive Reporting:** Generated a publication-quality PDF report using Python (`WeasyPrint`, `Matplotlib`, `Seaborn`).

---

## 📊 Key Analytical Findings
* **Store Format Dominance:** Store Type A outlets exhibit an average weekly sales velocity exceeding **$20,000**, significantly outperforming Type B (~$12,237) and Type C (~$9,519) formats.
* **Holiday Uplift Dynamics:** Holiday trading weeks generate an average weekly revenue spike exceeding **$17,035** compared to standard baseline periods ($15,901).
* **Future Predictive Scalability:** Incorporating machine learning regression models (e.g., XGBoost, Random Forest) will enable automated stockout prevention 4 to 6 weeks in advance of peak holiday surges.

---

## 📂 Repository Structure
```text
├── Arshi_Verma_Advanced_Retail_Report.pdf     # Executive Portfolio Report
├── walmart_advanced_dashboard_ready.csv       # Cleaned & Tiered Dataset for BI Tools
└── README.md                                  # Project Documentation
