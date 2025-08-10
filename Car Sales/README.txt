Project Overview
================

The project aims to analyze a car sales dataset containing various attributes related to different car models, such as manufacturer details, vehicle specifications, pricing, performance indicators, and sales figures. The primary goal is to identify the data types (dependent or independent variables, and categorical or continuous variables) and establish their roles in predictive modeling. This classification will serve as a foundation for further statistical analysis, machine learning modeling, and business decision-making.

Objectives
==========
Data Understanding – Gain familiarity with the dataset, its structure, and contents.

Variable Classification – Identify each attribute as:

Dependent or Independent: Determine whether the variable is the target to be predicted or a predictor.

Categorical or Continuous: Determine the type of data for statistical and modeling purposes.

Reasoning for Classification – Provide logical explanations for each categorization to ensure transparency.

Documentation – Prepare a structured output for future reference in the modeling phase.

Dataset Details
================
Source: Car sales dataset containing specifications, pricing, and performance metrics of various vehicles.

Total Attributes: 16 columns (features).

Target Variable: Sales_in_thousands – Represents the number of car sales in thousands.

Data Types: A mix of categorical (e.g., Manufacturer, Vehicle_type) and continuous (e.g., Price_in_thousands, Horsepower) variables.

Variable Classification Table
=============================
| Column                  | Dependent / Independent | Category / Continuous | Reason                                                                 |
| ----------------------- | ----------------------- | --------------------- | ---------------------------------------------------------------------- |
| Manufacturer            | Independent             | Categorical           | Identifies the car brand; used as a feature to help predict sales.     |
| Model                   | Independent             | Categorical           | Identifies the specific car model; descriptive feature for prediction. |
| Sales\_in\_thousands    | **Dependent**           | Continuous            | Target variable representing the sales quantity in thousands.          |
| \_\_year\_resale\_value | Independent             | Continuous            | Resale value can influence sales but is not the target itself.         |
| Vehicle\_type           | Independent             | Categorical           | Vehicle classification (e.g., Passenger); impacts sales.               |
| Price\_in\_thousands    | Independent             | Continuous            | Pricing affects sales but is not the target.                           |
| Engine\_size            | Independent             | Continuous            | Vehicle engine size can influence buyer interest and sales.            |
| Horsepower              | Independent             | Continuous            | Performance measure impacting sales appeal.                            |
| Wheelbase               | Independent             | Continuous            | Car dimensions related to segment and market demand.                   |
| Width                   | Independent             | Continuous            | Influences design perception and possibly demand.                      |
| Length                  | Independent             | Continuous            | Dimension that may affect the market segment.                          |
| Curb\_weight            | Independent             | Continuous            | Impacts fuel economy and handling; indirectly affects sales.           |
| Fuel\_capacity          | Independent             | Continuous            | Larger capacity can attract specific buyer segments.                   |
| Fuel\_efficiency        | Independent             | Continuous            | Efficiency is a key buying factor in many markets.                     |
| Latest\_Launch          | Independent             | Categorical           | Launch timing can influence sales figures.                             |
| Power\_perf\_factor     | Independent             | Continuous            | Composite performance indicator that can impact demand.                |

Approach & Methodology:
======================
Data Loading & Inspection – Import the dataset and check data types, missing values, and sample records.

Variable Role Assignment – Determine the dependent variable (Sales_in_thousands) and classify other variables as independent.

Categorical vs. Continuous Identification – Based on data type and real-world interpretation.

Documentation of Reasoning – Provide justification for each classification.

Preparation for Modeling – Use this classification to decide preprocessing steps (encoding, scaling, etc.).

Deliverables:
============
Variable Classification Table – As above.

Formal Documentation – Project overview, methodology, and reasoning for classification.

Prepared Dataset – With clearly marked data types for further analysis.

Future Steps:
============
Perform exploratory data analysis (EDA) to uncover patterns, correlations, and trends.

Handle missing values and prepare features for predictive modeling.

Train and evaluate machine learning models to predict car sales based on given features.

