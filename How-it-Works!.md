# Principles
Once cloned/installed in a Web Server, visit the address of your new Csd (eg: http://localhost).
Since it is the first installation, the installation procedure automatically begins.
All you need is a username and password to be able to create and subsequently manage the Csd database, as explained by the PopUp that will appear:

> By clicking on 'Test DB Connection' the Framework will test the connection parameters you have provided and, if the connection to the Database is successful, the standard tables (if present) will be completely deleted and recreated!
> If you don't want this, you have to manually edit the Framework configuration file (/application/config/framework.php) and fix $config["framework_configured"] = true; in the Framework configuration file (/application/config/framework.php).

You will then be asked for a little more information to complete the initial setup.

At the end of the procedure, you can log in to the system and start creating classes and libraries to manage your tables.

This means that FIRST OF ALL you will have to create the tables you need for your application (e.g. a table for the articles, a table for the price lists, a table for the user details, etc.).

The better you design your tables, the easier you will be able to develop with CSD.
Try to build the tables so that they have an autoincrement primary key, 3 or 4 descriptive fields for the type of data you need to store, a couple of fields to manage the record insertion/modification date. If the data contained in this table is to be connected with other data in other tables, it is advisable for the relational field to be at the beginning of the table. Also take into account that it is preferable to insert numeric fields at the beginning and text fields at the end of the structure.