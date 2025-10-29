# OpenAPI Specification

- OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs.
    - https://swagger.io/specification/
- The OpenAPI Specification (OAS) was donated to the Linux Foundation under the OpenAPI Initiative in 2015.
    - https://github.com/OAI/OpenAPI-Specification

## Key Features of OpenAPI
- **Standardized Format**: YAML or JSON format for API definitions.
- **Interactive Documentation**: Tools like Swagger UI that generate interactive documentation.
- **Code Generation**: Automatically generate client libraries, server stubs, and even API documentation from specifications.
    - https://swagger.io/docs/specification/v3_0/about/

## Core Components of an OpenAPI Document
- **Basic Structure**:
    - `openapi`: The version of the OpenAPI Specification.
    - `info`: Metadata about the API (title, version, description).
    - `server`: Defines server URLs where the API is hosted.
    - `security`: Authentication and authorization schemes.
    - `paths`: The available endpoints and their operations.
    - `components`: Reusable components (schemas, parameters, responses).

## OpenAPI Specification Structure

- Format: YAML or JSON.
- YAML: YAML is a human-readable data serialization language. 
- Example of YAML Structure (metadata and servers):
    ```yaml
    openapi: 3.0.0
    info:
        title: Sample API
        description: Optional multiline or single-line description in [CommonMark](http://commonmark.org/help/) or HTML.
        version: 0.1.9

    servers:
        - url: http://api.example.com/v1
            description: Optional server description, e.g. Main (production) server
        - url: http://staging-api.example.com
            description: Optional server description, e.g. Internal staging server for testing
    ```

## Defining API Endpoints with OpenAPI

- Paths Object:
    - Specifies each resource path and available operations (GET, POST, etc.).
    - Each operation contains details like parameters, responses, and request bodies.
    ```yaml
    paths:
        /users:
            description: Optional extended description in CommonMark or HTML.
            get:
                summary: Returns a list of users.
                description: Optional extended description in CommonMark or HTML.
                responses:
                    "200": # status code
                        description: A JSON array of user names
                        content:
                            application/json:
                                schema:
                                    type: array
                                    items:
                                        type: string
    ```

## OpenAPI for Tasks Web API

- A web API contains: 
    - **Resources**: identified by an URI; 
    - **Operations**: what operations each resource supports (*e.g.*, GET, PUT, POST, DELETE).
- For each resource we must define its valid operations. 
- For each operation we must define: 
    - **Request**:
        - What (method);
        - Where:
            - resource URI;
            - additional information (*e.g.*, query string), if any.
        - Headers, if any;
        - Body, if any.
    - **Responses** (possible responses):
        - Status code;
        - Headers, if any;
        - Body, if any.

### Metadata, Servers, Security

- First, define:
    - metadata: OpenAPI Version and basic information.
    - servers: list of server (description and URL).
    - security: global security reference.

    ```yaml
    openapi: 3.0.1
    info:
        title: Tasks API
        description: This is a simple API for managing tasks
        contact:
            email: myemail@isel.pt
        license:
            name: Apache 2.0
            url: http://www.apache.org/licenses/LICENSE-2.0.html
        version: 1.0.0
    servers:
        - description: Localhost server for testing API
          url: http://localhost:8000

    security:
        - bearerAuth: []

    components:
        securitySchemes:
            bearerAuth:  # arbitrary name for the security scheme
                type: http
                scheme: bearer
    ```
- Security: https://swagger.io/docs/specification/v3_0/authentication/ 
    - Security scheme is defined in a component.
    - In our case, the scheme is Bearer HTTP.

### Resources and Operations

- Paths of the resources:
    ```yaml
    paths:
        /users: ...
        /tasks: ...
        /tasks/{id}: ...
    ```

- Operations:
    ```yaml
    paths:
        /users:
            post: ...
        /tasks:
            get: ...
            post: ...
        /tasks/{id}:
            get: ...
            put: ...
            delete: ...
    ```

### Components Section

- Components section allows to **reuse** response or body schemas or common parameters.
- All components can be referenced using `$ref`.
- Documentation in:
    - https://swagger.io/docs/specification/v3_0/components/

### Operation: Get All Tasks

- Details of the get operation for the resource path `/tasks` (and its components):
```yaml
    paths:
        /tasks:
            description: Resource that contains all Tasks
            get:
                tags:
                    - Tasks
                summary: get all tasks
                description: Get all tasks from an specified user (by token).
                operationId: getAllTasks
                parameters:
                    - name: search
                      in: query
                      schema:
                        type: string
                      required: false
                      description: Query to search a String in all tasks returning a subset of tasks.
                responses:
                    200:
                        description: In case of success, returns a list of tasks.
                        content:
                            application/json:
                                schema:
                                    $ref: "#/components/schemas/Tasks"
                    401:
                        $ref: "#/components/responses/401Unauthorized"
                    400:
                        $ref: "#/components/responses/400InvalidQuery"
    components:
        schemas:
            Tasks:
                type: object
                required:
                    - tasks
                properties:
                    tasks:
                        type: array
                        items:
                            $ref: "#/components/schemas/Task"
            Task:
                allOf:
                    - $ref: "#/components/schemas/NewTask"
                    - type: object
                        required:
                            - id
                            - userId
                        properties:
                            id:
                                type: integer
                                example: 1
                            userId:
                                type: integer
                                example: 1
            NewTask:
                required:
                    - title
                    - description
                type: object
                properties:
                    title:
                        type: string
                        example: Study HTTP
                    description:
                        type: string
                        example: Read the HTTP documentation.
```

### Operation: Add a Task

- Details of the post operation for the resource path `/tasks` (and its components):

    ```yaml
    paths:
        /tasks:
            post:
                tags:
                    - Tasks
                summary: adds a task
                description: Adds a task to the system
                operationId: addTask
                security:
                    - bearerAuth: [] # Redundant
                requestBody:
                    description: Task to add
                    content:
                        application/json:
                            schema:
                                $ref: "#/components/schemas/NewTask"
                responses:
                    201:
                        description: Task created
                        content:
                            application/json:
                                schema:
                                    $ref: "#/components/schemas/NewTaskCreated"
                    401:
                        $ref: "#/components/responses/401Unauthorized"
                    400:
                        $ref: "#/components/responses/400InvalidBody"
    components:
        schemas:
            NewTaskCreated:
                required:
                    - status
                    - task
                type: object
                properties:
                    status:
                        type: string
                        example: Task with id 123 created with success
                    task:
                        $ref: "#/components/schemas/Task"
    ```

### Operation: Get a Task by ID

- Details of the post operation for the resource path `/tasks/{id}` (and its components):
    ```yaml
    paths:
        /tasks/{taskId}:
            description: The resource that represents one Task
            get:
                tags:
                    - Tasks
                summary: Get a task given its id
                operationId: getTaskById
                parameters:
                    - name: taskId
                      in: path
                      description: ID of task that to be fetched
                      required: true
                      schema:
                        type: integer
                        minimum: 0
                responses:
                    200:
                        description: successful operation
                        content:
                            application/json:
                                schema:
                                    $ref: "#/components/schemas/Task"
                    401:
                        $ref: "#/components/responses/401Unauthorized"
                    404:
                        $ref: "#/components/responses/404NotFound"
    ```


### Status Code

- Each status code of error has a reference to a component in `responses` section.
- The response body are objects.
    - Each object is defined in `schemas` section.

```yaml
components:
    responses:
        401Unauthorized:
            description: "Access to the resource is unauthorized."
            content:
                application/json:
                    schema:
                        $ref: "#/components/schemas/MissingToken"
        404NotFound:
            description: "Resource not found"
            content:
                application/json:
                    schema:
                        $ref: "#/components/schemas/NotFound"
        400InvalidBody:
            description: "Invalid body content"
            content:
                application/json:
                    schema:
                        $ref: "#/components/schemas/InvalidBody"
        400InvalidParameter:
            description: "Missing parameter"
            content:
                application/json:
                    schema:
                        $ref: "#/components/schemas/MissingParameter"
        400InvalidQuery:
            description: "Invalid query string"
            content:
                application/json:
                    schema:
                        $ref: "#/components/schemas/InvalidQuery"
    schemas:
        MissingParameter:
            type: object
            properties:
                code:
                    type: integer
                    example: 1
                error:
                    type: string
                    example: "Missing required parameter"
        InvalidBody:
            type: object
            properties:
                code:
                    type: integer
                    example: 2
                error:
                    type: string
                    example: "Invalid body content"
        InvalidQuery:
            type: object
            properties:
                code:
                    type: integer
                    example: 3
                error:
                    type: string
                    example: "Invalid query string"
        NotFound:
            type: object
            properties:
                code:
                    type: integer
                    example: 4
                error:
                    type: string
                    example: "Task with id 1 not found"
        MissingToken:
            type: object
            properties:
                code:
                    type: integer
                    example: 5
                error:
                    type: string
                    example: "Missing token."
```

### Express Integration

- Consider that the task API specification is in `./docs/tasks-api.yaml`.
- The following modules are useful:
    - `swagger-ui-express`: generated API docs from express, based on a Swagger file (json or yaml).
    - `yamljs`: load YAML file with the API specification.
- The result is an interactive documentation for your API hosted from your API server via a route.
- Install with NPM:
    ```bash
    npm install swagger-ui-express yamljs
    ```
- In file `tasks-server.mjs`, add the use of these modules such as:
    ```javascript
    import swaggerUi from 'swagger-ui-express';
    import yaml from 'yamljs';

    const PORT = 8000;  // Port number for the tests
    const app = express(); // Express function returns an app

    const swaggerDocument = yaml.load('./docs/tasks-api.yaml');

    app.use('/doc', swaggerUi.serve, swaggerUi.setup(swaggerDocument));
    ```

- With the application server running, access to the interactive documentation in the browser:
    - http://localhost:8000/doc/


### Complete OpenAPI for Tasks API

- The yaml documentation is available at: [Week08/example-tasks-v0.2.0/docs/tasks-api.yaml][tasks-api-yaml]
- The complete code is available at: [Week08/example-tasks-v0.2.0/][example-tasks-v0.2.0]


---
[tasks-api-yaml]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week08/example-tasks-v0.2.0/docs/tasks-api.yaml
[example-tasks-v0.2.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week08/example-tasks-v0.2.0/
