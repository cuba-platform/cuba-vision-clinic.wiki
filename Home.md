# [CUBA Migration Tool](#CUBA-Migration-Tool)
This tutorial provides a step by step guide, explaining how you can migrate your legacy application to CUBA Platform with minimum efforts. 

We will use [CUBA Studio](https://www.cuba-platform.com/development-tools#cubastudio) - a specialized rapid application development tool for CUBA applications. Its built-in migration tool utilizes the well known [reverse engineering](https://en.wikipedia.org/wiki/Reverse_engineering) approach. During the migration, meta-information extracted from the legacy application database will be used to complete the following steps automatically:

1. Generate a data model, mapped to the legacy DB
2. Update the database to match the CUBA Platform requirements
3. Generate standard CRUD UI

As the result, most routine operations will be handled by CUBA Studio. However, business logic along with specific screens design will be transferred to the new application manually.

If you are interested only in the resulting application, scroll down to the How to Launch the Application without MSSQL section.

## [Legacy Application Overview](#Legacy-Application-Overview)
Let's have a short overview of the “victim” application we are going migrate. We have picked the official sample project for a fictional vision clinic [published on the Microsoft website](https://msdn.microsoft.com/en-us/library/ee256749.aspx). The application is based on the Microsoft Lightswitch, which was officially [abandoned](https://blogs.msdn.microsoft.com/lightswitch/2016/10/14/lightswitch-update/) by Microsoft a few months ago.

The sample is a standard 3 tier application. It demonstrates the major features of LightSwitch: creating data model, screens scaffolding and calculated attributes in entities. The Vision Clinic example stores data in two different databases, linking data between them. For simplicity, we will merge the two databases with the application tables into one. 

CUBA system tables will be created in the same database as well. As these changes will not affect the tables used by the LightSwitch application, the old LS app will retain the ability to run on the same database.
![Database schema](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/db-schema.png)

_Note: it is also possible to attach a legacy database as an [additional datastore](https://doc.cuba-platform.com/manual-6.3/data_store.html) to a CUBA application. Thus **the legacy database will remain completely unmodified**, CUBA-related tables will be stored separately._

Let's have a look at the user interface of the Lightswitch application, taking its most sophisticated - **Products**- screen as an example:
![Lightswitch application](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/LS-products-screen.png)

The application has a classic layout for enterprise software: the main menu of the application is on top of the main screen; screens are opened as tabs in the same window.

If you are curious about how to develop it yourself follow [the guide](https://msdn.microsoft.com/en-us/library/ee256749.aspx) or simply [download](https://code.msdn.microsoft.com/windowsdesktop/Visual-Studio-LightSwitch-c8e92df4) it. However, we will only need its database. The database setup procedure is listed below in the corresponding section.

## [CUBA Application](#CUBA-Application)
Looking ahead, let me announce the result we are going to achieve. We will create a fully functional Java based 3-tier application with a rich web client, that replicates the business logic and the user interface of the LightSwitch application. As it has already been mentioned, the application will not change the structure of the existing tables, so both CUBA and LightSwitch applications will be able to work simultaneously using the same database instance.

In the picture below you can see how the abovementioned Products screen will look in the CUBA application, so you can compare them:
![CUBA application](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/CUBA-products-screen.png)

## [Step 1. Environment Installation and Database Setup](#Step1-Environment-Installation-and-Database-Setup)
1. Follow the [Installation and Setup](https://doc.cuba-platform.com/manual-6.3/setup.html) section of the CUBA Platform documentation 
2. Download and install MS SQL Server 2012+ from the [official website](https://www.microsoft.com/en-US/download/details.aspx?id=43351). Skip this step if you already have it installed
3. Run the [create-db.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/create-db.sql) script on your MS SQL DB instance to create the **VisionClinic** database
4. Run the [insert-data.sql](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/mssql-db-scripts/insert-data.sql) script for the newly created **VisionClinic** database to fill it up with test data
5. Enable the **SQL Server and Windows Authentication** mode and **_sa_** user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember the password for **_sa_**, it will be used for connecting to the database from our CUBA application

## [Step 2. CUBA Project Setup](#Step2-CUBA-Project-Setup)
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

## [Step 3. Migration Tool - Data Model and CRUD UI Generation](#Step3-Migration-Tool-Data-Model-and-CRUD-UI-Generation)
In this section we will generate a data model (entities) based on the database structure with a simple user interface for data manipulation.

1. Switch to the **DATA MODEL** tab and click the **Generate model** link. 
1. CUBA Studio will ask you to update the database in order to create new tables required for the generic platform functionality, such as security management, audit, dynamic attributes and so on. 
**Confirm** the update.
![Update DB](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_1.png)
1. Now the **GENERATE MODEL FROM DATABASE** window comes up. Here we will configure the mapping of the database tables and their columns to entities and their fields
1. Click the **Settings** button on the top panel to configure the global mapping options. 
In our example both frameworks track who and when created or updated records in the database, so map the predefined CUBA fields **createTs, createdBy, updateTs, updatedBy** to the corresponding system columns in the existing database, which exist in most tables: **Created (1), CreatedBy (2), Modified (3), ModifiedBy (4)**.
**RowVersion (5)** is another system column used by LightSwitch for optimistic locking. Unfortunately, it cannot be mapped to the version column, used by the platform for the same purpose, because the types of those fields do not match. We could add another field to support [optimistic locking](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) for the CUBA application, but as we have decided to avoid changing the structure of the existing tables, we will globally exclude this column from mapping.
Click **OK**
![Columns mapping](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_2.png).
1. Click the **Show tables** button on the top panel to select tables that should be mapped to the entities in your application.
Click the **Select all** button and remove **sysdiagrams** from the selection (1), as this table is a MS SQL service table, containing information about the database diagram, so it does not have any value for our application.
Click **Next** (2)
![Select tables](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_3.png)
1. At this stage, we can make a fine grained mapping tune on the level of separate entities and their fields. 
For example, by a convention all entities in CUBA should be named in singular form, mainly because Studio auto-generates default strings used in the User Interface: for example in menu items and screen names. So, we will modify entities to be called in the singular form. 
Select the **Appointments** table - click the **Edit mapping** button - Edit the class name: **Appointment** - Click **OK**
![Class name](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_4.png)
1. Repeat the previous action for the rest entities named in plural: **InvoiceDetails, Invoices** and **Patients**
1. Another thing we can adjust at this stage is **Instance Name** - this is a string representation of an entity (record), that will be displayed in UI, for example, in a table cell or a dropdown list.
Select the **Product** table - click **Edit mapping** - select the **ProductName** field in the **Instance name column** combobox - **OK**
![Instance name](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_5.png)
1. We will be able to modify everything later on, so no worries if we have forgotten anything or did anything wrong. Click **Next**
1. At this stage we can automatically generate CRUD screens for the entities to be able to manipulate with data. 
Currently CUBA offers the following standard screen templates:

- **Browser** is a screen for viewing a list of records from a database, it includes data filter and supports paging by default;
- **Editor** is a screen for viewing or editing an individual record;
- **Browser and Editor** just means that both screens will be generated;
- **Single screen** embeds editor in a browser screen, so you see a list of records on the left and details of the selected record on the right.

_Note: Studio will support custom screen templates since the new release coming in January 2017. It is also worth mentioning that you can modify any generated screen later in Studio and IDE._

Configure screens in the following way and click **Next**
![Standard screens](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step3_6.png)

No update scripts have been generated for the existing tables, just as planned. Click **Save** to proceed and wait until the model and CRUD screens will be generated

From this stage we can already see the working application with auto-generated standard UI.

## [Step 4. First Launch](#Step4-First-Launch)
1. At this stage we already can launch the CUBA application. Click **Run - Start application server** in the main menu
![Start application server](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step4_1.png)

1. Use the **Web client** link in the bottom left corner of the Studio. The application will be opened in a new tab of your browser
![Web application link](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step4_2.png)

1. The default login and password is **admin/admin**, submit the credentials and open the application
![Login form](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step4_3.png)

1. Screens we have created can be accessed from the **Application** menu on top of the app
![Application menu](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step4_4.png)

1. Open the **Products** screen to see how it looks with the default single screen layout.
![Products screen](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step4_5.png)

Of course, it will take some time to transfer the business logic and adjust the user interface, but at this stage we already have the first version of a cross-platform web application, fully based on an open source stack.

## [Further Development](#Further-Development)

Now you have the full freedom to enhance your application further. CUBA Platform doesn't restrict modifications of the generated source code and even the source code of the platform. You can also integrate any 3rd party technology existing in the vast Java universe.

For example, as you may see, the **Product** screen is missing the **rebates**, **similar products** tables and the product image. With CUBA Platform and Studio we can easily polish it up to look similarly to the original screen from the LightSwitch application. 

The source code of the modified [Product entity](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/modules/global/src/com/company/cubavisionclinic/entity/Product.java) and the [Product screen descriptor](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/modules/web/src/com/company/cubavisionclinic/web/product/ProductBrowse.java) can be found in the GitHub project. Note that all the modifications of the entity declaration and the screen descriptor have been generated by the CUBA Studio visual designer.

![CUBA Studio screen editor](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step5.png)

All the hand-coded changes are documented in the [screen controller](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/modules/web/src/com/company/cubavisionclinic/web/product/ProductBrowse.java).
An example of the autocalculated attributes can also be found in the source code of the **Product** entity (see the [Product#getCurrentPrice method](https://github.com/aleksey-stukalov/cuba-vision-clinic/blob/master/modules/global/src/com/company/cubavisionclinic/entity/Product.java#L114-L136) method).

## [How to Launch the Application without MSSQL](#How-to-Launch-the-Application-without-MSSQL)

By default, when you clone the application from the GitHub repo, it is configured to use the lightweight HyperSQL Database. So, right after сlonning the application you can start it and the Studio will create the required database. However, the database will be empty, so will need to fill it up manually, using the application user interface. 

If you would like to change the underlying database, CUBA Studio makes migration between different DBMS trivial: Open the **Project Properties** section - **Edit** - pick the desired **database type** from the list. The studio will generate new scripts to create the database, so you can launch your application on the selected DB. 

![Database types](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step6.png)

Feel free to explore the final version of the migrated application!