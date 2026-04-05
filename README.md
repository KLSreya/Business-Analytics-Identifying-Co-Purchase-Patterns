# Business Intelligence Market Basket Analysis using Alteryx & Power BI

## Overview

This project analyzes customer purchase behavior using Market Basket Analysis to identify frequently co-purchased products. The objective is to generate actionable business insights that support cross-selling and product recommendation strategies.

## Objectives

* Identify frequently purchased product combinations
* Generate product pairs from transactional data
* Analyze co-purchase frequency
* Visualize key insights for business decision-making

## Tools Used

* Alteryx Designer: Data preparation and transformation
* Power BI Desktop: Data visualization and dashboard development

## Methodology

1. Data Preparation
   Transactional data was cleaned and joined using product and order datasets.

2. Basket Creation
   Products were grouped by order to form transaction baskets.

3. Pair Generation
   Product pairs were generated using a Cartesian join approach within each order.

4. Frequency Calculation
   The number of occurrences for each product pair was computed.

5. Visualization
   A Power BI dashboard was created to highlight top co-purchased products and key metrics.

## Key Insights

* Identified high-frequency product combinations
* Highlighted opportunities for cross-selling and bundling
* Provided data-driven support for retail decision-making

## Project Structure

* data/: Processed dataset used for analysis
* alteryx/: Workflow or workflow screenshots
* powerbi/: Power BI dashboard file (.pbix)
* images/: Dashboard preview image


## Future Enhancements

* Apply association rule mining (Apriori algorithm)
* Build a recommendation system
* Use full dataset for improved accuracy

## Author

K. Lakshmi Sreya
B.Tech CSE (AI & DS), IIIT Kottayam
