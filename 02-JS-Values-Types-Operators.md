# JavaScript: Values, Types, and Operators

## Introduction to JavaScript Values
- **Key Point:** JavaScript is a **dynamic** language that can handle different types of values.
    - **Weakly typed**: allows implicit type conversion stead of throwing type error.
- **Definition:** Values are the pieces of data that we manipulate in programs.
- **Example:** Numbers, Strings, Booleans, Objects, etc.


## Primitive Values
- **Description:** JavaScript has seven primitive types.
    - **Types:**
        - **Number**
        - **String**
        - **Boolean**
        - **BigInt**: Big Integer
        - **Symbol** (ES6): an unique value
        - **Undefined**
        - **Null**
- **Example:**

  ```javascript
  let age = 25; // Number
  let name = "Alice"; // String
  let isStudent = true; // Boolean
  let tenQuadrillions = 10000000000000000n; // BigInt
  let symbol = Symbol("unique"); // Symbol
  let myVar; // Undefined
  let myNullVar = null; // Null
  ```

---

## Numbers in JavaScript
- **Key Points:**
    - JavaScript uses a single number type (floating-point format).
    - You can perform calculations as addition, subtraction, multiplication, and division.
- **Example:**

  ```js 
  console.log(10 + 5); // Addition: 15
  console.log(10 - 5); // Subtraction: 5
  console.log(10 * 5); // Multiplication: 50
  console.log(10 / 5); // Division: 2
  console.log(10 % 3); // Remainder of division: 1
  console.log(10 ** 3); // Power: 10^3 = 1000
  ```

---

## Strings in JavaScript
- **Description:** Strings are sequences of characters enclosed in quotes.
    ```javascript
    `Down on the sea`
    "Lie on the ocean"
    'Float on the ocean'
    ```
- Backslash inside quoted text allows *escape characters*.
    - A useful example is **newline**: `'\n'`

### Strings in JavaScript: Operations
- **Key operations:**
    - Concatenation using `+`
    - Template literals for embedding expressions
- **Example:**
  ```js
  let greeting = "Hello, " + "world!"; // Concatenation
  console.log(greeting); // Output: "Hello, world!"
  
  let name = "Bob";
  console.log(`Hello, ${name}!`); // Template literals
  ```

---

## Boolean
- **Definition:** Boolean values represent `true` or `false`.
- **Usage:** Commonly used in conditional statements.
- **Example:**
  ```js
  let isRaining = false;
  if (isRaining) {
      console.log("Take an umbrella!");
  } else {
      console.log("Enjoy the sunshine!");
  }
  ```

### Boolean: Comparison
- **Comparison**:
    - Operates over expressions (*e.g.* arithmetic).
    - Results in a **Boolean value**.
- Examples of comparison operators:
    - `>`: greater than
    - `<`: less than
    - `>=`: greater than or equal to
    - `<=`: less than or equal to
    - `==`: equal to
    - `!=`: not equal to

### Boolean: Logical Operators
- **Logical operators**:
    - Operate over logical expressions (*e.g.* comparison).
    - Result in a **Boolean value**.
- There are three logical operators:
    - `&&`: logical and
    - `||`: logical or
    - `!`: logical not (is a unary operator)

### Boolean: Examples of Expressions

- Examples with logical operators, comparison expressions and arithmetic expressions.
    ```js
    let x = 18;
    let ok = true;
    console.log(x >= 0 && x <= 20); // x is in the interval [0, 20]
    console.log(x < 0 || x > 20); // x is not in the interval [0, 20]
    console.log(!(x >= 0 && x <= 20)); // the same as above
    console.log((x >= 0 && x <= 20) && ok);
    console.log(((x + 3) >= 0 && (x + 3) <= 20) && ok);
    ```

### Boolean: Ternary Conditional Operators
- `A ? B : C`: the result will be `B` when `A` is `true` and `C` otherwise.
- Examples:
    ```js
    console.log(true ? 1 : 2);
    // → 1
    console.log(false ? 1 : 2);
    // → 2
    console.log((99 % 2 == 0) ? "even" : "odd");
    // → odd
    ```

---

## Undefined and Null
- **Undefined:** A variable that has been declared but not assigned a value.
- **Null:** A special value representing "no value".
- **Example:**
  ```js
  let x; // x is undefined
  console.log(x); 
  // → undefined

  let y = null; // y is explicitly set to null
  console.log(y);
  // → null
  ```

---

## Type Checking
- Use `typeof` to check the type of value.
- **Example:**
  ```js
  console.log(typeof 42); 
  // → number
  console.log(typeof "hello"); 
  // → string
  console.log(typeof true); 
  // → boolean
  console.log(typeof 123n); 
  // → bigint
  console.log(typeof undefined); 
  // → undefined
  console.log(typeof null); // (a known quirk)
  // → object
  ```

---

## Automatic Type Conversion
- **Coercion**: JS forces value conversion to "fit" the operations.

```js
console.log(8 * null)
// → 0
console.log("5" - 1)
// → 4
console.log("5" + 1)
// → 51
console.log("five" * 2)
// → NaN
console.log(false == 0)
// → true
```

### Comparison without Coercion

- `===`: strict equality.
```js
console.log(false == 0) // loose equality (has coercion of types)
// → true
console.log(false === 0) // strict equality
// → false
```

- `!==`: strict inequality.
```js
console.log(null != undefined); // loose inequality
// → false
console.log(null !== undefined); // strict inequality
// → true
```

- To avoid coercion, use the strict (in)equality.

---

## Primitive Types: Example Codes
- [Week01/primitive-types.js](../Week01/primitive-types.js)

---