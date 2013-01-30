# Release Notes

Nuget package: http://nuget.org/packages/FluentMigrator/

## 1.0.6

Released: Monday, December 31, 2012

[1.0.6](https://github.com/schambers/fluentmigrator/issues?milestone=6&state=closed) was a release with lots of small bug fixes and improvements.
* More [SystemMethods](https://github.com/schambers/fluentmigrator/wiki/Use-inbuilt-database-functions-when-setting-the-default-value) implemented. CurrentUser for SqlServer and Postgres. CurrentUTCDateTime for Postgres. CurrentDateTime for MySql. [@daniellee](https://github.com/daniellee)
* SqlServerCE now works after some fixes done by [@heing](https://github.com/heing)
* Quoting and case sensitivity issues for Oracle fixed by [@heing](https://github.com/heing) again.
* The default versiontablemetdata is now overridable (see [Overriding the DefaultVersionTableMetaData class](https://github.com/schambers/fluentmigrator/wiki/Create-custom-metadata-for-the-VersionInfo-table) by [@tommarien](https://github.com/tommarien)
* A small fix to the SqlServerSchemaDumper by [@qntmfred](https://github.com/qntmfred)
* A bug fix for SqlServer so that default value constraint names are now escaped. This allows you to have dots in your table names (don't ask me why you'd do that). The fix was done by [@Pathoschild](https://github.com/Pathoschild)
* Added support for byte arrays when inserting data. Change done by [@spaccabit](https://github.com/spaccabit)
* A change to allow using raw sql when using the Insert.IntoTable expression. [Description in the wiki here.](https://github.com/schambers/fluentmigrator/wiki/Raw-Sql-Helper-for-inserting-data). Change done by [@duereg](https://github.com/duereg).