# CUBA Migration Tool
This tutorial provides a step by step guide, explaining how you can migrate your legacy application to CUBA Platform with minimum efforts. 

We will use [CUBA Studio](https://www.cuba-platform.com/development-tools#cubastudio) - a specialized rapid application development tool for CUBA applications. Its built-in migration tool utilizes the well known [reverse engineering](https://en.wikipedia.org/wiki/Reverse_engineering) approach. During the migration, meta-information extracted from the legacy application database will be used to complete the following steps automatically:

1. Generate a data model, mapped to the legacy DB
2. Update the database to match the CUBA Platform requirements
3. Generate standard CRUD UI

As the result, most routine operations will be handled by CUBA Studio. However, business logic along with specific screens design will be transferred to the new application manually.

If you are interested only in the resulting application, scroll down to the How to Launch the Application without MSSQL section.

## Legacy Application Overview
Let's have a short overview of the “victim” application we are going migrate. We have picked the official sample project for a fictional vision clinic [published on the Microsoft website](https://msdn.microsoft.com/en-us/library/ee256749.aspx). The application is based on the Microsoft Lightswitch, which was officially [abandoned](https://blogs.msdn.microsoft.com/lightswitch/2016/10/14/lightswitch-update/) by Microsoft a few months ago.

The sample is a standard 3 tier application. It demonstrates the major features of LightSwitch: creating data model, screens scaffolding and calculated attributes in entities. The Vision Clinic example stores data in two different databases, linking data between them. For simplicity, we will merge the two databases with the application tables into one. 

CUBA system tables will be created in the same database as well. As these changes will not affect the tables used by the LightSwitch application, the old LS app will retain the ability to run on the same database.
![Database schema](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/db-schema.png)

_Note: it is also possible to attach a legacy database as an [additional datastore](https://doc.cuba-platform.com/manual-6.3/data_store.html) to a CUBA application. Thus **the legacy database will remain completely unmodified**, CUBA-related tables will be stored separately._

Let's have a look at the user interface of the Lightswitch application, taking its most sophisticated - **Products**- screen as an example:
![Lightswitch application](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/LS-products-screen.png)

The application has a classic layout for enterprise software: the main menu of the application is on top of the main screen; screens are opened as tabs in the same window.

If you are curious about how to develop it yourself follow [the guide](https://msdn.microsoft.com/en-us/library/ee256749.aspx) or simply [download](https://code.msdn.microsoft.com/windowsdesktop/Visual-Studio-LightSwitch-c8e92df4) it. However, we will only need its database. The database setup procedure is listed below in the corresponding section.

## CUBA Application
Looking ahead, let me announce the result we are going to achieve. We will create a fully functional Java based 3-tier application with a rich web client, that replicates the business logic and the user interface of the LightSwitch application. As it has already been mentioned, the application will not change the structure of the existing tables, so both CUBA and LightSwitch applications will be able to work simultaneously using the same database instance.

In the picture below you can see how the abovementioned Products screen will look in the CUBA application, so you can compare them:
![CUBA application](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/CUBA-products-screen.png)

## Step 1. Environment Installation and Database Setup
1. Follow the [Installation and Setup](https://doc.cuba-platform.com/manual-6.3/setup.html) section of the CUBA Platform documentation 
2. Download and install MS SQL Server 2012+ from the [official website](https://www.microsoft.com/en-US/download/details.aspx?id=43351). Skip this step if you already have it installed
3. Run the [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script on your MS SQL DB instance to create the **VisionClinic** database
4. Run the [insert-data.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/insert-data.sql) script for the newly created **VisionClinic** database to fill it up with test data
5. Enable the **SQL Server and Windows Authentication** mode and **_sa_** user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember the password for **_sa_**, it will be used for connecting to the database from our CUBA application

## Step 2. CUBA Project Setup
1. Launch the CUBA Studio server (1)  and open Studio in the browser (2)
![CUBA Studio Server](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/Screenshot_4.png)
1. Create a new project (1), input **vision-clinic** as a project name (2) and press **OK**
![Create new project](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/Screenshot_5.png)
1. Open **Project properties** for editing to set up the connection to the **VisionClinic** database and fill the following fields:

- **Database type** - _**Microsoft SQL Server 2012**_, or whatever you have installed (1)
- **Database URL** - _**localhost**_, or domain name/IP of the machine with SQL Server installed (2)
- **Database name** - _**visionclinic**_, which was created by executing the [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script in step 1, item 3 (3)
- **Database user** and **Database password** - use your SQL server credentials for the sa, or your specific admin user (4)
![Database connection](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/Screenshot_6.png)

Click **Test connection** (1) to check if Studio can reach the database. If you get the **Connection successful** (2) message, click **OK** (3) to save the changes
![Test connection](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/Screenshot_7.png)

## Step 3. Migration Tool - Data Model and CRUD UI Generation
In this section we will generate a data model (entities) based on the database structure with a simple user interface for data manipulation.

1. Switch to the **ENTITIES** tab and click the **Generate model** link. 
1. CUBA Studio will ask you to update the database in order to create new tables required for the generic platform functionality, such as security management, audit, dynamic attributes and so on. 
**Confirm** the update.
![Update DB](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/Screenshot_8.png)
1. Now the **GENERATE MODEL FROM DATABASE** window comes up. Here we will configure the mapping of the database tables and their columns to entities and their fields
1. Click the **Settings** button on the top panel to configure the global mapping options. 
In our example both frameworks track who and when created or updated records in the database, so map the predefined CUBA fields **createTs, createdBy, updateTs, updatedBy** to the corresponding system columns in the existing database, which exist in most tables: **Created, CreatedBy, Modified, ModifiedBy**.
**RowVersion** is another system column used by LightSwitch for optimistic locking. Unfortunately, it cannot be mapped to the version column, used by the platform for the same purpose, because the types of those fields do not match. We could add another field to support [optimistic locking](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) for the CUBA application, but as we have decided to avoid changing the structure of the existing tables, we will globally exclude this column from mapping.
Click **OK**