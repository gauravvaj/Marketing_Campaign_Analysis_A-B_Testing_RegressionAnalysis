
# 🧾 Marketing Campaign Analysis - A/B Testing and Regression Analysis 

_Analyzing marketing campaign data of two advertising platforms using python._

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

- Converted data types of the columns into proper format required for further analysis.
- Created category columns based on the number of conversions per day.
- Created dataframes with sorting columns important for further Hypothesis Testing and Regression Analysis.

---
<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>

**Comparing Campaign Performance:**
- The histograms of the clicks and conversions of Instagram Ads showed us  that the data is distributed somewhat similar to normal distribution with no outliers .
- The histograms of the clicks and conversions of Google Ads showed us  that the data is distributed in multiple peak formation with no outliers .

**Categorization of the days based on number of conversions per day:**
- Instagram Ads have more number of days in higher conversions category than Google Ads. In-fact there are no days in '11-15' and 'more than 15' conversions category for Google Ads which indicates a need to review the strategies and what external factors are causing such numbers .
- We can see that Google Ads have more days in the low conversion category of 'less than 6 ' and '6-10'.
- The overall number of conversions are also more in Instagram Ads than Google Ads.

**Correlation Analysis:**
- The correlation coefficient between Instagram Ad Clicks correlation and Instagram Ad Conversion is 0.833 which shows they are highly correlated and this correlation is used in regression analysis as well .

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

### **Hypothesis Testing:** <br>
- **Null Hypothesis (H0)** : There is no difference in the number of conversions between Instagram Ads and Google Ads , or the number of conversions from Google Ads are more than the number of conversions from Instagram .<br>
**H0 : μ_InstagramAds <= μ_GoogleAds** <br>
- **Alternate Hypothesis(H1)** : The number of conversions from Instagram is more than the number of conversions from Google Ads . <br>
**H1 : μ_InstagramAds > μ_GoogleAds**<br>
- **Results from Hypothesis Testing** <br>
1. The Mean number of conversions from Instagram Ads is 11.73 which is substantially higher than the mean number of conversions from Google Ads which is 5.97 . This suggests on average Instagram Advertising is more effective than Google Advertising.<br>
2. T-statistics (58.55) is a measure of difference between means of the two groups relative to the variation within the groups . Larger T_statistics shows greater difference between two groups.<br>
3. P-Value (0.0) shows it is smaller than the decided significance level indicating strong evidence against null hypothesis.
Instagram Advertising appears to be more effective in generating conversion/sales than Google Ads .<br>

### **Regression Analysis:**

1. Regression model was created using Instagram Ad Clicks as independent columnn and Instagram Ad Conversions as dependent column .
2. Results from Regression Model creation : <br>
   Accuracy (R2 score) = 69.44 % <br>
   Mean Squared Error =  2.41 
3. From  the model some values were predicted , example : <br>
   - For 50 Clicks , Expected Conversions : 12.89
   - For 90 Clicks , Expected Conversions : 20.88

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/gauravvaj/Marketing_Campaign_Analysis_A-B_Testing_RegressionAnalysis
```
2. Open and run notebooks:
   - `A_BTesting_and_RegressionAnalysis_MarketingCampaign.ipynb`
3. Open Report PDF for fully understanding the project:
   - `MarketingCampaignAnalysis_A_BTesting_RegressionAnalysis_FinalReport.pdf`

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Instagram Ad campaign proved out to be more beneficial for the company in terms getting more conversion/sales as compare to Google Ads .

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Gaurav Vajpayee**  
📧 Email: gauravvajpayee99@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/gaurav-vajpayee/)  
🔗 [Portfolio Website](https://gauravvaj.github.io/AnalyticsPortfolio2.0/)
