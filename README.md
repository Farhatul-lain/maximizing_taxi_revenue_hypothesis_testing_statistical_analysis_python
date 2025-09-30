# 🚕 Maximizing Revenue for Taxi Cab Drivers – Payment Type Analysis  

_Analyzing NYC Taxi trip data to understand how **payment type (card vs. cash)** impacts fare amount, passenger behavior, and driver earnings._  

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
- <a href="#dashboard">Dashboards</a>  
- <a href="#how-to-run-this-project">How to Run This Project</a>  
- <a href="#final-recommendations">Final Recommendations</a>  
- <a href="#author--contact">Author & Contact</a>  

---

<h2><a class="anchor" id="overview"></a>Overview</h2>  

This project explores **NYC Taxi trip records**, focusing on whether **payment method** affects revenue.  
By combining statistical testing and regression analysis, we evaluate how **cash vs. card** payments influence fare amount, trip distance, and customer behavior.  

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>  

Taxi drivers aim to **maximize earnings** while maintaining customer satisfaction. This project investigates:  
- Is there a relationship between **fare amount** and **payment type**?  
- Do **card users** take longer/more expensive trips?  
- How can drivers **encourage profitable payment methods** without harming customer experience?  

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>  

- **Source**: NYC Taxi Trip Records  
- **Columns Used**:  
  - `passenger_count`  
  - `payment_type` (Card / Cash)  
  - `fare_amount`  
  - `trip_distance` (miles)  
  - `duration` (minutes)  

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>  

- Python (Pandas, NumPy, Matplotlib, Seaborn, Scipy, Statsmodels)  
- Jupyter Notebook  
- GitHub  

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>  

taxi-revenue-analysis/  
│  
├── README.md  
├── data/  
│   └── taxi_data.csv  
│  
├── notebooks/  
│   └── taxi_revenue_analysis.ipynb  
│  
├── images/  
│   ├── Capture.PNG  
│   ├── Capture1.PNG  
│   └── Capture2.PNG  

---

<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>  

- Filtered dataset to include only relevant columns.  
- Standardized payment types (card vs. cash).  
- Removed invalid/missing values.  
- Engineered features: trip duration and distance.  

---

<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>  

- Distribution of **fare amounts** by payment type.  
- Passenger count vs. payment preference.  
- Trip distance and duration comparison between cash and card payers.  

---

<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>  

1. **Do card users spend more?**  
   - Yes. Average fare for card payments = **$13.7** vs. **$12.25** for cash.  
2. **Are card trips longer?**  
   - Yes. Card trips average **3.23 miles** vs. **2.8 miles** for cash.  
3. **Is the difference significant?**  
   - Hypothesis testing (t-test, p < 0.05) confirms fare differences are statistically significant.  

---

<h2><a class="anchor" id="dashboard"></a>Dashboards</h2>  

### 🧑‍🤝‍🧑 Passenger Count vs. Payment Type  
![Passenger Counts](images/Capture.PNG)  

### 💳 Payment Method Distribution  
![Payment Distribution](images/Capture1.PNG)  

### 🚖 Payment Preferences by Passenger Count  
![Preferences by Passenger Count](images/Capture2.PNG)  

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>  

1. Clone the repository:  
```bash
git clone add_link_here
cd taxi-revenue-analysis
```
2. Install dependencies:
```
pip install -r requirements.txt

```
3. Run the notebook:

jupyter notebook notebooks/taxi_revenue_analysis.ipynb

<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

Promote card payments (customers already prefer them and spend more).

Offer small discounts or loyalty rewards for card usage.

Ensure digital payment systems are reliable and secure.

Train drivers to encourage card transactions for higher earnings.

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Farhat-Ul-Ain**
📧 Email: farhatulainakmal@gmail.com  
🔗 [LinkedIn](www.linkedin.com/in/farhat-ul-ain-akmall-6a1b89374/) 