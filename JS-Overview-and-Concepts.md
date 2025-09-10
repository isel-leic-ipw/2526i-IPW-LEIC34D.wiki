# JavaScript: Overview and Language Concepts

## JavaScript Overview
- Origin:
    - Introduced in 1995 for Netscape Navigator.
    - Created by Brendan Eich.
    - Enabled adding interactive programs to web pages.
- Adoption:
    - Adopted by all major web browsers.
    - Powers modern web applications with direct user interaction (no page reloads).

### JavaScript *vs.* Java
- Misleading Name:
    - JavaScript is unrelated to Java.
    - The name was a marketing tactic to capitalize on Java’s popularity at the time.

### Standardization: ECMAScript
- ECMAScript Standard established to ensure uniformity across different browsers.
- ECMAScript and JavaScript are interchangeable terms.

### Versions of JavaScript

- ECMAScript 3 (2000-2010):
    - Dominated the early growth of JavaScript.
- Abandonment of Version 4:
    - Version 4’s ambitious changes were politically difficult and ultimately abandoned.
- ECMAScript 5 (2009):
    - Introduced modest improvements.
- ECMAScript 6 (2015):
    - A major update incorporating some ideas from the abandoned version 4.
- Annual updates:
    - JavaScript continues to evolve with small updates each year.

### Compatibility and Updates
- Browser Compatibility:
    - Older browsers may not support newer features.
- Efforts are made to ensure backward compatibility, so older programs continue to run in new browsers.

### Beyond Web Browsers
- Non-Browser Platforms:
    - Used in databases (*e.g.*, MongoDB, CouchDB) for scripting and queries.
- **Node.js**:
    - JavaScript platform for server-side and desktop programming.

### JavaScript Implementations

- Google's V8 engine: Google Chrome, Node.js
- Mozilla's SpiderMonkey: Firefox, MongoDB
- [JavaScript Implementations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/JavaScript_technologies_overview#javascript_implementations)

### IDE Recommendation

- Visual Studio Code (VSCode)
    - https://code.visualstudio.com/docs
- Install Node.js
    - https://code.visualstudio.com/docs/nodejs/nodejs-tutorial

---

## JavaScript Language Concepts

- Dynamic typing:
    - No type declaration.
    - _duck typing_: the type is inferred from the associated value.
    - **Weakly typed**: implicit type conversion.
- Prototype-based object-orientation.
- First-class functions.
- Multi-paradigm:
    - event-driven,
    - functional,
    - object-oriented,
    - imperative and structured.

### Interpretation _vs._ Compilation

- Originally, JavaScript is an **interpreted language**.
    - not a compiled language.
- An interpreter in the browser, for example, reads over the JavaScript code, interprets each line, and runs it.
- Recent browsers use a technology known as **Just-In-Time (JIT) compilation**.
    - Dynamic compilation when necessary.
    - Combines interpretation and compilation.

### Browser Example

- [Testing JavaScript Example.](../Week01/examples/testJS_Browser.html)
    - With click event.