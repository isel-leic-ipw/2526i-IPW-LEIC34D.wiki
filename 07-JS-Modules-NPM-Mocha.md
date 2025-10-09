# JavaScript: Modules, NPM and Testing

## JavaScript Modules
- The original JavaScript language did not have any concept of a module.
- Since ECMAScript 2015, JavaScript supports two different types of programs:
    - *Scripts*: all script in the same scope (global).
    - *ES Modules*: modules with their own separate scope.

### Modular Program
- **Module**: a piece of program with functionality and with interface to other modules.
    - Reuse of code.
- A modular program is composed of modules.
- **Dependency**: 
    - If a module A uses a module B, then A depends on B.
- Modules are connected by their *imports* and *exports*.

### Packages
- A package is a chunk of code that can be distributed (copied and installed).
- It contains:
    - One or more modules;
    - Their dependencies (other packages);
    - Documentation.
- [NPM (Node.js Package Manager)](https://www.npmjs.com/)
    - Installed with Node.js

## Node.js

### Modules
- Two ways:
    - Javascript/ECMAScript Module - ESM
        - Uses `export`, `import`, as we see before.
        - Exported files has extension `.mjs`
    - CommonJS Module - CJS
        - Original approach.
        - To import: use of keyword `require`
        - To export: use of `modules.export`
        - Exported files has extension `.cjs`
- **We will use the ESM**.
- **Note**: Node.js will treat `.js` as the default module, which is CommonJS.
    - Unless ESM is indicated (we will see how below).

### Import and Export
- The keyword `export` is used to interface a function or any binding definition.
    - Example:
    ```javascript
    const names = ["Sunday", "Monday", "Tuesday", "Wednesday",
                   "Thursday", "Friday", "Saturday"];

    export function dayName(number) {
        return names[number];
    }
    export function dayNumber(name) {
        return names.indexOf(name);
    }
- The keyword `import` is used to get one or more exported bindings.
    - Example:
    ```javascript
    import {dayName} from "./dayname.mjs";
    let now = new Date();
    console.log("Today is", dayName(now.getDay()));
    // → Today is Monday
    ```
- **Notes**:
    - The `import` has a list of biding names in braces.
    - Modules are identified by strings after the keyword `from`.
    - Import and export declarations cannot appear inside of functions, loops, or other blocks.

### Import Interface
- Imported bindings can be renamed to a new local name using `as` after their name.
- Example:
    ```javascript
    import {dayName as nomeDoDia} from "./dayname.mjs";
    console.log(nomeDoDia(3));
    // → Wednesday
    ```
- To import all bindings from a module at the same time, you can use import `*`.
- Example:
    ```javascript
    import * as dn from "./dayname.mjs";
    console.log(dn.dayName(3));
    // → Wednesday
    ```

### NPM
- Provide tools (in command line) to create projects, add dependencies, test, ...

### Basic Commands
- Creating a project in the current directory:
    ```bash
    npm init
    ```
    - You should provide the required information.
    - The file `package.json` is generated.
        - See https://docs.npmjs.com/cli/v10/configuring-npm/package-json
        - User `"type": "module"` to indicate the use of ECMAScript Module (ESM).
    - Example of a `package.json` content:
        ```json
        {
            "name": "examples",
            "version": "1.0.0",
            "description": "Test examples",
            "type": "module",
            "main": "index.js",
            "scripts": {
                "test": "echo \"Error: no test specified\" && exit 1"
            },
            "author": "Professor",
            "license": "ISC"
        }
        ```
- Installing a package:
    ```bash
    npm install <package name>
    ```
    - Example: installing `express` package:
        ```bash
        npm install express
        ```

## Testing with Mocha

### Mocha Install
- Installing Mocha in the project for development:
    ```bash
    npm install mocha --save-dev
    ```

### Basic Test Description
- One or more files in JavaScript Language.
    - Files must be in `test` directory, by default.
- Function `describe`: groups tests with a description string.
- Function `it`: individual test.
    - Has an *arrange* step to define values to test;
    - has an *act* step to call the function to test;
    - has an *assert* step to verify the output.
- Example:
    ```javascript
    describe("Simple test suite", () => {
        // Arrange

        it("Test 1", () => {
            // Arrange
            // Act
            // Assert                
        });
    });
    ```

### Assert
- Function `assert` from module `node:assert`.
    - See https://nodejs.org/api/assert.html
    - To import, use the ESM form.


### Basic Usage
1. Initialize a new Node.js project: `npm init`
    - Answer the questions using default value or introducing a new value.
    - Or `npm init -y` to answer *yes* to every question.
2. Install Mocha:
    ```bash
    npm install mocha --save-dev
    ```
3. Create folder `test` to put Mocha test files there.
4. Add `"type": "module"` to `package.json` file to enable ESM.
5. Add mocha to `package.json` in the property `test` from property `script`, in `package.json` file.
    - `"scripts": {"test": "mocha"}` 
6. Command to run test with NPM:
    ```bash
    npm test
    ```

### Example

1. Example with power built-in operation: [Week03/Power-mocha-example/test/power-test.js][power-test].
    - Here, the file extension `.js` was used instead of `.mjs` (for demonstration purposes);
    - But it is preferable to use the extension `.mjs`.
2. Example with `daytime.mjs` module: [Week03/Dayname-mocha-example/test/dayname-test.mjs][dayname-test].

- To run these tests (from [Week03/Power-mocha-example/][Power-mocha-example] or [Week03/Dayname-mocha-example/][Dayname-mocha-example]):
    1. Initialize a new Node.js project: `npm init -y`.
    2. Install Mocha: `npm install mocha --save-dev`.
    3. Open the `package.json` file to edit its properties:
        1. Add `"type": "module"` to `package.json` file to enable ESM.
        2. Modify `"scripts"` property to `"scripts": {"test": "mocha"}` in `package.json` file to enable the Mocha testing.
        3. Optionally, change other properties values, such as `"description"`, `"name"`, and `"author"`.
    4. Run the tests from the terminal: `npm test`

## Exercises

1. Include the two functions from [**Exercise 2 and 3**](06-JS-Higher-Order-Functions#exercises) in an **ECMAScript module** so that they can be imported and reused. Create a separate module containing example code that imports this module and demonstrates how to call the functions.  

2. Write a set of **unit tests** for the functions from **Exercise 2** using the **Mocha** testing framework.  
The tests should verify that each function behaves correctly with various inputs, including edge cases.

---

[power-test]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week03/Power-mocha-example/test/power-test.js
[dayname-test]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week03/Dayname-mocha-example/test/dayname-test.mjs
[Power-mocha-example]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week03/Power-mocha-example/
[Dayname-mocha-example]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week03/Dayname-mocha-example/
