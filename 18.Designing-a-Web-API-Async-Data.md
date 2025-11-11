# Designing a Web API: Asynchronous Data Module


- This lesson consists of implement asynchronous data modules (mock, and memory data).
- Main steps:
  1. Create the documentation of the API using OpenAPI Specification.
  2. Organize modules (*e.g.*, Web API, services and data) in directories according their functionalities.
  3. Create the server module with Express framework according to the paths and methods specified in the documentation.
  4. Create and test Web API modules.
  5. Create and test services modules.
  6. **Create and test data (in memory) modules with Promises**.


## 6. Asynchronous Data Module

- Data module contains:
    - the data structure, *i.e.* the array, in memory;
    - some auxiliary functions;
    - functions to handler data in the array: all **asynchronous**.
- Files: `data/mock-tasks-data-mem.mjs` and also `data/tasks-data-mem.mjs`.
- All asynchronous functionalities are implemented using **Promises**.
- All other modules need to be changed to handle Promises.
    - web API;
    - services;
    - Mocha tests.

### Mock Data Asynchronous

- The promise of a data should be propagated from data module until web API module.
    - Data module generate a Promise and returns it to the service;
    - Service returns the Promise for the web API;
    - Web API handle the Promise to generate the HTTP responses.
- **Data modules**:
    - Return a Promise of the required data object.
- **Services modules**: 
    - In case of success, return the Promise of the required object data.
    - In case of error, return a rejected Promise with the internal error.
- **Web API modules**:
    - Handle the Promises (with then and catch methods), and;
    - Prepare the HTTP response with the values (the body object or error object).

#### Example with **add user**

- **Data module** (mock): the output is now a promise of a User object.
```javascript
function addUser(username){
    return new Promise((resolve, reject) => {
        let user = {
            id: nextId(),
            token: crypto.randomUUID(),
            name: username
        };
        USERS.push(user);
        resolve(user);
    });
}
```

- **Service module**: always returns a Promise.
    - `userData.getUserIdByName(username)` also returns a Promise of a userId (Number).

```javascript
function addUser(username){
    if (! username) {
        return Promise.reject(errors.INVALID_USER(username));
    }
    const userIdPromise = userData.getUserIdByName(username); // return a promise
    return userIdPromise.then(userId => {
        if (userId) {
            return Promise.reject(errors.USER_ALREADY_EXISTS(username));
        }
        return userData.addUser(username); // it is a promise
    });
}
```

- **Web API module**: handle the Promise.

```javascript
function addUser(req, res) {
    const userPromise = usersServices.addUser(req.body.username);
    return userPromise.then(user => {
        res.status(201);
        res.json({token: user.token});
    })
    .catch(internalError => {
        const error = errorToHttp(internalError);
        res.status(error.status);
        res.json(error.body);
    });
}
```

- **Mocha tests**:

```javascript
describe("Testing Tasks Management API services with mock users data", () => {
    // User 2 token
    const userToken = "f1d1cdbc-97f0-41c4-b206-051250684b19";
    const regExp = /^[0-9A-F]{8}-[0-9A-F]{4}-[4][0-9A-F]{3}-[89AB][0-9A-F]{3}-[0-9A-F]{12}$/i;

    describe("Adding a new user", () => {
        // With explicitly promise (should always return a promise to Mocha)
        it("Adding username xyz", () => {
            // Act
            const resp1Promise = usersServices.addUser("xyz");
            return resp1Promise.then(resp1 => {
                // Assert
                assert.match(resp1.token, regExp);
                return usersServices.getUserId(resp1.token).then(resp2 => 
                    // Assert
                    assert.deepEqual(resp2, 3) // Next user of the mock data is 3
                );
            });
        });
        // The same, with async/await: it is easier.
        it("Adding username alice", async () => {
            // Act
            const resp1 = await usersServices.addUser("alice");
            const resp2 = await usersServices.getUserId(resp1.token);
            // Assert
            assert.match(resp1.token, regExp);
            assert.deepEqual(resp2, 4); // Next user of the mock data is 4
        });
    });
    // Other tests...
});
```

#### Example with **get task**

- **Data module** (mock): the output is now a promise of a Task object.
```javascript
function getTask(idTask, userId){
    return new Promise((resolve, reject) => {
        const task = TASKS.find(
            task => task.id == idTask && task.userId == userId
        );
        resolve(task);
    });
}
```

- **Service module**: always returns a Promise.
    - `usersServices.getUserId(userToken)`: returns a Promise of a userId (Number).

```javascript
function getTask(idTask, userToken){
    if (! Number(idTask) || idTask < 0) {
        return Promise.reject(errors.INVALID_PARAMETER(idTask));
    }
    const userIdPromise = usersServices.getUserId(userToken);
    return userIdPromise.then(userId => {
        if (! userId) return Promise.reject(errors.USER_NOT_FOUND());
        const taskPromise = tasksData.getTask(idTask, userId);
        return taskPromise.then(task => {
            if (! task) {
                return Promise.reject(errors.TASK_NOT_FOUND(idTask));
            }
            return (task);
        });
    });
}
```

- **Web API module**: handle the Promise.
    - Case of success: all internal function must return the Promise to be handled by the `processRequest` function.

    ```javascript
    function internal_getTask(req, res){
        const taskPromise = tasksServices.getTask(req.params.taskId, req.userToken);
        return taskPromise.then(task => res.json(task));
    }
    ```

    - Case of error is handled by the `processRequest` function:

    ```javascript
    function processRequest(operation){
        return function (req, res){
            const token = getToken(req);
            // Handling missing token
            if (! token){
                return setHttpError(errors.MISSING_TOKEN());
            }
            req.userToken = token;
            // Call the operation:
            operation(req, res).catch(internalError => {
                // Handling services errors
                return setHttpError(internalError);
            });
        };
    }

    // Auxiliary function.
    // Input: an internal error object.
    function setHttpError(internalError) {
        const error = errorToHttp(internalError);
        res.status(error.status);
        res.json(error.body);
    }
    ```

- **Mocha tests**:

```javascript
describe("Testing Tasks Management API services with mock tasks data", () => {
    // Arrange
    // User 2 token
    const userToken = "f1d1cdbc-97f0-41c4-b206-051250684b19";
    const userId = 2;

    describe("Getting a specific task", () => {
        // Case of success
        it("Getting task 1 from user 2 should return a task", async () => {
            // Arrange
            const expectedTask = { // mock data
                id: 1,
                title: `Task ${1}`,
                description: `Task ${1} description`,
                userId: 2
            }
            // Act
            const task = await tasksServices.getTask(1, userToken);
            // Assert
            assert.deepStrictEqual(task, expectedTask)
        });

        // Case of error
        it("Getting task 2 from user ${userId} should return internal error", async () => {
            // Arrange
            const idTask = "2";
            // Act
            try {
                // An error is expected
                await tasksServices.getTask(idTask, userToken);
            }
            catch (error){
                // Assert
                assert.deepStrictEqual(error, errors.TASK_NOT_FOUND(idTask));                
            }
        });
    });
    // Other tests...
});
```

### Data Module: Auxiliary Functions

- Constructor function `Task` to build a task.
```javascript
function Task(title, description, userId){
  Task.counter = Task.counter === undefined ? 
                 TASKS.length + 1 : Task.counter + 1;
  this.id = Task.counter;
  this.title = title;
  this.description = description;
  this.userId = userId;
}
```

- Constructor function `User` to build a user.
```javascript
function User(username){
  User.counter = User.counter === undefined ?
                 USERS.length + 1 : User.counter + 1;
  this.id = USERS.counter;
  this.name = username;
  this.token = crypto.randomUUID();
}
```

## Complete Code (Version 1.3.0)

- The code is available at: [Week10/example-tasks-v1.3.0/][example-tasks-v1.3.0]

---
[example-tasks-v1.3.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week10/example-tasks-v1.3.0/
