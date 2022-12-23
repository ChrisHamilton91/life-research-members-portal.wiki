# Schema

The database schema is slowly integrating the previous schema used by the LIFE Research Institute, with some modifications.

Here is the new schema so far:

[[images/sql-schema-1.png|SQL Schema 1]]

These relationships also exist, but the design for them is not complete.

[[images/sql-schema-2.png|SQL Schema 2]]

The database also contains a table named `legacy` which was used as a staging area for porting data from the other database to this one.

For designing relationships [DrawSQL](https://drawsql.app/) is a good tool, although there is a limit to the number of tables you can draw in the free tier.

# Azure SQL Server

This application is using an SQL Server hosted by Azure. To manage the database, login to the [Azure Portal](https://azure.microsoft.com/en-us/get-started/azure-portal) and select *SQL Databases*, there you will see a list of databases you have access to. Clicking on a database will bring you to the management interface.

Take note of the server name, something like `life-server.database.windows.net`. This will be needed to connect a management tool to the server.

The database password is only visible when it is first created, however it can be reset at this interface. You can also get the connection string here, which is necessary for the app to connect.

If making a new database, ensure the *Compute and Storage* setting is set to *DTU based purchasing model* -> *basic* to minimize cost.

# Editing The Database (SSMS)

You can edit the database using any SQL management tool, [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) is suggested.

To connect to the SQL server using SSMS, simply enter the server name, username, and password.

[[/images/ssms-login.png|SSMS Login]]

Once connected, expand the server -> Databases -> life-database -> Tables to see all tables in the database. 

You can always execute SQL queries on the database using the *New Query* button.

Right clicking on a table will allow you to edit the design, select the top 1000 rows, or edit the top 200 rows. [These numbers can be adjusted to allow you to edit larger tables](https://blog.discountasp.net/how-to-change-the-default-value-of-select-top-rows-in-sql-server-management-studio/).

[[/images/ssms-right-click.png|SSMS Right Click]]

Selecting *New Table* will bring you to the design GUI.

The table's name can be changed on the far right.

You can add columns and their types in the main work area.

## Primary Key

To make a column into an auto incrementing primary key, right click the column and select *Set Primary Key*.

Then locate *Identity Specification* -> *(Is Identity)* at the bottom of the screen and change to *Yes*.

[[/images/ssms-new-table.png|SSMS New Table]]

## Foreign Key

To assign a column as a foreign key, right click the column and select *Relationships*.

In the popup, select *Add*.

Rename the constraint using the form FK_this_table_that_table to indicate the two connected tables.

Click the ellipsis next to *Tables And Columns Specifications*.

On the left, select the table you want this key to link to, then the specific column name.

On the right, leave the table as it is and just select the foreign key column.

Finally, set appropriate Delete and Update rules for when the foreign key is deleted from the other table. These values will be different depending on the specific relationship.

[[/images/ssms-fk-1.png|SSMS Foreign Key]]

## Unique Key

To ensure a column contains a unique value, you can add a Unique Constraint by right clicking a column and selecting *Indexes / Keys*.

In the popup, change the *Type* to *Unique Key*.

Change the name to UK_this_table to indicate it is a unique constraint.

[[/images/ssms-uk.png|SSMS Unique Key]]