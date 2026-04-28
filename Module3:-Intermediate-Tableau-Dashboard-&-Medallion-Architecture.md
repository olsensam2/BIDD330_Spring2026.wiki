# Introduction
This week we explored some more advanced tableau topics in order to build upon our visualizations made in Module 2. We looked at Table calculation functions & Level of Detail Expressions. Table calculation functions are crucial for performing key calculations to incorporate into your visualizations within Tableau. In addition to expanding our knowledge of tableau, we learned about the medallion architecture and how to apply the different layers to our final project. We were tasked with deploying a local SQL server database onto the UW azure cloud database. This manual data pipeline gave a firsthand look at processing the bronze layer of the medallion architecture.




***

# Medallion Architecture
## Bronze Layer

The Bronze layer is the landing zone for all data coming from source systems (APIs, SQL databases, CSVs).

State: Raw and unprocessed.

Purpose: To act as a "Source of Truth" that can be reprocessed if logic changes later.

Structure: Often stored in its original format (e.g., JSON or Parquet) with additional metadata like "ingestion timestamp."

_image 1-1_
<img width="576" height="459" alt="bronze_layer_screenshot" src="https://github.com/user-attachments/assets/45f5eb11-8da3-4d27-9857-83c3044ecbae" />



## Silver Layer

In the Silver layer, data is cleaned, filtered, and augmented.

Processing: This is where you handle null values, enforce schemas, and join different tables together.

COVID Example: If your raw COVID data has inconsistent date formats or missing country codes, the Silver layer standardizes those dates and fills in missing geographic information.

Purpose: Provides a "clean" version of the data for data scientists and analysts to perform deeper ad-hoc exploration.

_image 1-2_
<img width="576" height="470" alt="silver_layer_screenshot" src="https://github.com/user-attachments/assets/cd1f336e-2de2-49ef-8aad-48cf028df136" />



## Gold Layer

The Gold layer is optimized for consumption. It contains data that has been aggregated and shaped for specific business use cases.

Structure: Often organized in Star Schemas (Fact and Dimension tables).

COVID Example: Instead of millions of individual test records, the Gold layer might contain a table showing "Weekly Vaccination Rates by Region."

Purpose: To provide high-performance, easy-to-understand data for reporting tools.

_image 1-3_
<img width="576" height="386" alt="gold_layer_screenshot" src="https://github.com/user-attachments/assets/12e873d1-2260-4375-8e64-4fcb1736004d" />

***

# Tableau Dashboard

Tableau's function within the Medallion Architecture serves as the Consumption layer, or Serving Layer. The bulk of the data transformation and processing should fall under the Silver & Gold Layers. SQL server is the most effective tool for handling data transformation at a scale of thousands to millions of rows. While Tableau does have the capability for data cleaning (Tableau Prep), optimized ETL performance would exclude tableau from the earlier medallion layers. 

Tableau should ideally connect to the gold layer. Data should flow into tableau pre-aggregated and cleaned to avoid the need for complex calculations at this stage. For exploratory data analysis, some analysts might connect Tableau to the silver layer data to peel back the curtain and inspect the data before packaging it into the gold layer. To avoid performance issues and navigating messy data, its generally wise to avoid connecting tableau directly to the bronze layer data. 

I created two visualizations with our covid database below. 

Image 1-4 reflects the use of a trend line to inspect our data over time. I created a filter on the date dimension to focus in on a snapshot of the full time period (filtered to 2020 - 2021). There are two calculations - a sum of the confirmed cases on the top level, and a sum of the deaths on the bottom level. This visualization shows how these aggregations trended over the period 2020 - 2021.

Image 1-5 reflects the use of a table calculation function. I calculated a 3-month moving average of cases by state. The data is filtered on the date dimension again - this time focusing only on 2021. This visualization gives a clear picture of how cases were trending for each state throughout 2021.

_image 1-4_
<img width="768" height="391" alt="TrendLineScreenshot" src="https://github.com/user-attachments/assets/82e094ab-3c6c-481a-98b9-a41afa062a6d" />

_image 1-5_
<img width="768" height="394" alt="RollingAverageScreenshot" src="https://github.com/user-attachments/assets/7a8e78b9-59eb-4d4b-a89c-2c3f803510dc" />

***


# Summary
So far this quarter we have primarily dealt with the bronze layer of ingesting raw data directly to sql server in preparation for further cleaning in the silver layer. This is the first, yet very important step towards developing our final projects. It will be really rewarding to approach the silver & gold layer to witness our full data pipeline come together.