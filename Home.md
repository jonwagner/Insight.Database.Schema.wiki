# Insight.Database.Schema #

Insight.Database.Schema is a simple schema management tool for .NET projects to use with SQL Server. 

It uses the SQL Server Management Objects (SQL-SMO) to automatically detect changes in your database schema and apply the appropriate changes. Developers can write their SQL code in SQL, and use the engine to automatically deploy the changes. This works great in team environments where multiple people are editing the schema at the same time. You don't have to worry about diffs or upgrades. Insight.Database.Schema handles (most of) the changes automatically.

The NuGetProject is [here](http://nuget.org/packages/Insight.Database.Schema)!

Follow [@jonwagnerdotcom](http://twitter.com/#!jonwagnerdotcom) for latest updates on this library or [code.jonwagner.com](http://code.jonwagner.com) for more detailed writeups.

BTW - Insight.Database.Schema works REALLY well with [Insight.Database](https://github.com/jonwagner/Insight.Database).

## Getting Started ##

* [[Installing Insight]]
* [[Loading a SQL Schema]]
* [[Dealing with Scripted SQL]]
* [[AutoProcs]]
* [[Optimistic Concurrency]]
* [[Installing a Schema]]
* [[Logging the Results]]
* [[Upgrading a Schema]]
* [[Tricky Upgrades]]
* [[Design Goals]]
* [[Insight.Database.Schema v EF Code Migrations]]
* [[Insight Installer]] Command-line tool

## Tutorials ##

* [Code with Me: Episode 1: Solution Setup and Database Version Control (external site)](http://blog.23bits.com/2013/11/25/code-with-me-episode-1-solution-setup-and-database-version-control/)
* [Using Powershell and Insight.Database.Schema to Install Your Database (external site)](http://www.sirchristian.net/blog/2013/11/06/using-powershell-to-install-your-database/)

## Revision History ##
* [[Change Log]]
* [[TODO]]

## Compatibility ##

Insight.Database.Schema was...

* Originally written against SQL Server 2005.
* Rewritten against SQL Server 2008.
* Currently developed against SQL Server 2012 and SQL Azure.
* Probably compatible with SQL Server 2014.

Pull requests for other support will be happily accepted.

## Advanced & Other Stuff ##
* [[Supported Schema Objects]]
* [[Special Schema Object Tags]]
* [[Importing an Existing Database]]
* [[Schema Groups]]
* [[Test Runs]]
