For Resharper users a File Template that can be accessed from the quick menu (Alt + Insert) can make life a bit easier. Creating migration classes for hand every time can be repetitive and a template that sets the migration attribute automatically reduces the risk of errors. 

![ResharperQuickMenu](http://farm8.staticflickr.com/7266/7566857892_d47a7461df_d.jpg)

## A Starter Template

A starter File Template (Migration.DotSettings) for FluentMigrator migrations can be found in the [docs folder](https://github.com/schambers/fluentmigrator/tree/master/doc/VisualStudioTemplates). It can be tricky to find the download url for a single file from Github, so if you have downloaded the html for the github page by accident, the direct download url is https://github.com/schambers/fluentmigrator/raw/master/doc/VisualStudioTemplates/Migration.DotSettings (which is the same url as the Raw button in Github).

In the template are a couple of macros that set the namespace to the current assembly's namespace, class name to the filename and the migration attribute to the current date in yyyyMMddHHmm format.

The second Resharper DotSettings file (StandardAndAutoReversingMigrations.DotSettings) contains two File Templates, one for normal migration and one for [[Auto Reversing Migrations]].

The third Resharper DotSettings file (ForwardOnlyMigration.DotSettings) contains one File Template for Forward Only Migrations (has no Down, only an Up).

## Importing A Template

1. In Visual Studio click on the Resharper menu and open Templates Explorer and then open the File Templates tab.
![ResharperBeforeImport](http://farm8.staticflickr.com/7109/7566858078_edd024db60_d.jpg)

2. Click the Import button and choose the Migration.DotSettings file.
![ResharperSelectFile](http://farm9.staticflickr.com/8282/7566858000_e59340482f_z_d.jpg)

3. You should now see the imported Migration template under "Not in quicklist" section.
![ResharperNotInQuickList](http://farm8.staticflickr.com/7251/7566858144_25475348c3_d.jpg)

4. Drag and drop the Migration template up to the "In quicklist" section to make it available in the quicklist.
![ResharperInQuickList](http://farm8.staticflickr.com/7116/7566858204_964aa9900f_d.jpg)

5. Done! Now you should be able to see Migration as an option in the Alt+Insert menu for Visual Studio's Solution Explorer. 

Try it out and adjust the template to suit your own style.