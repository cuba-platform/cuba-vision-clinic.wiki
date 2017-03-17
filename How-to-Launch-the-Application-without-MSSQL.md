By default, when you clone the application from the GitHub repo, it is configured to use the lightweight HyperSQL Database. So, right after сlonning the application you can start it and the Studio will create the required database. However, the database will be empty, so will need to fill it up manually, using the application user interface. 

If you would like to change the underlying database, CUBA Studio makes migration between different DBMS trivial: Open the **Project Properties** section - **Edit** - pick the desired **database type** from the list. The studio will generate new scripts to create the database, so you can launch your application on the selected DB. 

![Database types](https://github.com/cuba-platform/cuba-vision-clinic/blob/master/screenshots/step6.png)

Feel free to explore the final version of the migrated application!