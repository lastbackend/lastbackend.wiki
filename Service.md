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