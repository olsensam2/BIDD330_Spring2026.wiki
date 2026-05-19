# Introduction
This week, we continued building out our Power BI reports to add 2 new visualizations & learned a few new formatting techniques. Once the new dashboard was complete, we published our reports to the class Fabric server. This gave us a chance to become familiar with Microsoft Fabric and its interface compared with Power BI. The two platforms are similar, in that Power BI is essentially one function within Fabric. Fabric is an extremely powerful tool in that it offers a single integrated environment for teams to collaborate on different stages of the data cycle. Additionally, we used microsoft's copilot to help generate JSON code for custom Power BI themes. 


***

# Power BI Report
We created 2 visualizations which aren't overly complex, but display several key insights.

**Trend line chart**\
This chart pairs trend lines of confirmed covid cases & unemployment claims in the United States. The benefit of this chart type is the ability to make direct comparisons between these two metrics based on their trends over time. 

**Worldwide death rate table**\
A data table may not be as visually appealing as a chart, but it can serve as another very useful way to communicate insights. In this table, we filter down to only reflect the top 10 countries by confirmed cases. We then sort descending by death rate for those 10 countries. Data bars are added on the columns for confirmed cases & deaths. The data bars help add visual flair to the table and show comparative metrics to the viewer.



<img width="750" height="450" alt="PowerBIReport Screenshot" src="https://github.com/user-attachments/assets/d70c1cd4-0b4f-4b47-a18c-9db126ffafc5" />



***

# Fabric 
Microsoft Fabric is an end-to-end analytics platform that provides a single, integrated environment where data professionals and the business collaborate on data projects. Built on a unified data lake called OneLake, Fabric brings together the tools you need across that entire lifecycle.
Microsoft Fabric is built to provide a single integrated environment for all users - those working as a Power BI developer, Data Engineer, or Data Scientist.

**Benefits of Using Fabric**
* Offers the entire capability of Power BI and then some - Data pipelines, Warehouses, Spark
* Scalability - All components fall under a usage-based cost model
* Covers large-scale and end-to-end workflows all in one place


**Drawbacks of Using Fabric**
* Risk of incurring steeper costs for using fabric inefficiently
* Could be overkill for smaller organizations whose needs for reporting could be met with Power BI
* With any new tool on the market, you introduce training & operational transition investment

The image below is an example of a feature called a 'landing page' in fabric. I selected the trend line visualization from my report to showcase in this interactive hub. Users have the ability to immediately interact with the data and draw insights from the convenience of the landing page:

<img width="750" height="450" alt="Landing Page Screenshot" src="https://github.com/user-attachments/assets/c40538f7-f908-4011-a133-a783a0d25fb0" />



***

# AI Tool
This week, I used Microsoft's copilot to gather json code for a Power BI theme. I prompted for a Seattle Mariners theme so I could add their primary colors to my report. Copilot immediately returned the correct json code to upload to Power BI for custom theme design. This tool is incredibly useful - whenever I need a specific or unique color palette for my report I can simply prompt AI for that json code and load it right into my report. 

<img width="750" height="450" alt="SeattleMarinersTheme Copilot prompt" src="https://github.com/user-attachments/assets/dbe07587-adb9-4a4c-bb22-7e1bef1bd8ac" />




***

# Summary
It's always satisfying to learn a new tool and immediately dive into it with a practical use case. The collaborative nature of Fabric is already reflecting in the way we can view each classmate's report & landing page. I'm excited to continue to get familiar with Fabric and the way it integrates with Power BI. 