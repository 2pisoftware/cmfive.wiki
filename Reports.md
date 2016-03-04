## Report
### Working with reports
The reports module provides tools to develop and show summary reporting from a database system.

Report administrators can use a powerful combination of templating and sql queries to build reports.

The module provide fine grained access control by associating users with reports as described below under Report Members.

Users must have one of `report_admin`, `report_editor`, `report_user` roles to access this module.


### Report Dashboard
The reports dashboard lists reports that are available to the logged in user.

Where the user has permission, reports can be edited and deleted.

The report results can be accessed by clicking the report title in the list.
![Timelog List](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/report_dashboard.png)

### Creating a Report
Start by clicking the `Create a Report` menu item. You only need to provide a title.
When you click `Save Report`, additional tabs are shown to enter more details about the report.

The SQL tab allows you to enter SQL queries that will be used in the report.

The Templates tab allows multiple templates to be associated with the report.
You must first create emplates to render the data. Create a System Template in Admin and set the module to the text `report` so it can be used for developing reports.

The template processer uses the Twig language, you can find more information about this on the Twig Website.

A good first step when creating a new template, is to look at the data. You can use the following twig statement in your template to do this:

{{dump(data)}}


### Report Members
Users can be associated with a report as OWNER, EDITOR or USER.

Users cannot access a report unless explictly associated in one of these roles.

All roles enable a user to list and view a reports results.

Only report administrators and EDITORs can edit and approve reports.

Only report adminstrators and OWNERs can delete reports.

### Report connections
This module stores Database connection parameters to be used in reports.

### Feeds dashboard
Reports can be exported as feeds. The feeds dashboard allows management of exported feeds.
