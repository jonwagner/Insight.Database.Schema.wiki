# ConvertingTable Event #

There are a few cases where you need to do a schema upgrade, but modify the data in the process. The simplest way to do this is with a manual script (see [[Tricky Upgrades]]), but you can also hook the SchemaInstaller.ConvertingTable event.

This event is called at the point in time where your old table exists with data, and the new table exists but does not have any data yet.

ConvertingTable receives a ConvertTableEventArgs parameter with the following properties:

* Connection - the sql connection that is performing the conversion
* BeforeTableName - the name of the table that currently has the data
* AfterTableName - the name of the table to receive the data
* Converted (out) - set this to true if you have handled the conversion manually

	// hook the converting table event
	installer.ConvertingTable += (ConvertTableEventArgs ca) =>
	{
		// Use Insight.Database extensions to do the modification
		ca.Connection.Execute(
			String.Format("INSERT INTO {0} SELECT * FROM {0}", ca.BeforeTableName, ca.AfterTableName)
		);		

		// since we did the conversion in here, set Converted to true so Insight doesn't do it again
		ca.Converted = true;
	};