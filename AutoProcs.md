# AutoProcs #

One of the excuses for not writing SQL is that the standard operations are so mundane to write. So Insight writes them for you. AutoProcs are special scripts that the schema engine uses to automatically generate standard stored procedures for you. You can put them in your SQL scripts just like any other script.

In its simplest form:

	AUTOPROC All tablename
	GO

Note that you can also put this in a SQL comment so your scripts are still valid SQL (although SQL server will ignore them of course):

	-- AUTOPROC All tablename
	GO

## Types of AutoProcs ##

Currently Insight will generate the following procedures for you. Let's assume you have a `Users` table:

	SelectUser - takes the primary key(s) as input and returns a match
	InsertUser - inserts a single record and returns any identity or computed columns
	UpdateUser - uses the primary key(s) to update all of the non-readonly columns of a given record
	DeleteUser - deletes a record matching the primary key(s)

Note that when naming procedures Insight changes the table name from plural to singular form (Users -> User).

## Generating Some, but not Other AutoProcs ##

If you only want to generate some of the AutoProcs, you can do that too:

	AUTOPROC Select tablename
	GO
	AUTOPROC Insert tablename
	GO

Note that these need to be in separate GO sections.

## Renaming the AutoProcs ##

If you don't like the names that Insight generates, you can specify the names manually:

	AUTOPROC Select Beer Name=Beer_SelectOne
	GO
	AUTOPROC Insert Beer Name=Beer_Insert
	GO

You can also use templates for names. This is handy if you want to rename all of the procedures.

- {0} = Proc Type (Select, Insert, etc.)
- {1} = Table Name (original, not singularized)
- {2} = Table Name (singular or plural as appropriate)

So to rename all of the Beer procs to Beer_Select, Beer_Insert, etc.:

	AUTOPROC All Beer Name={1}_{0}
	GO

## Overriding the Singular Form ##
If the AutoProc guesses the singular form of your table wrong, you can override that:

	AUTOPROC All Foo Single=Fo

Yes, the singular form of 'Foo' is 'Fo'.

## More AutoProcs ##

We'd like to add more types of AutoProcs over time. Send suggestions. Perhaps we can add Select by ID List, Merge Multiple, etc.