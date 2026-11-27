# Project Overview
This project focuses on analyzing healthcare operations, patient encounters, financial performance, payer coverage and procedure utilisation using Power BI. 
It uses Power BI and SQL to analyse healthcare encounters, patient flow, claim costs, payer coverage and procedure utilisation. The interactive dashboard presents key findings clearly and helps identify patterns and areas that may need further review.
Project Objectives
•	Understand encounter volumes and patterns over time.
•	Compare encounter classes and review encounter durations.
•	Analyse claim costs and recorded payer coverage.
•	Identify frequently performed procedures and compare average base costs.
•	Document data-quality issues and validate important dashboard measures.
## Dashboard Pages
•	Healthcare Operations Overview — summary indicators, encounter trends and class comparisons.
•	Encounter Operations & Patient Flow — encounter activity and duration analysis.
•	Financial Performance & Payer Coverage — claim cost and payer coverage analysis.
•	Procedure Utilisation & Cost Analysis — procedure frequency and base-cost analysis.
## Data and Tools
The project uses the supplied encounters, procedures, patients, payers, organizations and data dictionary datasets. Power BI was used for data modelling, DAX measures and dashboard development, while SQLite and SQL supported additional analysis and validation.
## Selected Findings
•	27,891 encounter records and 47,701 procedure records.
•	75 encounters (0.27%) have calculated durations above 24 hours.
•	13,586 encounters (48.71%) have zero recorded payer coverage.
•	Total claim cost: 101,514,375.52; average claim cost: 3,639.68.
•	The procedure data contains 163 distinct descriptions.
## Data Limitations
Some encounter and procedure reason fields are missing. A small number of encounters have unusually long calculated durations, and the encounter trend shows a sharp spike in 2014 that needs further investigation. Zero recorded payer coverage does not necessarily mean the patient paid the full claim. These limitations should be considered when interpreting the results.
## Project Files
The project includes the SQL query file and supporting documents covering data quality, KPI definitions, validation evidence and the executive summary. Dashboard screenshots and the Power BI report can also be added to the repository.
## Feedback channel
For feedback, you can contact me on bashirushaibu@gmail.com
