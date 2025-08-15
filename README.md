
# Project # Insurance Analysis-Dashboard

### Dashboard Link :https://app.powerbi.com/groups/me/reports/b60641bd-5aed-4f2b-a831-faad47138a2f/27ae9330b4a4ce9da6db?experience=power-bi



## Problem Statement

Developed an interactive Power BI dashboard to analyze insurance claims, policy performance, and customer demographics. Used data modeling, DAX calculations, and visualizations to identify trends, detect high-claim risk segments, and support data-driven decision-making . Design of the dashboard to display key insurance metrics, including total premium, coverage, and claim amounts; gender distribution; premium amounts by policy type; active vs. inactive policy counts; claim counts by claim status; claim amounts by age group; and total amounts by policy type.



### Steps followed 

-Step 1: Utilized Microsoft SQL Server as the primary data source for the Power BI project by creating a new database and importing a flat file. Verified and adjusted data types during import to ensure accuracy, then queried the database to prepare data for seamless integration and reporting in Power BI.

-Step 2: Connected Power BI Desktop to a Microsoft SQL Server database in Import mode to access an insurance dataset containing policy details, customer information, and claim data. Used Power Query Editor to preview and transform the data before loading approximately 10,000 rows into the model for reporting and analysis.

-Step 3:Utilized Power BI's Table View to review column-level information, including distinct values and total records. Leveraged Power Query Editor’s data profiling tools—column distribution, column profile, and column quality—to assess data characteristics. Applied distinct and unique counts to identify potential primary keys, and ensured correct data types were set for each column prior to analysis and report creation

-Step 4: Added and customized slicers for Policy Number, Claim Number, and Customer ID to enhance report interactivity. Applied a dark theme for improved visual appeal and inserted a formatted text box displaying the company name 'Prism Insurance Private Limited.' Adjusted the size, position, and styling of visuals and text elements to achieve a polished, professional layout in the Power BI report view.

-Step 5: Formatted slicers by customizing header and value font styles to improve readability. Added card visuals to display total premium, total coverage, and total claim amounts, customizing their shapes, sizes, and text formatting. Enabled dynamic filtering of card visuals based on selected policies, claim numbers, and customer names to enhance interactivity and user experience.

-Step 6: Added and configured a Multi-Row Card visual to display counts of male and female customers, formatting labels, fonts, colors, and borders for clarity and aesthetics. Created a Ribbon Chart to represent claim counts by claim status categories, customizing axis titles, data labels, colors, and borders to improve visualization and readability.

-Step 7: Added a stacked bar chart to visualize total premium amounts by policy type and created an Age Group column in Power Query Editor using conditional logic. Designed a line chart to display claim amounts by age group with customized formatting, and demonstrated interactive filtering across visuals to enhance report interactivity and user engagement.

-Step 8: Added a conditional column to classify policies as active or inactive based on the policy end date. Designed and formatted a donut chart to visualize active vs. inactive policy counts and added a matrix visual to display claim coverage amounts by policy type and claim status. Applied customized formatting for colors, fonts, borders, and grid lines to enhance report presentation and readability.

-Step 9: Published reports to Power BI Service using a registered Power BI account, organizing them within workspaces that serve as containers for reports, dashboards, and datasets. Shared reports with colleagues by assigning permissions via email and configured scheduled refresh to automatically update reports when underlying data changes.

-Step 10: Configured scheduled refresh in Power BI by setting up a data gateway, using Personal Mode for single-user scenarios. Installed and signed into the gateway, configured data source credentials, and customized refresh frequency and time zone to ensure timely and accurate report updates.

-Step 11: Implemented drill-through filters in Power BI to display detailed data on a separate page based on selections from visuals such as bar charts. Added relevant fields to the drill-through filters pane, leveraging the automatically generated back button for easy navigation. Enhanced report interactivity by linking summary visuals to detailed data views.


-Step 12: Verified that scheduled refreshes in Power BI update reports with backend data changes and demonstrated how to check refresh history and status in the Power BI Service. Explained the need to republish reports after making changes in Power BI Desktop to reflect updates, and clarified the distinction between data refresh (updating data) and report republishing (updating report structure and design).


-Step 13: Implemented Row-Level Security (RLS) in Power BI to filter data based on user roles, ensuring users see only relevant insights. Created and tested roles in Power BI Desktop using the Manage Roles feature, validated role-based filters with the 'View As' option, and published reports to Power BI Service for further verification and deployment.

-Step 14: Configured Row-Level Security (RLS) in Power BI Service to filter data based on user roles. Tested roles using the 'Test as role' feature and assigned users by adding their email addresses to the respective roles. Set up a Power BI Gateway for data sources such as Microsoft SQL Server to enable scheduled refreshes and maintain connectivity. 


-Step 15: Developed and differentiated between Power BI reports and dashboards, noting that reports (created in both Power BI Desktop and Service) can span multiple pages for detailed insights, while dashboards (created only in Power BI Service) are single-page summaries highlighting key information. Shared dashboards with colleagues by configuring customizable access permissions.


# Insights

A two page report was created on Power BI Desktop & it was then published to Power BI Service.

PAGE 1:Designed the dashboard to display key insurance metrics, including total premium, coverage, and claim amounts; gender distribution; premium amounts by policy type; active vs. inactive policy counts; claim counts by claim status; claim amounts by age group; and total amounts by policy type.
 

Slicers Used

![Slicer_page](https://github.com/user-attachments/assets/ebcf4ad0-aeec-428e-85f7-7d31bcd77bc6)









Premium Amount

![Premium_Amount](https://github.com/user-attachments/assets/d221caa4-ed9b-4a86-bd3c-5ed4ff801aad)






 
 
 
Coverage Amount

![Coverage_Amount](https://github.com/user-attachments/assets/cd437683-93db-4d87-81da-521bc553362f)








 
Claim Amount 


![Claim_Amount](https://github.com/user-attachments/assets/35547fad-c172-4c4d-9280-a5de226e7068)


Gender


![Gender](https://github.com/user-attachments/assets/f9264e35-ee7c-4404-a537-cb47a37c42bf)

Count Of Active/Inactive Policies


![Count_of_Active/Inactive_Policies](https://github.com/user-attachments/assets/1cf38c01-d5a4-4bf4-8c97-591175542006)

Premium Amount By Policy Type

![Premium_Amount_By_Policy_Type](https://github.com/user-attachments/assets/af71d739-b076-496f-9a38-71bea1f29ffd)



Number of Claims by Claim Status

![Number_of_claim_by_claim_status](https://github.com/user-attachments/assets/d0bf0e12-1fb1-46cf-bb24-b006b7bdf1c3)


Claim Amount by Age Group

![Claim_Amount_by_Age_Group](https://github.com/user-attachments/assets/490af668-51aa-4eba-9883-cbe35ca246cb)

# Dashboard Page 1

    
 ![Dashboard_Page1](https://github.com/user-attachments/assets/eaea0d58-d8f5-45ab-9a1c-fa80acc97558)



# Dashboard Page 2
Designed the dashboard to present detailed insurance data in a tabular format, including policy number, claim number, age, gender, customer ID, coverage amount, policy start and end dates, claim status, claim date, claim amount, age group, active/inactive status, and policy type.


![Dashboard_Page2](https://github.com/user-attachments/assets/b3809b4d-d09c-49fa-9648-c8b356d10d78)

