# Change Log #

## v1.1.8 ##

* Found some cases where SQL SMO still changes the database connection back to master. (Fixed).

## v1.1.7 ##

* Installer no longer uses master database unless creating/dropping database.

## v1.1.6 ## 
## v1.1.5 ##

* Fixed Upsert AutoProc when there are no identity columns.

## v1.1.4 ##

* Fixed different GO split problem.

## v1.1.3 ##

* NEW [[AutoProcs]]: Upsert, SelectPlural, InsertPlural, UpdatePlural, UpsertPlural, DeletePlural, Find
* Fixed incorrect split on GO in "alGOrithm"

## v1.1.2 ##

* Fixes for [[AutoProcs]].
* Allow override of singular for form [[AutoProcs]].

## v1.1.1 ##

* Added support for [[AutoProcs]].
* Started refactor of code to make it more testable. This will take several versions.

## v1.0.58 ##

* Added SchemaObjectCollection.Load(Assembly, Predicate)
