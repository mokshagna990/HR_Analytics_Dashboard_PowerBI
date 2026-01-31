# HR Dashboard - Power BI Analytics Project

A comprehensive Human Resources analytics dashboard built with Power BI, providing actionable insights into employee data, promotions, retrenchments, and workforce demographics.

![HR Dashboard](./home_page.png)

## 📊 Project Overview

This interactive Power BI dashboard analyzes HR data for a workforce of **1,470 employees**, delivering insights across multiple dimensions including gender distribution, job satisfaction, promotions, retrenchments, and employee demographics.

### Key Metrics
- **Total Employees**: 1,470
- **Gender Distribution**: 60% Male (882) | 40% Female (588)
- **Employees Due for Promotion**: 72 (4.90%)
- **Employees Due for Retrenchment**: 117 (8.0%)
- **Active Employees**: 1,353 (92.0%)
- **High Employee Rating**: 84.6%

## 🎯 Dashboard Features

### **Home Page**
The landing page provides an overview with:
- Total employee count and gender breakdown
- Lists of employees due for promotion (72 employees)
- Lists of employees scheduled for retrenchment (117 employees)
- Quick navigation to detailed analytics

### **Action Page**
Detailed departmental and role-based analysis:
- **Promotion & Retrenchment by Department**: Stacked bar chart showing Research & Development, Sales, and Human Resources
- **Employee Distribution by Job Satisfaction**: Breakdown across High, Low, and Medium satisfaction levels
- **Overtime Analysis**: Pie chart showing employees working overtime vs. regular hours
- **Employee Rating Distribution**: 84.6% high rating, 15.4% low rating
- **Job Role Matrix**: Comprehensive table showing total employees, promotions, and retrenchments by role

### **Detail Page**
In-depth workforce analytics:
- **Service Years Distribution**: Horizontal bar chart showing employee tenure (1-10 years)
- **Job Level View**: Bar chart displaying employee distribution across 5 job levels
- **Distance from Office**: Donut chart categorizing employees by proximity (Close, Very Close, Very Far)
- **Promotion Status**: 95.10% not due for promotion, 4.90% due for promotion
- **Retrenchment Metrics**: 117 employees (8.0%) scheduled for next retrenchment

## 📁 Project Structure

```
HR Dashboard Practice/
├── HR dashboard.pbix          # Power BI dashboard file
├── HR Analytics Data.csv      # Primary dataset
├── HR employee data.csv       # Employee information dataset
├── HR Dashboard.mp4           # Dashboard walkthrough video
└── README.md                  # Project documentation
```

## 📈 Data Sources

The dashboard utilizes two CSV datasets:

1. **HR Analytics Data.csv** (230 KB)
   - Comprehensive employee analytics data
   - Includes performance metrics, satisfaction scores, and demographic information

2. **HR employee data.csv** (31 KB)
   - Employee master data
   - Contains employee names, job roles, departments, and service details

## 🔍 Key Insights

### Departmental Analysis
- **Research & Development**: Highest employee count with significant promotion and retrenchment activity
- **Sales**: Moderate workforce with balanced promotion/retrenchment ratio
- **Human Resources**: Smallest department with minimal retrenchment

### Job Roles
- **Healthcare Representative**: 131 employees (16 promotions, 13 retrenchments)
- **Manufacturing Director**: 145 employees (4 promotions, 9 retrenchments)
- **Manager**: 102 employees (22 promotions, 44 retrenchments)
- **Laboratory Technician**: 259 employees (3 promotions, 5 retrenchments)

### Workforce Demographics
- **Service Years**: Majority of employees have 5 years (196) and 1 year (171) of service
- **Job Levels**: Concentration at Level 1 (543 employees) and Level 2 (534 employees)
- **Distance from Office**: 33.39% live very close, 20.48% very far, 16.86% close

## 🛠️ Technologies Used

- **Power BI Desktop**: Dashboard development and visualization
- **DAX (Data Analysis Expressions)**: Calculated measures and KPIs
- **Power Query**: Data transformation and cleaning
- **CSV**: Data source format

## 🚀 Getting Started

### Prerequisites
- Microsoft Power BI Desktop (latest version)
- Windows 10 or later / macOS with Power BI support

### Installation

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   ```

2. **Open the Power BI file**
   - Launch Power BI Desktop
   - Open `HR dashboard.pbix`

3. **Refresh data (if needed)**
   - Click on "Refresh" in the Home ribbon
   - Ensure CSV files are in the same directory

### Viewing the Dashboard

1. Navigate through pages using the left sidebar:
   - **Home**: Overview and employee lists
   - **Action**: Departmental and role analysis
   - **Detail**: Workforce demographics and trends

2. Use interactive filters and slicers to drill down into specific segments

## 📊 Dashboard Pages Preview

### Home Page
![Home Page](./home_page.png)
*Overview of total employees, gender distribution, and promotion/retrenchment lists*

### Action Page
![Action Page](./action_page.png)
*Departmental analysis, job satisfaction, overtime, and role-based metrics*

### Detail Page
![Detail Page](./detail_page.png)
*Service years, job levels, distance from office, and detailed statistics*

## 💡 Use Cases

- **HR Planning**: Identify promotion candidates and plan succession strategies
- **Workforce Optimization**: Analyze retrenchment needs and optimize headcount
- **Diversity Monitoring**: Track gender distribution across departments and roles
- **Employee Satisfaction**: Monitor job satisfaction levels and overtime patterns
- **Strategic Decision Making**: Data-driven insights for HR policy formulation

## 📝 Future Enhancements

- [ ] Add time-series analysis for trend identification
- [ ] Implement predictive analytics for attrition forecasting
- [ ] Include salary and compensation analysis
- [ ] Add employee performance tracking over time
- [ ] Integrate with live HR management systems
- [ ] Create mobile-optimized views

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📧 Contact

For questions or feedback regarding this project, please reach out through:
- GitHub Issues
- Email: [Your Email]
- LinkedIn: [Your LinkedIn Profile]

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Note**: This dashboard is created for educational and portfolio purposes. The data used is anonymized and does not represent any real organization.
