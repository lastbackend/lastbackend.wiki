# Overview
The LB CLI exposes commands for managing your services, as well as lower level tools to interact with each component of your system. 
This topic guides you through getting started with the CLI, including installation and logging in to create your first project.

* [User session](https://github.com/lastbackend/lastbackend/wiki/CLI#user-session)
 * [Sign up](https://github.com/lastbackend/lastbackend/wiki/CLI#sign-up) 
 * [Sign in](https://github.com/lastbackend/lastbackend/wiki/CLI#sign-in) 
 * [Whoami](https://github.com/lastbackend/lastbackend/wiki/CLI#whoami) 
 * [Sign out](https://github.com/lastbackend/lastbackend/wiki/CLI#sign-out) 
* [Project](https://github.com/lastbackend/lastbackend/wiki/CLI#service)
* [Service](https://github.com/lastbackend/lastbackend/wiki/CLI#service)
* [Template](https://github.com/lastbackend/lastbackend/wiki/CLI#template)

# User session
### Sign up
```
$ lb signup
Username: demo
Password:
Registration completed successfully
```
### Log in
```
$ lb login
Username: demo
Password:
Login successful
```
### Whoami
```
$ lb whoami
Username: demo
Email: demo@lastbackend.com
Balance: 10
Organization: false
Created: 2012-01-02
Updated: 2016-10-08
```
### Log out
```
$ lb logout
Logout successfully
```

# Project
### Creating new project 
You can create a new project using the next command:
```
$ lb project <project_name> --description="<description>" --tplname="<template-name>" --tplversion="latest" create
```
### View a project info
To get a project info:
```
$ lb project <project_name> inspect
| ID                                   | Name | Created    | Updated    |
| ------------------------------------ | ---- | ---------- | ---------- |
| 51b551f3-1821-464c-bb8a-bbd23aea3c56 | demo | 2016-11-28 | 2016-11-28 |
```
### Viewing projects
When viewing projects, you are restricted to seeing only the projects you have access to view based on the authorization policy.
To view a projects info:
```
$ lb projects
| ID                                   | Name         | Created    | Updated    |
| ------------------------------------ | ------------ | ---------- | ---------- |
| 51b551f3-1821-464c-bb8a-bbd23aea3c56 | test         | 2016-11-28 | 2016-11-28 |
| 442c66f1-0000-408f-80ac-79f5ed765230 | test-project | 2016-11-26 | 2016-11-26 |
| d9cb1c6a-c87e-4c37-a5a0-bafe95b005c8 | test2        | 2016-11-26 | 2016-11-26 |
```
### Switch project
To switch a project:
```
$ lb project <project_name> switch
The project <project_name> was selected as the current
```
### Current project
To view current a project:
```
$ lb project current
| ID                                   | Name | Created    | Updated    |
| ------------------------------------ | ---- | ---------- | ---------- |
| 51b551f3-1821-464c-bb8a-bbd23aea3c56 | test | 2016-11-28 | 2016-11-28 |
```
### Deleting a project
When you delete a project, the server updates the project status to Terminating from Active. The server then clears all content from a project that is Terminating before finally removing the project.
While a project is in Terminating status, a user cannot add new content to the project.
To delete a project:
```
$ lb project <project_name> remove
```

# Service
### Creating new service
You can create a new service using the next command:
```
$ lb service <service_name> create
```
### View a service info
To view a service info:
```
$ lb service <service_name> inspect
```
### Viewing services
When viewing services, you are restricted to seeing only the services you have access to view based on the authorization policy and the selected project.
To view a services info:
```
$ lb services
```
### Deleting a service
When you delete a service, the server updates the service status to Terminating from Active. The server then clears all content from a service that is Terminating before finally removing the service.
To delete a service:
```
$ lb service <service_name> remove
```

# Template
### Viewing templates
When viewing templates, you are restricted to seeing only the services you have access to view based on the authorization policy and the selected template.
To view a templates info:
```
$ lb templates
| Name            | Version  |
| --------------- | -------- |
| mysql-wordpress | latest   |
```