# Telecom-Customer-Churn-Analysis
This analysis was conducted as a small project for the women in data science bootcamp that I was in for a month. It basically analyzes the factors that lead to customers leaving a service.

# Executive Summary
Customer churn is a critical issue in the telecommunications industry, as it directly affects revenue, profitability, and long-term growth. Understanding why customers leave a service allows companies to implement targeted strategies to keep their customers. This project focuses on analyzing customer churn patterns using Microsoft Excel and Power BI. The goal is to identify key factors influencing churn and provide data driven insights for decision making.

# Business Objectives
The objectives of this project are:
- To determine the overall customer churn rate 
- To analyze the impact of contract type on customer churn 
- To examine the relationship between customer tenure and churn
- To evaluate how monthly charges influence customer churn

# Dataset Description
The dataset used is the Telco Customer Churn Dataset which has 7043 records and includes the following;
- Customer demographics (gender, senior citizen) 
- Account information (tenure, contract type, payment method) 
- Service details (internet service, add-ons) 
- Financial data (monthly charges, total charges) 
- Target variable: Churn (Yes/No)

# Data Cleaning And Preparation
Data cleaning was performed in Microsoft Excel to ensure data quality and reliability. Steps undertaken include:
- Importing the dataset into Excel
- Converting raw data into a structured Excel Table for easier analysis
- Checking for missing values, especially in the TotalCharges, Tenure, MonthlyCharges and Churn columns of which none of them had no missing values. 
- Checking for duplicate records of which there were none 
- Ensuring correct data types: 
      - Numerical fields ~ numeric format 
      - Categorical fields ~ text format

# Feature Engineering
To enhance analysis and improve interpretability, several new variables were added:
- Actual Total Charges column was added which was a result of Monthly Charges multiplied by Tenure. We observed discrepancies in the dataset values therefore we recalculated the Total Charges. This indicates that customer billing is not constant over time and may include additional charges, discounts or service change. The original Total Charges column was retained after cleaning as it better reflects real customer billing behavior.
- Tenure Group column was created using the IF function because raw numbers are hard to interpret hence grouping them into (0-1 Year, 1-2 Years and 2+ Years) helps simplify analysis of customer lifecycle and helps identify high risk churn periods.
- Monthly Charges Category column was also created using the IF function and customers were categorized into ( low, medium and high) which enables for easier comparison of pricing impact on churn.

# Exploratory Data Analysis 
Exploratory data analysis was conducted using Pivot tables to analyze relationships between variables and churn and to uncover patterns aligned with business objectives.

1. Overall Churn Count/Rate
  - Total Customers: 7043
  - Churned Customers: 1869
  - Churn Rate ≈ 27%
    
Interpretation:
Approximately 1 in 4 customers has left the service.

2. Contract Type vs Churn

Month-to-Month Contracts: 
- High churn (1655 customers)
  
One-Year Contracts: 
- Significantly lower churn (166 customers)
  
Two-Year Contracts: 
- Very low churn (48 customers)
  
Interpretation:
Customers on flexible, short-term contracts are more likely to churn.

3. Payment Method vs Churn
- Electronic check shows the highest churn 
- Credit card and bank transfer show lower churn
  
Interpretation:
Payment convenience and reliability may influence customer retention.

4. Monthly Charges vs Churn
- High charge customers: 2677
  
Observation:
- Higher monthly charges are associated with increased churn
   
Interpretation:
Customers paying more may be more sensitive to pricing.

5. Tenure Group Vs Churn
- New customers are more likely to churn 
- Long-term customers are more stable
  
# Excel Dashboard Development
<img width="692" height="399" alt="image" src="https://github.com/user-attachments/assets/f8dea93c-8dd5-4ca7-b640-2d0a4af9a03e" />
A structured dashboard was created to present insights clearly.

Key Performance Indicators (KPIs)
- Total Customers: 7043
- Churned Customers: 1869
- Month-to-Month Customers: 3875
- High Charge Customers: 2677
  
These KPIs provide a quick overview of customer distribution and churn risk.

Visualizations Included
- Bar Chart: Contract Type vs Churn
- Bar Chart: Payment Method vs Churn
- Pie Chart: Overall churn distribution (73% retained, 27% churned)
- Pie Chart: Monthly charges distribution
- Slicers: Contract and Churn filters
   
Dashboard Purpose

The dashboard allows for:
- Quick identification of churn trends
- Interactive filtering using slicers
- Clear visualization of key risk factors

# Power BI Visualization
<img width="692" height="389" alt="image" src="https://github.com/user-attachments/assets/01abcf6f-533f-4be3-a22b-9b5d31b91ecd" />
The cleaned dataset was imported into Power BI to enhance visualization and interactivity. Power BI improves usability and provides a more dynamic analytical environment. Features included:

- KPI cards (Total Customers, Churn Rate) 
- Interactive charts 
- Slicers for filtering 
- DAX measure for churn rate 

# Key Business Findings
- Month-to-month contracts have the highest churn rate ~
The analysis shows that customers on month-to-month contracts contribute the largest proportion of churn compared to those on one-year or two-year contracts. That implies that month to month contracts provide flexibility with no long-term commitment, making it easier for customers to switch to competitors. This indicates that customers without contractual commitment are less loyal and more sensitive to factors such as pricing, service quality, or competitor offers.
- Customers using electronic checks are more likely to churn ~
Customers who use electronic checks as their payment method exhibit significantly higher churn rates compared to those using credit cards or bank transfers. Electronic check payments may involve more manual processes, delays, or inconvenience compared to automated payment methods. Payment experience plays a role in customer satisfaction. Less convenient or less reliable payment methods may contribute to frustration and eventual churn
- Higher monthly charges are linked to increased churn ~
Customers categorized under high monthly charges show a greater likelihood of churning compared to those in low or medium pricing tiers. Customers paying higher fees may have higher expectations regarding service quality and value. If these expectations are not met, they are more likely to leave. Pricing must align with perceived value. High-cost customers are not only more likely to churn but are also more valuable, making their loss more impactful.
- Short-tenure customers are more likely to leave ~
Customers with a shorter tenure (especially within the first year) demonstrate a higher churn rate compared to long-term customers. New customers are still evaluating the service and may leave if they experience dissatisfaction early on. The early stage of the customer lifecycle is critical. Poor onboarding or initial experiences can lead to rapid customer loss.
- Long-term customers are more stable and valuable ~
Customers with longer tenure (over two years) show significantly lower churn rates and are more likely to remain with the company. Long-term customers tend to build trust and familiarity with the service, making them less likely to switch providers. These customers represent a stable revenue base and should be prioritized for retention strategies and loyalty programs.

# Strategic Recommendations
- Encourage Customers to Switch to Long-Term Contracts ~
Customers on month-to-month contracts showed the highest churn rates, indicating low commitment.

Recommended actions:
- Introduce discounted pricing for customers who upgrade to 1-year or 2-year contracts 
- Offer loyalty rewards such as free data, streaming subscriptions, or service upgrades 
- Provide contract upgrade prompts through SMS, email, or app notifications
  
Expected outcome:
Increased customer retention through stronger commitment and reduced switching behavior.

- Offer Incentives for New Customers to Improve Retention ~
Customers with shorter tenure are more likely to churn, suggesting dissatisfaction in early stages.

Recommended actions:
- Implement a welcome program (e.g., first 3 months discount or bonus data) 
- Provide onboarding support, such as tutorials or customer care follow ups 
- Introduce early engagement campaigns (calls, messages, satisfaction surveys
  
Expected outcome:
Improved customer experience during early stages, leading to reduced early churn.

- Review Pricing Strategies for High-Cost Plans ~
Customers with higher monthly charges tend to churn more frequently, indicating price sensitivity.

Recommended actions:
- Evaluate whether pricing reflects the value of services offered 
- Introduce flexible pricing tiers to cater to different income levels 
- Bundle services (e.g., internet + streaming) to increase perceived value 
- Offer personalized discounts to high-paying but at-risk customers
  
Expected outcome:
Better alignment between pricing and customer expectations, reducing churn among high-value customers.

- Improve Payment Systems to Reduce Friction ~
Customers using certain payment methods (e.g., electronic checks) showed higher churn rates, possibly due to inconvenience or failed transactions.

Recommended actions:
- Promote automated payment options such as bank transfers or card payments 
- Simplify the payment process via mobile apps or USSD platforms 
- Send payment reminders before due dates 
- Reduce payment failures by improving system reliability
  
Expected outcome:
Smoother payment experience, reducing frustration and unintentional churn.

- Target High-Risk Customers with Retention Campaigns ~
Analysis identified high-risk groups such as:
- Month-to-month customers 
- New customers 
- High-paying customers
  
Recommended actions:
- Use data to identify at-risk customers early 
- Launch personalized retention campaigns (discounts, offers, follow-ups) 
- Provide customer support interventions for dissatisfied users 
- Implement a customer feedback system to address issues quickly
  
Expected outcome:
Proactive retention strategies reduce churn and improve customer satisfaction.

# Conclusion
The analysis demonstrates that customer churn is influenced by contract type, pricing, and customer lifecycle stage. Businesses can reduce churn by focusing on high-risk segments and improving customer engagement strategies.

