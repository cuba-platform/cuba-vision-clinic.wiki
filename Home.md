# CUBA Migration Tool

This tutorial provides a step by step guide, explaining how you can migrate your legacy application to CUBA Platform with minimum efforts. 

We will use [CUBA Studio](https://www.cuba-platform.com/development-tools#cubastudio) - a specialized rapid application development tool for CUBA applications. Its built-in migration tool utilizes the well known [reverse engineering](https://en.wikipedia.org/wiki/Reverse_engineering) approach. During the migration, meta-information extracted from the legacy application database will be used to complete the following steps automatically:

1. Generate a data model, mapped to the legacy DB
2. Update the database to match the CUBA Platform requirements
3. Generate standard CRUD UI

As the result, most routine operations will be handled by CUBA Studio. However, business logic along with specific screens design will be transferred to the new application manually.

If you are interested only in the resulting application, scroll down to the [How to Launch the Application without MSSQL](https://github.com/cuba-platform/cuba-vision-clinic/wiki/How-to-Launch-the-Application-without-MSSQL) section.

## Content
1. [Legacy Application Overview](Legacy-Application-Overview)
1. [CUBA Application](CUBA-Application)
1. [Step 1. Environment Installation and Database Setup](Step-1)
1. [Step 2. CUBA Project Setup](Step-2)
1. [Step 3. Migration Tool - Data Model and CRUD UI Generation](Step-3)
1. [Step 4. The first Launch](Step-4)
1. [Further Development](Further-Development)
1. [How-to-Launch-the-Application-without-MSSQL](How-to-Launch-the-Application-without-MSSQL)