Financial Expense Optimization Dashboard

Project Overview
This project focuses on analyzing and optimizing organizational expenses using Power BI.
A financial monitoring dashboard was developed to provide insights into departmental spending, 
monthly expense trends, expense category distribution, and budget performance. 
The dashboard helps management identify overspending areas and take cost-control actions.

Problem Statement
A mid-size enterprise tracks expenses across departments such as HR, IT, Finance, 
Operations, Marketing, Sales, and Admin. Despite stable revenue, rising operational 
costs are reducing profit margins. Management requires better visibility into 
expenses to control costs and improve budgeting decisions.

Objectives
Analyze department-wise expense distribution
Understand monthly spending patterns
Identify expense categories contributing to overspending
Compare actual expenses vs budget
Detect departments exceeding budget limits
Support cost-control and budgeting decisions

Dataset Description
The project uses two main datasets:
1.Expense Table
Month
Department
Expense Category
Amount

2.Budget Table
Department
Expense Category
Budget Amount

Data cleaning was performed to handle missing values, inconsistent naming, and formatting issues.

Data Preparation & Modeling
Cleaned and standardized department and expense category names
Handled missing budget values using average-based estimation
Created a Departments lookup table to avoid many-to-many relationships
Established a star schema for accurate analysis
Created required DAX measures

Key DAX Measures:
Total Expenses
Total Budget
Budget Variance
Monthly Average Expense
Variance Status

Dashboard Features
The dashboard includes:
KPI Cards: Total Expenses, Total Budget, Budget Variance, Departments Over Budget
Bar Chart: Department-wise total expenses
Donut Chart: Expense distribution by category
Line Chart: Monthly expense trend
Clustered Column Chart: Actual expenses vs budget by department
Table: Departments exceeding budget limits
Slicers: Department and Expense Category for interactive filtering

Key Insights
Operations and HR incur the highest expenses
Salary and operational costs are the major expense drivers
Expenses show a gradual increasing trend over months
Certain departments exceed their allocated budgets, indicating cost overruns

Cost-Control Recommendations
Optimize operational and logistics expenses
Review salary and workforce-related costs
Monitor IT and software subscriptions
Conduct monthly budget variance reviews
Use historical data for realistic budget planning

Conclusion
The Financial Expense Monitoring Dashboard provides a comprehensive and 
interactive view of organizational spending. It enables management to 
track expenses, identify inefficiencies, detect budget overruns 
early, and make data-driven financial decisions.

Tools Used
Microsoft Power BI
DAX
Power Query
