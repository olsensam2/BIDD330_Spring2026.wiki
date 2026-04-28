# Introduction
This week we explored some more advanced tableau topics in order to build upon our visualizations made in Module 2. We looked at Table calculation functions & Level of Detail Expressions. Table calculation functions are crucial for performing key calculations to incorporate into your visualizations within Tableau. In addition to expanding our knowledge of tableau, we learned about the medallion architecture and how to apply the different layers to our final project. We were tasked with deploying a local SQL server database onto the UW azure cloud database. This manual data pipeline gave a firsthand look at processing the bronze layer of the medallion architecture.

***

# Tableau Dashboard
<img width="768" height="391" alt="TrendLineScreenshot" src="https://github.com/user-attachments/assets/82e094ab-3c6c-481a-98b9-a41afa062a6d" />

<img width="768" height="394" alt="RollingAverageScreenshot" src="https://github.com/user-attachments/assets/7a8e78b9-59eb-4d4b-a89c-2c3f803510dc" />




***

# Medallion Architecture
## Bronze Layer

Bronze (Raw Layer)
The Bronze layer is the landing zone for all data coming from source systems (APIs, SQL databases, CSVs).

State: Raw and unprocessed.

Purpose: To act as a "Source of Truth" that can be reprocessed if logic changes later.

Structure: Often stored in its original format (e.g., JSON or Parquet) with additional metadata like "ingestion timestamp."
<img width="576" height="459" alt="bronze_layer_screenshot" src="https://github.com/user-attachments/assets/45f5eb11-8da3-4d27-9857-83c3044ecbae" />\



## Silver Layer

Silver (Enriched/Validated Layer)
In the Silver layer, data is cleaned, filtered, and augmented.

Processing: This is where you handle null values, enforce schemas, and join different tables together.

COVID Example: If your raw COVID data has inconsistent date formats or missing country codes, the Silver layer standardizes those dates and fills in missing geographic information.

Purpose: Provides a "clean" version of the data for data scientists and analysts to perform deeper ad-hoc exploration.
<img width="576" height="470" alt="silver_layer_screenshot" src="https://github.com/user-attachments/assets/cd1f336e-2de2-49ef-8aad-48cf028df136" />\



## Gold Layer
<img width="576" height="386" alt="gold_layer_screenshot" src="https://github.com/user-attachments/assets/12e873d1-2260-4375-8e64-4fcb1736004d" />



***


# Summary
