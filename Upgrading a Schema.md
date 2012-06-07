# Upgrading a Schema #

Upgrading a schema is pretty simple:

1. Update your SQL.
1. Run SchemaInstaller.Install with your new SchemaObject collection.
1. Insight will take care of the rest (almost)

## How It Works - the Schema Registry ##

Insight maintains a table called Insight_SchemaRegistry in the database. The schema registry has a record for each object in all of the schemas managed by Insight. Each object has a signature, which is calculated as the MD5 hash of the SQL Text used to create the object.

Each time you run SchemaInstaller.Install, Insight will look at the registry for the current schema collection and determine what has changed - whether a new object, deleted object, or a changed object.

Insight is pretty smart. It knows what order to install objects or remove objects, and uses the SQL Server SMO objects to determine the dependencies of the objects when it is modifying objects.

When the upgrade process runs, Insight will:

1. Calculate changed objects.
1. Delete any objects no longer in use.
1. Script dependencies for objects that have changed.
1. Update objects that have changed.
* If a table has changed, Insight will create a new table and copy the data to the new table. See [[Tricky Upgrades]] for more information.
1. Create new objects.