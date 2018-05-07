# Use GitHub pages for 3.0+

Our official documentation is now on [fluentmigrator.github.io](https://fluentmigrator.github.io).

# Old documentation!

## Install from Nuget

The project is split into multiple packages:

Package | Description
--------|-------------
FluentMigrator | The base assembly needed to create migrations
FluentMigrator.Runner | The runner classes required for in-process execution of migrations
FluentMigrator.Console | The .NET 4.0/4.5/.NET Core 2.0 executable for out-of-process execution of migrations
FluentMigrator.MSBuild | The .NET 4.0/4.5/.NET Standard 2.0 task for MSBuild
FluentMigrator.DotNet.Cli | The .NET Core 2.0 executable that integrates into the .NET Core CLI tooling (`dotnet` command)

## Getting Started

* Check out the tour of FluentMigrator starting with [[Getting FluentMigrator]]
* How to create a [[Migration]]
* Learn about the [[Fluent Interface]]
* [[Profiles]] can be used to seed test data
* And then choose one of the [[Migration Runners]] to run your migrations

## More Features

* [[Use inbuilt database functions when setting the default value]] (SystemMethods)
* [[Sql Server Specific Extensions]]
* [[Raw Sql Helper for inserting data]]
* For some migrations you do not need to provide a down action. See [[Auto Reversing Migrations]] for more.
* [[Transaction Modes for the Migration Runner]]

## Advanced Features and Techniques of FluentMigrator

* [[ApplicationContext: Passing parameters to Migrations]]
* [[Dealing with Multiple Database Types]]
* [[Filter migrations run based on Tags]]
* [[Enforce migration version numbering rules]]
* [[Create custom metadata for the VersionInfo table]]

## Current Release

* [Release Notes](https://github.com/schambers/fluentmigrator/releases)

For the [current release](https://github.com/schambers/fluentmigrator/releases/latest) these are the [[Supported Databases]].

## More Information on FluentMigrator

* [[Community articles]]
* Sean Chambers on the [Herding Code podcast](http://herdingcode.com/?p=233)

## Contributors

* [[Code Formatting]]
* [[Line endings in git]]
* [[ContributorList]]