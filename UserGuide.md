# User Guide
## Introduction
Cmfive is a web application for phones and computers. 

Cmfive provides a number of modules that can be accessed through the menu.

Context sensitive help is available through the menu question mark.
## Admin
### Users
This module can be used to list all users, create, update and delete users.
![Users](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/users.php)
They can also manage the role based access controls for this user using the Permissions button from the list. By checking roles, the user is allowed to use additional features.
![User Permissions](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/user_permissions.php)
Access to this module is limited to a user with `user` role.

### Groups
This module can be used to list all user groups, create, update and delete user groups.
![User Groups](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/listgroups.php)
After creating a group, a user can click the group title to edit the name or use the More Information button to update the roles based permissions that are associated with this group.

The More Information page also provides membership management to add and delete members from the group.

A user is considered to have access to all the roles in the user record and those of any groups the user is a member of.

Access to this module is limited to a user with `user` role.


### Permissions
Each module provides a number of roles as described below.

Each role is associated with behaviors of the module usually around limiting access. 
 
Roles are assigned as described above in Users and Groups.

    Admin
        comment
        user
    Favorites
        favorites_user
    File
        file_upload
        file_download
    Help
        help_view
        help_contact
    Inbox
        inbox_reader
        inbox_sender
    Report
        report_admin
        report_editor
        report_user
    Tag
        tag_admin
        tag_user
    Task
        task_admin
        task_user
        task_group
    Timelog
        timelog_user
    Example
        example_admin
        example_view
    Wiki
        wiki_user

### Lookup Tables
This module can be used to manage lookup items available to users. Lookup tables are used by other modules to provide options for radio, select and autocomplete fields. 

Access is limited to `admin users`.

### Templates
This module allows the management of template records.

Template records can be used in association with the reports module.

Access is limited to `admin users`.

### Printers
This module allows review and management of remote printers.

Access is limited to `admin users`.

### Print Queue
This module allows review and management of the remote print queue.

Access is limited to `admin users`.

### Backup
An admin user can use the backup action to dump the database to the webroot/backups folder.

Access is limited to `admin users`.

### Composer update
This action collates all the composer dependancies across all modules and then updates the available composer libraries.

Access is limited to `admin users`.

### Email
This module provides information about email in the system.???? I'm missing configuration to make this work ?

Access is limited to `admin users`.

### Migrations
The migration module allows an admin user to run database model updates resulting from changes to the software.

Migrations can be run forwards for update or backwards to revert model changes.

Access is limited to `admin users`.


## Tasks
### Working with Tasks
The tasks module allows management of users and tasks in groups.

To start, create a task group. It is then possible to create and assign tasks using the various submodules.

As a task assignee, the dashboard is a useful entry point to the tasks module.

### Dashboard
The Task Dashboard provides a summary of tasks and task groups relating to you. 
![Task Dashboard](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/task_dashboard.php)

Summaries are shown for your tasks, overdue and urgent tasks.

Access to this module is limited to a user with `task` role.

### Task List
The Task List allows fine grained filtering of Tasks.
![Task List](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/task_list.php)

To view a Task in detail, click on the task title.

When searching for tasks, or when arriving here via the Task Dashboard, the filter will show the selections you made to arrive at the current list of Tasks. 

Selections available include:        
 
- **Assignee:** The person currently assigned to a task
- **Creator:** The person who created the task
- **Group:** The Task Group to which a task belongs
- **Type:** The type of task
- **Priority:** The task priority
- **Status:** The current task status
- **From/To Date:** Filter tasks by their due date occuring within a given date span
- **Include Closed Tasks:** Closed tasks are excluded by default, check this box to include closed task in your search returns.

Access to this module is limited to a user with `task` role.

### Taskgroups
This module allows managing groups and group members.
![Task Group](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/task_groups.php)

Create a new task group using the `New Task Group` button.

The task group requires a title. You must also assign values for who can create tasks in,view tasks in and assign users to tasks for this task group. 
The is active field allows temporarily disabling the task group.
There is also an optional description and defaults for task type, priority and assignee for tasks in this group.

You can modify a task and manage members and notifications by clicking on the title of the task group on the Manage Task Groups page. 
A detailed task view is shown including members and their roles. Membership and roles can be managed using the member list buttons.
![Task Group Details](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/view_task_group.php)

The task group fields can be managed using the `Edit Task Group` button.

Notifications for this taskgroup can be managed using the `Notifications` tab.
![Task Group Notifications](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/task_group_notifications.php)

You can also click `Task List` to see a list of tasks in this task group.

Access to this module is limited to a user with `task_group` role.

### Task access controls
A task group has member users who can be GUESTS, MEMBERS AND OWNERS. They can also have ALL roles(what does this do????).

A task group has fields defining the abilities of each of GUESTS, MEMBERS AND OWNERS. 
- The visibility in search listings of tasks in this group is limited to members who match the `Who Can View` field.
- The ability to create new tasks in this group is limited to members who match the `Who Can Create` field.
- ????The ability to create assign users to tasks in this group is limited to members who match the `Who Can Assign` field.

Owners and members of a task group can be assigned to tasks in the task group.

### Creating a Task
Start by clicking the `New Task` link in the menu.
By first selecting the Task Group, the form will allow you to make further selections relevant to that Task Group.
You must enter a type, title and status for the task.
You may also want to assign the task to a user or fill priority, due date, effort, hours or description fields.
![New Task](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/new_task.php)

Access to this module is limited to a user with `task` role.

### Task notifications

By default you will recieve all available notifications. You can limit this using this module to manage the notifications that you receive in response to task changes.

The module lists the Task Groups you are a member of, showing your role within that group and the types of notifications you will receive. 
![New Task](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/new_task.php)

You can set up each of your Task Groups so that you will be notified of events that take place to Tasks relevant to you. For any given group,you can click the `Edit` button to edit your notifications. 
Depending upon your role, you can receive notifications for Tasks you have created, for Tasks assigned to you or, if you are a Group Owner, for activity in any Task within that group.

You can also set the specific Task Events for which you wish to receive notifications. 

Each task group also has notification selections that affect the choices available in this module.
![Task Notifications](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/task_group_notifications_edit.php)

Access to this module is limited to a user with `task` role.


### Timelog 
The timelog modules provides a simple way to capture time logged against tasks. It lists of all time logs for the logged in user sorted by most recent. 
![Timelog List](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/timelog_list.php)
The timelog module also offers a quick entry for adding time logs. You must fill the module (Tasks), select a task from the autocomplete list and provide start and end dates and description.
![Timelog List](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/new_timelog.php)
If you visit a task page before clicking the add timelog button, the task will be automatically populated.

Access to this module is limited to a user with `task` role.

### Task Timer
When a editing a task, an extra element appears on the menu to start and stop a timer. 
![Timer](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/start_timer.php)
When a timer is started you are asked to enter a description for the time log.

When a timer is stopped a new time log entry is created for this task.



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
![Timelog List](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/report_dashboard.php)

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

## Inbox

This module provides features similar to an email in listing and filtering messages and allowing a user to create and reply to messages.
![Inbox](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/inbox.php)
The system generates a number of notifications to individual users which can always be found here. Where a user has an email address set, notifications are sent to their email address as well.

Messages can be archived and deleted. This can be applied to many messages at once using the checkboxes.

Access to this module is limited to a user with `inbox_reader` role however only users with the `inbox_sender` role are allowed to send messages.


## Tag


## Wiki
The wiki module provides for collaborative document development using the popular markdown shorthand syntax for formatting.

Wikis can be created using the `New Wiki` menu item. You must provide a title. You may choose to make the wiki public, bypassing other access controls.

A detailed view of a wiki is available by clicking the title of the wiki in the list.

The Edit tab provides a textarea for editing the wiki content in Markdown syntax. 
![Wiki Edit](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/wiki_edit.php)

A wiki contains many pages. By default, the wiki will open on it's home page. 

To create a new page, enter a link where you surround the page title with double square brackets. eg [[MyNewPage]] .
Page titles cannot include spaces.
Save the current wiki page and then click the link to the new page in the `View` tab to edit the new page.
![Wiki Edit](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/wiki_view.php)

The Wiki History and Page History tabs provide access to previous versions of the wiki pages.
![Wiki Edit](https://raw.githubusercontent.com/2pisoftware/cmfive/0-8-0-BRANCH/doc/wiki/wiki_history.php)

Access to the wiki is managed using the Members tab. Users can be assigned or removed  to/from the wiki. 
Users are assigned as either `readers` or `editors` and `readers` will see a wiki with a restricted set of tabs.

Access to this module is limited to a user with `wiki_user` role.

Comments can be added to any wiki page.


## Forms

## Favorites
The favorites module allows tagging of certain types of records as favorites by clicking the `star icon` near the editing form. 

Records that have been tagged in this way are available as a list using the `star icon` in the menu.


## Top Menu Features
### Help
Context specific help is available for many pages in the system. 

Help can be accessed by clicking the question mark in the menu.

### Search
Through the menu search icon, it is is possible to search across many records in the system.

You must enter at least three letters to search. The single input text search typically searches across all text fields in records.

This search does not provide the fine grained selection of module based searches.

Search can be started with the keyboard shortcut Ctrl-F.

### Profile/Logout
The person icon in the top menu provides links to edit the logged in user profile and to logout.

### History Breadcrumbs.
The history panel shows recently visited pages.

## Channel and Processor workflow 
The channels module allows an `admin user` to configure how data from an external system is fed into the cmfive database.

For example email messages could be polled as a source, converted to tasks as a processor and result in notification messages to relevant users.
