# REST Web API

- A Web API (*Application Programming Interface*) is a programmatic interface to a system that is accessed via standard HTTP methods and headers.

- There are several API protocols and architectures, such as:
    - Remote Procedure Call (RPC) protocols such as XML-RPC;
    - Simplified Object Access Protocol (SOAP);
    - **Representational State Transfer (REST) architecture**.

- **API Documentation**: describes the surface of an API and its semantics.
    - Defines inputs, outputs (*e.g.*, status code) and behavior of the API.
    - Example: OpenAPI Specification
        - Describe the API and allow to generate its documentation.

## REST Architecture

- An architectural style for distributed *hypermedia* (or *hypertext*) systems.
    - https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm
- Six constraints:
    1. **Client-Server**: separation of concerns between client and server.
    2. **Stateless**: each request from client to server must contain all of the information necessary to understand the request.
    3. **Cache**: requires that a response should implicitly or explicitly label itself as cacheable or non-cacheable.
    4. **Uniform Interface**: consistent and uniform interface for interactions between clients and servers.
    5. **Layered System**: hierarchical layers where each component cannot see beyond the immediate layer they are interacting with.
    6. **Code-On-Demand** (optional): client functionality can be extended by downloading and executing code in the form of applets or scripts.  
- A Web API conforming to the REST architectural style is called a REST API (or RESTful API).
- **REST and HTTP are not the same!**
    - REST is an architectural style while HTTP is an communication protocol.
    - HTTP can be used (and currently, it is!) to implement a REST system.

## Example: The Tasks API

- Tasks API is a REST Web API.
    - It is **client-server** HTTP **stateless** application;
        - We have developed a server that receives HTTP (interface) requests and operates on the tasks;
        - CRUD operations can be performed on the tasks;
    - The interface is **uniform** with HTTP methods and URI-path routes;
        - URI paths are defined as nouns to identify the resources (e.g., `/tasks`, `/tasks/:id`).

- Now, let's implement modules and add new functionalities.
    1. Define the modules for the TASKs and organize them.
    2. Add a new functionality: each task will have now an associated user.
    3. Organize the user modules.

### Defining Modules

- **Server**: contains the entry point to the server application.
    - Defines an Express application `app` and middleware functions.
    - Defines the **route endpoints**.
    - Starts the server with `app.listen()`.
    - Module: a server file (*e.g.*, `tasks-server.mjs`).
- **Web API interface**: implementation of the HTTP routes that make up the web application interface.
    - Contains the handler functions associated to each route endpoint.
    - Module: web API files (*e.g.*, `tasks-web-api.mjs`).
- **API services**: implementation of the logic of each of the application's functionalities.
    - Everything that is related to application data but does not involve HTTP messages.
    - Module: service API files (*e.g.*, `tasks-services.mjs`).
- **API data**: direct access to data.
    - Data in a database or, simply, in memory (as the first example).
    - Module: data files (`tasks-data-mem.mjs`).
    - We will see this later...

### Modules

- Server file: `tasks-server.mjs`
- Web API module file: `tasks-web-api.mjs`
- API services module file: `tasks-services.mjs`
- API tasks data in memory: `tasks-data-mem.mjs`
    - We will see this file later...
    - `tasks-services.mjs` and `tasks-data-mem.mjs` are together for now.
- Import dependencies:
    ```
    tasks-server.mjs → tasks-web-api.mjs → tasks-services.mjs → tasks-data-mem.mjs
    ```
- See example available at: [Week07/example-tasks-v0.0.2/][example-tasks-v0.0.2]

### Add Users to the Tasks API

- Consider that each task has an owner user associated.
- Example:
    ```javascript
    {
        id: 4,
        title: "Study HTTP",
        description: "Read the documentation.",
        userId: 1
    }
    ```
- Now, we need an interface and the logic to create users.
    - A new route to users.
    - New web API users.
    - New users services.
- **Rule**: a task can only be accessed by its user. 

### User Route

- New route in `tasks-server.mjs`:
    ```javascript
    // add user
    app.post("/users", usersAPI.addUser);
    ```

### Identifying the User: Token

- HTTP is stateless: each request is responded independently from others.
    - There is no context (*e.g.*, who is the user).
- Some ways to maintain a state in HTTP:
    - Token in a header, cookies, parameters in the URI.
- **Rule**: the owner user from a task is identified by a **token**.
    - Client must always send its token in the header to identify its user.

### Create User Service

- A user should have an username, an id, and a token.
- Token is a UUID, determined by crypto node module.
    - Universally Unique Identifier (UUID) is a 128-bit value used to identify information.
    ```javascript
    import crypto from 'node:crypto';

    token = crypto.randomUUID();
    ```
- Example:
    ```javascript
    {
        id: 1,
        name: "asilva",
        token: "b0506867-77c3-4142-9437-1f627deebd67"
    }
    ```

### CRUD Tasks: New Rules for an User

- `getAllTasks`: filter tasks from the user given a token.
- `getTask`, `deleteTask`, `updateTask`: verify if task belongs to the user.
- `addTask`: get the userId given a token and create a task with this userId.
- Notes:
    - In all cases, a token should be informed in the HTTP request.
    - Where? In the Header Authentication.

### Token: Header Authentication

- In this example, the token is always forwarded in the **Authentication** header.
    - https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication
- Header Authentication is used for access control and authentication in HTTP requests.
    - It contains the credentials to authenticate a user agent with a server.
- **Header syntax**:
    ```
    Authorization: <type> <credentials>
    ```
- In our example, we will use:
    - **type**: Bearer.
    - **credential**: the token string.

### Implementing the New Rules

- All in *services* file module.
    - For users: `users-services.mjs`
    - For tasks: `tasks-services.mjs`

#### Creating User

- Returns false if the username already exists.
- Otherwise, returns the new user with a randomUUID token.

    ```javascript
    export function addUser(username){
        if (USERS.find(user => username == user.name)){
            return false;
        }
        else {
            let user = {
                id: nextId(),
                token: crypto.randomUUID(),
                name: username
            };
            USERS.push(user);
            return true;
        }
    }
    ```

#### Getting User Id from a Token

- This function is useful for task handlers.
    ```javascript
    export function getUserId(token){
        let user = USERS.find(user => user.token == token);
        if (user)
            return user.id;
    }
    ```

#### Getting All Tasks

- Now, `getAllTasks` method expects an user token as input.
- This function should filter the tasks by the user ID.
    ```javascript
    export function getAllTasks(userToken){
        const userId = usersServices.getUserId(userToken);
        return TASKS.filter(task => task.userId == userId);
    }
    ```

#### Getting a Task by Id

- Now, `getTask` method expects an user token as input, besides the task id.
- This function should find only the task id with the user id.
    ```javascript
    export function getTask(taskId, userToken){
        const userId = usersServices.getUserId(userToken);
        const task = TASKS.find(
            task => (task.id == taskId && task.userId == userId)
        );
        return task;
    }
    ```

#### Adding a Task

- Now, `addTask` method expects the newTask and a user token as input.
    ```javascript
    export function addTask(newTask, userToken){
        const userId = usersServices.getUserId(userToken);
        let task = {
            id: nextId(),
            title: newTask.title,
            description: newTask.description,
            userId: userId
        }
        TASKS.push(task);
        return task;
    }
    ```

#### Deleting a Task by Id

- Now, `deleteTask` method expects the id of a task and a user token as input.
    ```javascript
    export function deleteTask(idTask, userToken){
    let tasks = TASKS;
    const userId = usersServices.getUserId(userToken);
        let taskIndex = tasks.findIndex(
            task => (task.id == idTask && task.userId == userId)
        );
        if (taskIndex != -1){
            let task = tasks[taskIndex];
            // Usage: array.splice(startIndex, deleteCount)
            tasks.splice(taskIndex, 1);
            return(task);
        }
    }
    ```

#### Updating a Task by Id

- Now, `updateTask` method expects the id of a task, the newTask and a user token as input. 
    ```javascript
    export function updateTask(idTask, newTask, userToken){
        let tasks = TASKS;
        const userId = usersServices.getUserId(userToken);
        let taskIndex = tasks.findIndex(
            task => (task.id == idTask && task.userId == userId)
        );
        if (taskIndex != -1){
            tasks[taskIndex].title = newTask.title;
            tasks[taskIndex].description = newTask.description;
            return tasks[taskIndex];
        }
    }
    ```
### Getting Token in the Tasks Web API

- Remembering the header Authentication syntax:
```http
Authentication: Bearer <token>
```

```javascript
// Auxiliary module function
function getToken(req) {
  const authHeader = req.get("Authorization");
  if (authHeader){
    const tokenParts = authHeader.split(" ");
    if(tokenParts && tokenParts[0] == "Bearer") {
        return tokenParts[1];
    }
  }
}
```

### Complete Code
- Available at: [Week07/example-tasks-v0.1.0/][example-tasks-v0.1.0]

### Testing with Rest Client

- Now, to request a task, we need to indicate the token.
- Example (supposing a user token already created):
    - Define the variable: `@token = f1d1cdbc-97f0-41c4-b206-051250684b19`

    ```http
    ### Insert a task

    POST http://localhost:8000/tasks HTTP/2
    Content-Type: application/json
    Authorization: Bearer {{token}}

    {
        "title": "Study HTTP",
        "description": "Read the documentation."
    }

    ### Get all tasks

    GET http://localhost:8000/tasks HTTP/2
    Authorization: Bearer {{token}}
    ```

---
[example-tasks-v0.0.2]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week07/example-tasks-v0.0.2/
[example-tasks-v0.1.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week07/example-tasks-v0.1.0/
