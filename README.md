# Bike Purchase and Customer Behaviour Analysis Using Microsoft Excel

## Project Overview

This project explores customer purchasing behaviour within the bicycle retail industry using Microsoft Excel.

A publicly available bike purchase dataset obtained from GitHub was analysed to investigate how customer characteristics, including age, income, gender, commuting distance, occupation, education and family size, relate to bicycle purchasing decisions.

The project demonstrates an end-to-end data analytics workflow, covering data cleaning, data transformation, exploratory data analysis, customer segmentation and interactive dashboard development.

## Business Problem

Understanding customer purchasing behaviour is essential for businesses seeking to improve sales performance, identify potential customers and develop effective marketing strategies.

This project investigates customer characteristics associated with bicycle purchases and provides analytical insights that could support customer segmentation, targeted advertising and commercial decision-making.

## Project Objectives

- Clean and prepare customer purchasing data using Microsoft Excel.
- Identify and remove duplicate records.
- Develop calculated columns using Excel formulas.
- Categorise customers into different age brackets.
- Investigate relationships between customer characteristics and purchasing decisions.
- Analyse purchasing behaviour across income and gender groups.
- Evaluate purchasing patterns across commuting distances.
- Develop PivotTables and PivotCharts.
- Create an interactive Excel dashboard.
- Communicate meaningful business insights through data visualisation.

## Technologies and Tools

- Microsoft Excel
- Excel Formulas and Functions
- IF and Nested IF Statements
- PivotTables
- PivotCharts
- Excel Slicers
- Exploratory Data Analysis
- Customer Segmentation
- Interactive Dashboard Development
- Git and GitHub

## Dataset Overview

The dataset contains customer demographic, socioeconomic and purchasing information relating to bicycle purchases.

### Key Variables

| Variable | Description |
|---|---|
| Age | Customer age |
| Gender | Customer gender |
| Income | Customer income |
| Education | Customer educational qualification |
| Occupation | Customer occupational category |
| Children | Number of children |
| Commute Distance | Customer commuting distance |
| Purchased Bike | Whether the customer purchased a bicycle |
| Age Brackets | Derived variable used to categorise customers by age |

## Data Cleaning and Preparation

The original dataset was preserved in a separate worksheet before performing data cleaning and transformation.

The data preparation process included:

- Preserving the original source data.
- Creating a dedicated working worksheet.
- Inspecting customer records.
- Identifying and removing duplicate entries.
- Reviewing data consistency.
- Preparing relevant variables for further analysis.

This approach maintained the availability of the original dataset while allowing changes to be performed on a separate working copy.

## Data Transformation

Excel formulas were used to transform existing variables into more meaningful analytical categories.

IF and nested IF statements were applied to create calculated columns, including age brackets.

Customers were categorised into three age groups:

- Adolescents.
- Middle-aged customers.
- Older customers.

This transformation supported customer segmentation and allowed purchasing behaviour to be compared across different age groups.

## Exploratory Data Analysis

PivotTables were created to summarise customer information, aggregate purchasing records and investigate relationships between customer characteristics and bicycle purchases.

The analysis focused on three main areas:

- Bicycle purchases by customer age bracket.
- Average customer income by gender and purchase status.
- Bicycle purchases by commuting distance.

PivotCharts were subsequently developed from the aggregated results to communicate analytical findings visually.

## Interactive Excel Dashboard

An interactive dashboard was developed to consolidate customer purchasing information into a single reporting interface.

### Dashboard Components

| Visualisation | Chart Type | Analytical Purpose |
|---|---|---|
| Customer Age Brackets | Line chart | Compare bicycle purchasing behaviour across age groups |
| Average Income by Purchase Status | Clustered column chart | Compare average income across gender and purchasing groups |
| Customer Commute | Line chart | Investigate purchasing patterns across commuting distances |

### Interactive Filters

Excel slicers enable users to explore the dashboard across three customer characteristics.

**Occupation**

- Clerical
- Management
- Manual
- Professional
- Skilled Manual

**Education**

- Bachelor's Degree
- Graduate Degree
- High School
- Partial College
- Partial High School

**Number of Children**

- Zero to five children

These filters allow users to investigate customer segments and explore how purchasing behaviour varies across different demographic and socioeconomic characteristics.

## Key Findings and Insights

### Age and Purchasing Behaviour

Middle-aged customers accounted for the highest number of bicycle purchases compared with adolescent and older customer groups.

Within the middle-aged category, the number of customers who purchased bicycles exceeded the number who did not.

This suggests that middle-aged customers represent an important customer segment within the dataset.

### Income and Purchasing Behaviour

Customers who purchased bicycles recorded higher average incomes than customers who did not purchase bicycles across both male and female customer groups.

Male customers who purchased bicycles recorded the highest average income among the groups displayed.

The results suggest an association between customer income and bicycle purchasing behaviour.

### Commute Distance and Purchasing Behaviour

Customers commuting between zero and one mile recorded the highest number of bicycle purchases.

Customers commuting ten miles or more recorded considerably fewer purchases.

Purchases also exceeded non-purchases within the two-to-five-mile commuting category.

These findings provide a basis for investigating the relationship between commuting requirements and bicycle demand.

## Business Recommendations

Based on the observed purchasing patterns, further commercial analysis could focus on:

- Evaluating middle-aged customers as a potential target market.
- Investigating the relationship between income and customer purchasing preferences.
- Exploring marketing opportunities among customers with shorter commuting distances.
- Developing customer-specific promotional strategies.
- Using occupation, education and family size to investigate more detailed customer segments.
- Comparing purchase conversion rates across customer groups before making marketing decisions.

## Technical Skills Demonstrated

- Microsoft Excel
- Data cleaning and transformation
- Duplicate record removal
- Data quality management
- Excel formulas
- Nested IF statements
- Calculated column development
- Data categorisation
- Customer segmentation
- PivotTables
- PivotCharts
- Excel slicers
- Exploratory data analysis
- Interactive dashboard development
- Data visualisation
- Analytical interpretation
- Business Intelligence reporting

## Workbook Structure

The Excel workbook is organised into four worksheets:

| Worksheet | Purpose |
|---|---|
| `bike_buyers` | Original customer dataset |
| `Working sheet` | Data cleaning and transformation |
| `Pivot table` | Aggregated analytical summaries |
| `Dashboard` | Interactive data visualisation and reporting |

This structure separates raw data, data preparation, analytical calculations and dashboard presentation.

## Project Limitations

- The analysis is based on a historical, publicly available dataset.
- Customer counts may reflect differences in the size of each customer segment.
- Higher purchase counts do not necessarily indicate higher purchase conversion rates.
- The observed relationships do not establish causation.
- Additional statistical analysis would be required to determine which customer characteristics are significant predictors of bicycle purchases.

## Future Improvements

- Calculate customer purchase conversion rates across demographic groups.
- Investigate the combined influence of income, age and commuting distance.
- Introduce additional customer segmentation techniques.
- Automate data preparation using Power Query.
- Develop a Power BI version of the dashboard.
- Apply statistical tests to evaluate relationships between customer characteristics and purchasing decisions.
- Develop a Logistic Regression classification model to predict bicycle purchasing behaviour.
- Compare predictive performance with alternative machine learning models.

## Accessing the Interactive Dashboard

The complete Excel workbook is available within this GitHub repository.

To explore the interactive dashboard:

1. Download the Excel workbook.
2. Open the workbook in Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the occupation, education and children slicers to explore customer purchasing behaviour.

Downloading the workbook provides access to the complete interactive functionality.

## Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw customer data into structured analytical information and meaningful business insights.

By combining data cleaning, conditional formulas, customer segmentation, PivotTables, PivotCharts and interactive slicers, the project showcases an end-to-end Business Intelligence workflow.

The analysis highlights relationships between bicycle purchasing behaviour and customer characteristics, including age, income and commuting distance, providing a foundation for further customer analytics and targeted marketing.

## Author

**Ola Olupeka — Data Analyst**

Microsoft Excel | SQL | Python | Power BI | Customer Analytics | Data Visualisation | Business Intelligence
