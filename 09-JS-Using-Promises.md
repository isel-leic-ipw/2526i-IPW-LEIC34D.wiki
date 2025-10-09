# JavaScript: Using Promises
- Two main examples:
    1. File System (FS) with Promise
    2. Request HTTP with fetch (and Promise)

## 1. FS-Promise Module

- File system module with promise.
    - https://nodejs.org/api/fs.html#promises-api
- The fs/promises API provides asynchronous file system methods that return promises.
- Examples of methods:
    - `readFile`: asynchronously reads the entire contents of a file.
        - https://nodejs.org/api/fs.html#fspromisesreadfilepath-options
    - `writeFile`: asynchronously writes data to a file, replacing the file if it already exists.
        - https://nodejs.org/api/fs.html#fspromiseswritefilefile-data-options

### Reading and Writing Files
- **Example 1**:
    - Objective: read the content of a local file and print it.
    - Available at: [Week04/fs-promise/fs-read-print.mjs][fs-read-print]
- **Example 2**:
    - Objective: read the first line of a local file and write this line in a new file.
    - Available at: [Week04/fs-promise/fs-read-write.mjs][fs-read-write]

- Remarks:
    - `readFile` returns a promise of Buffer (with the content of the file).
        - `Promise<Buffer>`
    - `writeFile` returns a promise with no arguments.
        - `Promise<undefined>`

### Chaining Promises
- Promises can be chained as the methods then/catch return a Promise.
- **Example 1**:
    - Objective: read the first line of a local file and write this line in a new file.
    - Available at: [Week04/fs-promise/fs-promise-chaining.mjs][fs-promise-chaining]

- **Example 2**:
    - Objective: read a JSON file and extract the object.
    - Available at: [Week04/fs-promise/fs-read-json.mjs][fs-read-json]



## 2. Fetch
- The **Fetch standard** defines requests, responses, and the process that binds them: fetching.
    - Specification at: https://fetch.spec.whatwg.org/
    - WHATWG: Web Hypertext Application Technology Working Group
- Also defines the **fetch JavaScript API**.
    - https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

### Fetch API
- Provides an interface for fetching resources (*e.g.*, web page).
- In some platforms `fetch()` is a global method.
    - Such as Nodejs (since version 18) and browsers.
- Syntax:
    ```javascript
    fetch(resource[, options])
    ```
    - resource: a mandatory argument, the path to the resource to be fetched.
        - A string, a `Request` object or an object that produce a string.
    - options (optional): an object containing options to configure the request.
    - Return: a Promise to a `Response` object.
        - `Promise<Response>`

### Response Object

- An object that represents the response to a request.
- Some properties:
    - `status`: the status code of the response (200 for success).
    - `headers`: the headers associated to the response.
    - `body`: the body content.
- Some methods:
    - `text()`: returns a promise that resolves with a text representation of the response body.
        - `Promise<String>`
    - `json()`: returns a promise that resolves with the result of parsing the response body text as JSON.
        - `Promise<Object>`

### Example 1: An HTTP Request

- Objective: get the length of a response from an HTTP request.
    - From a free web API.
- Available at: [Week04/fetch-examples/fetch-chucknorris-joke.mjs][fetch-chucknorris-joke]
- Both following codes are equivalent:
    1. Each then() return, *i.e*., a promise, is assigned to a constant individually.
        ```javascript
        const responseP = fetch(URL_CHUCK_NORRIS_JOKE);
        const textP = responseP.then(resp => resp.text());
        const textP2 = textP.then(text => {console.log(text); return text});
        const lenP = textP2.then(text => text.length);
        const p = lenP.then(len => console.log(len));
        p.catch((err) => {console.error("Error:", err.message)});
        ```
    2. Each then() is chained (most common way).

        ```javascript
        fetch(URL_CHUCK_NORRIS_JOKE)
            .then(resp => resp.text())
            .then(text => {console.log(text); return text})
            .then(text => text.length)
            .then(len => console.log(len))
            .catch((err) => console.error("Error:", err.message));
        ```

### Example 2: Another HTTP Request

- Objective: get the joke question and present the answer after ~3s.
    - From the free API: https://official-joke-api.appspot.com/random_joke
- Available at: [Week04/fetch-examples/fetch-random-joke.mjs][fetch-random-joke]

### Example 3: Multiple HTTP Requests
- Objective: make two HTTP requests and get the sum of the length of each response.
- Available at: [Week04/fetch-examples/http-requests.mjs][http-requests]

---

## Promise Concurrency

- See the [Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#promise_concurrency).

### Promise all

- Fulfills when **all** of the promises fulfill; 
    - Rejects when **any** of the promises rejects.
- **Input**: an iterable of promises (*e.g.*, Array).
- **Return**: a single Promise with an array of the fulfillment values.
    - In case of rejection, returns the first rejection reason.
- Usage:
    ```javascript
    const promiseArrayValues = Promise.all(iterable);
    ```
- An implementation of Promise **all** using then/catch:
    ```javascript
    function promiseAll(arrayPromises){
        const arrayValues = [];
        let count = 0;
        let rejected = false;
        return new Promise((resolve, reject) => {
            for (let p of arrayPromises){
                p.then(value => {
                    arrayValues.push(value);
                    count++;
                    if (count == arrayPromises.length)
                        resolve(arrayValues);
                }).catch(err => {
                    if (! rejected){
                        reject(err);
                        rejected = true;
                    }
                });

            }
        });
    }
    ```
- Example:
    - Objective: make multiple HTTP requests and get the sum of the length of each response. 
    - available at: [Week05/promise-concurrency/promise-all.js][promise-all].

### Promise any

- Fulfills when **any** of the promises fulfills;
    - Rejects when **all** of the promises reject.
- **Input**: an iterable of promises (*e.g.*, Array).
- **Return**: a single Promise with the first fulfillment value.
    - In case of rejection, returns an *AggregateError* containing an array of rejection reasons.
- Usage:
    ```javascript
    const promiseFirstValue = Promise.any(iterable);
    ```
- An implementation of Promise **any** using then/catch:
    ```javascript
    function promiseAny(arrayPromises){
        let count = 0;
        let rejectArray = [];
        return new Promise((resolve, reject) => {
            for (let p of arrayPromises){
                p.then(value => resolve(value))
                .catch(err => {
                    count++;
                    rejectArray.push(err);
                    if (count == arrayPromises.length){
                        reject(rejectArray);
                    }
                });

            }
        });
    }
    ```
- Example:
    - Objective: make multiple HTTP requests and get the length of the first response. 
    - Available at: [Week05/promise-concurrency/promise-any.js][promise-any].

### Promise race

- Fulfills when **any** of the promises fulfills; 
    - Rejects when **any** of the promises rejects.
- **Input**: an iterable of promises (*e.g.*, Array).
- **Return**: a single Promise with the first fulfillment value or an error, what happens first.
- Usage:
    ```javascript
    const promiseFirst = Promise.race(iterable);
    ```
- An implementation of Promise **race** using then/catch:
    ```javascript
    function promiseRace(arrayPromises){
        return new Promise((resolve, reject) => {
            for (let p of arrayPromises){
                p.then(p => resolve(p))
                .catch(err => reject(err));
            }
        });
    }
    ```
- Example:
    - Objective: make multiple HTTP requests and get the first event: in the case of a success, get the length of the response; in the case of a failure, an error. 
    - available at: [Week05/promise-concurrency/promise-race.js][promise-race].

---
## Exercises

1. Implement an application that fetches an URL from the book Eloquent Javascript (e.g., [https://eloquentjavascript.net/11_async.html](https://eloquentjavascript.net/11_async.html)) and print the title page. The title page is a string surrounded by the tags `<title>` and `</title>`.

2. Implement an application that fetches an URL and counts the occurrence of a given word in the content response.

3. Implement an application that fetches multiple URL from the book Eloquent Javascript (*e.g.*, [https://eloquentjavascript.net/](https://eloquentjavascript.net/)) and prints the title page of the first response (any response). The title page is a string surrounded by the tags `<title>` and `</title>`.

4. Implement an application that fetches multiple URL and counts the occurrence of a given word in the content response of each resource.

---

[fs-read-print]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fs-read-print.mjs
[fs-read-write]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fs-read-write.mjs
[fs-promise-chaining]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fs-promise-chaining.mjs
[fs-read-json]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fs-read-json.mjs

[fetch-chucknorris-joke]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fetch-examples/fetch-chucknorris-joke.mjs
[fetch-random-joke]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fetch-examples/fetch-random-joke.mjs
[http-requests]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fetch-examples/http-requests.mjs

[promise-all]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/promise-concurrency/promise-all.js
[promise-any]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/promise-concurrency/promise-any.js
[promise-race]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/promise-concurrency/promise-race.js

