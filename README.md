# Canadian Fuel Inventory Optimization & Cost Analysis
## Overview

This project analyzes real-world gas station fuel data to evaluate inventory management practices and recommend cost-effective ordering strategies. The goal is to minimize fuel purchasing costs while maintaining sufficient inventory levels to avoid stockouts.

The analysis uses Python to clean, merge, and explore multiple datasets, followed by data-driven recommendations for optimizing fuel replenishment.

## Dataset Description

The project uses multiple datasets representing gas station operations:

Locations.csv
Gas station ID, name, address
Latitude & longitude
Tanks.csv
Tank ID, location, fuel type (Regular, Premium, Diesel)
Tank capacity
Invoices.csv
Purchase date and cost
Fuel quantity purchased
Fuel type
Fuel Levels (Part 1 & 2)
Tank ID
Fuel level over time
Timestamped inventory data

These datasets track over a year of fuel purchases and inventory levels across multiple gas stations.

## Objectives

Evaluate current fuel inventory management
Identify inefficiencies in ordering patterns
Maximize supplier discount savings
Prevent stockouts while minimizing excess inventory
Provide data-driven business recommendations
Business Problem

Gas stations must balance:

Frequent small orders → lower inventory cost but no discounts
Large bulk orders → higher upfront cost but discounted pricing
Supplier Discounts:
Quantity (Liters)	Discount
0–15,000	0¢
15,000–25,000	2¢
25,000–40,000	3¢
40,000+	4¢

Key challenge: optimize ordering strategy to maximize discounts without running out of fuel

## Methodology

Data Processing
Merged all datasets (locations, tanks, invoices, fuel levels)
Handled missing values and inconsistencies
Combined fuel level datasets
Exploratory Data Analysis (EDA)
Visualized fuel levels over time for each tank
Identified patterns in consumption and replenishment
Detected stations at risk of stockouts

## Analysis Performed

1. Current Inventory Evaluation
Analyzed ordering frequency and quantities
Measured discount usage and cost efficiency
2. Optimization Strategy
Calculated average daily fuel consumption
Established 7-day inventory thresholds
Determined optimal order quantities to maximize discounts
3. Price Optimization
Compared fuel prices across days of the week
Identified cheapest purchasing days
4. Capacity Expansion Analysis
Evaluated benefits of adding new tanks
Estimated long-term cost savings (5-year projection)

## Key Insights

Many stations fail to maximize discount thresholds, leading to higher costs
Inventory patterns show inefficient ordering cycles
Some locations are at risk of stockouts due to poor timing
Strategic bulk ordering can significantly reduce costs
Certain days of the week offer lower fuel prices

## Recommendations

Increase order sizes to hit higher discount tiers
Use 7-day consumption thresholds for smarter replenishment timing
Standardize ordering schedules across locations
Purchase fuel on historically cheaper days
Consider adding tanks at high-demand locations

## Tools & Technologies

Python
Jupyter Notebook
Pandas
NumPy
Matplotlib / Seaborn
