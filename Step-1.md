## Environment Installation and Database Setup
1. Follow the [Installation and Setup](https://doc.cuba-platform.com/manual-6.3/setup.html) section of the CUBA Platform documentation 
2. Download and install MS SQL Server 2012+ from the [official website](https://www.microsoft.com/en-US/download/details.aspx?id=43351). Skip this step if you already have it installed
3. Run the [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script on your MS SQL DB instance to create the **VisionClinic** database
4. Run the [insert-data.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/insert-data.sql) script for the newly created **VisionClinic** database to fill it up with test data
5. Enable the **SQL Server and Windows Authentication** mode and **_sa_** user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember the password for **_sa_**, it will be used for connecting to the database from our CUBA application

[next →](Step-2)