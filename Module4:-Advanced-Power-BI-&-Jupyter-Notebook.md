# Introduction
This week we built on the foundation of our first report in Power BI. We learned new functionality and design tools to enhance our report. Additionally, we explored Jupyter Notebook by loading several packages to perform some exploratory data analysis. The packages we loaded all played a distinct role in facilitating the ETL and analysis of our data. For example, Pyodbc lets us connect to our cloud server in order extract our data. Sqlalchemy allows us to run sql queries inside of our jupyter terminal. Pandas is designed for efficient analysis, with the capability of loading raw data into dataframes. These tools really compliment each other. So far we're really just unlocking the rudimentary skills to leverage these tools.


***
# Power BI Report 
For this report, we created 3 donut charts reflecting 3 different metrics:
* Top 5 Unemployment Claims by State
* Top 5 Confirmed Covid Cases by State
* Top 5 Deaths by State

Instead of extracting data directly from the bronze layer tables, I extracted from the views. This required adjusting the data source. I initiated the BIG-IP Edge Client in order to establish the connection to the class server. When I established the connection, I pulled the views from the 'black_unemployment' database. These are the tables used for this report.

Key Features of each chart & the report:
* **Top 5 filter**. each chart filters to only reflect the top 5 states by each metric. I added the 'State' dimension as a filter to achieve this. I also included a filter to reflect only values that are not blank. This ensures that we are summing only valid state data.
* **Detail labels**. Each chart includes labels that show the state name, total count for each state, and percent of total.
* **Card reflecting total count.** Each chart includes a card in the center to reflect the total count of the visible data. In this case, the cards sum the top count of the top 5 states for each metric.
* **Date Slicer.** I included a data slicer in order to narrow down our time period if needed.
* **Navigation Pane.** This is a trick that I learned for this assignment. I added different buttons that when clicked, navigate the user to a different page of the report. The buttons are created with visual hints as to where they lead: home, admin, etc. My navigation design in this report isn't fully optimized yet but the navigation buttons are a nice visual touch for now.
* **Measure Table.** A measure table organizes all of your created measures into one place. In the model view, this table sits off to the side. No connection to the dimension or fact tables is needed. This feature improves organization since measures typically live scattered through multiple tables based on where they were created. My measures sum each metric by state, filtering out for blanks.


_image 1-1_
<img width="768" height="439" alt="ReportScreenShot" src="https://github.com/user-attachments/assets/b38e2f8b-1771-40c8-94e9-3c807e2c8b82" />


***
# DAX Studio Code converter with AI tool
DAX Studio is an open-source, specialized client tool used to write, execute, and analyze DAX queries against Microsoft tabular models (Power BI, Analysis Services, and Excel Power Pivot).

Think of it as the "SQL Server Management Studio" for Power BI. While you usually write DAX in Power BI to create single measures or calculated columns, you write code in DAX Studio to return entire tables of data for testing and analysis.

I've included 2 screenshots below of my AI prompts to return DAX Studio Code for a couple desired metrics. I entered the resulting code into the studio for testing. DAX studio code returned the tables very quickly. This is a powerful tool that can be used as a substitute for SQL if we want to keep our workflow in the Power BI ecosystem.

_image 1-2_
<img width="504" height="331" alt="DAX studio code top 100 rows" src="https://github.com/user-attachments/assets/4da48c47-d91e-4289-9e22-2cde06689a6a" />

_image 1-3_
<img width="504" height="331" alt="DAX studio code group deaths by state" src="https://github.com/user-attachments/assets/8f567c3f-e519-477f-a631-11a39fe830c2" />


***
# Summary
So far we've seen how different AI tools can offer quick code conversion between different languages. We're continuing to develop expertise in Power BI leveraging data connections, modeling, creating measures, and filtering. We're beginning to explore Jupyter Notebook which will open up more data science and analytics capabilities. 