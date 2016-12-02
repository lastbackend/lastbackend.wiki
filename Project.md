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
