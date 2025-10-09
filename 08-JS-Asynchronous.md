# JavaScript: Asynchronous Programming

## Synchronous *vs.* Asynchronous

- Sync program:
    - When you call a function, it returns only when the action has finished and it can return the result. 
    - This stops your program for the time the action takes.
    - Example: [Week04/basic-sync-async/sync.mjs][sync]
- Async program:
    - Allows multiple things to happen at the "same time".
    - When you start an action, your program continues to run. 
    - When the action finishes, the program is informed and gets access to the result.
- Example (from the book *Eloquent JavaScript*):

![Figure with timeline sync and async.](https://eloquentjavascript.net/img/control-io.svg)

## JavaScript Asynchronous
- Two ways to implement:
    - Callback: 
        - The async function starts a (typically long) process with a **callback** function that is called when the process finishes.
        - Generally hard to read/write, debug and handle errors.
    - **Promises**: 
        - It is an object returned by an async function, which represents the current state of the operation.

### Async Functions
- Functions that start but eventually finish later with some result.
    - Generally, receives a callback as parameter to process the result.
- Examples:
    - `setTimeout`: wait time to start a callback function;
    - Read/write from/to a file;
    - Get a data from a client;
    - Mouse events, such as `onclick`;
    - Web page loaded;
    - ...


### Callback Example with setTimeout
- A simple example with the async function: `setTimeout`
    - https://developer.mozilla.org/en/docs/Web/API/setTimeout
- This function set a callback to be executed when a given number of milliseconds has elapsed (timeout).
    ```js
    setTimeout(() => console.log("Ok!"), 1000);
    ```
    - The callback function is `() => console.log("Ok!")`
    - In this example, the program wait 1s (= 1000 ms).
    - setTimeout **returns immediately** after register the callback.
- Example:
    ```js
    // Asynchronous function with asynchronous implementation
    function longOperationAsyncWithCallback(v, cb) {
        // Simulating a long operation with setTimeout
        setTimeout(() => cb(v), 3000); // 3s
        console.log("Timeout was set!");
    }

    function processResult(result) {
        console.log("processResult");
        console.log(result); // Do something with the result
    }

    console.log("BEGIN");
    // Async model with callback
    longOperationAsyncWithCallback(10, processResult);
    console.log("END");
    ```
    - This example is available at: [Week04/basic-sync-async/async-with-callback.mjs][async-with-callback].


## Promises
- **[Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**: "The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value."
    - That is, an object that is returned to handle the promise of a result in the future.
- States of a promise:
    - *pending*: initial state, neither fulfilled nor rejected.
    - *fulfilled*: meaning that the operation was completed successfully.
    - *rejected*: meaning that the operation failed.

![Figure with Promise states.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/promises.png)

### Defining a Promise
- Syntax of a Promise() constructor:
    ```javascript
    new Promise(executor)
    ```
- `executor` is a callback function that receives two functions as parameters:
    - `resolveFunc`: when successful. 
    - `rejectFunc`: when error.
- Example:
    ```js
    const promise1 = new Promise(function(resolveFunc, rejectFunc) {
        if(! Number(a)) {
            rejectFunc("'a' must be a number");
        }
        else {
            // Do something (long operation) and resolve:
            setTimeout(() => resolveFunc(a), 3000);   
        }
    });
    ```

### Promise Method: then
- Allows to define the code that consumes the value of a Promise in case of success (on fulfilled).
- Syntax of method `then`:
    ```javascript
    then(onFulfilled)
    then(onFulfilled, onRejected)
    ```
- `onFulfilled`: a function to asynchronously execute when this Promise becomes fulfilled.
- `onRejected` (optional): a function to asynchronously execute when this promise becomes rejected.
- **Return**:
    - A new Promise immediately, in the pending state.
- Example where `processResult` is associated to `resolve`:
    ```javascript
    function processResult(v){
        console.log(v, "is a number");
    }

    promise1.then(processResult);
    ```
- Example with error:
    ```javascript
    function processResult(v){
        console.log(v, "is a number");
    }
    function processError(v){
        console.error(v);
    }

    promise1.then(processResult, processError);
    ```

### Promise Method: catch
- The code that consumes in case of failure (on rejected).
- Syntax of method `catch`:
    ```javascript
    catch(onRejected)
    ```
- `onRejected`: a function to asynchronously execute when this promise becomes rejected.
- **Return**:
    - A new Promise, immediately, in the pending state.
- Example:
    ```javascript
    function processResult(v){
        console.log(v, "is a number");
    }
    function processError(v){
        console.error(v);
    }

    promise1.then(processResult)
            .catch(processError);
    ```

### Promise Method: resolve

- This method resolves a given value to a Promise.
- Syntax: 
    ```javascript
    Promise.resolve(value)
    ```
- Parameter:
    - `value`: the value to be resolved by this Promise.
- Return:
    - another Promise.
- Example:
    ```js
    promiseRes = Promise.resolve(123);
    promiseRes.then((v) => console.log(v));
    // promiseRes.then(console.log); // The same
    ```

### Promise Method: reject

- This method rejects with a given reason.
- Syntax: 
    ```javascript
    Promise.reject(reason)
    ```
- Parameter:
    - `reason`: reason why this Promise rejected.
- Return:
    - another Promise (rejected with the given reason).
- Example:
    ```js
    promiseRej = Promise.reject("This failed...");
    promiseRej
        .then((v) => console.log("Success:", v))
        .catch((e) => console.log("Failure:", e));
    ```

### Promise Method: finally

- This method schedules a function to be called when the promise is settled.
    - Either fulfilled or rejected.
- Returns another Promise.
- [Example in the documentation.](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise/finally)

### Promise Example with setTimeout
- `setTimeout` is used to simulate an async long operation.
- Example is available at [Week04/basic-sync-async/async-with-promise.mjs][async-with-promise].


## JavaScript Single-threaded 
- JavaScript has one single thread to handle the events.
    - That is, there is no parallelism.
- Async functions (*e.g.*, file system I/O, network I/O) only interrupt the processing.
    - While waiting the interrupt come back, the processor can be used by another operation.
- The follow example shows a blocked JavaScript program to illustrate this behavior.
    - [Week04/deadly-javascript-sync.js][deadly-javascript-sync]
    - `setTimeout` async function never has CPU to set `x = 1` because while-loop is always using the CPU in the single-threaded mode.

---

[sync]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/basic-sync-async/sync.mjs
[async-with-callback]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/basic-sync-async/async-with-callback.mjs
[async-with-promise]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/basic-sync-async/async-with-promise.mjs
[deadly-javascript-sync]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/deadly-javascript-sync.js
