## Reports
### Working with reports
The reports module provides tools to develop and show summary reporting from a database system.

Report administrators can use a powerful combination of templating and sql queries to build reports.

The module provides fine grained access control by associating users with reports as described below under Report Members.

Users must have one of `report_admin`, `report_editor`, `report_user` roles to access this module.

All newly created reports, or edits of existing reports will be reviewed and approved by the Report Administrator prior to being made available to report_users.


### Report Dashboard
The reports dashboard lists reports that are available to the logged in user.

Where the user has permission, reports can be edited and deleted.

The report results can be accessed by clicking the report title in the list.
![Report Dashboard](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/report_dashboard.png)

### Creating a Report
Start by clicking the `Create a Report` menu item. You only need to provide a title.
When you click `Save Report`, additional tabs are shown to enter more details about the report.


#### Basics
The SQL tab provides a textarea to enter SQL queries that will be used in the report.

Report SQL lines are wrapped in double @ symbols allowing for multiple SQL statements.

Each SQL line contains multiple fields ending in a raw SQL query. Fields are seperated by double pipes (||). There must be at least two fields, a title and a sql query.

> @@All Contacts||SELECT id, concat(firstname, ' ', surname) as fullname, email FROM contact@@


#### Marker Replacements
Double curly brackets {{<fieldName>}} in the SQL query are replaced by report parameters and special values.

Special marker replacements include

- {{current_user_id}}	Will be substituted with the User ID of the person who is running the report.
- {{roles}}	Will be substituted with the list of roles of the person running the report.
- {{webroot}}	Will be substituted by the full web site URL.
- {{<parameter>}}	Will be substituted by the selected value of the parameter of the same name.



#### Parameters
The report can be configured to respond to parameters. Parameters are added as a block before the SQL lines surrounded by double square brackets in the format `[[<fieldName>||<fieldType>||<Title>]]`.
!!This syntax means that you cannot use || in your SQL statements. Use OR instead. 

Field types include date, datetime, time, text, textarea, select, autocomplete, radio.
!! Date and time fields must start with dt_, d_ or t_  

> @@[[date_created||date||Created ]] || [[ date_modified||date||Modified]] | All Contacts||SELECT id, concat(firstname, ' ', surname) as fullname, email FROM contact where dt_created > {{date_created}}@@

These parameters can be filled when the report is run.
![Report Parameters](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/report_parameters.png)

Select and autocomplete type fields can be populated with a sql query. Your SQL must rename the appropriate fields as `value` and `title`, for populating selectable options.
> [[status||select||Status||select distinct status as value, status as title from task order by status]] 

See Advanced Reports below for more details.


### Templates

The Templates tab allows multiple templates to be associated with the report.

You must first create templates to render the data. Create a System Template using the Template menu item in Admin and set the module to the text `report` so it can be used for developing reports.

The template processer uses the Twig language, you can find more information about this on the Twig Website.

A good first step when creating a new template, is to look at the data. You can use the following twig statement in your template to do this:

{{dump(data)}}



Reports can be exported as CSV, PDF, XML or viewed as a web page. Special term substitutions are available which are listed under the View Database tab of the Create Report form and the View Report forms.

Also provided under this tab is a quick reference to lookup Flow tables and their fields for building SQL statements.



### Report Members
Users can be associated with a report as OWNER, EDITOR or USER.

Users cannot access a report unless explictly associated in one of these roles.

All roles enable a user to list and view a reports results.

Only report administrators and EDITORs can edit and approve reports.

Only report adminstrators and OWNERs can delete reports.

When generating reports by email, report members are the recipients of personalised report emails.

### Report connections
This module stores Database connection parameters to be used in reports. By default the site installation database connection is used.

### Feeds dashboard
Reports can be exported as feeds. The feeds dashboard allows management of exported feeds.
!! TODO

### Advanced queries

#### Counting Rows
You can use mysql variables to add a count column to your results. This will work with ordering and grouping.

> SELECT contact.*, @num := @num + 1 contact_order from contact, (SELECT @num := 0) d;

[More Information](http://www.xaprb.com/blog/2006/12/02/how-to-number-rows-in-mysql/)


#### Images


#### Hyperlinks
For display on the web page format only, links may be created linking a given field with a given URL. This requires the use of the <field>_link name. It is requred that the field be repeated in the statement without a reference to hyperlinks.

To create a link it is necessary to use concat to concatenate the given URL with the field value which will complete the link, eg. an item ID. This field is renamed as <field>_link.

NOTE: if using {{webroot}}, DO NOT include a leading '/' in your URL. Also include an unlinked reference to the field.

Example:
... concat('{{webroot}}','task/viewtask',id) as title_link, title ....

This syntax will return: <a href="http://flow.pyramidpower.com.au/task/viewtask/54">My Task</a>

Example:
It may be required that the field to be linked is a concatenation of other fields as follows:

... concat('{{webroot}}','task/viewtask',id) as fullname_link, concat(firstname,' ',lastname) as fullname ....

NOTE: the URL will not be displayed in export types other than Web Page.



#### A complete sample report
So our complete report may look like the following:

[[status||select||Status||select distinct status as value, status as title from form_data_gc order by status]]
[[salesrep||select||SalesRep||select u.id as value, concat(c.firstname,' ',c.lastname) as title from user u, contact c where u.contact_id = c.id and u.id in (select distinct user_id from sales_agency_member where role = 'sales_rep') order by title]]
[[dt_fromdate||date||From]]
[[dt_todate||date||To]]

@@GC Leads||SELECT status, concat(firstname, ' ', surname) as fullname, phone, suburb, state, dt_created FROM form_data_gc WHERE status = '{{status}}' and dt_created >= '{{dt_fromdate}}' and dt_created <= '{{dt_todate}}'@@

This report provides a list of status and from and to date selections to generate a report of Grid Connect leads of given status and within the date span given.

An Example with Multiple SQL and a Hyperlink:
[[dt_from||date||From]]
[[dt_to||date||To]]

@@With URL||select concat('{{webroot}}','task/viewtask/',id) as title_link, task_type, status, priority, dt_due from task where dt_due >= '{{dt_from}}' and dt_due <= '{{dt_to}}' and assignee_id = {{current_user_id}}@@

@@Without URL||select title, task_type, status, priority, dt_due from task where dt_due >= '{{dt_from}}' and dt_due <= '{{dt_to}}' and assignee_id = {{current_user_id}}@@

This example will return a list of tasks for the logged in user for a given date span. The first recordset provides the list of tasks with the title With URL. It will display the task title linked to the details of the actual task.

The second recordset returns the same list of tasks with a title Without URL and indeed there is no links in this recordset.

