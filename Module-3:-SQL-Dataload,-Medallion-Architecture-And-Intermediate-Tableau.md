In this assignment, I worked on both the Tableau and SQL Server parts of the data pipeline process. For the Tableau portion, I expanded my Homework 2 workbook into an intermediate Tableau workbook by creating a trend chart, a table calculation worksheet, and a dashboard. For the SQL Server portion, I created a local database, imported the raw CSV files into SQL Server, exported the database as a bacpac file, and deployed it to the class server. This assignment brought together data preparation, data modeling, and visualization in one project.

 

For the Tableau section, I used my Homework 2 workbook as the starting point and added two new worksheets: HW3_Trend_Chart and HW3_Table_Cal. In the trend chart, I used a date field over time together with a moving average table calculation to show how confirmed change trended across months. In the table calculation worksheet, I ranked country regions using a rank calculation, used that table calculation in the filter, and also displayed the same calculation on the worksheet itself. I then added both worksheets to a dashboard to make the results easier to review in one place. This part of the assignment helped me better understand intermediate Tableau concepts such as trend analysis, table calculations, filters, and the differences between physical, logical, and relationship-based data models.

  

This assignment also connected well to medallion architecture. The Bronze layer represents raw data that has been ingested with little to no transformation. In my database work, the imported CSV files acted like Bronze-layer tables because they were loaded directly into SQL Server as raw source data. The Silver layer is where the raw data would normally be cleaned, validated, and transformed into more reliable fact and dimension tables. The Gold layer is the business-ready layer, where curated data is prepared for reporting, dashboards, and decision-making. Thinking about the assignment in terms of Bronze, Silver, and Gold helped me understand how raw data moves through a structured analytics pipeline before it becomes useful for reporting.

Overall, this assignment helped me better understand how database preparation and Tableau reporting fit together. On the SQL side, I learned how to import large CSV files into a local SQL Server database, verify that the rows loaded correctly, export the database as a bacpac file, and deploy it to the class server. On the Tableau side, I learned how to build a trend chart with a moving average, how to use a rank table calculation in both filters and labels, and how to organize the final worksheets into a dashboard. This assignment made the full workflow much clearer, from raw data ingestion to structured visualization.

<img width="1366" height="718" alt="Screenshot (541)" src="https://github.com/user-attachments/assets/629230f1-2cc2-4fa6-a5c1-bea838070175" />

<img width="1366" height="715" alt="Screenshot (542)" src="https://github.com/user-attachments/assets/cab167fc-bfbe-4c73-9ceb-4314bb5432f3" />

<img width="1366" height="718" alt="Screenshot (540)" src="https://github.com/user-attachments/assets/6b1ef870-0f0d-4b3b-baec-4f185ef72144" />

<img width="1366" height="628" alt="Screenshot (544)" src="https://github.com/user-attachments/assets/30b09fb6-e8f3-4aae-a52a-599567bb4f87" />
