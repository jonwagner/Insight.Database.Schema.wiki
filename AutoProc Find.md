# AutoProc Find #

The AutoProc Find procedure is quite handy. It lets you match on any number of columns, take the top records, and sort (by up to two columns)

## General Parameters ##

* Top = Specifies the maximum number of records to return
* OrderBy = Specifies a column to order on
* ThenBy = Specifies a second column to order on

## Operators ##
By default, find uses exact matches for columns. So if you specify Name, you get Name=@Name. You can change the operator for a column by using the @ColumnOperator parameters:

	EXEC FindBeer @OriginalGravity=0.06, @OriginalGravityOperator='>'

Find supports the following operators:

* >, <, >=, <=, =, <>
* LIKE
* IS NULL, IS NOT NULL (the parameter value is then ignored)

## TOP ##
You can take the top records by passing in the @Top parameter.

## Sorting ##
Use the OrderBy and ThenBy parameters to order your result set.

	EXEC FindBeer @Name='%IPA%, @NameOperator='LIKE', @Top=5, @OrderBy='[OriginalGravity] DESC, @ThenBy='[Flavor]'

Notes:

* The column name must be enclosed in square brackets.
* You can sort descending by adding [DESC].
* ThenBy is ignored unless OrderBy is specified.

