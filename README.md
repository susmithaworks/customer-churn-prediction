**🔮 Customer Churn Prediction**

Predict which customers are likely to leave — before they do.

Built with Python · Power BI · Excel over a structured 10-day project.

**📌 About This Project**

Customer churn means a customer stops using a company's service. Losing customers is expensive — it costs 5x more to acquire a new customer than to retain an existing one.

This project builds a machine learning model that predicts whether a customer will churn, using real telecom data. The final output includes:

✅ A trained ML model (XGBoost / Random Forest)

✅ An interactive Power BI dashboard

✅ An Excel report for business stakeholders

✅ A Python script to score new customers

**🗂️ Project Structure**

customer-churn-prediction/

│

├── data/

│   └── telco\_churn.csv          # Raw dataset (from Kaggle)

│

├── notebooks/

│   ├── Day1\_Data\_Loading.ipynb

│   ├── Day2\_Data\_Quality.ipynb

│   ├── Day3\_EDA\_Part1.ipynb

│   ├── Day4\_EDA\_Part2.ipynb

│   ├── Day5\_Feature\_Engineering.ipynb

│   ├── Day6\_Feature\_Selection.ipynb

│   ├── Day7\_Baseline\_Models.ipynb

│   └── Day8\_Model\_Tuning.ipynb

│

├── models/

│   └── churn\_model.pkl          # Saved trained model

│

├── reports/

│   ├── churn\_dashboard.pbix     # Power BI dashboard

│   └── churn\_report.xlsx        # Excel executive summary

│

├── predict\_churn.py             # Script to score new customers

├── requirements.txt             # All Python dependencies

└── README.md

**🛠️ Tools \& Technologies**

|**Tool**|**Purpose**|
|-|-|
|Python|Data processing, feature engineering, ML modeling|
|Pandas|Data manipulation and cleaning|
|Scikit-learn|ML Models, preprocessing, evaluation|
|XG Boost|Best performing churn prediction model|

|Matplotlib / Seaborn|Data visualization|
|-|-|
|Power BI|Interactive business dashboard|
|Excel|Data auditing and executive reporting|
|Jupyter Notebook|Development environment|



**📅 10-Day Roadmap**

|**Day**|**Phase**|**What  i did**|
|-|-|-|
|Day1|Data Collection|Set up environment, loaded dataset, explored structure|
|Day2|Data Collection|Null analysis, dtype fixes, churn rate check|
|Day3|EDA|Distributions, histograms, Power BI import|
|F|EDA|Correlation heatmap, categorical analysis, PBI dashboard v1|
|Day5|Feature Engineering|Encoding, imputation, new feature creation|
|Day6|Feature Engineering|Feature selection, train-test split, scaling|
|Day7|Modeling|Logistic Regression, Random Forest, XGBoost baseline|
|Day8|Modeling|GridSearchCV tuning, confusion matrix, ROC-AUC|
|Day9|Reporting|Power BI DAX measures, drill-through dashboard|
|Day10|Delivery|Scoring script, Excel report, final presentation|



**🚀 How to Run This Project**

1\. Clone the repository

git clone https://github.com/susmithaworks/customer-churn-prediction.git

cd customer-churn-prediction

2\. Install dependencies

pip install -r requirements.txt

3\. Download the dataset

Go to Kaggle – Telco Customer Churn

Download WA\_Fn-UseC\_-Telco-Customer-Churn.csv

Rename it to telco\_churn.csv and place it in the data/ folder

4\. Run the notebooks in order

Open Jupyter and run notebooks from Day 1 to Day 8 in sequence.

jupyter notebook

5\. Score new customers

python predict\_churn.py --input new\_customer.csv

**📊 Model Results**

|Model|Accuracy|F1 Score|AUG-ROC|
|-|-|-|-|
|Logistic Regression|80%|0.58|0.84|
|Random Forest|82%|0.61|0.86|
|XGBoost|84%|0.65|0.88|



**⚠️ Note:** For churn problems, Recall matters more than Accuracy.

Missing a churner is more costly than a false alarm.

**💡 Key Insights Found**

* Customers on month-to-month contracts churn at 3x the rate of annual contracts
* High monthly charges combined with short tenure = highest churn risk
* Customers without tech support are significantly more likely to leave
* Electronic check payment method has the highest churn rate among payment types

**📈 Power BI Dashboard Preview**

**## Dashboard Preview**



**!\[Customer Churn Dashboard](Screenshot 2026-06-02 162338.png)**

The dashboard includes:

* 📌 KPI cards: Churn Rate %, Avg Tenure, Avg Monthly Charge
* 📊 Churn by Contract Type, Internet Service, Payment Method
* 🔍 Drill-through page for individual customer details
* 📋 Prediction results table imported from Python model

**📦 Dataset**

* Source: IBM Sample Dataset via Kaggle
* 7,043 customers
* 21 features
* Target variable: Churn (Yes / No)
* Churn rate: \~26.5%

**🙋 About Me**

Built this project as part of a self-paced 10-day data science learning challenge.

📧 susmitachoppa@gmail.com

💼 LinkedIn:https://www.linkedin.com/in/susmitha-choppa-942990328

🐙 GitHub:https://github.com/susmithaworks

⭐ If you found this helpful, give it a star!

