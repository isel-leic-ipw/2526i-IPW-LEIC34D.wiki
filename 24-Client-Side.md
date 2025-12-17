# Client-side Javascript

- Client-side JavaScript (JS) makes web pages **interactive** and **dynamic** directly within a user's web browser.
- It is one of the three core technologies of the World Wide Web, alongside HTML (structure) and CSS (styling).

## Core Concepts

| Concept | Description |
| :--- | :--- |
| **Execution Environment** | The **Web Browser** (*e.g.*, Chrome, Firefox, Safari). The browser contains a JS engine (like V8 for Chrome) that interprets and executes the JS code. |
| **Purpose** | Manipulate the structure (HTML) and style (CSS) of a web page, handle user input (clicks, keyboard), fetch data from servers, and run animations. |
| **Integration** | JS can be included in an HTML document using the `<script>` tag. |
| **Asynchronous Nature** | JS often performs non-blocking operations (like fetching data) to prevent the browser from freezing. |

## Including JavaScript in HTML

- There are three primary ways to include JS.


### 1. Inline JS

- Used for simple event handlers directly within an HTML tag (generally discouraged for complex tasks).

    ```html
    <button onclick="alert('Hello from inline JS!');">Click Me</button>
    ```

### 2. Internal JS

- Placed directly within a `<script>` tag in the HTML file.
    - Typically in the `<head>` or before the closing `</body>` tag.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <script>
            console.log("This code runs immediately when the body loads.");
            alert("Welcome!");
        </script>
        <title>Internal JS</title>
    </head>
    <body>
        <h1>Hello!</h1>
    </body>
    </html>
    ```

### 3. External JS (Recommended)

- Written in a separate `.js` file and linked to the HTML using the `src` attribute. 
- This keeps content (HTML) and behavior (JS) separate, making the code cleaner and easier to maintain.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <script src="app.js"></script>
        <title>External JS</title>
    </head>
    <body>
        <button id="myButton">Click Me</button>
    </body>
    </html>
    ```

    ```javascript
    // app.js
    document.getElementById('myButton').addEventListener('click', function() {
        alert('Button was clicked!');
    });
    ```

## The Browser `window` Object

- The `window` object is the **global object** in client-side JavaScript. 
- All global variables, functions, and objects (*e.g.*, `document`, `console`) are properties of the `window` object.

### Core Window Elements and Properties

- The `window` object provides access to both the browser interface and the loaded document.

| Property / Object | Description | Example Access |
| :--- | :--- | :--- |
| **`window.document`** | The object that represents the structure of the HTML content (the **DOM**). Used for manipulating the page elements. | `document.getElementById('id')` |
| **`window.history`** | The object that provides access to the browser's history. Allows navigation back and forth. | `history.back()` |
| **`window.location`** | The object that holds information about the current URL and allows redirection. | `location.href = 'newUrl'` |
| **`window.navigator`** | The object that provides information about the browser (*e.g.*, name, version) and the operating system. | `navigator.userAgent` |
| **`window.screen`** | The object that provides information about the user's display screen. | `screen.width` |


### Key Window Methods (Functions)

- The `window` object provides essential methods for interaction, timing, and navigation.

#### Dialogue Boxes

- These methods interrupt the execution flow until the user interacts with the box.

| Method | Purpose | Return Value |
| :--- | :--- | :--- |
| **`alert('msg')`** | Displays a message and an "OK" button. | `undefined` |
| **`confirm('msg')`** | Displays a message with "OK" and "Cancel" buttons. | `true` (OK) or `false` (Cancel) |
| **`prompt('msg')`** | Displays a message prompting the user for text input. | The user's input (String) or `null` (Cancel) |

```javascript
// Example of confirm
const userConfirmed = window.confirm("Are you sure you want to proceed?");
if (userConfirmed) {
    console.log("User clicked OK.");
}
```


## The Document Object Model (DOM)

- The DOM is a programming interface for web documents. 
- It represents the page so that programs can change the document structure, style, and content. 
- The browser creates a **tree-like structure** of all HTML **elements**.
    - See [HTML and CSS Overview](20-HTML-and-CSS-Overview.md).
- `document.documentElement` returns the root HTML element.

### Some DOM Manipulation Methods

| Method/Property | Description | Example |
| :--- | :--- | :--- |
| `document.getElementById('id')` | Selects a single element by its unique `id`. | `const el = document.getElementById('header');` |
| `element.innerHTML` | Gets or sets the HTML content of an element. | `el.innerHTML = 'New **Content**';` |
| `element.textContent` | Gets or sets the *text only* content of an element. | `el.textContent = 'New text.';` |
| `element.style.property` | Gets or sets the inline CSS style of an element. | `el.style.backgroundColor = 'red';` |
| `document.querySelector('cssSelector')` | Selects the **first** element that matches a CSS selector. | `const el = document.querySelector('.item');` |
| `document.querySelectorAll('cssSelector')` | Selects **all** elements that match a CSS selector (returns a NodeList). | `const list = document.querySelectorAll('li');` |
| `element.classList.add('class')` | Adds a CSS class to an element. | `el.classList.add('highlight');` |

## Event Handling

- Events are actions or occurrences that happen in the browser, such as a user clicking a button, hovering over an image, or pressing a key.
- Client-side JS allows us to execute code in response to these events.

### Event Listener (`addEventListener`)

This is the standard and preferred way to handle events.

```javascript
// Get the button element
const button = document.getElementById('myButton');

// Define the function (event handler) to run on click
function handleClick() {
    console.log('The button was clicked!');
}

// Attach the listener
button.addEventListener('click', handleClick);

// To remove the listener (important for cleaning up resources):
// button.removeEventListener('click', handleClick);
```

### Common Events

| Event Type | Triggered By |
| :--- | :--- |
| `click` | User clicks an element. |
| `mouseover` | User moves the mouse pointer over an element. |
| `keydown` | User presses a key on the keyboard. |
| `submit` | A form is submitted. |
| `load` | The entire page (HTML, CSS, images) has finished loading. |


## Example: Tasks Web Site

- In the last version, the use of forms made us to use the following non-REST endpoints:
    - Deleting a task: `POST /site/tasks/:id/delete`
    - Replacing a task: `POST /site/tasks/:id/update`
- Two problems here:
    1. Wrong Verb for HTTP Action: POST method means CREATE or submit data.
    2. Action in URI: actions such as `/delete` and `/update` into the URL path do not identify correctly the resource.
        - REST advocates for the URL to identify the noun (the resource) only.
        
- **Solution**: use client-side JS.
    - Allow us to use DELETE or PUT instead of POST.
    - Allow us to remove the actions from the URI path.

### Correcting the Routes

- In `tasks-server.mjs`, replace the non-RESTful routes by:

    ```javascript
    app.delete("/site/tasks/:taskId?", tasksSite.deleteTask);
    app.put("/site/tasks/:taskId?", tasksSite.updateTask);
    ```

### Client-Side Code

- All client-side Javascript code for the tasks are placed in:
    - `web/site/public/js/tasks.js`
- Then, this JS file must be included in the main `layout.hbs` file:

    ```html
    <!DOCTYPE html> 
    <html> 
        <head> 
            <title>Tasks Web Site</title>
            <link rel="stylesheet" href="/css/bootstrap.min.css">
            <script src="/js/tasks.js"></script>
        </head> 
        <body> 
            {{{body}}}
        </body> 
    </html>
    ```

### Client-Side Fetch

- Now, the client needs explicitly to request the server.
- Needs a function to make de requests and handle the responses. 
- The expected response is an HTML view.
    - `document.documentElement.innerHTML = htmlText`: replaces the HTML DOM element (in case of success or not).

```javascript
function fetchWebSite(uri, options, messages){

    fetch(uri, options)
        .then(response => {
            // Message in the alert window
            if (response.ok){
                alert(messages.ok);
            }
            else {
                alert(messages.error);
            }
            // Parser HTML text
            return response.text();
        })
        // Replaces HTML document with response
        .then(htmlText => document.documentElement.innerHTML = htmlText)
        .catch(err => {
            console.log("Fetch error:", err);
            alert(`Fetch error: ${err.message}`);
        });
}
```

### Updating a Task

- The new partial view for the update form:
    - Using a button to include the onclick event associated to the `handleClickUpdate` function.

```html
<section class="container p-2 bg-light shadow border">
    <h3> Update {{title}}: </h3>
    <form id="formUpdateTask" action="/site/tasks/{{id}}">

        {{> taskContentForm}}

        <button id="btn-update-task"
            class="btn btn-primary" 
            type="button" 
            form="formUpdateTask" 
            onclick="handleClickUpdate({{id}}, '{{title}}')"
        > Submit </button>
    </form>
</section>
```

- The following function is the client-side action for the click event.
    1. Confirmation: `confirm()` window to confirm the update action.
    2. Resource Targeting: Uses the `taskId` (for path) and the PUT method for RESTful updating.
    3. Data Serialization: Converts form inputs into a URL-encoded body for the server.
    4. Asynchronous Execution: Delegates the final network request and response handling to the `fetchWebSite` function. 

```javascript
function handleClickUpdate(taskId, taskTitle) {

    // Confirmation window
    if (! confirm(`Do you confirm updating ${taskTitle}?`)) return;

    // URI for the Web site server:
    const uriUpdate = `/site/tasks/${taskId}`;
    // const uriUpdate = form.getAttribute('action'); // get the form action URI

    // Get the update form
    const form = document.getElementById('formUpdateTask');
    const formDataTask = new FormData(form);
    // Prepare the body with form data
    const urlencoded = new URLSearchParams(formDataTask);

    const options = {
        method: 'PUT',
        body: urlencoded
    };

    // Convert the body to an object
    const urlencodedObj = Object.fromEntries(urlencoded);
    // Messages for the fetch function
    const messages = {
        ok: `Task '${taskTitle == urlencodedObj.title ? taskTitle : urlencodedObj.title}' was updated!`,
        error: `Task '${taskTitle}' was NOT updated!`
    }

    // Call the fetch web site
    fetchWebSite(uriUpdate, options, messages);
}
```

### Avoiding Re-trigger Operation in Redirect

- Redirect can re-trigger the same request operation.
    - Examples: 
        - A GET request is redirected with a GET request.
        - A DELETE request is redirected with a DELETE request.
- Solution 1:
    - Redirect with status 303.
    - Status `303 See Other`: refreshing the result page doesn't re-trigger the operation.
- Solution 2:
    - Use render function instead of redirect.
- Example available in: [Week15/example-redirect-operation/][example-redirect-operation] 

### Code: Web Site Tasks with Client-side JS

- Only for updating operation.
    - Delete operation was not implemented.
- Example available in: [Week15/example-tasks-v2.2.0/][example-tasks-v2.2.0] 


---
[example-tasks-v2.2.0]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week15/example-tasks-v2.2.0
[example-redirect-operation]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week15/example-redirect-operation

