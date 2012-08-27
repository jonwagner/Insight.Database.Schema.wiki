# Tricky Upgrades #

Insight can handle most types of schema upgrades automatically, particularly throughout the development cycle of a project. There are a few situations where it needs some help.

## Updating Tables ##

Insight.Database.Schema 2.0 now supports column-level database changes. So adding/dropping/changing a column or constraint should work automatically.

However, if you want to rename a column, you have to do a little bit of work:

For example:

	EXEC sp_rename 'Sales.SalesTerritory.TerritoryID', 'TerrID', 'COLUMN'
	GO

After running this, the column will be renamed. When you run the installer, Insight will detect that the TerrID column is already there and it won't need to make the change.
