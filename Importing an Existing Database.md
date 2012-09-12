# Importing an Existing Database #

Insight now works with existing databases. Just install over it and it will fix up all of the objects it knows about and create a new schema registry.

It will be able to use an existing database as long as it can handle the dependencies on the types of objects. (Currently the list of object types that it does not handle is in the [[TODO]] page.)

## Copy the Insight Schema Registry ##

If Insight can't handle your existing database or some of the objects in there, there is still a way to get it to work.

The first time you run the installer on your database, Insight will not have a populated schema registry, so it will try to re-create all of the objects in your database, and likely encounter errors. There are a few ways to handle this.

The simplest method is just to copy the schema registry from a copy of the database.

1. Generate the scripts for the current database and put them in your project.
1. Run the installer to install your schema to a new database.
1. Copy the records from the Insight_SchemaRegistry table in the temporary database to your real database.

## IgnoreMissingObjects property ##

In some cases, when dropping an object, Insight thinks there should be an object in the database, but it's not there. It will normally throw an exception in this case to help prevent bugs caused by poor dependency handling.

If you come across a case where you need to drop an object, you can do it manually, or set the IgnoreMissingObjects property on the SchemaInstaller. If it is set to true, the installer will ignore missing objects and just log a warning.
