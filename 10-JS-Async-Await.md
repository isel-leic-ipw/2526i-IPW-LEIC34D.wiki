# JavaScript: Async/Await

## Async and Await

- ECMAScript 2017 introduced the JavaScript keywords `async` and `await`.
- Async and await allow a new model to handle promises.
    - The code is asynchronous but structure **appears** to be synchronous.
    - Tends to make promises easier to write.

### Async Function

- The keyword `async` before a function makes the function be asynchronous and return a Promise.
- Syntax:
    ```javascript
    async function name(parameters) {
        statements
    }
    ```
- Example:
    ```js
    async function foo(x) {
        return x;
    }
    
    const p = foo(2);
    console.log(p);
    // → Promise { 2 }
    p.then(v => console.log(v));
    // → 2
    ```
- Equivalent usage without async:
    ```js
    function foo(x) {
        return new Promise(resolve => { 
                resolve(x);
            });
        // The same, with the method resolve:
        //return Promise.resolve(x); 
    }

    const p = foo(2);
    console.log(p);
    // → Promise { 2 }
    p.then(v => console.log(v));
    // → 2
    ```

### Await

- The **await** keyword is used to wait for a Promise and get its fulfillment value.
- It can only be used inside an `async` function or at the top level of a module.
- Example:
    ```js
    function resolveAfter3Seconds(x) {
        return new Promise((resolve, reject) => {
            setTimeout(() => resolve(x), 3000);
        });
    }

    async function f1() {
        const x = await resolveAfter3Seconds(5);
        console.log("Value of x is:", x);
    }

    console.log("BEGIN");
    f1();
    console.log("END");
    // → BEGIN
    // → END
    // → Value of x is: 5
    ```
- Equivalent example with method `then`:
    ```js
    function resolveAfter3Seconds(x) {
        return new Promise((resolve, reject) => {
            setTimeout(() => resolve(x), 3000);
        });
    }

    console.log("BEGIN");
    resolveAfter3Seconds(10)
        .then(x => console.log("Value of x is:", x));
    console.log("END");
    ```

### Handling Rejected Promises: Try-catch
- `await` is usually used to unwrap promises by passing a Promise as the expression.
    - When promise resolve successfully, the await expression returns the fulfilled value.
    - If the promise is rejected, the await expression **throws the rejected value**.
- **Try-catch** structure can be used to surround the await expression:
    ```js
    function resolveAfterNSeconds(x, time) {
        return new Promise((resolve, reject) => {
            if (typeof time !== 'number')
                reject("time is not a Number!");
            else
                setTimeout(() => resolve(x), time*1000);
        });
    }

    async function f1() {
        try {
            const x = await resolveAfterNSeconds(5, "Three");
            console.log("Value of x is:", x);
        }
        catch (e) {
            console.log(e);
        }
    }

    console.log("BEGIN");
    f1();
    console.log("END");
    // → BEGIN
    // → END
    // → time is not a Number!    
    ```

### Examples with async/await:
1. Examples with `setTimeout` as async function (and their equivalences with then method):
    - Available at: [Week05/async-await/sample-settimeout.js][sample-settimeout]

2. Example with `fetch` as async function:
    - Objective: get the joke question and present the answer after ~5s.
    - Available at: [Week05/async-await/fetch-sample2.js][fetch-joke-sample]

3. Another example with `fetch` as async function:
    - Objective: make two HTTP requests and get the sum of the length of each response.
    - Available at: [Week05/async-await/http-requests.js][http-requests]

---
## Exercises

1. Implement the async/await version for the example available at: [Week04/fs-promise/fs-promise-chaining.mjs][fs-promise-chaining]. The objective is to read a text file and writing the first line in another file.

2. Implement two versions of an application that fetches more than one URL and counts the occurrence of a given word in the content response of each one.
    1. Using Promises explicitly
    2. Using the async/await style

3. Implement two versions of an application to read a JSON file (available at: [Week04/fs-promise/fruits.json][fruits-json]) and write in another file an object with a single property named "links". The property value is an array with the links of the fruit images from the original object.
    1. Using Promises explicitly
    2. Using the async/await style

---

[sample-settimeout]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/async-await/sample-settimeout.js
[fetch-joke-sample]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/async-await/fetch-joke-sample.js
[http-requests]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week05/async-await/http-requests.js

[fs-promise-chaining]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fs-promise-chaining.mjs
[fruits-json]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week04/fs-promise/fruits.json
