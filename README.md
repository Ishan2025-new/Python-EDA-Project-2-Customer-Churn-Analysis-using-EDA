# Customer Churn Analysis using EDA

## Project Overview

**Customer Churn Analysis using EDA** is an exploratory data analysis project that investigates customer churn in a telecom/customer service context. The analysis identifies key factors associated with customer churn and provides business recommendations for retention.

## Project Purpose

This project performs exploratory data analysis on customer churn data to:
- Understand the overall churn rate and distribution
- Identify key drivers and patterns associated with churn
- Provide actionable business recommendations for customer retention
- Demonstrate EDA techniques using Python data science tools

## Data Source

- **Dataset:** `churn_data.csv` — 7,043 customer records with 21 columns
- **Columns include:** customerID, gender, SeniorCitizen, Partner, Dependents, tenure, PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies, Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges, Churn

## Key Findings

### Overall Statistics
- **26.54%** overall customer churn rate

### Key Churn Drivers
- **Short tenure:** Customers with 1-2 months tenure have higher churn rates
- **Month-to-month contracts:** Significantly higher churn compared to annual contract customers
- **Payment method:** Electronic check users churn more than other payment methods
- **Internet service:** Fiber optic customers show higher churn than DSL
- **Additional services:** Customers without Online Security, Tech Support, Online Backup, or Device Protection have higher churn

### Demographics
- **Senior citizens** have higher churn rates
- **Gender** does not significantly correlate with churn

## Business Recommendations

1. **Targeted retention campaigns** for early churn indicators (short tenure, month-to-month contracts)
2. **Encourage contract upgrades** — incentivize month-to-month customers to switch to 1- or 2-year contracts
3. **30-90 day onboarding/early engagement program** to improve early customer experience
4. **Service bundles** — offer bundles for Online Security, Tech Support, Online Backup, and Device Protection
5. **Investigate Fiber Optic** service quality and pricing to address higher churn
6. **Encourage automatic payment methods** to reduce churn from electronic check users
7. **Enhanced senior citizen support** with personalized retention offers

## Project Structure

```
Customer Churn Analysis using EDA/
├── churn_data.csv              # Raw customer data (7,043 records, 21 columns)
├── Customer Churn using EDA.ipynb  # Jupyter Notebook with EDA analysis (32 cells)
├── Customer Churn Analysis Report.pdf  # Formal report summarizing findings
├── Customer Churn using EDA.pdf    # PDF version of the analysis report
├── requirements.txt            # Project dependencies
├── .gitignore                  # Ignores .ipynb_checkpoints and .venv/
```

## Technical Details

### Notebook Analysis (32 cells)
The Jupyter notebook performs:

1. **Data loading** and inspection
2. **Data cleaning** — replacing blank TotalCharges values, converting data types
3. **Univariate analysis** — churn distribution, tenure distribution
4. **Bivariate analysis** — churn by contract, payment method, senior citizen status
5. **Multi-feature analysis** — 3x3 grid of service features vs. churn
6. **Feature listing** and summary statistics

### Visualizations
- Pie charts and bar charts for churn distribution
- Count plots by gender, senior citizen status, contract type, and payment method
- Histogram for tenure distribution
- Multi-plot grid showing various service features
- Correlation analysis via cross-tabulation

### Dependencies
See `requirements.txt` for the full list of required Python packages.

## Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

### Installation
1. Clone or download this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `Customer Churn using EDA.ipynb` to explore the analysis

### Running the Analysis
```bash
jupyter notebook Customer Churn using EDA.ipynb
```

## About the Data

The dataset contains customer information for a telecom company, including:
- Customer demographics (gender, senior citizen status, partner, dependents)
- Service details (phone service, internet service type, multiple lines, online security, backup, device protection, streaming TV/movies)
- Contract terms (contract type, paperless billing)
- Payment methods
- Financial metrics (monthly charges, total charges)
- Churn status (whether the customer churned or not)

## License

This project is for educational and analytical purposes. The dataset is synthetic/simulated for demonstration of EDA techniques.