# Designing a Web API: Services Modules

- This lesson consists of showing the "Services Module" in the design of a Web API.
  - Case study application: **Tasks Web API**.
- All steps:
  1. Create the documentation of the API using OpenAPI Specification.
  2. Organize modules (*e.g.*, Web API, services and data) in directories according their functionalities.
  3. Create the server module with Express framework according to the paths and methods specified in the documentation.
  4. Create and test Web API modules.
  5. **Create and test services modules.**
  6. Create and test data (in memory) modules with Promises.

## 5. Services Modules

- The defined interface between web API modules and services modules is:
  - Input: information about the user or task, such as userId and taskId (it depends on the operation);
  - Output:
    - Case of success: the data handled, such as an user object, a task object, or a tasks group object;
    - Case pf error: an internal error object.

### Internal Error Module

- In addition to defining the internal errors, a constructor function is needed to define the **Error object**.
  ```javascript
  function Error(code, description) {
      this.internalError = code;
      this.description = description;
  }
  ```

- Then, we can define an object to create a Error object for each internal error.
  ```javascript
  export const errors = {
    INVALID_USER: (who) => {
      return new Error(INTERNAL_ERROR_CODES.INVALID_USER, `Invalid username '${who}'.`);
    },
    INVALID_TASK: () => {
      return new Error(INTERNAL_ERROR_CODES.INVALID_TASK, `Invalid task. A task needs a title and description.`);
    },
    INVALID_QUERY: () => {
      return new Error(INTERNAL_ERROR_CODES.INVALID_QUERY, `Invalid query.`);
    },
    INVALID_PARAMETER: (what) => {
      return new Error(INTERNAL_ERROR_CODES.INVALID_PARAMETER, `Invalid parameter ${what}`);
    },
    TASK_NOT_FOUND: (what) => { 
      return new Error(INTERNAL_ERROR_CODES.NOT_FOUND,`Task ${what} not found`);
    },
    USER_NOT_FOUND: () => { 
      return new Error(INTERNAL_ERROR_CODES.USER_NOT_FOUND,`User not found`);
    },
    USER_ALREADY_EXISTS: (who) => {
      return new Error(INTERNAL_ERROR_CODES.USER_ALREADY_EXISTS, `User ${who} already exists. Try another username.`);
    },
    MISSING_PARAMETER: (what) => {
      return new Error(INTERNAL_ERROR_CODES.MISSING_PARAMETER, `Missing parameter ${what}`);
    },
    MISSING_TOKEN: () => { 
      return new Error(INTERNAL_ERROR_CODES.MISSING_TOKEN,`Missing token`);
    },
    NOT_AUTHORIZED: (who, what) => { 
      return new Error(INTERNAL_ERROR_CODES.NOT_AUTHORIZED,`${who} has no access to ${what}`);
    },
  }
  ```
- This module is available at: [Week09/example-tasks-v1.1.0/commons/internal-errors.mjs][commons-internal-errors]

### Users Service Module

- In `services/users-services.mjs` file.
- For demonstration purposes, we have implemented only the addUser operation.
- In case of success, this operation returns an user object.
- Cases of error:
  - Invalid user;
  - User already exists and can not be recreated.

#### Add User

```javascript
export function addUser(username){
  if (! username) {
    return errors.INVALID_USER(username);    
  }
  const userId = userData.getUserIdByName(username);
  if (userId) {
    return errors.USER_ALREADY_EXISTS(username);
  }
  const user = userData.addUser(username);
  return user;
}
```

- **Testing with Mocha**:
  - First, create an user-data mock.
    - This mock has 2 predefined users.
    - [Week09/example-tasks-v1.1.0/data/mock-users-data-mem.mjs][mock-users-data]
  - So, automatic tests with Mocha should consider these data.
    - Install Mocha: `npm install mocha --save-dev`
    - Run all tests: `npm test`
    - Run specific test: `npm test ./test/test-users-services.mjs`
  - Example for adding a new user:
    - We use `match` function from assert module to verify the UUID with an regular expression.
      - The regular expression follows the RFC: https://datatracker.ietf.org/doc/html/rfc9562#name-uuid-version-4
    - After adding the user, we get the user using the new token to verify if the new user was added.

```javascript
import * as usersServices from "../services/users-services.mjs";
import {errors} from "../commons/internal-errors.mjs";
import assert from 'assert';

describe("Testing Tasks Management API services", () => {
  // Arrange
  // Regular expression for a UUID V4:
  const regExp = /^[0-9A-F]{8}-[0-9A-F]{4}-[4][0-9A-F]{3}-[89AB][0-9A-F]{3}-[0-9A-F]{12}$/i;

  describe("Adding a new user", () => {

    it("Adding username xyz", () => {
      // Act
      const resp1 = usersServices.addUser("xyz");
      const resp2 = usersServices.getUserId(resp1.token);
      // Assert
      assert.match(resp1.token, regExp);
      assert.deepEqual(resp2, 3, "User id 3 is expected");
    });
  });
});
```

### Tasks Service Module

- This module implement the main service logic for the tasks:
  - Handling tasks data; 
  - Decisions of data error.

#### Get all Tasks

- This service operation:
  - get the user id by the given token;
  - get all tasks from the user;
  - if there is no query string, then returns the tasks object;
  - verify the query string;
  - if there is a search query string, then search the query in tasks and returns the result.
- Input: a query object (or an empty object {}) and a user token (String).
- Output: an array of tasks or an internal error object. 
- `usersServices` is the users-services module that imports the mock users-data module.
- `tasksData` is the mock tasks-data module with:
  - `getAllTask` function to return all tasks from an user;
  - `searchTasks` function to return a subset of tasks searched by the query string.

```javascript
export function getAllTasks(query, userToken){
  const userId = usersServices.getUserId(userToken);

  const tasks = tasksData.getAllTasks(userId);

  const queryLen = Object.keys(query).length;
  if (queryLen == 0){ // There is no query string
    return tasks;
  }
  if (queryLen == 1 && "search" in query){
    const querySearch = query["search"];
    tasksData.searchTasks(tasks, querySearch);
    return searchedTasks;
  }
  else {
    return errors.INVALID_QUERY();
  }
}
```

- **Testing with Mocha** (example):
  - The mock tasks-data module operates over the data to get, add, update and delete tasks.
    - All error verifications are done by service and web API modules.
    - Data handling and verification are also performed by the tasks-data module.
    - There are 10 predefined tasks divided alternately between 2 users (each user has 5 tasks) from mock users-data module.
    - The mock tasks-data module is available at: [Week09/example-tasks-v1.1.0/data/mock-tasks-data-mem.mjs][mock-tasks-data]

```javascript
describe("Testing Tasks Management API services with mock tasks data", () => {
  // Arrange
  // User 2 token
  const userToken = "f1d1cdbc-97f0-41c4-b206-051250684b19";
  const userId = 2;

  describe("Getting all tasks", () => {
    it("Getting all tasks from user 2 should return 5 tasks", () => {
      // Act
      const tasks = tasksServices.getAllTasks({}, userToken);
      // Assert
      assert.equal(tasks.length, 5);
    });
  });

  describe("Getting all tasks searching by string '3'", () => {
    // Arrange
    const taskId = "3";

    it("This should return an array with only one task", () => {
      // Act
      const tasks = tasksServices.getAllTasks({search: taskId}, userToken);
      const task1 = tasksServices.getTask(taskId, userToken);
      // Assert
      assert.equal(tasks.length, 1);
      assert.deepStrictEqual(tasks[0], task1);
    });
  });

  describe("Getting all tasks with invalid query", () => {
    it("Getting all tasks with invalid query should return an internal error (INVALID_QUERY)", () => {
      // Act
      const output = tasksServices.getAllTasks({filter: "abc"}, userToken);
      // Assert
      assert.deepStrictEqual(output, errors.INVALID_QUERY());
    });
  });

  describe("Getting all tasks with invalid token", () => {
    it("Getting all tasks with invalid token should return an internal error (USER_NOT_FOUND)", () => {
      // Act
      const output = tasksServices.getAllTasks({}, undefined);
      // Assert
      assert.deepStrictEqual(output, errors.USER_NOT_FOUND());
    });
  });

});
```

#### Get Task

- Input: an idTask (Number) and a userToken (String).
- Output: a task or a internal error object.
- `tasksData` is the mock tasks-data module with `getTask` function.

```javascript
export function getTask(idTask, userToken){
  if (! Number(idTask) || idTask < 0) {
    return errors.INVALID_PARAMETER(idTask);
  }
  const userId = usersServices.getUserId(userToken);
  if (! userId) {
    return errors.USER_NOT_FOUND();
  }
  const task = tasksData.getTask(idTask, userId);
  if (! task) {
    return errors.TASK_NOT_FOUND(idTask);
  }
  return (task);
}
```

- **Testing with Mocha** (example):

```javascript
describe("Testing Tasks Management API services with mock tasks data", () => {
  // Arrange
  // User 2 token
  const userToken = "f1d1cdbc-97f0-41c4-b206-051250684b19";
  const userId = 2;

  describe("Getting a specific task", () => {
    it("Getting task 1 from user 2 should return a task", () => {
      // Arrange
      const expectedTask = {
          id: 1,
          title: `Task ${1}`,
          description: `Task ${1} description`,
          userId: 2
      }
      // Act
      const task = tasksServices.getTask(1, userToken);
      // Assert
      assert.deepStrictEqual(task, expectedTask)
    });
    it("Getting task 2 from user 2 should return internal error", () => {
      // Arrange
      const idTask = "2";
      // Act
      const task = tasksServices.getTask(idTask, userToken);
      // Assert
      assert.deepStrictEqual(task, errors.TASK_NOT_FOUND(idTask));
    });
  });
});
```

#### Add Task

- `tasksData` is the mock tasks-data module.
  - This module provides a function to validate the new task.

```javascript
// Input: a new task object.
// Output: a task or a internal error object.
export function addTask(newTask, userToken){
  const userId = usersServices.getUserId(userToken);
  if (! userId) {
    return errors.USER_NOT_FOUND();
  }
  if (! tasksData.isValidTask(newTask)){
    return errors.INVALID_TASK();
  }
  return tasksData.addTask(newTask, userId);
}
```

- **Testing with Mocha** (case of success example):

```javascript
describe("Testing Tasks Management API services with mock tasks data", () => {
  // Arrange
  // User 2 token
  describe("Adding a task", () => {
    // Arrange
    const newTask = {
      title: `A new Task`,
      description: `This is the description fo the new task.` 
    }

    it("Adding a task for user 2", () => {
      // Arrange
      const expectedTask = Object.assign({}, newTask, {id: 10, userId: userId});
      // Act
      const addedTask = tasksServices.addTask(newTask, userToken);
      const taskGet = tasksServices.getTask(addedTask.id, userToken);
      // Assert
      assert.deepStrictEqual(addedTask, expectedTask, "addTask should return a task of id 10");
      assert.deepStrictEqual(taskGet, addedTask, "getTask should return the added task");
    });
  });
  // Other tests go here...
});
```

#### Other Operations

- For each operation (*e.g.*, getTask, deleteTask, updateTask):
  1) Consider the defined interface with web API;
  2) Define interface with data;
  3) Implement mock for data in memory;
  4) Define Mocha test for the services (cases of success and errors).

## Code (Version 1.1.0)
- The project of the code implemented until now is available at:
    - [Week08/example-tasks-v1.1.0/][example-tasks-v1.1.0]


---
[example-tasks-v1.1.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week09/example-tasks-v1.1.0/
[mock-users-data]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week09/example-tasks-v1.1.0/data/mock-users-data-mem.mjs
[mock-tasks-data]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week09/example-tasks-v1.1.0/data/mock-tasks-data-mem.mjs
[commons-internal-errors]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week08/example-tasks-v1.1.0/Week09/commons/internal-errors.mjs
