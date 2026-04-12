**Introduction**

This document explains the process used to complete Module 1 for BIDD 330, including building a Power BI application, creating a data model, using AI tooling to translate DAX logic into SQL, and connecting to a SQL Server database instead of using CSV files. The purpose of this document is to help new hires, students, or technical staff understand how the workflow functions from start to finish and how to troubleshoot common issues if the process fails. This process follows a business intelligence development approach in which data is imported from a structured source, modeled using relationships between tables, and then presented through a dashboard and supporting measures. The goal of the project was not only to build a visual report, but also to understand how the underlying data structure, calculations, and source connections work together.




**Power BI Application**

The Power BI application was built by first installing Power BI Desktop and connecting it to the assigned SQL Server database. After authentication, the required fact and dimension tables were imported into the model. These tables were then connected using the appropriate keys and business fields so the report could filter and aggregate data correctly. After the model was established, DAX measures were created to support the required dashboard visuals, including row counts, distinct counts, and month-based calculations. The report page was then formatted to match the assignment example as closely as possible, including cards, slicers, and a donut chart. During troubleshooting, the model view was used to confirm relationship direction, cardinality, and date-based connections, since incorrect relationships can cause slicers and visuals to produce misleading results.
 
<img width="392" height="325" alt="image" src="https://github.com/user-attachments/assets/6250b4f0-6a88-42d8-bbb5-95cc26f7f0de" />




**Used our AI Tool to reverse engineer DAX code to SQL**

An AI tool was used during the assignment to help reverse engineer DAX measures into SQL-style logic. This was useful because DAX and SQL often perform similar analytical tasks in different ways, and comparing them helps confirm whether a calculation is logically correct. For example, row count measures, distinct count measures, and date-based calculations can often be translated into SQL aggregate functions such as COUNT, COUNT DISTINCT, and date expressions. Using AI in this way can support technicians and analysts who need to troubleshoot reporting logic, document how a metric was built, or validate results across different reporting tools. It also provides a faster starting point when converting business logic between Power BI and SQL environments, although each generated result still needs to be reviewed for accuracy and adjusted to match the actual schema and business rules.

   
<img width="477" height="416" alt="image" src="https://github.com/user-attachments/assets/135ec6cf-78fe-4600-baa8-a9cf553d9ff5" />

<img width="485" height="397" alt="image" src="https://github.com/user-attachments/assets/eb1567c1-a45c-4648-9dff-8828c6a5e0e1" />

<img width="441" height="394" alt="image" src="https://github.com/user-attachments/assets/1b992fec-23f4-4667-ad31-2330815accf2" />





**How you connected to a server rather than a few csv files**

This assignment used a SQL Server connection instead of importing a small set of CSV files, which is closer to how enterprise reporting systems are maintained in production. In Power BI, the connection was created through the SQL Server data connector by entering the correct server name, database name, and authentication credentials. After the connection was established, the required tables were selected directly from the database rather than manually downloading and loading flat files. This method provides a more controlled and scalable process because the data remains centralized in the database and can be refreshed more consistently. From a support perspective, the most common issues in this stage include incorrect server names, incorrect database names, expired credentials, network restrictions, or broken saved connections inside a starter file. Verifying those settings is usually the first troubleshooting step if the report fails to connect or refresh.

 
<img width="595" height="377" alt="image" src="https://github.com/user-attachments/assets/1ed47ff3-fd3a-41f8-b70d-85464ddad058" />


**Summary and Conclusion**

In summary, this project demonstrated the core steps of a business intelligence workflow: connecting to a structured data source, building a dimensional model, creating DAX measures, validating logic with AI-assisted SQL translation, and presenting the results in a Power BI dashboard. The process also introduced practical troubleshooting skills, such as checking relationships, validating measure behavior, confirming login credentials, and identifying source connection errors. From a technical support perspective, the most important lesson is that dashboards depend on both the visual design and the underlying data model being correct. A report may look complete on the surface, but errors in source connection, model design, or calculation logic can still produce incorrect results. For that reason, documenting the setup and reasoning behind each step is valuable for future maintenance, onboarding, and troubleshooting.
<img width="638" height="348" alt="image" src="https://github.com/user-attachments/assets/30dacaf0-75d8-447d-9344-25d3bb1d7472" />
