# HTML and CSS Overview

- HTML: *HyperText Markup Language*.
- **Markup** language for **hypertext** documents.
    - **Markup**: content annotations used to change its properties.
        - _e.g._, font type, background color, font size.
    - **Hypertext**: text that contains references to other texts, images, sounds, ...
- Allows creating documents containing:
    - Text.
    - Special formatting.
    - Images.
    - Tables.
    - Videos.
    - Sounds.
    - References to other documents.
    - ...

## Document Structure

- A document is formed by a hierarchy tree of **elements**.
- Terms of a tree hierarchical structure:
    - Root Node: the topmost node in the structure, with no parent.
    - Parent Node: a node that has one or more child nodes connected to it.
    - Child Node: a node that is connected to a parent node.
    - Leaf Node: a node at the end of a branch that has no children.
    - Edges: the lines connecting the nodes, representing the relationships between them. 
- At the highest level of abstraction, an HTML document contains two elements:
    - `head`: 
        - Metadata.
        - Settings.
        - General definitions.
    - `body`:
        - The actual content.


    ```html
    <!DOCTYPE html>
    <html>
        <head>
            ...
        </head>

        <body>
            ...
        </body>
    </html>
    ```

- Each node in the hierarchy corresponds to an element.
    - An element is wrapped by a _tag_, with a start and (optionally, in some cases) an end.
    - Example: `<tagName> child </tagName>`.
- Elements are nested, creating a hierarchy.

    ```html
    <!DOCTYPE html>
    <html>
        <head>
        </head>

        <body>
            <h1>An HTML tutorial</h1>

            <p>This <i>web</i> document presents some...</p>
        </body>
    </html>
    ```

- Example of HTML-document hierarchy:

![HTML Hierarchy image.](images/HTMLHierarchy.svg)


### Tags Applicable to `head`

| Tag Name   | Purpose                                            |
| ---------- | -------------------------------------------------- |
| `script`   | Loads or defines a script executed on the page     |
| `title`    | Defines a title for the page                       |
| `style`    | Defines styles applied to the page elements        |
| `meta`     | Defines metadata about the page                    |
| `link`     | Loads an external resource into the page (e.g., CSS) |

### Typical Formatting Tags

| Tag Name             | Purpose                                                    |
| -------------------- | ---------------------------------------------------------- |
| `h1`, `h2`, ..., `h6`| Define headings (e.g., for sections)                       |
| `i`, `b`, `s`, `u`   | Italic, bold, strikethrough, underline                     |
| `p`                  | Defines a paragraph                                        |
| `table`              | Defines a table                                            |
| `th`                 | Defines a header row in a table                            |
| `tr`                 | Defines a normal table row                                 |
| `td`                 | Defines a cell in a table row                              |
| `br`                 | Line break                                                 |
| `span`               | Defines a text fragment (e.g., for special formatting)     |
| `a`                  | Creates a hyperlink to another document                    |
| `ul`, `ol`           | Create lists of items (unordered or ordered)               |
| `li`                 | Creates an item in a list.                                 |


```html
<!DOCTYPE html>
<html>
    <head>
    </head>
    <body>
        <h1>Title</h1>
        <h2>Section</h2>
        A <b>table</b>:<br>
        <table>
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
            <tr><td><a href="otherPage.html">val 3</a></td><td>val 4</td></tr>
        </table>
        <ul><li>1st item</li><li>2nd item</li></ul>
    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample1.html][html-sample1]


### Multimedia Element Tags

| Tag Name | Purpose         |
| -------- | --------------- |
| `img`    | Insert image    |
| `video`  | Insert video    |
| `audio`  | Insert audio    |


```html
<!DOCTYPE html>
<html>
    <head>
    </head>
    <body>
        <img src="test.svg"></img>
    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample2.html][html-sample2]

### Tag Attributes

- Several tags receive parameters through their **attributes**.
- Attributes are of the form `attributeName="value"` and appear after the tag name.
    - Example: `<img src="test.svg">`
    - The `src` attribute defines the path of the image to be displayed.
- Each tag has its standardized possible attributes.

| Attribute Name | Purpose                                    | Some tags it applies to         |
| -------------- | ------------------------------------------ | ------------------------------- |
| `src`          | Path to the resource associated with element| `img`, `audio`, `video`, `script` |
| `id`           | Defines the element identifier             | Many                            |
| `class`        | Associates element with a class            | Many                            |
| `style`        | Changes style characteristics of the element| Many                           |
| `width`        | Sets the width of the element              | Many                            |
| `height`       | Sets the height of the element             | Many                            |

::::

### Tag Attributes (Example)

```html
<!DOCTYPE html>
<html>
    <head>
    </head>
    <body>
        <table class="tableType" id="tab1" width="50px">
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
            <tr><td>val 3</td><td>val 4</td></tr>
        </table>

        <table class="tableType" id="tab2" style="width: 150px">
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
            <tr><td>val 3</td><td>val 4</td></tr>
        </table>

    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample3.html][html-sample3]


### The `div` Tag

- A `div` is an element that groups other elements.
    - Creates a **division** in the document containing a part of the content.
- Very useful for logically organizing the document.
- In certain situations, it also allows applying style rules to several elements at once.
    - To the child elements of the `div`.

```html
<!DOCTYPE html>
<html>
    <head>
    </head>
    <body>
        <div style="color: red; border: 1px solid;">
            <p>First paragraph</p>
            <p>Second paragraph</p>
        </div>
    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample4.html][html-sample4]


### Buttons

- A button is useful to create interaction with the user and trigger events.
- Tag `input` with `type="button"`:

    ```html
        <input type="button" value="Click here">

    ```

- Tag `button`:

    ```html
        <button type="button">Click here!</button>
    ```

- Any HTML element (*e.g.*, a button) has attribute to handle events, such as click, page loading, ...
- Example of the attribute `onclick` in a `button`:
    - Allows to define an action to the button for the click event.
    - The action is a Javascript code.
    ```html
    <button type="button" onclick='console.log("Console message!");'>
        Generate a console.log()
    </button>
    ```

- Example available at: [Week11/html-samples/Sample8.html][html-sample8]

### Forms

- An **HTML form** is used to obtain user inputs.
- Created with the `form` tag.
- Can contain elements such as buttons, text inputs, checkboxes, radio buttons, ...
    - Created with the `input` tag, varying the `type` attribute.
    - Examples:

    | `type`     | Purpose                | Example                                           |
    | ---------- | ---------------------- | ------------------------------------------------- |
    | `button`   | Creates a button       | `<input type="button" value="Click here!">`     |
    | `text`     | Creates a text box     | `<input type="text">`                            |
    | `password` | Creates a password box | `<input type="password">`                        |
    | `checkbox` | Creates a checkbox     | `<input type="checkbox" value="option1">`       |


- In most cases, an `input` can/should have an associated `label`.
    - Associates text with the `input`.
- Example:

    ```html
    <!DOCTYPE html>
    <html>
        <head>
        </head>
        <body>
            <form>
                <label for="nameId">Name:</label>
                <input type="text" name="name" id="nameId"><br><br>
                <label for="surnameId">Surname:</label>
                <input type="text" name="surname" id="surnameId"><br><br>
                <input type="radio" name="country" id="country1Id" value="Angola">
                <label for="country1Id">Born in Angola</label><br>
                <input type="radio" name="country" id="country2Id" value="Brazil">
                <label for="country2Id">Born in Brazil</label><br>
                <input type="radio" name="country" id="country3Id" value="Portugal">
                <label for="country3Id">Born in Portugal</label><br>
                <input type="radio" name="country" id="otherId" value="other">
                <label for="otherId">Other</label>
            </form> 
        </body>
    </html>

    ```

- Example available at: [Week11/html-samples/Sample5.html][html-sample5]

- See more examples at the [W3Schools documentation](https://www.w3schools.com/html/html_form_input_types.asp).

### Form Attributes

- Some relevant form attributes:
    - `action`: the URL that processes the form submission.
    - `name`: the name of the form. 
        - Can not be an empty string.
    - `method`: HTTP method, GET or POST.

### Form Elements

- The HTML `<form>` element can contain one or more of the following form elements:
    - `<input>`: defines an input element.
    - `<label>`: defines a label for an `<input>` element.
    - `<textarea>`: defines a multiline input field (a text area).
    - `<select>`: defines a dropdown list.
    - `<option>`: defines an option that can be selected (inside a `<select>`).
    - `<optgroup>`: defines a group of related options in a dropdown list.
    - `<button>`: defines a button.
    - `<fieldset>`: used to group related data in a form.
    - `<legend>`: defines a caption for the `<fieldset>` element.
    - `<datalist>`: specifies a list of predefined options for an `<input>` element.
    - `<output>`: represents the result of a calculation (such as one performed by a script).

- See examples at: https://www.w3schools.com/html/html_form_elements.asp

### Form Submission

- Form information is usually submitted to some HTTP object.
    - A backend software responsible for processing it.
- In HTML, this is done in two parts:
    1. Filling in the `action` attribute of the `form` element.
    2. Including a button.

```html
<!DOCTYPE html>
<html>
    <head>
    </head>
    <body>
        <form action="/" method="POST">
        <label for="nameId">Name:</label>
        <input type="text" name="name" id="nameId"><br><br>
        <label for="surnameId">Surname:</label>
        <input type="text" name="surname" id="surnameId"><br><br>
        <input type="radio" name="country" id="country1Id" value="Angola">
        <label for="country1Id">Born in Angola</label><br>
        <input type="radio" name="country" id="country2Id" value="Brazil">
        <label for="country2Id">Born in Brazil</label><br>
        <input type="radio" name="country" id="country3Id" value="Portugal">
        <label for="country3Id">Born in Portugal</label><br>
        <input type="radio" name="country" id="otherId" value="other">
        <label for="otherId">Other</label><br>
        <input type="submit" value="Send">
        </form> 
    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample6.html][html-sample6]

#### Form Method: POST

- In POST, the message goes in the body with the `Content_type` *URL-encoded*:
    - `application/x-www-form-urlencoded`
- The message is in the format `key=value` separated by `&` and depends on the type of input in the form:
    - key: value of the "name" field;
    - value: value of the "value" field or input value (*e.g.*, value of the text box).
    - Example: `name="Ana"&surname="Silva"`
- For sensitive data, this is the recommended method.

#### Form Method: GET

- Sends request without HTTP body.
    - Form content goes in the URL, also in *URL-encoded* format.

- Example:

```html
<form action="/greeting" method="GET">
    <div>
        <label for="sayId">What greeting do you want to say?</label>
        <input name="say" id="sayId" value="Hi" >
    </div>
    <div>
        <label for="toId">Who do you want to say it to?</label>
        <input name="to" id="toId" value="Mom" >
    </div>
    <div>
        <input type="submit" value="Send my greetings">
    </div>
</form>
```

- Example of result in the URL: 
    ```url
    http://localhost:7200/greeting?say=Hi&to=Mom
    ```

#### Simple Server with Forms

- Sending an HTML form (for `Sample9.html` example):
    ```javascript
    function formGreeting(req, res){
        const path = new URL('../html-samples/Sample9.html', import.meta.url);
        res.sendFile(path.pathname);
    }
    ```
    - Notes:
        - `import.meta` is an global object with module metadata.
        - `import.meta.url` contains the module complete path.
        - A `URL` object represents a path given a relative path and the module path.
        - The `pathname` property of a `URL` object returns the complete path.

- Middleware for URL-encoded parser:
    ```javascript
    app.use(express.urlencoded());
    ```

- Endpoints:
    ```javascript
    app.get("/greeting-form", formGreeting);
    app.get("/greeting", greeting);
    app.post("/greeting", greeting);
    ```

- Callback for the path `/greeting`:
    ```javascript
    function greeting(req, res){
        let src;
        if (req.method == "GET") {
            src = req.query;
        }
        else { // POST
            src = req.body;
        }
        res.send(Object.values(src).join(" "));
    }
    ```

- This server code is available at: [Week11/test-server][test-server]



## HTML Semantic Elements

- A semantic element clearly describes its meaning to both the browser and the developer.

- Examples of non-semantic elements: 
    - `<div>` and `<span>`
    - Say nothing about their content.

- Examples of semantic elements:
    - `<form>` and `<table>`
    - Clearly define their content.

- In HTML, there are some semantic elements that can be used to define different parts of a web document:

    - `<header>`: specifies the introductory content of a document.
    - `<footer>`: specifies the footer content of a document.
    - `<main>`: specifies the main content of a document.
    - `<section>`: defines a section of a document.
    - `<article>`: groups article text.
    - `<aside>`: defines some aside content (like a sidebar).
    - `<nav>`: defines a set of navigation *links* (e.g., a menu).
    - `<figcaption>`: defines a caption for a `<figure>` element.
    - `<figure>`: defines an environment for inserting a figure or illustration.
    - `<details>`: specifies additional details that the user can open and close on demand.
    - `<summary>`: used with the `<details>` element to specify a visible title for the details.
    - `<mark>`: defines text that should be marked or highlighted.
    - `<time>`: defines a date/time.

![Image with semantic elements of a Web page.](https://www.w3schools.com/html/img_sem_elements.gif)

## CSS: _Cascading Style Sheets_

- Language used to apply styles to HTML elements.
- Allows changing **several** properties:
    - Color, font, spacing, background, ...
- Can be used in three ways:
    1. Directly in the element's `style` attribute.
        - Example: `<p style="color: blue;">Some text</p>`.
    2. As content of a `style` tag (usually in the `head`).
    3. As a separate file loaded through the `link` tag in the `head`.

- **Note**:
    - The last two ways allow applying the same style to multiple instances of a tag at once.

### Properties and Values

- The syntax to change a style aspect of an element is simple.
    - Uses the notation `property-name: value;`
- Each HTML element has default properties.
- Each property accepts values of certain types.
- Examples:

| Property Name | Purpose                                   | Example                 |
| ------------- | ----------------------------------------- | ----------------------- |
| `width`       | Width of the element                      | `width: 70px;`          |
| `height`      | Height of the element                     | `height: 50px;`         |
| `color`       | Color (of the element or font)            | `color: green;`         |
| `font-size`   | Font size                                 | `font-size: 12px;`      |
| `border`      | Color, type, and thickness of the border  | `border: 1px red solid` |

### Selectors

- When used in a separate file or inside a `<style>`, we must indicate which element(s) we are referring to.
    - Done through **selectors**.
- In these contexts, CSS code takes the following general form:

    ```css
    selector [, selector2, ...][:pseudo-class] {
    property: value;
    [property: value;
    ...]
    }

    selector [, selector2, ...][:pseudo-class] {
    property: value;
    [property: value;
    ...]
    }

    /* We can have any number of blocks like the above. */
    ```

- Selectors specify elements to which the rules of a block apply.

#### Selectors: Format

- In a simplified way, elements can be selected by:
    1. Their **id** (**specific element**); or
    2. Their **type** (**all elements of that type**); or
    3. Their **class** (**all elements of a class**).
- It is also possible to combine these criteria.

| Selector      | Description                                                    |
| ------------- | -------------------------------------------------------------- |
| p             | Selects **all** `<p>` elements in the document                 |
| #myElement    | Selects the element with **id** `myElement`                    |
| .myClass      | Selects **all** elements of the class `myClass`                |
| p.myClass     | Selects **all** `<p>` elements of the class `myClass`          |

#### CSS: An Example

```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            table {color: blue;}
            table, td, th {
                border: 1px solid; 
                border-collapse: collapse;
            }
            .specialTable {color: red;}
            #tab3 {color: green;}
        </style>
    </head>
    <body>
        <table id="tab1">
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
        </table>

        <table class="specialTable" id="tab2">
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
        </table>

        <table class="specialTable" id="tab3">
            <tr><th>Col 1</th><th>Col 2</th></tr>
            <tr><td><s>val 1</s></td><td><u>val 2</u></td></tr>
        </table>
    </body>
</html>
```

- Example available at: [Week11/html-samples/Sample7.html][html-sample7]

#### Hierarchy-Based Selectors

- Fourth way to select elements:
    - Position in the document hierarchy.
    - Relationships with other elements.
    - Examples of relationships:
        - "Select `p` elements that are children of `div` elements."
        - "Select `p` elements that are declared after `div` elements."
        - "Select `p` elements that have no children."
         
- Some examples:

| Selector         | Description                                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| `div` > `p`      | Selects `<p>` elements that are direct children of `<div>` elements         |
| `div` `p`        | Selects `<p>` elements that are descendants (direct or not) of `<div>`      |
| `div` + `p`      | Selects `<p>` elements declared immediately after `<div>` elements          |
| `div` ~ `p`      | Selects `<p>` elements declared after `<div>` elements                      |
| `p`:empty        | Selects `<p>` elements that have no children.                               |

#### Other Useful Selectors

- The range of available selectors is quite large. 
- Other examples:

| Selector              | Description                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------- |
| `p[title]`            | Selects `<p>` elements that have the `title` attribute defined                           |
| `p[title="test"]`    | Selects `<p>` elements whose `title` attribute has value "test"                        |
| `*`                   | Selects **all** elements in the document                                                |
| `p:not(.myClass)`     | Selects `<p>` elements that are not of the class `myClass`                              |
| `input:checked`       | Selects `input` elements that are checked (e.g., checkboxes)                            |

#### Loading CSS from an External File

- In general, improves organization.
- Loading is done in the `head` section:

```html
<!DOCTYPE html>
<html>
    <head>
        <link href="path/to/file.css" rel="stylesheet" type="text/css">
    </head>
    <body>
        ...
    </body>
</html>            
```

## Bootstrap

- Bootstrap is a free front-end framework for faster and easier web design development.
- Bootstrap includes HTML and CSS design templates for typography, forms, buttons, tables, navigation, modals, images, carousels, and many others.
- It is a framework for creating responsive and mobile-first websites.
- Bootstrap 5 is the latest version of Bootstrap.

### Usage

- Include Bootstrap CSS and JS in the HTML page header element.
    - You can download or use a CDN link.
- You must first specify the **viewport** page to use **responsive** features.
- Bootstrap uses the **class** and **id** properties of elements to define features.
    - See the [documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/) or [W3C tutorials](https://www.w3schools.com/bootstrap5/index.php).
- Simple example:
    ```html
    <!DOCTYPE html>
    <head>
        <title>Bootstrap Example</title>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
    </head>
    <body>

    <section class="container">
        <h1>My First Bootstrap Page</h1>
        <p>This part is inside a .container class.</p>
        <p>The .container class provides a responsive fixed width container.</p>
    </section>

    </body>
    </html>
    ```
- Another example available at [Week11/html-samples/semantic-Bootstrap.html][semantic-Bootstrap].

---
[base]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/
[html-sample1]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample1.html
[html-sample2]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample2.html
[html-sample3]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample3.html
[html-sample4]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample4.html
[html-sample5]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample5.html
[html-sample6]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample6.html
[html-sample7]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample7.html
[html-sample8]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample8.html
[html-sample9]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/Sample9.html
[semantic-Bootstrap]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/html-samples/semantic-Bootstrap.html
[test-server]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week11/test-server