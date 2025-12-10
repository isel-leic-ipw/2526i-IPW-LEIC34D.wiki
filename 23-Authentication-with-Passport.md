# Authentication and Passport Middleware

## Authentication

- Most of web application needs a **authentication method**.
    - Verify a user's identity (credentials) before granting access.
- There are some credential methods available:
    - password;
    - biometric;
    - delegate to a authentication server (*e.g.*, OpenId Connect);
    - ...
- But how to maintain an **authenticated session** with the User-agent (*e.g.*, Browser) to avoid give credentials in each HTTP requests?
    - Remember: HTTP is **stateless**.
- A **Session** associates an user with a series of requests and responses.
    - That is, maintain state.

### Web Cookies

- **Web Cookie** is a very common way to implement a **authenticated session** with a Browser.
- **Definition**: [**Web cookies**](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) are small data used for web site server and client browser to maintain some state between transactions.
    - Server application **set cookies** with web Browser.
    - Web Browser sends these cookies back in every request.
- Cookies are placed in the **HTTP headers**.
    - Setting a cookie: server sends `Set-Cookie` header in the response to the Browser.
        - https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
    - A cookie is a key-value string: `name=value`.
        ```http
        HTTP/2.0 200 OK
        Content-Type: text/html
        Set-Cookie: yummy_cookie=chocolate
        Set-Cookie: tasty_cookie=strawberry Max-Age=2592000

        ```

    - Next, the Browser sends all requests including the cookies:
        ```http
        GET /sample_page.html HTTP/2.0
        Host: www.example.org
        Cookie: yummy_cookie=chocolate; tasty_cookie=strawberry

        ```
- Cookie has some attributes, such as:
    - `Max-Age`: Indicates the number of seconds until the cookie expires. 
        - A zero or negative number will expire the cookie immediately.
    - `domain`: defines the host to which the cookie will be sent.
    - ...
- To clear a cookie in a Browser, set the cookie with `Max-Age=0`.

### Session with Cookies

- A **Session** is established for a user by setting **Web cookies** in the browser.
    - **Session ID**: the session identification.
        - Typically, a session ID is a random number or string.
        - Also with an authentication tag, for security reasons.
    - **Session User Information**: a set of user data.
        - Minimal information to identify a user, such as an user ID.

![Cookie basic example.](https://developer.mozilla.org/shared-assets/images/diagrams/http/cookies/cookie-basic-example.png)

- Example of a session object in Node.js (with session ID cookie `'79bd7503-6c49-4415-acc4-706b40df7543'`):
    ```javascript
    {
        '79bd7503-6c49-4415-acc4-706b40df7543': {
            userId: 2,
            expires: "1765030560446"
        }
    }
    ```

### Main Authentication Operations

- **Login**: user provide his/her credentials and application authenticates the user, creating a session.
    - A login HTML form can be used for this process.
```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant DB as User Database

    UA->>EA: 1. GET /login
    EA-->>UA: 2. HTTP 200 Ok (Send Login Form)
    UA->>EA: 3. POST /login (submit credentials)
    EA->>DB: 4. Validate User Credentials
    alt User Credentials Valid
        DB-->>EA: 5. Validation Successful
        EA->>EA: 6. Create Session (Generate sessionID)
        EA-->>UA: 7. HTTP 200 Ok (Set-Cookie: sessionID=...)
    else User Credentials Invalid
        DB-->>EA: 5. Validation Failed
        EA-->>UA: 6. HTTP 401 Unauthorized
    end
```

- **Logout**: user leaves the session.

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    
    UA->>EA: 1. POST /logout (Includes Cookie: sessionID=...)
    EA->>EA: 2. Destroy/Invalidate Server Session
    EA-->>UA: 3. HTTP 200 Ok (Set-Cookie: sessionID=..., Max-Age=0)

    UA->>UA: (Browser expires/deletes session cookie)
```

- **Protected area**: protected web site resource.
    - User must be authenticated with a session.

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant PR as Protected Resource

    Note right of UA: The browser has the sessionID cookie set <br> in a previously completed login process.

    Note right of EA: /dashboard is the protected path

    UA->>EA: 1. GET /dashboard (Includes Cookie: sessionID=...)
    EA->>EA: 2. Look up sessionID in Session store
    alt Session Valid or Active
        EA->>PR: 3. Request Protected Data
        PR-->>EA: 4. Return Data
        EA-->>UA: 5. HTTP 200 Ok (Resource Data)
    else Session Invalid or Expired
        EA-->>UA: 3. HTTP 401 Unauthorized (Redirect to Login)
    end
```

- **Register**: create an user with an authentication method (*e.g.*, password).
    - A register HTML form can be use for this process.
    - Login

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant DB as User Database

    UA->>EA: 1. GET /register
    EA-->>UA: 2. HTTP 200 Ok (Send Register Form)
    UA->>EA: 2. POST /register (Credentials)
    EA->>DB: 3. Create User
    alt User Creation Valid
        DB-->>EA: 4. Creation Successful
        EA-->>UA: 5. HTTP 200 Ok (Redirect /login)
    else User Creation Invalid
        DB-->>EA: 4. Creation Failed (User already exists)
        EA-->>UA: 5. HTTP 400 Bad Request 
    end
```

### Example with Cookies

- Example of Cookie sessions available at: [Week14/session-cookies-example/][session-cookies-example]
    - This implementation does not use HBS views solely for the sake of simplicity in demonstrations.
    - Use HBS to render the views (*e.g.*, home view, dashboard view, forms views).

#### Setting a Cookie Session

- Express provides a function to **set cookies** in the Response object.
    ```javascript
    res.cookie(name, value [, options])
    ```
    - `name`: the name of the cookie.
    - `value`: the value of the cookie.
    - `options` (optional): an object that contains the cookie attributes.
        - Note: in Express, `MaxAge` corresponds to `Max-Age` cookie attribute and the format is in milliseconds.
- Setting a cookie:
    ```javascript
    const sessionId = randomUUID();
    res.cookie('sessionId', sessionId, {maxAge: 60 * 60 * 1000}); // 1h
    // 1h = 60 * 60 * 1000 ms
    ```
- Storing the session:
    ```javascript
    const expiryTime = Date.now() + 60 * 60 * 1000;
    activeSessions[sessionId] = { userId: user.id, expires: expiryTime };
    ```
- For this example, an active session is identified by the session cookie (`sessionId`).
    - The stored session information is the user ID and the expiry time.
    - The expiry time is used to validate 

#### Getting the Cookie Session
- Needs a middleware to parser the request header.
    - [Middleware cookie-parser](https://expressjs.com/en/resources/middleware/cookie-parser.html).
    - Installation: `npm install cookie-parser`.
    - The middleware parser the cookies request in `req.cookies`.
- Getting the session ID:
    ```javascript
    // Get the cookie sessionId
    const sessionId = req.cookies['sessionId'];
    ```
- Validating a session by the session ID:
    ```javascript
    function isAuthenticated(sessionId) {

        // Check if the session is active
        if (sessionId && sessionId in activeSessions) {

            const sessionData = activeSessions[sessionId];
            
            // Check for expiration
            if (sessionData.expires > Date.now()) {

                // Get user information in the database (in memory)
                const user = USERS.find(user => sessionData.userId === user.id);

                // Attach the user information to the request for later use
                if (user) {
                    req.user = {
                        username: user.name,
                        token: user.token
                    }
                }

                // User is authenticated and session is valid
                return true;

            } else {

                // If expired, clear the session from storage
                delete activeSessions[sessionId];

            }
        }

        return false;    
    } 
    ```

## Module Passport

- **Passport** is authentication middleware for Node.js.
    - Implements all cookie-session good practices.
    - Does not handle cookies directly.
    - Exposes functions for authentication such as `login` and `logout`.
- Passport authenticates an user and can be associate to a **web session**.
    - An Express session (`express-session` module), for an Express Node.js server.
- Installing the `passport` module:
    ```bash
    npm install passport
    ```
- See the [Passport documentation](https://www.passportjs.org/concepts/authentication/).

### Express Session

- The module `express-session` settings object for the session ID cookie. 
- Installation:
    ```bash
    npm install express-session
    ```
- Supporting sessions in the requests:
    ```javascript
    import session from 'express-session';

    const sessionHandler = session({
        secret: 'a-secret',
        resave: false,
        saveUninitialized: false,
        cookie: {maxAge: 60 * 60 * 10000} // 1h
    });

    const app = express();

    app.use(sessionHandler);
    ```
- Configuration notes:
    - `secret`: for security reasons.
    - `resave`: forces the session to be saved back to the session store, even if the session was never modified during the request.
    - `saveUninitialized`: forces a session that is "uninitialized" to be saved to the store.
    - Cookie properties, such as `max-age`, can be configured here.
- Example of a cookie session:
    - To see this value, import `cookie-parser` module and use its middleware in Express.
    ```javascript
    req.cookies: {
        'connect.sid': 's:6GwaGa39CWXl2TAjMPbDbQqQV93L-8Zk.pv/Qvdfnm3H73xfSLvGnj0TzJPDGJ87NGOAuXx7yhWs'
    }
    ```
- Example of a Session object with passport:
    ```javascript
    req.session: Session {
            cookie: {
                path: '/',
                _expires: 2025-12-04T22:16:48.683Z,
                originalMaxAge: 36000000,
                httpOnly: true
            },
            passport: { user: 2 }
        }
    ```

### Passport with Sessions

- `passport.session()` is  a **middleware** to add passport to the session and alter the request object related to the user.
- This middleware **hides the implementation details of a session**.
- The `passport` uses **serialization** and **deserialization** to manage user sessions.
    - Keeps the session store lightweight while ensuring the full user data is available on every subsequent request.
    - The application implements this functions according its requirements.

#### 1. Serialization (`passport.serializeUser`)

- **Serialization** is the process of deciding **what piece of information** from the full user object should be stored in the session after a user successfully logs in.

- Example where only the user ID is stored in the session:
    ```javascript
    passport.serializeUser((userInfo, done) => { 
        done(null, userInfo.id); 
    });
    ```
    - The function receives the **full user object (`userInfo`)** retrieved after a successful authentication (login).
    - `done(null, userInfo.id)` instructs Passport to store only the **`id`** of the user in the session.
    - The session object will contain the user ID, typically saved as `req.session.passport.user = id`.

#### 2. Deserialization (`passport.deserializeUser`)

- **Deserialization** is the process of retrieving the minimal identifier from the session (*e.g.*, the user id).
    - This identified is used to fetch the **full user data** from the user database for every request.
    - A **subset of user data object** is attached to the request.
- Security Note: **filter sensitive data** like passwords before attaching the object to the request.
- Example corresponding the serialization example:
    ```javascript
    passport.deserializeUser((userId, done) => {
        // Find the user in the database in memory (the array USERS) 
        const user = USERS.find(user => userId === user.id);
        const userInfo = {
            name: user.name,
            // token: user.token // if necessary
        }
        done(null, userInfo); 
    });
    ```

    - The function receives the **user ID (`userId`)** that was stored in the session during serialization.
    - It uses this ID to **find the full user record** (*e.g.*, from a database or a simple array in memory like `USERS`).
    - It creates a **safe subset (`userInfo`)** of the user data, excluding sensitive fields (like passwords).
    - `done(null, userInfo)` attached the `userInfo` object to the request in **`req.user`**.


### Authentication: Login

- Passport middleware exposes a `login()` function on request object that can be used to establish a login session.
- Arguments:
    - an user object to be serialized;
    - a function to be executed when the login is completed.
- Example:
    ```javascript
    req.login(user, loginAction);

    function loginAction(err) {
		if (err) return next(err);
	
		console.log('>> login ok for', req.user);
		return res.redirect('/');
	}
    ```

#### Flow
1. **Login form**: User goes to resource with the view for the login form:
    ```javascript
    // GET /login
    app.get('/login', loginHome);

    function sendLoginForm(req, res){
        // If user is already authenticated, go to home
        if (req.isAuthenticated())
            return res.redirect('/');        
        return res.render('form-login-view');
    }
    ```

2. **Submit login**: user submits the form giving the credentials (username and password):
    ```javascript
    // POST /login
    app.post('/login', login);

    function login(req, res, next){

        const username = req.body.username; 
        const password = req.body.password;

        const user = USERS.find(user => username === user.name);

        if (isValidUser(user, username, password)) {
            return req.login(user, loginAction);
        } 
        else {
            // TODO: implement a view error (or an error message in the login page)
            return res.status(401).send('<p>Invalid user/password</p> <br> <a href="/"> Go back </a>');
        }

        // Function to validate the credentials
        function isValidUser(user, username, password) {
            return user && user.name === username && user.password === password;
        }

        // Action related to the req.login()
        function loginAction(err) {
            if (err) return next(err);
            return res.redirect('/');
        }	
    }
    ```

### Protected Resources

- Create an **authentication middleware** using the passport function `req.isAuthenticated()` to verify the session.
    - Automatically, this function verifies if the cookie session is associated to an active session.
    ```javascript
    function authenticate(req, res, next){
        if (req.isAuthenticated()){
            next();
            return ;
        }
        
        // In this case, the user is not authenticated
        // TODO: implement a error view
        res.status(401);
        res.send('Unauthorized access. Please log in. (<a href="/">Home</a>)');
    }
    ```
- Protected resource must to call the authentication middleware first.
    ```javascript
    app.get('/dashboard', authenticate, showDashboard);
    ```

### Logout

- Resource to be associated to a button or link for logging out:
    ```javascript
    app.post('/logout', logout);
    ```
- Function: redirect to home `'/'`.
    ```javascript
    function logout (req, res) {
        return req.logout(function (){
            return res.redirect('/');
        });
    }
    ```

### Register Flow

#### Flow

1. **Form register**: shows the user register form (GET method).
    ```javascript
    app.get('/register', sendRegisterForm);

    function sendRegisterForm(req, res){
        return res.render('register-form-view');
    }
    ```
2. **Submit register**: creates an user based on the form data (POST method) and automatically logs in.
    ```javascript
    app.post('/register', register);

    function register(req, res, next) {

        // Get the body
        const username = req.body.username;
        const password = req.body.password;

        // Find the user by username
        if (USERS.find(user => user.name === username)){
            // TODO: implement a view error (or an error message in the login page) 
            res.status(400);
            return res.send(username + ' already exists!');
        }

        // Create and store the user
        const user = new User(username, password);
	    USERS.push(user);

        // Login automatically with the new user
        return req.login(user, loginAction);

        function loginAction(err) {
            if (err) return next(err);
            return res.redirect('/');
        }
    }
    ```

---
[session-cookies-example]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week14/session-cookies-example
[passport-auth-example]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week14/passport-auth-example