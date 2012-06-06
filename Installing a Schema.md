# Installing a Schema #

Once you have a populated SchemaObjectCollection, you are ready to install your schema into the database.

First, get a SchemaInstaller and give it a connection string to the server you want to connect to.

	SqlConnectionStringBuilder connection = new SqlConnectionStringBuilder("Database=.;Initial Catalog=InsightTest;Integrated Security=true");

	SchemaInstaller installer = new SchemaInstaller(connection.ConnectionString, connection.InitialCatalog);

## Creating the Database ##

Now, make sure that the database you want exists. You can skip this step if you know your database is already there.

	installer.CreateDatabase();

## Installing the Schema ##

One line to do this:

	installer.Install("BeerGarten", schema);

This will install the objects. If the schema collection "BeerGarten" was already created, then Insight will calculate the differences and apply the changes to the database.

You can uninstall a schema by referencing the name:

	installer.Uninstall("BeerGarten");

## Multiple Schema Collections ##

You can install more than one schema collection into the same database. Insight will manage them separately. That way you can have two different projects/executables in the same database, and use Insight to automatically manage the two schemas, including the cross-dependencies.