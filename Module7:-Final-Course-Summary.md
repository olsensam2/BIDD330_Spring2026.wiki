# BIDD330 Spring 2026 — Final Course Summary

## Introduction

This course provided a comprehensive, hands-on introduction to the modern business intelligence landscape. Across seven modules, I worked with an interconnected suite of tools — Power BI, Tableau, Jupyter Notebook, Python libraries, PowerShell, Microsoft Fabric, and DAX Studio — building skills that span data ingestion, transformation, visualization, automation, and deployment. The common thread throughout was learning how each tool fits into a larger BI ecosystem, and how they complement one another when building end-to-end solutions. Below is a reflection on what I learned from each major tool and how the course experience as a whole shaped my understanding of business intelligence.

---

## Power BI

Power BI was the most consistently visited tool throughout the course, and my skills with it grew substantially from module to module.

In the early modules, I established foundational skills: connecting to a class SQL Server database via the BIG-IP Edge Client, importing views rather than raw bronze-layer tables, and building a data model. I learned to create measures organized into a dedicated Measure Table — a best practice that keeps calculated fields from scattering across multiple tables. From there I moved into designing visualizations: donut charts with Top 5 state filters, detail labels, cards reflecting totals, and date slicers.

As the course progressed, I added more sophisticated report features. I built a navigation pane with page-link buttons to improve user experience across multi-page reports. In later modules I created trend line charts to compare COVID case and unemployment data over time, as well as a worldwide death rate table using data bars to communicate comparative metrics visually. I also implemented drillthrough — a technique that allows a user to right-click a data point and navigate to a dedicated page filtered to that selection, keeping executive-level views uncluttered while still making granular detail accessible.

One of the more practical skills I developed was using AI tools to accelerate DAX work. I learned about DAX Studio — essentially an SSMS-equivalent for Power BI — which lets you write and test DAX queries that return entire tables. By prompting AI tools like ChatGPT and Microsoft Copilot for DAX Studio code, I could validate logic quickly before bringing measures into my report. Copilot also proved useful for generating custom JSON theme files, such as a Seattle Mariners color palette, which could be loaded directly into Power BI for custom report styling.

---

## Tableau

Tableau was introduced in Modules 2 and 3, with an emphasis on understanding how it compares to Power BI and where it fits in the broader data pipeline.

In Module 2, I connected to the class server and performed the necessary joins to build a data model — applying prior knowledge from SQL Server and SSAS star schema work. A key activity was using AI to convert familiar SQL syntax into Tableau's native calculation language, reinforcing how skills transfer across tools with different syntax conventions. I also engaged with external content through a blog post review on effective slide title design from Storytelling with Data, which broadened my thinking about how to communicate insights clearly to an audience.

Module 3 deepened my Tableau skills by introducing table calculation functions and Level of Detail (LOD) expressions. I built a trend line visualization showing confirmed COVID cases and deaths from 2020–2021, and a rolling 3-month moving average of cases by state filtered to 2021. These visualizations demonstrated Tableau's strength in exploratory analysis once data has been properly prepared.

An important conceptual lesson from Module 3 was understanding where Tableau belongs in the Medallion Architecture. Tableau functions best as a consumption-layer tool, connecting to the Gold layer where data has already been aggregated and cleaned. Connecting directly to bronze-layer raw data is generally inadvisable due to performance and data quality concerns, though analysts might connect to the Silver layer for exploratory purposes.

---

## Medallion Architecture

Module 3 introduced the Medallion Architecture as a framework for organizing data pipelines — a concept that provided important structure for the rest of the course.

The three layers serve distinct purposes. The **Bronze layer** is the raw landing zone — an unprocessed source of truth where data arrives from APIs, SQL databases, or flat files, often stored in its original format with metadata like ingestion timestamps. The **Silver layer** is where cleaning happens: null values are handled, schemas are enforced, and tables are joined. The **Gold layer** is optimized for consumption, typically organized into star schemas with fact and dimension tables ready for reporting tools. Throughout the course, most hands-on work involved the Bronze layer — ingesting raw data from the class SQL Server into our Azure cloud database — laying the groundwork for Silver and Gold refinement down the pipeline.

---

## Jupyter Notebook & Python

Jupyter Notebook was introduced in Module 4 as a complement to Power BI, opening up data science and analytics capabilities beyond what a point-and-click BI tool provides.

The key Python packages explored each played a specific role in the ETL workflow. **Pyodbc** establishes a connection to cloud SQL servers, enabling data extraction. **SQLAlchemy** allows SQL queries to be executed directly from within the Jupyter environment. **Pandas** is built for efficient data analysis, loading query results into DataFrames for inspection and manipulation. Together these packages form a pipeline: connect to the database, query the data, load it into a DataFrame, and analyze it — all within a single notebook environment. While the course only unlocked foundational Jupyter skills, it established a clear picture of how Python-based analysis can extend and enhance a BI workflow, particularly for data exploration that precedes dashboard development.

---

## Microsoft Fabric

Module 5 introduced Microsoft Fabric, which provided an important perspective on where Power BI sits within a larger enterprise data platform.

Fabric is an end-to-end analytics platform built on a unified data lake called OneLake. It brings together capabilities across the full data lifecycle — data engineering, data science, and business intelligence — in a single integrated environment. Publishing reports to the class Fabric workspace made clear how Fabric enables collaboration: classmates' reports and landing pages were immediately visible, demonstrating the platform's shared-workspace model. The landing page feature in particular was notable — it allows a specific visualization to be pinned as an interactive hub that users can engage with directly, without navigating into the full report.

The tradeoffs of Fabric versus standalone Power BI are worth understanding. Fabric's breadth — covering data pipelines, warehouses, Spark compute, and more — makes it a powerful choice for large-scale or cross-functional teams. However, it operates on a usage-based cost model and may be overkill for smaller organizations whose needs are well-served by Power BI alone. It also introduces a training investment for teams transitioning to the platform.

---

## PowerShell

Module 6 introduced PowerShell as a tool for automating administrative BI tasks — a side of business intelligence that is easy to overlook when focused on reports and dashboards.

The module began with terminal environment setup, including the installation of **Oh My Posh**, a customizable prompt engine that enhances the PowerShell terminal with contextual information and visual themes. This small but meaningful customization improved the readability and usability of the command-line environment.

The more significant work involved connecting PowerShell to Power BI through Microsoft's Power BI REST API and the Power BI PowerShell Module. I demonstrated two practical administrative workflows: **listing workspaces**, which returns workspace names, IDs, and metadata programmatically; and **exporting reports**, which uses a combination of Workspace ID and Report ID (retrieved from the Power BI Service URL) to write a `.pbix` file to a local directory. These capabilities open the door to automation use cases like scheduled backups, bulk user management, and workspace auditing — tasks that would be tedious to perform manually through the UI. ChatGPT was used throughout this module to accelerate script drafting and syntax validation, demonstrating how AI assistance fits naturally into a DevOps and BI engineering workflow.

---

## AI Tools as a Cross-Cutting Skill

One theme that ran consistently through the entire course was the use of AI tools to accelerate development. Whether converting SQL to Tableau Calculation Language, generating DAX Studio queries, producing PowerShell scripts, or creating custom Power BI JSON themes via Microsoft Copilot, AI tools served as a force multiplier at every stage. The key skill developed was not just knowing which tools to use, but how to craft effective prompts that return actionable, accurate code — and how to evaluate and test that output before applying it.

---

## SQL & Data Modeling Context

While SQL was not a primary focus of this course, it formed an important backdrop for much of the work. Prior knowledge of SQL Server, SSAS, and star schema design informed how I approached data connections in both Power BI and Tableau, how I structured joins, and how I thought about the separation of raw versus processed data. The final module (Module 7) was planned to include SQL interview question practice alongside final deliverables in Power BI and Jupyter — a fitting capstone that ties together the full range of skills developed over the quarter.

---

## Conclusion

BIDD330 provided a broad yet practical tour of the modern BI toolset. The course moved from foundational report-building in Power BI and Tableau through to cloud deployment via Microsoft Fabric, command-line automation with PowerShell, and Python-based analysis in Jupyter Notebook. Across all of these tools, consistent themes emerged: understanding where each tool belongs in a data pipeline, leveraging AI assistance to work more efficiently, and thinking critically about how to communicate insights clearly to an audience. The skills developed this quarter form a strong foundation for tackling real-world business intelligence challenges.