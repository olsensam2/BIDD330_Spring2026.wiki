# Introduction
This module explores the intersection of command-line automation and business intelligence by integrating PowerShell with Power BI. The focus of this week's work is twofold: enhancing the local development terminal environment for efficiency and utilizing programmatic tools to streamline administrative BI tasks.

Additionally, this module covers advanced report navigation techniques in Power BI Desktop. We implemented drill through cross-report design patterns to isolate granular details without cluttering executive-level views. We leveraged Chat GPT to safely accelerate script drafting, environment configuration, and API interaction workflows.

***
# PowerShell
'Oh My Posh' is a customizable prompt engine for command-line shells. It enhances your terminal prompt by displaying useful contextual information. I installed and updated 'Oh My Posh' in order to load into PowerShell. Image 6-1 reflects my modified prompt displayed in PowerShell after installing Oh My Posh. I set my theme to 'JanDeDobbeleer' but there are many others to work with.\
_image 6-1_
<img width="1000" height="450" alt="powershell_ohmyposh_jand_final" src="https://github.com/user-attachments/assets/c5721c5e-a4e5-4ccf-940b-c983d09e3dbe" />

PowerShell can interact with Power BI through Microsoft's Power BI REST APIs and Power BI PowerShell Module. There are many common use cases for interacting with Power BI through PowerShell, but the two I demonstrated below Listing Workspaces and Exporting Reports. Image 6-2 demonstrates a prompt in PowerShell to list my current workspaces. You can see that it returns my two workspaces along with other key information such as the workspace ID and the Name.\
_image 6-2_
<img width="1000" height="450" alt="Retreiving Workspaces from PowerBI in PowerShell" src="https://github.com/user-attachments/assets/d0283c0c-be77-4bbd-b0f4-0c3763a3de90" />

We take it a step further below. Image 6-3 demonstrates a script to export a Power BI report into our file drive. You need both your Workspace ID & Report ID to prompt this command. These can be found in the URL string of the specific report in Power BI Service. Then you can specify your output - writing the report to specific folder on your drive and giving it a new name. For the sake of the demonstration, I named my report 'SalesReport.pbix'.\
_image 6-3_
<img width="1000" height="450" alt="Exporting PowerBI Report to File using powerShell" src="https://github.com/user-attachments/assets/7f361f2e-0f3c-41a4-baf4-615ebcee1c33" />

Below are some additional notes from my OneNote for this assignment. I've included a step by step workflow for the interaction between PowerShell and Power BI. Additionally included are some common administrative tasks and use cases:\
<img width="500" height="252" alt="image" src="https://github.com/user-attachments/assets/e02f76ba-6b9e-4f78-931c-624db4d1fd47" />

<img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/c148f53a-513e-42d8-a9ef-15651d95883d" />

<img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/11097462-a134-4235-90ef-cd6190154223" />






***
# Power BI Report
The only objective for this week's report was to drill through 'United States' data on a new page. In image 6-4, You can see the 'drillthrough' setting appear after selecting a specific data point. Selecting to drill through on a specific country allows you to zoom in and display more granular data on a new page. Doing this on the same page would create a cluster. Image 6-5 reflects the new page where the drill through is assigned. The visualizations and aggregations on this page are filtered to only show 'United States' data. the back arrow button in the top right of our drill through page takes us back to the original page.\
_image 6-4_
<img width="750" height="450" alt="HW5_report_drillthrough_highlighted" src="https://github.com/user-attachments/assets/c352836d-7a31-4918-96fa-a03ab52ff064" />

_image 6-5_
<img width="750" height="450" alt="HW6_report_drillthrough" src="https://github.com/user-attachments/assets/2519f31d-9317-489d-aca7-7ccf05345edf" />


***
# AI Tool
This week we worked with Chat GPT to gather a workflow & scripts for interacting with Power BI from PowerShell. Below are my prompts to assist with downloading PowerShell & working with Power BI.

_image 6-6_
<img width="750" height="450" alt="installingAndUpdatingPowerShell" src="https://github.com/user-attachments/assets/c04da840-cf89-412a-82f7-a7b7d95698fd" />

_image 6-7_
<img width="750" height="450" alt="WorkingWithPowerBI" src="https://github.com/user-attachments/assets/5e32fee9-ec4f-49bb-94a8-bfcd5f1013e3" />

_image 6-8_
<img width="750" height="450" alt="ExportingReportsPowerShell" src="https://github.com/user-attachments/assets/ef623449-84c2-447f-9a8b-a6c78c557488" />


***
# Summary
Module 6 successfully demonstrates how command-line automation and structured report hierarchies enhance both the administration and consumption of business intelligence assets.

Key takeaways from this module include:

Terminal Optimization: Installing and configuring Oh My Posh (utilizing the JanDeDobbeleer theme) significantly improves command-line readability, providing critical context directly inside the PowerShell prompt.

API & PowerShell Integration: Interacting with the Power BI REST API via the Power BI PowerShell module unlocks powerful administrative capabilities. This module successfully demonstrated automated workspace inventorying (Listing Workspaces) and backup automation (Exporting specialized .pbix reports using explicit Workspace and Report GUIDs).

Enhanced User Experience: Implementing data 'drillthrough' targets (configured here for granular 'United States' regional profiles) ensures data-dense reports remain clean, structured, and highly intuitive for end-users moving between summary and detail layers.

AI-Assisted Development: Utilizing intentional, structured prompting with ChatGPT accelerates the learning curve for environment setup, module installations, and syntax validation, proving to be an invaluable assistant for DevOps and BI engineering workflows.