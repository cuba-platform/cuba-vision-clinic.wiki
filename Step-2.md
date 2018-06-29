## CUBA Project Setup
1. Launch the CUBA Studio server (1) and open Studio in the browser (2)
![CUBA Studio Server](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step2_setup_1.png)
1. Create a new project (1), input **vision-clinic** as a project name (2) and press **OK**
![Create new project](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step2_setup_2.png)
1. Open **Project properties** for editing to set up the connection to the **VisionClinic** database and fill the following fields:

- **Database type** - _**Microsoft SQL Server 2012**_, or whatever you have installed (1)
- **Database URL** - _**localhost**_, or domain name/IP of the machine with SQL Server installed (2)
- **Database name** - _**visionclinic**_, which was created by executing the [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script in step 1, item 3 (3)
- **Database user** and **Database password** - use your SQL server credentials for the sa, or your specific admin user (4)
![Database connection](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step2_setup_3.png)

Click **Test connection** (1) to check if Studio can reach the database. If you get the **Connection successful** (2) message, click **OK** (3) to save the changes
![Test connection](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step2_setup_4.png)

[next →](Step-3)