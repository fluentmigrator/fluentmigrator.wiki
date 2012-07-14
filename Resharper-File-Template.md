For Resharper users a File Template that can be accessed from the quick menu (Alt + Insert) can make life a bit easier. Creating migration classes for hand every time can be repetitive and a template that sets the migration attribute automatically reduces the risk of errors. 

![ResharperQuickMenu](http://farm8.staticflickr.com/7266/7566857892_d47a7461df_d.jpg)

## A Starter Template

A starter File Template for FluentMigrator migrations can be found in the [docs folder](https://github.com/schambers/fluentmigrator/blob/master/doc/Migration.DotSettings).

In the template are a couple of macros that set the namespace to the current assembly's namespace, class name to the filename and the migration attribute to the current date in yyyyMMddHHmm format.

## Importing A Template

![ResharperBeforeImport](http://farm8.staticflickr.com/7109/7566858078_edd024db60_d.jpg)
![ResharperSelectFile](http://farm9.staticflickr.com/8282/7566858000_e59340482f_z_d.jpg)
![ResharperNotInQuickList](http://farm8.staticflickr.com/7251/7566858144_25475348c3_d.jpg)
![ResharperInQuickList](http://farm8.staticflickr.com/7116/7566858204_964aa9900f_d.jpg)
