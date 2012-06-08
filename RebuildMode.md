# RebuildMode #

The SchemaInstaller.Install method takes a RebuildMode parameter that determines how thorough it should be when installing objects:

* RebuildMode.DetectChanges - only make changes if object signatures have changed
* RebuildMode.RebuildSafe - rebuild anything that can safely be updated without data destruction and can be done in a reasonable amount of time (e.g. stored procedures, views)
* RebuildMode.RebuildFull - rebuild anything that can safely be updated without data destruction. This will rebuild all indexes as well as procedures and views

You may need this if other processes or people have modified or removed SQL objects without updating the Insight Schema Registry. Rebuilding the schema with one of the rebuild modes can help bring a database back inline with the designed schema.