## Migration Tool - Data Model and CRUD UI Generation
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

[next →](Step-4)