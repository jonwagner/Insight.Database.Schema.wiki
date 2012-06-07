# Tricky Upgrades #

Insight can handle most types of schema upgrades automatically, particularly throughout the development cycle of a project. There are a few situations where it needs some help.

## Updating Tables ##

By default, when you modify a table, Insight will:

1. Rename your table to Insight_tmpTable (or something like that)
1. Create the new table
1. Insert the old data into the new table

If you delete a column, the data will just go away. If you add a column, then the column needs to have a default.

If you need to run a manual conversion on your data, you can either hook the [[ConvertingTable Event]], or you can do it the easy way:

1. Write a SQL script for your upgrade
1. Run it manually
1. Update the Insight_SchemaRegistry table with the new signature of the table

For example:

	ALTER TABLE [MyTable] ADD COLUMN ([NewColumn] [int])
	UPDATE Insight_SchemaRegistry SET Signature = 'blahblahblah' WHERE ObjectName = '[MyTable]'
	GO

After running this, Insight will know to not update MyTable, and it won't have to because you already did it.

## Updating Large Tables ##

Remember that when you modify a table, Insight will make a copy of the data in the table. If you have a large table, you may not want this to happen. In that case, use the technique above to manually perform the upgrade.

In development situations, you generally don't have a large amount of data, so you can move very quickly on development environments, and save the data upgrade scripts until the deployment phase of the project when your data structures have stabilized.

## Complex Dependencies ##

Occasionally, Insight can't figure out the dependencies between certain types of schema objects. Usually this results in a SQL error where an object references another object that doesn't exist or is an old version. In this case, you can solve the problem by modifying the SQL script for one of the objects. Insight uses a hash of the text for the signature, so changing even whitespace will dirty the object and tell Insight to update it.

In some cases, it is handy to put a "signature breaker" in the SQL:

	-- [MyProc] - this does cool stuff
	-- Signature Breaker: [6] - update this to force Insight to rebuild this object
	CREATE PROC MyProc AS PRINT 'foo'
	GO