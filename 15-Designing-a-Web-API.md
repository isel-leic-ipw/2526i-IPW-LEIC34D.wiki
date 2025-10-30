# Designing a Web API: Structure and Web API Modules

- This lesson consists of showing some steps in the design of a Web API.
  - Case study application: **Tasks Web API**.
- Main steps:
  1. Create the documentation of the API using OpenAPI Specification.
  2. Organize modules (*e.g.*, Web API, services and data) in directories according their functionalities.
  3. Create the server module with Express framework according to the paths and methods specified in the documentation.
  4. Create and test Web API modules.
  5. Create and test services modules.
  6. Create and test data (in memory) modules with Promises.

## 1. OpenAPI Documentation

- Presented in the last lesson: [14-OpenAPI](14-OpenAPI)
- In this lesson, we will follow the example for Tasks Web API:
    - [Week08/example-tasks-v1.0.0/docs/tasks-api.yaml][tasks-api-yaml]

## 2. Directory Structure

- Organize modules in directories:
    - **commons**: modules that are common to all or a set of other modules (*e.g.*, errors).
    - **data**: data content (*e.g.*, users, tasks).
    - **services**: service modules with application logic.
    - **test**: automatic tests (with Mocha).
    - **web**: web part, such as API and representation files (*e.g.*, HTML).
- Example for Tasks Web API:
    ```tree
    └─── example-tasks/
         ├─── package.json
         ├─── tasks-server.mjs
         ├─── docs/
         |    └─── tasks-api.yaml
         ├─── commons/
         ├─── data/
         |    └─── tasks-data.mjs
         ├─── services/
         |    ├─── tasks-services.mjs
         |    └─── users-services.mjs
         ├─── test/
         └─── web/
              └─── api/
                   ├─── tasks-web-api.mjs
                   └─── users-web-api.mjs
    ```

## 3. Web API Modules

- In this step, the web API module only has a view of HTTP **requests** and **responses**, and the return **output from service modules**.
    - Can not define all HTTP status codes: responsibility of the services modules.
    - For while, can only define:
        - Success statuses (*e.g.*, 200, 201);
        - Status code 401, missing token;
        - A generic status code error, such as 404 (Not Found).
    - Error status code will be better defined later...
- Tasks Web API: there are 2 modules.
    - for Users: `web/api/users-web-api.mjs`;
    - for Tasks: `web/api/tasks-web-api.mjs`.

### Defining Interface: Web API ⇦ Services

- Services send:
    - in case of success: the response body content (*e.g.*, the task).
    - in case of error: an internal error code and an error message.
- Independency between modules: 
    - Services modules handle internal errors;
    - Web API modules handle HTTP status code.
- Example of error interface:
    ```json
    {
        internalError: <number>,
        description: <string>
    }
    ```
#### Common Internal Errors Module

- The common file `commons/internal-errors.mjs` describe an example of internal errors:
```javascript
export const INTERNAL_ERROR_CODES = {
    INVALID_BODY: 1,
    INVALID_QUERY: 2,
    INVALID_PARAMETER: 3,
    TASK_NOT_FOUND: 4,
    USER_NOT_FOUND: 5,
    MISSING_TOKEN: 6,
    NOT_AUTHORIZED: 7,
    MISSING_PARAMETER: 8,
    USER_ALREADY_EXISTS: 9
};
```

#### Module to Convert Internal Errors to HTTP Responses

- Auxiliary module in `web/api/errors-to-http-responses.mjs`:

```javascript
import { INTERNAL_ERROR_CODES } from '../../commons/internal-errors.mjs';

// Constructor function for an Http-response error object.
function HttpResponseError(status, e) {
    this.status = status;
    this.body = {
        code: e.internalError, // internal code error
        error: e.description
    };
}

export function errorToHttp(e) {
    switch(e.internalError) {
        case INTERNAL_ERROR_CODES.INVALID_BODY: return new HttpResponseError(400, e);
        case INTERNAL_ERROR_CODES.INVALID_QUERY: return new HttpResponseError(400, e);
        case INTERNAL_ERROR_CODES.INVALID_PARAMETER: return new HttpResponseError(400, e);
        case INTERNAL_ERROR_CODES.MISSING_PARAMETER: return new HttpResponseError(400, e);
        case INTERNAL_ERROR_CODES.TASK_NOT_FOUND: return new HttpResponseError(404, e);
        case INTERNAL_ERROR_CODES.USER_NOT_FOUND: return new HttpResponseError(404, e);
        case INTERNAL_ERROR_CODES.MISSING_TOKEN: return new HttpResponseError(401, e)
        case INTERNAL_ERROR_CODES.NOT_AUTHORIZED: return new HttpResponseError(401, e);
        case INTERNAL_ERROR_CODES.USER_ALREADY_EXISTS: return new HttpResponseError(400, e);
        default: return new HttpResponseError(500, {
          internalError: 0,
          description: "Internal server error. Contact your professor!"
        });
    }
}
```

### Users: Add User

- The specification indicates that:

    ```yaml
    /users:
        description: The resource that contains all users
        post:
            tags:
                - Users
            summary: adds a user
            description: Adds a user to the system
            operationId: addUser
            security: []  # Remove the need for authorization
            requestBody:
                description: User to add
                content:
                application/json:
                    schema:
                    $ref: "#/components/schemas/NewUser"
                required: true
            responses:
                201:
                    description: user created
                    content:
                        application/json:
                          schema:
                              required:
                                - token
                              type: object
                              properties:
                                token:
                                    type: string
                                    format: uuid
                400:
                    $ref: "#/components/responses/400InvalidBody"  
    ```
- NewUser component:
    ```yaml
    NewUser:
        type: object
        required:
            - username
        properties:
            username:
                type: string
                example: asilva    
    ```
- The operation should be:
    ```javascript
    export function addUser(req, res){
        const output = usersServices.addUser(req.body.username);
        if (output.internalError){
            const error = errorToHttp(output);
            res.status(error.status);
            res.json(error.body);
            return ;
        }
        // Success
        const userToken = output;
        res.status(201);
        res.json({token: userToken});
    }
    ```
- **Testing**:
    - Mocking the `users-services.mjs`: [Week08/example-tasks-v1.0.0/services/mock-users-services.mjs][mock-users-services]
        - This file contains a static array of 2 users predefined and a very basic implementation of the services logic (this will be changed later...).
    - With REST Client, such as:
        ```http
        POST http://localhost:8000/users
        Content-Type: application/json

        {
            "username": "mpereira"
        }
        ```

### Tasks

#### Get All Tasks

- OpenAPI specification:
  ```yaml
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
        400:
          $ref: "#/components/responses/400InvalidQuery"
        401:
          $ref: "#/components/responses/401Unauthorized"
  ```

- `Tasks` schema components:
    ```yaml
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

- The corresponding code should be:
    ```javascript
    export function getAllTasks(req, res){
        const userToken = getToken(req);
        // Missing token error
        if (! userToken){
            const error = errorToHttp({
              internalError: INTERNAL_ERROR_CODES.MISSING_TOKEN,
              description: "Missing Token"
            });
            res.status(error.status);
            res.json(error.body);
            return ;
        }
        const output = tasksServices.getAllTasks(req.query, userToken);
        // Handling services errors
        if (output.internalError){
            const error = errorToHttp(output);
            res.status(error.status);
            res.json(error.body);
            return ;
        }
        // Success
        const tasks = output;
        return res.json(tasks);
    }
    ```
- Success response complies with the HTTP response specification because `tasksServices.getAllTasks()` returns an object such as:
    ```json
    {
        "tasks" : [
            {
                "id": 1,
                "title": "Task 1",
                "description": "Task 1 description",
                "userId": 2
            },
            {
                "id": 3,
                "title": "Task 3",
                "description": "Task 3 description",
                "userId": 2
            }
        ]
    }
    ```

- **Testing**:
    - Mocking the `tasks-services.mjs`: [Week08/example-tasks-v1.0.0/services/mock-tasks-services.mjs][mock-tasks-services]
        - This file contains a static array of predefined 10 tasks distributed equally between the 2 users.
        - This file also contains a very basic implementation of the services logic (this will be changed later...).
    - With REST Client, such as:
        ```http
        @token = f1d1cdbc-97f0-41c4-b206-051250684b19

        ### Get all tasks
        GET http://localhost:8000/tasks
        Authorization: Bearer {{token}}
        ```

#### Processing Requests

- All operations (`e.g.`, getAllTasks, getTask, addTask, ...) need to verify the token request.
- Moreover, all operations need to handle the internal error code and convert to HTTP-response status code.
- For these reasons, a function called `processRequest` will be implemented to handle the processing of requests.
    - Input: a function representing the main operation.
    - Output: a function that receives request and response objects wrapping an operation.
    - All previous operations (e.g., getAllTasks, getTask, addTask, ...) will be replace by a respective internal (non-exported) function with prefix `internal_`.
        - Example for `getAllTasks`: `internal_getAllTasks`.

```javascript
export const getAllTasks = processRequest(internal_getAllTasks);
export const getTask = processRequest(internal_getTask);
export const addTask = processRequest(internal_addTask);
export const updateTask = processRequest(internal_updateTask);
export const deleteTask = processRequest(internal_deleteTask);

function processRequest(operation){
  return function (req, res){
    const token = getToken(req);
    // Handling missing token
    if (! token){
      const error = errorToHttp({
        internalError: INTERNAL_ERROR_CODES.MISSING_TOKEN,
        description: "Missing Token"
      });
      res.status(error.status);
      res.json(error.body);
      return ;
    }
    // Store the token in the request object
    req.userToken = token;

    // Call the operation
    const internalError = operation(req, res);

    // Handling services errors
    if (internalError){
      const error = errorToHttp(internalError);
      res.status(error.status);
      res.json(error.body);
    }
  };
}
```
- Then, `internal_getAllTasks` becomes:
```javascript
function internal_getAllTasks(req, res){
  const output = tasksServices.getAllTasks(req.query, req.userToken);
  if (output.internalError) return output;

  // Success case
  const tasks = output;
  res.json(tasks);
}
```

#### Add Task

- OpenAPI specification:
    ```yaml
    /tasks:
        description: Resource that contains all Tasks
        post:
            tags:
                - Tasks
            summary: adds a task
            description: Adds a task to the system
            operationId: addTask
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
            
    ```
- OpenAPI `Task` component:
    ```yaml
    NewTask:
      required:
        - title
      type: object
      properties:
        title:
          type: string
          example: Study HTTP
        description:
          type: string
          example: Read the HTTP documentation.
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

- The operation code should be:
    ```javascript
    function internal_addTask(req, res){
        const output = tasksServices.addTask(req.body, req.userToken);
        if (output.internalError) return output;

        // Success case
        const task = output;
        res.status(201);
        res.json({
            status: `Task ${task.id} was added!`,
            task: task
        });
    }
    ```
- In case of success, this code complies with the HTTP response specification because the HTTP response is such:
    ```json
    {
        "status": "Task 10 was added!",
        "task": {
            "id": 10,
            "title": "Task 10",
            "description": "Task 10 description",
            "userId": 2
        }
    }
    ```
- In case of error, such as 400 Bad Request, the HTTP response is:
    ```json
    {
        "code": 1,
        "error": "Invalid body: missing title and/or description."
    }
    ```    

#### Other Operations

- Get task by id (`getTask`), delete a task by id (`deleteTask`) and update/replace a task by id ((`updateTask`)) methods follow the same design and development process.
- That is:
    1) OpenAPI documentation (request and all possible responses);
    2) Create tests with HTTP requests compatible with REST Client;
    3) Implementation of the operation in the web API for tasks using the function `processRequest`;
    4) Mocking the services operations;
    5) Testing the web API module with the HTTP requests.

## Code (Version 1.0.0)
- The project of the code implemented until now is available at:
    - [Week08/example-tasks-v1.0.0/][example-tasks-v1.0.0]


---
[example-tasks-v1.0.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week08/example-tasks-v1.0.0/
[mock-users-services]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week08/example-tasks-v1.0.0/services/mock-users-services.mjs
[mock-tasks-services]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week08/example-tasks-v1.0.0/services/mock-tasks-services.mjs
[tasks-api-yaml]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week08/example-tasks-v1.0.0/docs/tasks-api.yaml