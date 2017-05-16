# Overview
The LB Origin API exposes operations for managing a Last.Backend cluster, including namespace management, services, image and source builds, HTTP(s) routing, and dns management.

> [Namespace](https://github.com/lastbackend/lastbackend/wiki/API-Reference#namespace) <br>
> [Service](https://github.com/lastbackend/lastbackend/wiki/API-Reference#service) <br>
> [Tempalte](https://github.com/lastbackend/lastbackend/wiki/API-Reference#template) <br>


***


# Namespace
### Object structure
**Parameters:**

| Name        | Type   | Description                                           |
|-------------|--------|-------------------------------------------------------|
| id          | string | unique identificator                                  |
| name        | string | namespace name                                        |
| description | string | namespace description                                 |
| created     | string | information when about the namespace was created      |
| updated     | string | information when about the namespace was last updated |

```json
{
  "id": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "user": "7e8514c7-979a-4261-a0b8-9fbe0ea111f9",
  "name": "test-ns",
  "description": "test-ns description",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

***

### Create
**Request parameters:**

Body:
* name - namespace unique name
* description - namespace description info

**Response parameters:**

Status codes:
* 200 – no error
* 400 – incorrect json
* 401 – access denied
* 406 – bad parameter
* 500 – server error

Errors:
* ACCESS_DENIED
* INCORRECT_JSON
* BAD_PARAMETER_NAME
* NAME_NOT_UNIQUE

**`REQUEST`**
```bash
POST /namespace HTTP/1.1
Authorization: Bearer <token>
{
  "name": "test-ns",
  "description": "this description info about this namespace"
}
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-ns",
  "description": "this description info about this namespace",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

***

### Get
**Request parameters:**

Query:
* id - unique identificator or unique name

**Response parameters:**

Status codes:
* 200 – no error
* 401 – access denied
* 404 – not found
* 500 – server error

Errors:
* ACCESS_DENIED
* PROJECT_NOT_FOUND
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
GET /project/{id} HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-project",
  "description": "this description info about this project",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

### List
**Response parameters:**

Status codes:
* 200 – no error
* 401 – access denied
* 500 – server error

Errors:
* ACCESS_DENIED
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
GET /project HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
[{
  "id": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-project",
  "description": "this description info about this project",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}]
```

### Update
**Request parameters:**

Query:
* id - unique identificator or project name

Body:
* name - project unique name
* description - project description info

**Response parameters:**

Status codes:
* 200 – no error
* 400 – incorrect json
* 401 – access denied
* 406 – bad parameter
* 500 – server error

Errors:
* ACCESS_DENIED
* INCORRECT_JSON
* BAD_PARAMETER_NAME
* NAME_NOT_UNIQUE
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
PUT /project/{id} HTTP/1.1
Authorization: Bearer <token>
{
  "name": "test-new-project",
  "description": "this new description info about this project"
}
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-new-project",
  "description": "this new description info about this project",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

### Remove
**Request parameters:**

Query:
* id - unique identificator or project name

**Response parameters:**

Status codes:
* 200 – no error
* 401 – access denied
* 404 – not found
* 500 – server error

Errors:
* ACCESS_DENIED
* PROJECT_NOT_FOUND
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
DELETE /project/{id} HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
```

***
***

# Service
### Object structure
**Paramrters:**

| Name    | Type   | Description                  |
|---------|--------|------------------------------|
| id      | string | unique identificator         |
| project | string | project unique identificator |
| name    | string | service name                 |

```json
{
  "id": "e92a93b5-374b-4d3c-a094-f510666a663d",
  "project": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-service",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

***

### Create
**Request parameters:**

Query:
* project - unique identificator or project name

Body:
* name - unique name in project

**Response parameters:**

Status codes:
* 200 – no error
* 400 – incorrect json
* 401 – access denied
* 404 – not found
* 406 – bad parameter
* 500 – server error

Errors:
* ACCESS_DENIED
* TEMPLATE_NOT_FOUND
* INCORRECT_JSON
* BAD_PARAMETER_NAME
* BAD_PARAMETER_PROJECT
* BAD_PARAMETER_TEMPLATE_NAME
* NAME_NOT_UNIQUE
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
POST /project/{project}/service HTTP/1.1
Authorization: Bearer <token>
{
  "name": "test-service"
}
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "e92a93b5-374b-4d3c-a094-f510666a663d",
  "project": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-service",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

### Get
**Request parameters:**

Query:
* project - unique identificator or project name
* service - unique identificator or service name

**Response parameters:**

Status codes:
* 200 – no error
* 401 – access denied
* 404 – not found
* 500 – server error

Errors:
* ACCESS_DENIED
* SERVICE_NOT_FOUND
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
GET /project/{project}/service/{service} HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "e92a93b5-374b-4d3c-a094-f510666a663d",
  "project": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-service",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

### List
**Response parameters:**

Query:
* project - unique identificator or project name

Status codes:
* 200 – no error
* 401 – access denied
* 500 – server error

Errors:
* ACCESS_DENIED
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
GET /project/{project}/service HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
[{
  "id": "e92a93b5-374b-4d3c-a094-f510666a663d",
  "project": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-service",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}]
```

### Update
**Request parameters:**

Query:
* project - unique identificator or project name
* service - unique identificator or service name

Body:
* name - unique name in project

**Response parameters:**

Status codes:
* 200 – no error
* 400 – incorrect json
* 401 – access denied
* 404 – not found
* 406 – bad parameter
* 500 – server error

Errors:
* ACCESS_DENIED
* TEMPLATE_NOT_FOUND
* INCORRECT_JSON
* BAD_PARAMETER_NAME
* NAME_NOT_UNIQUE
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
PUT /project/{project}/service/{service} HTTP/1.1
Authorization: Bearer <token>
{
  "name": "test-new-service"
}
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": "e92a93b5-374b-4d3c-a094-f510666a663d",
  "project": "ef3ad1ff-4b9a-4d1c-9bf7-6095e0cafd74",
  "name": "test-new-service",
  "created": "2014-01-16T07:38:28.45Z",
  "updated": "2014-01-16T07:38:28.45Z"
}
```

### Remove
**Request parameters:**

Query:
* project - unique identificator or project name
* id - unique identificator or service name

**Response parameters:**

Status codes:
* 200 – no error
* 401 – access denied
* 404 – not found
* 500 – server error

Errors:
* ACCESS_DENIED
* SERVICE_NOT_FOUND
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
DELETE /project/{project}/service/{service} HTTP/1.1
Authorization: Bearer <token>
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
```

### Deploy
**Request parameters**

Body:
* project - unique project id
* target - template:version or url for git repo

**Response parameters:**

Status codes:
* 200 – no error
* 400 - incorrect json
* 401 - access denied
* 404 - not found
* 406 - bad parameter
* 500 – server error

Errors:
* ACCESS_DENIED
* INCORRECT_JSON
* BAD_PARAMETER_PROJECT
* BAD_PARAMETER_TARGET
* PROJECT_NOT_FOUND
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
POST /deploy HTTP/1.1
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
```

***
***

# Template
### Object structure
**Paramrters:**

|       Name      |  Type |        Description        |
|-----------------|-------|---------------------------|
| template-name   | array | list versions by template |

```json
{
  "mysql-wordpress": [
    "latest"
  ],
  "nodesjs-mongodb": [
    "latest"
  ]
}
```

***

### List
**Response parameters:**

Status codes:
* 200 – no error
* 500 – server error

Errors:
* INTERNAL_SERVER_ERROR

**`REQUEST`**
```bash
GET /template HTTP/1.1
```

**`RESPONSE`**
```bash
HTTP/1.1 200 OK
Content-Type: application/json
{
  "mysql-wordpress": [
    "latest"
  ],
  "nodesjs-mongodb": [
    "latest"
  ]
}
```