# Test Runs #

You can use the SchemaInstaller.DryRun method to test whether any changes need to be made to the target database. DryRun will return the scripts that would be executed to upgrade the database.

```c#
string scripts = installer.ScriptChanges("schemaGroup", schemaObjectCollection);
```