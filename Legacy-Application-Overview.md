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
