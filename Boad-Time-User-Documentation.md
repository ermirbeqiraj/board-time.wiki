## General
This is an Asp.Net Mvc 5 web application with Sql Server as database.
#### Created using
- Visual Studio 2013 Comunity
- Microsoft Sql Server Managemend Studio


#### Contains third party Libraries like
- [ckeditor](https://github.com/ckeditor/ckeditor-releases)
- [datatables.js] (https://datatables.net/)
- [CheckBoxListFor] (http://mvccbl.com/)

#### To deploy it you need 
- IIS 7.0+
- Sql Server Express+

## Getting Started

If this is very first time for you running this project, use the default credentials provided at the web.config for logging into the app.

Board-Time is a web application based on [Asp.Net Mvc](http://www.asp.net/mvc) for managing work progress on your project by:

*   Setting projects your company is working on
*   Specifying relations between projects and customers
*   Setting Tasks/TODO's ,attaching them to your developers
*   Categorize tasks and create phases on which a task can go through
*   etc..

In web.config under application settings you can change the values for autocreation of user,Board-Columns and task categories. The defaults are as follows :  
`<add key="createDefaultTaskMarkCat" value="true" />
<add key="createAdminUser" value="true" />
<add key="defaultAdminEmail" value="admin@boardtime.com"/>  
<add key="defaultAdminPass" value="****"/>  
<add key="defaultAdminName" value="Admin"/>`  
_Note: After you login please change imideatly the password for this user_

To get started you need to modify your Kanban board columns and task categories so they can met your company needs.  
The default values are like this :


![Kanban Board](https://github.com/ermirbeqiraj/board-time/blob/master/MvcToDo/Content/image/Kanban.png)


The default values for board columns are : **Backlog,Ready,Work in progress,Done,Tested**  
The default options for task categories are : **Feauture,Bug,Question**.  


* * *

## Customers


This task manager has a place where your customers can view the work progress of their project.  

#### When a user in role customer logs in, he will see :

*   The projects page with the project that this customer has been attached
*   Can view the description of its project.  
    _Note: The project description is in WYSWYG control , so you can set even some project rules in here._
*   For each of its projects customer can see the tasks, in Kanban board just like the other users see.

#### What a customer can't do is:

*   Change data about any project
*   View a project that does not belong to him
*   Change task progress in Kanban board.
*   View task description.  
    _Why? Because the task description is for the developers, there is techical details in there that can gave some headace to him :)_

Creating a user for your customer is like creating any other user, just attach them in a specific Customer.  
_This will be treated in users and roles section._

* * *

## Users and Roles

This task manager works as a role-based application, there are several predefined roles that access different parts of te app and do specific actions.  
_admin_ is by default the role on which any user attached can do everything, without any restriction.  
Based on the <samp>configuration</samp> on <samp>application_start</samp> there will be a user attached to this role, from where you can configure the app to met your office requirenments. A user that belongs to the "admin", from the navbar under **Security** dropdown can access the panel to manage the roles and users.  
All roles supported across the application are created at application start. Their names and description are ass folows,

<table class="table table-hover table-responsive">

<thead>

<tr>

<th>Role Name</th>

<th>Role Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>admin</td>

<td>"The man"!</td>

</tr>

<tr>

<td>projectCRUD</td>

<td>Any user attached on this role can Create,Update and Delete any project</td>

</tr>

<tr>

<td>taskCRUD</td>

<td>Create,Update and Delete any task that _can see_</td>

</tr>

<tr>

<td>taskAddFiles</td>

<td>Can add files to any task that _can see_</td>

</tr>

<tr>

<td>taskDeleteFiles</td>

<td>Can delete the files attached to any task that this user can access</td>

</tr>

<tr>

<td>taskAttachUser</td>

<td>Attach users to any task that this user can access</td>

</tr>

<tr>

<td>customer</td>

<td>Special type of user that can access the project list, and see all the projects that belongs to the customer that the user is attached and view the task board with all the tasks that belong to his projects. _Note that a customer can't run any action on the tasks._</td>

</tr>

</tbody>

</table>

Note that in the upper table there are used some phrases like _can see_ and _can access_ , and in the navigation menu there is not a **Team** section! But there is no reason to worry.  
The _Team option_ is implemented like this:

*   Any user logged under a role different from <samp>admin/customer</samp> will see just the projects on which has at least one task assigned to him
*   Any user logged under a role different from <samp>admin/customer</samp> can see just the tasks that belong to projects on which he/she has at least one task assigned to him

By following this rule , to create _a Team_ that works on _Project A_ we attach at least one task from this project to all users we want to include in this team.  
If there is a _Project B_ and these users does not have any task from that project assigned to them, they will not see it.  
From this logic we have the benefits like we save some headache from another panel that would be used to attach user to a team, create another team, manage current teams, share users between them etc.

* * *

## Tasks


After you have Categories and kanban columns you can create tasks on your project.  
On task creation view there are default values selected for categories and mode, so the _task name_ is the only required field, anyway there are several aditional fields that you can fill for a task like

*   Description
*   Parent Task
*   Due Date
*   Priority
*   Start Date
*   Time Estimated
*   Mark _determines the column in board_
*   Category


There are two options for displaying tasks _Kanban Board_ and _List_.

![Task List](https://github.com/ermirbeqiraj/board-time/blob/master/MvcToDo/Content/image/List.png)



In both list and board you can filter tasks based in _Task Category,User Assigned and Due Date_,however in list mode thanks to the datatable.js there are options like order list, search and paginate.  
Other actions like _edit,dublicate,assign users, add files and delete_ for a task can be found under details,that is after click in task name.  


* * *

## Live chat


In this task manager there is a section where users can comunicate with each other in real time. If the user opens the website it will appear online to other users and will see users that are online as well.  
This is implemented using the awesome [SignalR](http://www.asp.net/signalr)  
In the right side of page is the panel of users. All users will be appeared here and not just the _team_ members.

![Chat Page](https://github.com/ermirbeqiraj/board-time/blob/master/MvcToDo/Content/image/chat.png)


If the chat page is not in focus the user will be noticed by a web notification and a beep sound in case a message arrives. The conversation is one by one and the messages are saved. _Note that the sent message will be saved even when a user is not online, and will be retrieved when it selects the sender in users panel._

* * *

## Statistics

<article>The statistics are available for admin role. If you are logged in as an admin then you can vist this page from the nav-bar, under _Admin_ drop click the _Statisics_ item. The graphs are from google charts. The statistics that we support by now are as follows

#### Tasks per User

In this page is displayed the number of tasks in total for each user. This is done by using a standart horizontal bar chart.

#### Task Mode per User

This page contains a material bar chart that for each user shows the number of tasks in each board column. _for instance 5 ready, 3 in progres etc.._

#### Task Category per User

Shows the number of tasks grupped by categories that are assigned to each user. _example : John Smith 3 Bugs,17 Feauures etc..._

#### Task Movements

This page has no charts, instead it shows the latest task movements between board columns ordered by time that they are moved. _For example : John moved task "Create Documentation" from work in progress to done at 10:00 AM_. By default there are shown the last 50 movemets,the user can click in _show more_ and view as many as he wants to.</article>

* * *

## Licence

[Board-Time Copyright (C) 2016 Ermir Beqiraj](~/LICENSE.TXT)  
This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program. If not, see [http://www.gnu.org/licenses/](http://www.gnu.org/licenses/)

* * *
## TODO
There is a lot of feautures that can be implemented in this app... Lets see what to do :fireworks: 