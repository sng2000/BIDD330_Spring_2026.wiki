For Module 04, I expanded my Assignment 01 Power BI work into a more complete intermediate Power BI report. The biggest change was switching from the original tables to SQL views. This helped me understand how views can be used as a cleaner reporting layer in Power BI. Instead of connecting visuals directly to raw tables, the report can use prepared views that make the data model easier to manage and more professional.

I also practiced building DAX measures and organizing them in a measure table. This made the report cleaner because calculations such as unemployment totals, COVID confirmed cases, COVID deaths, and row counts could be reused across multiple visuals. I used these measures to create Top 5 donut charts by state and added a date slicer from the date dimension. Testing the slicer helped confirm that the relationships in the model were working correctly.
  
<img width="718" height="369" alt="Screenshot 1" src="https://github.com/user-attachments/assets/5a6ecbdc-9516-4bb5-b41f-614a79058057" />
<img width="713" height="462" alt="Screenshot 2" src="https://github.com/user-attachments/assets/546550bd-c201-4002-8423-64578c72f42a" />
<img width="737" height="675" alt="Screenshot 4" src="https://github.com/user-attachments/assets/5590dd49-964f-472d-8599-6b5892751d5a" />
<img width="1087" height="555" alt="Screenshot 3" src="https://github.com/user-attachments/assets/31637062-826a-4447-a54f-281adcebdf11" />
  

The Jupyter Notebook portion showed me how Python can connect directly to SQL Server and pull data into pandas. I used Python packages such as pyodbc, pandas, and matplotlib to query the database, create a dataframe, and show Top 5 unemployment results. This helped me see how SQL, Python, and Power BI can work together in a data analysis workflow.

The Bing COVID data issue showed why good data modeling is important. Large datasets can be difficult to analyze if the relationships, calculations, or data sources are not organized correctly. In a real business intelligence project, I would use SQL views to prepare the data, Power BI to create interactive reports, DAX to build consistent calculations, and Jupyter Notebook to test or explore the data before building final dashboards.

Overall, this assignment helped me move from basic Power BI reporting toward a more professional workflow. I learned how to use views, measure tables, Top N filtering, slicers, publishing, and Jupyter Notebook together. These skills will be useful for future analytics projects because they combine database work, reporting, and Python-based data analysis.

<img width="892" height="543" alt="Screenshot (588)" src="https://github.com/user-attachments/assets/d5b58421-c844-4c59-97f1-8e0a0c43757f" />
<img width="907" height="536" alt="Screenshot (589)" src="https://github.com/user-attachments/assets/42a2ff6b-be41-445a-8e9d-877593c20e08" />

  


