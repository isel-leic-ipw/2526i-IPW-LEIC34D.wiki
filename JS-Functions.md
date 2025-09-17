# JavaScript: Functions

- To work with functions, we need two steps:
    - **Definition**: define what the function does.
    - **Calling**: execute the function in the code.

## Defining a Function
- In Javascript, a function can be defined as:
    - **Declaration notation**
    - **Function as a value** or function expressing
    - **Arrow function**
---

## Calling a Function
- Functions are used calling:
    - by the name;
    - values of the arguments can be defined;
        - if not, `undefined` is assigned.
- Example:
    ```javascript
    console.log("Hello");
    ```

---

## Declaration Notation
- Traditional way (like many other programming language).
- **Syntax**:
    ```javascript
    function functionName(arg1, arg2, ..., argN){
        // Statements or block
        return expression; // optional
    }
    ```
- If the statement `return` is not specified, the function returns `undefined`.
- Example:
    ```js
    console.log(square(7)); // calling the function
    // → 49

    // Declaration of the function square
    function square(n) {
        return n * n;
    }
    ```

---

## Scopes
- Each variable has a **scope**.
    - Variables can be used only inside their scope.
- **Global scope**: variable is visible in all scopes.
- **Local scope**: variable is visible only inside a **function** or a **block**.
    ```js
    function test(n) { // local to the function
        let a = 1; // also local to the function
        console.log(x)
        return n - a;
    }
    x = 0
    //test(5)
    let x = 10;   // global
    if (x > 0) {
        let y = 20; // local to the block
    }
    ```

### Var Scope
- `var` has global and local-function scope.
- In a block, a variable declared with `var` has global scope.
- In a function, a variable declared with `var` has local-function scope.
    ```js
    function test() {
        var a = 1; // local to the function
        return a;
    }
    //console.log(a); // ReferenceError: a is not defined

    var x = 10;   // global
    if (x > 0) {
        var y = 30; // also global
        var x = 20; // Redeclaration of a var is allowed
    }
    console.log(x);
    console.log(y);
    ```
- A `var` variable can be redeclared in the same scope.

### Let Scope
- `let` has also a local-block scope.
- In a block, a variable declared with `let` has local scope.
- In a function, a variable declared with `let` has local scope.
- In the same scope, `let` can be reassigned but not re-declared:
    ```js
    let x = 10;
    //let x = 9; // Error (re-declaring)
    x = 9; // Reassigning is Ok
    if (x > 0) {
        let x = 30; // Ok: new x inside the block
        console.log(x); // Use x in the local scope
    }
    console.log(x); // Use x in the global scope
    // → 30
    // → 9
    ```

### Nested Scope
- Blocks and functions can be created inside each other.
- JavaScript allows you to declare functions inside functions (nested functions).
    ```js
    function addSquares(a, b) {
        function square(x) {
            return x * x;
        }
        return square(a) + square(b);
    }

    console.log(addSquares(2, 3)); 
    console.log(addSquares(3, 4));
    console.log(addSquares(4, 5));
    // → 13
    // → 25
    // → 41
    ```

### Hoisting

- JS moves all declarations to the top of the current scope.
    - This is called "*hoisting*".
- `var` hoisting causes undefined declaration of a variable.
    ```js
    console.log(b); // Ok
    var b = 3; // b is hoisted and initialized as undefined
    console.log(b);
    // → undefined
    // → 3
    ```
- `let` and `const` hoisting causes a initialization error.
    - A `ReferenceError`.
    - [Temporal dead zone (TDZ)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz).
    - This is because the `let` or `const` variable cannot be used before its initialization.
    ```js
    console.log(b); // ReferenceError
    let b = 3; // b is hoisted but not initialized
    console.log(b);
    // → ReferenceError: Cannot access 'b' before initialization
    ```
    - Only accesses outside TDZ works:
    ```js
    // TDZ starts at beginning of scope
    const func = () => console.log(letVar); // OK
    let letVar = 3; // End of TDZ (for letVar)
    func(); // Ok, letVar is called outside TDZ.
    ```

### Examples

- [Week02/functions-scopes.js](../Week02/functions-scopes.js)

### Summary

|        | block Scope | Re-association | Re-declaration | Hoisting
|--------|-------------|----------------|----------------|---------
|`var`   | no          | yes            | yes            | yes, initialized as `undefined`
|`let`   | yes         | yes            | no             | yes, but causes ReferenceError
|`const` | yes         | no             | no             | yes, but causes ReferenceError

- Hint: Declare the variables at the top!

---
## Stack and Recursion

### Call Stack
- Function callings changes the control flow of the program.
- A call to a function causes control to jump to the start of it.
    - In the end, the function returns and back to the point of calling.
- When the computer execute a function, the current context is stored in the **call stack**.
    - In the end of the function, computer removes the top of the call stack.
- Storing this stack requires space in the computer’s memory.
    - When memory runs out, the call stack "blows" (or **stack overflow**).
- Example:
    - Available at: [Week02/egg-chicken.js](../Week02/egg-chicken.js)
    - Throws the error "RangeError: Maximum call stack size exceeded".

    ```js
    function chicken() {
        return egg();
    }
    function egg() {
        return chicken();
    }
    console.log(chicken() + " came first.");
    // → ??
    ```
---

### Recursion
- What if a function to call itself?
    - It's ok (and very useful!), as long as it doesn’t overflow the stack.
- Example:
```js
    function power(base, exponent) {
        if (exponent == 0) { // stop the recursion
            return 1;
        } else {
            return base * power(base, exponent - 1);
        }
    }

    console.log(power(2, 3));
    // → 8
```

---

## First-class Function
- In JavaScript, functions are *first-class objects* (*i.e.* treated like any other variable).
    - Can be assigned as a value to variables or constants;
    - Returned from functions (*e.g.*, closures);
    - Passed as argument to other functions.
- This means: a function as a value.
- Example:
    ```js
    function square(x) {
        return x * x;
    };

    const mySquare = square; // assignment of a function
    console.log(typeof mySquare); // function as argument
    console.log(mySquare(7));
    // function
    // → 49
    ```
- The type of a function is `function`.

### Declaring Functions as Values
- Using **anonymous** function:
    ```javascript
    const functionName = function (arg1, arg2, ..., argN) {
        // Statements or block
        return expression; // optional
    };
    ```
- Example:
    ```js
    const square = function (x) {
        return x * x;
    };

    console.log(square(7));
    // → 49
    ```

### Arrow Functions
- A compact alternative.
- Use the operator `=>`.
- **Syntax**:
    ```javascript
    const functionName = (arg1, arg2, ..., argN) => {
        // Statements or block
        return expression; // optional
    };
    ```
- Example:
    ```js
        const square = (x) => { return x * x; };
        console.log(square(7));
        // → 49
    ```
- When there is only one argument, the parentheses can be omitted.
- If the statement is a single expression, then the braces and `return` word can be omitted.
    ```js
        const square = x => x * x;
        console.log(square(7));
        // → 49
    ```
- Examples: - [Week02/function-declarations.js](../Week02/function-declarations.js)

### Closure
-  A function that references variables/bindings from local scopes around it is called a **closure**. 
- Example:

    ```js
    function setCounter() {
        let c = 0; // local variable in a closure
        return function () {
            c += 1; 
            return c;
        }
    }

    const counter = setCounter();
    console.log(counter());
    console.log(counter());
    console.log(counter());
    ```
- Note:
    - The anonymous function inside the `setCounter` is returned by `setCounter`.
    - When `counter` function is assigned, variable `c` is locally defined in `setCounter`.

- Examples: [Week02/closures.js](../Week02/closures.js)

---

## Exercises

1. From the book Eloquent JavaScript: 
    - https://eloquentjavascript.net/03_functions.html#h-TcUD2vzyMe
    - First exercise - implement the 3 versions of the function using:
        - declaration notation;
        - anonymous function;
        - arrow function.
    - HW: The rest of the exercises of this book chapter.
2. Implement a **closure function** that makes an accumulator adding a number as argument.
    - Example:
    ```javascript
    console.log(acc(1))
    // → 1
    console.log(acc(4))
    // → 5
    console.log(acc(7))
    // → 12
    ```
3. [Challenge] Implement a **closure function** that makes a counter of a given digit (indicated as argument) in a given number.
    - *e.g.*, `countingNumber(digit)`
4. [Challenge] Using the previous closure function, make functions such as `counting1` or `counting5` to perform tests.
    - Example:
    ```javascript
    console.log("Counting 1:", counting1(1010002))
    // → Counting 1: 2
    console.log("Counting 1:", counting1(1011111))
    // → Counting 1: 8
    console.log("Counting 1:", counting1(1))
    // → Counting 1: 9
    console.log("Counting 5:", counting5(510))
    // → Counting 5: 1
    console.log("Counting 5:", counting5(5443))
    // → Counting 5: 3
    ```

---