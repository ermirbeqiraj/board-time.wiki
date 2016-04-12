<h3>Welcome to the board-time wiki!<h3>

If this is very first time for you running this project, use the default credentials provided at the web.config for logging into the app.
Now-Code-It is a web application based on Asp.Net Mvc 5 for managing work progress on your project by:

*     Setting projects your company is working on
*     Specifying relations between projects and customers
*     Setting Tasks/TODO's ,attaching them to your developers
*     Categorize tasks and create phases on which a task can go through
*     etc..

In web.config under application settings you can change the values for autocreation of user,Board-Columns and task categories. The defaults are as follows :

`<add key="createDefaultTaskMarkCat" value="true" />`<br>
`<add key="createAdminUser" value="true" />`<br>
`<add key="defaultAdminEmail" value="admin@boardtime.com"/>`<br>
`<add key="defaultAdminPass" value="****"/>`<br>
`<add key="defaultAdminName" value="Admin"/>`<br>

Note: After you login please change imideatly the password for this user

To get started you need to modify your Kanban board columns and task categories so they can met your company needs.
By default it looks like : 

_[to continue]_
_[image here]_

The default values for board columns are : 
_Backlog,Ready,Work in progress,Done,Tested_.
The default options for task categories are : 
_Feauture,Bug,Question_.
