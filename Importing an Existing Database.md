# Importing an Existing Database #

If you want to use Insight with an existing database, there is a little work to be done. The first time you run the installer on your database, Insight will not have a populated schema registry, so it will try to re-create all of the objects in your database, and likely encounter errors. There are a few ways to handle this.

## Copy the Insight Schema Registry ##
The simplest method is just to copy the schema registry from a copy of the database.

1. Generate the scripts for the current database and put them in your project.
1. Run the installer to install your schema to a new database.
1. Copy the records from the Insight_SchemaRegistry table in the temporary database to your real database.

## Try the Installer.Import Method ##

The SchemaInstaller has an Import method that will scan the database for existing SQL objects and import them into the registry. It currently only works with simple types such as Tables, Procedures, Views, and Functions.

	installer.Import("schemaGroup");
	installer.Install("schemaGroup", schemaObjectCollection);
