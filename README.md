
# 🧾 Vendor Performance Analysis – Retail Inventory & Sales

_Analyzing vendor efficiency and profitability to support strategic purchasing and inventory decisions using SQL, Python, and Power BI._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#exploratory-data-analysis-eda">Exploratory Data Analysis (EDA)</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project involves analysis of Marketing Campaign of a company on two major online platform of Instagram Advertizing and Google Ads . A/B Testig along with Regression and Time Series Analysis is performed to determine the better platform for advertizing campaign. 

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

As a marketing agency , our primary objective is to maximize the return on investment (ROI) for our clients' advertizing campaigns . We have conducted two ad campaign , one on Instagram Ads and other on Google Ads and we need to determine which platform yields better performance in terms of number of clicks , conversion and overall cost-effectiveness . By identifying the most effective platform , we can allocate our resources more efficiently and optimize our advertizing strategies to deliver better outcomes for our clients.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- Marketing Campaign Data of a company of three years from 2023 to 2025 saved in `/data/` folder .

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Google Colab (as Notebook platform)
- Python (Pandas, Matplotlib, Seaborn, SciPy , Statsmodel , Sklearn )
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Repository Structure</h2>

```
Marketing_Campaign_Analyis_AB_Testing_RegressionAnalysis/
│
├── README.md
├── .gitignore
├── MarketingCampaignAnalysis_A/BTesting_RegressionAnalysis_FinalReport.pdf
│
├── notebooks/                  # Jupyter notebooks
│   ├── A/BTesting_and_RegressionAnalysis_MarketingCampaign.ipynb

```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Removed transactions with:
  - Gross Profit ≤ 0
  - Profit Margin ≤ 0
  - Sales Quantity = 0
- Created summary tables with vendor-level metrics
- Converted data types, handled outliers, merged lookup tables

---
<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>

**Negative or Zero Values Detected:**
- Gross Profit: Min -52,002.78 (loss-making sales)
- Profit Margin: Min -∞ (sales at zero or below cost)
- Unsold Inventory: Indicating slow-moving stock

**Outliers Identified:**
- High Freight Costs (up to 257K)
- Large Purchase/Actual Prices

**Correlation Analysis:**
- Weak between Purchase Price & Profit
- Strong between Purchase Qty & Sales Qty (0.999)
- Negative between Profit Margin & Sales Price (-0.179)

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

1. **Brands for Promotions**: 198 brands with low sales but high profit margins
2. **Top Vendors**: Top 10 vendors = 65.69% of purchases → risk of over-reliance
3. **Bulk Purchasing Impact**: 72% cost savings per unit in large orders
4. **Inventory Turnover**: $2.71M worth of unsold inventory
5. **Vendor Profitability**:
   - High Vendors: Mean Margin = 31.17%
   - Low Vendors: Mean Margin = 41.55%
6. **Hypothesis Testing**: Statistically significant difference in profit margins → distinct vendor strategies

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

- Power BI Dashboard shows:
  - Vendor-wise Sales and Margins
  - Inventory Turnover
  - Bulk Purchase Savings
  - Performance Heatmaps

![Vendor Performance Dashboard](dashboard_image/VendorPerformanceAnalysisDashboard.jpg)

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/yourusername/vendor-performance-analysis.git
```
2. Load the CSVs and ingest into database:
```bash
python scripts/ingestion_db.py
```
3. Create vendor summary table:
```bash
python scripts/get_vendor_summary.py
```
4. Open and run notebooks:
   - `VendorPerformanceAnalysis_EDA.ipynb`
   - `VendorPerformanceAnalysis_FinalAnalysis.ipynb`
5. Open Power BI Dashboard:
   - `VendorPerformanceAnalysis_Dashboard.pbix`

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Diversify vendor base to reduce risk
- Optimize bulk order strategies
- Reprice slow-moving, high-margin brands
- Clear unsold inventory strategically
- Improve marketing for underperforming vendors

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Gaurav Vajpayee**  
📧 Email: gauravvajpayee99@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/gaurav-vajpayee/)  
🔗 [Portfolio](https://gauravvaj.github.io/AnalyticsPortfolio2.0/)
