# Macroeconomics-Africa-automated-report
Automated ETL pipeline for African macroeconomic data, integrating World Bank, IMF, and UNDP datasets into Google Sheets for analysis, dashboards, and reporting using Python.

# Project Overview

The Africa Economic Profile project is an automated Business Intelligence solution designed to generate country-level economic and governance profiles for African nations.

The solution combines data from multiple international organizations, automates data collection through APIs, processes and standardizes the information using Google Apps Script, and presents it through executive dashboards built in Google Sheets.

The project was developed for OpenGov Africa to provide decision-makers, researchers, and volunteers with a centralized platform for monitoring macroeconomic, institutional, and development indicators across African countries.


## 🌍 Live Interactive Dashboard

The complete interactive dashboard is available online in **Google Sheets**.

The file is shared in **read-only mode**, allowing users to explore the dashboards and interact with filters without modifying the original project.

🔗 **[View the Interactive Dashboard](https://docs.google.com/spreadsheets/d/1-JOEHriu0YnJchoB4XWLI0oWUMsHz8tdy1ECyyv8ezg/edit?usp=sharing)**


# Project Objectives

- The project aims to:

Automate the collection of economic and governance indicators from trusted international sources.
Eliminate manual data updates through ETL automation.
Standardize indicators from multiple organizations into a unified data model.
Generate executive country profiles.
Facilitate cross-country comparison.
Support evidence-based policy analysis.
Provide interactive dashboards for monitoring development indicators.

# Data Sources

The project integrates information from internationally recognized organizations:

World Bank (WDI)

Economic indicators including:

GDP
GDP Growth
GDP Per Capita
Inflation
Population
Trade
Infrastructure
Education
Health
Poverty
Agriculture
Industry
Services

# International Monetary Fund (IMF)

Macroeconomic indicators such as:

Exchange Rates
Inflation
Fiscal indicators (where available)

# African Development Bank (AfDB)

Regional development indicators and complementary statistics.

# UNDP

Human Development indicators.

# Worldwide Governance Indicators (World Bank)

Institutional quality indicators:

Political Stability
Government Effectiveness
Regulatory Quality
Rule of Law
Control of Corruption
Voice and Accountability


#  Project Architecture

The solution follows an automated ETL workflow:

External APIs
       │
       ▼
Google Apps Script
       │
       ▼
Data Cleaning
       │
       ▼
Data Transformation
       │
       ▼
Master Data Table
       │
       ▼
Dashboard Calculations
       │
       ▼
Executive Dashboards

# Data Model

The project uses a centralized Master Data Table where all indicators are normalized into a unified structure.

The model includes:

Country
Country Code
Year
Indicator
Indicator Code
Value
Source
Category

This structure allows dashboards to dynamically filter by:

Country
Year
Indicator
Category

while keeping calculations centralized and scalable.

# Template Dashboard

![Template Dashboard](https://raw.githubusercontent.com/jeisteve999/AFRICA-ECONOMIC-PROFILE-----AUTOMATED-REPORT/main/template.png)

Purpose

The Template Dashboard serves as the executive summary of each country.

Its objective is to provide a concise overview of the country's economic, demographic, institutional, and development profile before users explore the detailed analytical dashboards.

Main Sections
Country Information

Displays:

Country
Year
Last Update
Data Sources

# Country Snapshot

Provides a quick overview of key national indicators including:

Population
GDP
GDP per Capita
GDP Growth
Inflation
Life Expectancy
Exchange Rate

Each indicator includes a historical sparkline to visualize long-term trends.

# Economic Performance

Summarizes macroeconomic performance through indicators such as:

GDP Growth
Inflation
Interest Rate
Labor Productivity
Unemployment
Labor Force Participation

# External Sector

Presents international trade performance:

Exports
Imports
Trade Balance
Trade Openness
Foreign Direct Investment
Remittances
Foreign Exchange Reserves
Human Development

Includes social indicators such as:

Poverty
Gini Coefficient
Health Expenditure
School Enrollment
Literacy Rate
Life Expectancy
Infrastructure

Tracks infrastructure development through indicators including:

Electricity Access
Internet Access
Urban Population
Energy Consumption
Economic Structure

Shows the contribution of:

Agriculture
Industry
Services

to national GDP.

# Governance & Institutions

Displays the six Worldwide Governance Indicators.



# Dashboard 1 – Economic Performance


![Dashboard 1 - Economic Analysis](https://raw.githubusercontent.com/jeisteve999/AFRICA-ECONOMIC-PROFILE-----AUTOMATED-REPORT/main/dashboard%201.png)


-Purpose

Dashboard 1 provides a detailed analysis of the country's macroeconomic performance over time.

Unlike the Template Dashboard, which summarizes information, this dashboard focuses on trends, relationships, and economic evolution.

# Key Performance Indicators

Executive KPIs include:

GDP
GDP per Capita
GDP Growth
Inflation
Population
Unemployment
GDP Evolution

Visualizes long-term GDP growth trends to identify expansion or contraction periods.

GDP Growth vs Inflation

Compares economic growth against inflation to evaluate macroeconomic stability.

Trade Balance

Analyzes imports and exports through annual trade balance evolution.

Economic Structure

Displays changes in the composition of GDP across:

Agriculture
Industry
Services

allowing users to identify structural transformation over time.

Human Development & Infrastructure

Provides complementary indicators including:

Life Expectancy
Electricity Access
Literacy Rate
Internet Access

to relate economic performance with social development.

# Dashboard 2 – Governance & Benchmarking

![Dashboard 2 - Governance Analysis](https://raw.githubusercontent.com/jeisteve999/AFRICA-ECONOMIC-PROFILE-----AUTOMATED-REPORT/main/Dashboard%202.png)


Purpose

Dashboard 2 focuses on institutional quality and regional benchmarking.

It allows users to evaluate governance performance while comparing the selected country against neighboring countries and regional averages.

Governance Performance

Displays all Worldwide Governance Indicators:

Political Stability
Government Effectiveness
Regulatory Quality
Rule of Law
Control of Corruption
Voice and Accountability

Each indicator includes a normalized score for easier comparison.

# Governance Summary

Automatically identifies:

Overall Governance Score
Strongest Governance Dimension
Weakest Governance Dimension

providing an executive interpretation of institutional performance.

# Key Comparison Indicators

Compares the selected country against neighboring countries and regional averages using:

GDP per Capita
GDP Growth
Governance Score
Life Expectancy
GDP per Capita vs Governance Score

This visualization explores the relationship between economic prosperity and institutional quality, enabling users to compare countries from both economic and governance perspectives.

