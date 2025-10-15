# Introduction to the Web

> "The World Wide Web (WWW, or simply Web) is an information space in which the items of interest, referred to as resources, are identified by global identifiers called Uniform Resource Identifiers (URI)."
>
> Source: [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)

- *Directory tree model* is not good enough!
    - Need *hypertext* to link the resources.
- Web Application:
    - Most popular type of application on the Internet.
    - A computer network perspective:
        - Application Layer Protocol: HTTP.
        - Transport Protocol: TCP.

| Application           | Application Layer Protocol                                         | Underlying Transport Protocol |
|-----------------------|--------------------------------------------------------------------|-------------------------------|
| Electronic Mail        | SMTP [RFC 5321]                                                    | TCP                           |
| Remote Terminal Access | Telnet [RFC 854]                                                   | TCP                           |
| **Web**               | **HTTP [RFC 2616]**                                                | **TCP**                       |
| File Transfer         | FTP [RFC 959]                                                      | TCP                           |
| Streaming multimedia  | HTTP (for example, YouTube)                                        | TCP                           |
| TVoice over IP        | SIP [RFC 3261], RTP [RFC 3550] or proprietary (for example, Skype) | UDP or TCP                    |

## Brief History

- Tim Berners-Lee defines the WWW (World Wide Web) in 1990.
    - In 1989, he presented a proposal concerning the management of general information about accelerators and experiments at CERN. 
    - "I decided on 'World Wide Web' when writing the code in 1990."
    - https://www.w3.org/History/1989/proposal.html
- In 1991, the WWW (or Web) was published.
    - The HyperText Transfer Protocol (HTTP).
    - The HyperText Markup Language (HTML).
    - The first HTTP server running at CERN: CERN httpd.
    - The first Web browser: [WorldWideWeb](https://www.w3.org/People/Berners-Lee/WorldWideWeb.html).
- Next years, several browsers were developed, such as:
    - [ViolaWWW](https://en.wikipedia.org/wiki/ViolaWWW)(1992), for X Window System (Unix-based).
    - NCSA [Mosaic](https://www.ncsa.illinois.edu/research/project-highlights/ncsa-mosaic/) (1993), cross-platform.
        - For X Windows, MS Windows and Macintosh.
- In 1993, NCSA HTTPd server was developed.
- In 1994, [Netscape Navigator](https://en.wikipedia.org/wiki/Netscape_Navigator) was released based on Mosaic, also cross-platform.
    - Most popular browser of the 1990s.
    - In 1995, JavaScript was officially released (was standardized as ECMAScript in 1997).
- In 1994, Tim Berners-Lee founded the World Wide Web Consortium (W3C).
    - The main international standards organization for the WWW.
    - Maintains technical specifications for HTML, CSS, SVG, the Semantic Web stack, XML, and other technologies.
- In 1995, the [Internet Explorer](https://pt.wikipedia.org/wiki/Internet_Explorer_1) was released with Windows 95 OS.
- In 1995, Google released a web tool, the **Google search engine**.
- Other browser (*e.g.*, Firefox, Opera, Chrome) were created since then.
- Since 1995, more than 10,000 Web servers around the world!

## Web Architecture

- Originally, a client-server.
    - 2-Tier or 3-Tier layer.
    - Currently, an N-Tier layer architecture.
- Orthogonal (independent) concepts:
    - Identification: **resources** are identified with **URIs**.
        - Example: an URL of a web document.
    - Interaction: agents may use a **URI** to access the referenced **resource** with a protocol.
        - Example: HTTP.
    - Representation: **representation format** of a identified **resource**.
        - Example: HTML representation of a web document.

![Source: https://www.w3.org/TR/webarch/uri-res-rep.png](https://www.w3.org/TR/webarch/uri-res-rep.png)Source: https://www.w3.org/TR/webarch/uri-res-rep.png

## Resources

- A **resource** is defined by to be anything that has identity on the Web.
- Examples:
    - documents, files, menu items, machines, services, people, organizations, and concepts.

## URI

- Uniform Resource Identifier (URI) identifies a single resource.
- It is a character sequence with a **syntax scheme**.
- Relation 1:N:
    - A resource can have more than one URI.
        - URI aliases.
    - An URI identifies only one resource.
- [RFC 1630](https://datatracker.ietf.org/doc/html/rfc1630).
- Syntax (parts in brackets, `[` and `]`,  are optional):
    ```
    URI = scheme ":" ["//" authority] path ["?" query] ["#" fragment]
    ```
    - Where:
        ```
        authority = [userinfo "@"] host [":" port]
        ```
- Syntax diagram:
![Syntax Diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/URI_syntax_diagram.svg/1068px-URI_syntax_diagram.svg.png)

- Examples:
    ```
      foo://example.com:8042/over/there?name=ferret#nose
      \_/   \______________/\_________/ \_________/ \__/
       |           |            |            |        |
    scheme     authority       path        query   fragment
       |   _____________________|__
      / \ /                        \
      urn:example:animal:ferret:nose
    ```
- Details:
    - `userinfo`: an `username:password` (not used anymore for security reasons).
    - `path`: hierarchical path with segments separated by slash `/`.
    - `query`: is preceded by a question mark `?`, consisting of a **query string** of non-hierarchical data.
    - `fragment`: is preceded by a hash `#` that contains a fragment identifier providing direction to a secondary resource (*e.g.*, section).

### URI Schemes

- An URI scheme specifies the syntax/semantic of a URI.
    - An URI scheme name is typically a name before the colon (":").
- Examples of popular schemes:
    - http, https, ftp, mailto, file, data.
- Examples of URIs from various schemes:
    - `http://weather.example.com/`
    - `mailto:joe@example.org`
    - `ftp://example.org/aDirectory/aFile`
    - `file:///etc/fstab`
    - `news:comp.infosystems.www`
    - `tel:+1-816-555-1212`
    - `ldap://ldap.example.org/c=GB?objectClass?one`
    - `urn:isbn:0-486-27557-4`
- In `http://weather.example.com/`, the "http" part is a URI scheme name.
- The Internet Assigned Numbers Authority (IANA) maintains a registry of mappings between URI scheme names and scheme specifications.
    - All URI schemes: https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml
    - 'http' URI scheme is defined in [RFC2616](https://www.ietf.org/rfc/rfc2616.txt).
- Fragment identifiers: the string after '#'.
    - Identify a secondary resource by reference to a primary resource.
    - Example: `http://weather.example.com/oaxaca#weekend`
    - 'weekend' is the fragment identifier that identify the secondary resource.


### URL

- Uniform Resource Locators (URL).
- URL is a URI for locating resources over the Internet.
- [RFC 1738](https://datatracker.ietf.org/doc/html/rfc1738).
- Example for HTTP URL:
    ```
      http://example.com/somepath/?id=123456
      \__/  \__________/\_______/  \_______/
        |         |         |          |    
     scheme     host       path      query
    ```
- `host` gives the **locate** from the resource.
    - Domain Naming System (DNS) resolves the hostname to an IP.

### URN

- Uniform Resource Name (URN).
- URN is a URI that uses the `urn` scheme.
- URNs are intended to serve as persistent, location-independent, resource identifiers.
- IANA URN schemes: https://www.iana.org/assignments/urn-namespaces/urn-namespaces.xhtml
- Examples:
    - urn:isbn:0-486-27557-4
        - ISBN search: https://isbnsearch.org/
    - urn:uuid:6e8bc430-9c3a-11d9-9669-0800200c9a66

### URL: Query Strings

- The RFCs does not specify a format for a query string.
- A common format used in several HTTP applications is:
    - `key=value` separated by `&`
- **Example 1**: Google Search web application:
    ```url
    http://www.google.com/search?q=HTTP&lr=lang-pt
    ```
- Decomposing the URL:
    - `http`: HTTP scheme;
    - `www.google.com`: hostname;
    - `/search`: the service for the Google search application;
    - `q=HTTP&lr=lang-pt`: query string (defined by the application):
        - `q`: the Google query;
        - `lr`: ; language.
- **Example 2**: Nasa website search application:
    ```url
    http://www.nasa.gov/?search=black+hole&content_type=post&language=en
    ```
- Decomposing the URL:
    - `http`: HTTP scheme;
    - `www.nasa.gov`: hostname;
    - `/`: the service for the Nasa website;
    - `search=black+hole&content_type=post&language=en`: an Nasa-website query string:
        - `search`: the Nasa query;
        - `content_type`: type of document (`post` value is an article);
        - `language`: the language of the document.



## HTTP

- Hypertext Transport Protocol (HTTP) [[RFC 1945](https://datatracker.ietf.org/doc/html/rfc1945); [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616)].
    - Follows the **client-server** model.
    - **Stateless** connection.
- Based on **request-response** pattern.
    - Client (the user-agent) **requests** a document to the server.
    - Server returns a **response**.
- HTTP default port: 80
- HTTPS (HTTP for Secure) default port: 443

### HTTP Messages

![HTTP message Image](https://mdn.github.io/shared-assets/images/diagrams/http/messages/http-message-anatomy.svg)

### HTTP Request

- Start line syntax: `<method> <request-target> <protocol>`
    - **Method**: the request method, *e.g.* GET, POST, ...
    - **Request target**: URI request.
    - **Protocol**: HTTP version, *e.g.*, HTTP/1.1.
- Headers: list of header fields.
- Body: resource for the request (*e.g.*, for the POST method), if any.

#### Request Methods

| Method  | Description                                                                                                 |
|---------|-------------------------------------------------------------------------------------------------------------|
| GET     | Requests a representation of the specified resource.                                                        |
| HEAD    | Asks for a response identical to a GET request, but without a response body.                                |
| POST    | Submits an entity to the specified resource, often causing a change in state or side effects on the server. |
| PUT     | Replaces all current representations of the target resource with the request content.                       |
| DELETE  | Deletes the specified resource.                                                                             |
| CONNECT | Establishes a tunnel to the server identified by the target resource.                                       |
| OPTIONS | Requests permitted communication options for a given URL or server.                                         |
| TRACE   | Performs a message loop-back test along the path to the target resource.                                    |
| PATCH   | Applies partial modifications to the resource.                                                              |

#### Request URI

- **`*`**: means that the request does not apply to a particular resource.
    - *e.g.*, `OPTIONS * HTTP/1.1`
    - The above method indicates that the client wishes to request OPTIONS for the server as a whole.
- **abs_path**: most common way.
    - *e.g.* (`Host` header is necessary): 
    ```http
    GET /pub/WWW/TheProject.html HTTP/1.1
    Host: www.w3.org
    ```
- **absoluteURI**: required when the request is being made to a proxy.
    - *e.g.*, `GET http://www.w3.org/pub/WWW/TheProject.html HTTP/1.1`
- **authority**: used with CONNECT method.

### HTTP Response

- Start line contains: `<protocol> <status-code> <reason-phrase>`
    - **protocol**: HTTP version.
    - **status-code**: status code.
    - **reason-phrase**: status reason-phrase.
- Header: list of header fields.
- Body: resource for the response (*e.g.*, response for a GET), if any.

#### Status Code

- Indicates whether a specific HTTP request has been successfully completed. 
- Five classes:
    1. Informational responses (100 – 199)
        - *e.g.*, code `100 Continue` indicates the client to continue sending data (if the client asks the server to prepare to receive a PUT request, for example).
    2. Successful responses (200 – 299)
        - *e.g.*, code `200 Ok` indicates the request succeeded.
        - *e.g.*, code `201 Created` indicates that the request succeeded, and a new resource was created as a result (*e.g.*, for POST requests).
    3. Redirection messages (300 – 399)
        - *e.g.*, code `301 Moved Permanently` indicates that the requested resource has been permanently moved to the URL in the Location header.
        - *e.g.*, code `302 Found` indicates that the requested resource has temporarily moved to a new location.
    4. Client error responses (400 – 499)
        - *e.g.*, code `400 Bad Request` indicates a client request error.
        - *e.g.*, code `404 Not Found` indicates that the server cannot find the requested resource.
            - Example of arts for 404 error code: https://surfonthe.net/clever-404-error-pages/
        - *e.g.*, code `401 Unauthorized` indicates that the client has no credentials for the request resource.
        - *e.g.*, code `403 Forbidden` indicates that the client has valid credentials but does not have permissions for the request resource.
    5. Server error responses (500 – 599)
        - *e.g.*, code `500 Internal Server Error` indicates a generic error on the server side.
- See [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for a complete status code list.

### HTTP Headers

- **Message headers**:
    - Apply to both request and response messages and relate to the message itself rather than the entity body.
    - Examples:
        - `Cache-Control`: controls caching behavior in the client’s browser or intermediate caches (*e.g.*, validate);
        - `Connection`: related to the network connection. 
            - If the value sent is `keep-alive`, the connection is persistent and not closed;
        - `Date`: contains the date and time at which the message originated in GMT.
- **Request headers**:
    - Apply generally to the request message.
    - Examples:
        - `Host`: specifies the host and port number of the server.
        - `Authorization`: used to provide credentials that authenticate a user agent with a server, allowing access to protected resources;
        - `User-Agent`: identify the user agents.
        - Headers for content negotiation, including `Accept` (application), `Accept-Language` (language), and `Accept-Encoding` (encoding).
        - Headers for conditional requests, including `If-Match`, `If-None-Match`, and `If-Modified-Since`.
- **Response headers**:
    - Apply to the response message and not the entity body.
    - Examples:
        - `Allow`: lists the set of request methods supported by a resource (*e.g.*, in OPTIONS request).
        - `Server`: describes the software used by the origin server.
        - `Location`: indicates the URL to redirect a page to.
        - `ETag`: entity tag.
        - `Last-Modified`: contains a date and time when the origin server believes the resource was last modified.
        - `Accept-Ranges`: allow clients to request part or several parts of a resource.
- **Representation headers**:
    - Apply generally to the request or response entity body (content).
    - Examples:
        - `Content-Type`: indicate the original media type (*e.g.*, `application/json;charset=UTF-8`).
        - `Content-Length`: indicates the size, in bytes, of the message body.
        - `Content-Location`: indicates an alternate location for the returned data.
        - `Content-Encoding`: lists the encodings and the order in which they have been applied to a resource (*e.g.*, `gzip`).
- **Custom proprietary headers**:
    -  Custom proprietary headers have historically been used with an X- prefix, but this convention was deprecated in 2012.
    - Still, many websites and API use these headers.
- **Request header example** (from the Chrome Browser):
    ```http
    GET /hypertext/WWW/TheProject.html HTTP/1.1
    Host: info.cern.ch
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
    Accept-Encoding: gzip, deflate
    Accept-Language: pt-BR,pt;q=0.9,en-US;q=0.8,en;q=0.7
    Cache-Control: no-cache
    Connection: keep-alive
    Pragma: no-cache
    Upgrade-Insecure-Requests: 1
    User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36

    ```
- **Response header example**:
    ```http
    HTTP/1.1 200 OK
    Date: Fri, 10 Oct 2025 16:36:41 GMT
    Server: Apache
    Last-Modified: Thu, 03 Dec 1992 08:37:20 GMT
    ETag: "8a9-291e721905000"
    Accept-Ranges: bytes
    Content-Length: 2217
    Connection: close
    Content-Type: text/html 

    ```

### HTTP Versions

- HTTP/1.0 [RFC 1945](https://datatracker.ietf.org/doc/html/rfc1945)
    - Allowed only one request to be outstanding at a time on a given TCP connection.
- HTTP/1.1 [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616)
    - Persistent protocol with pipeline: multiple requests along the same TCP connection without waiting for a response to each.
- HTTP/2 [RFC 9113](https://datatracker.ietf.org/doc/html/rfc9113)
    - Multiplexing, binary message framing, allows prioritization of requests.
- HTTP/3 [RFC 9114](https://datatracker.ietf.org/doc/html/rfc9114)
    - Introduction of the QUIC protocol.

## Testing HTTP Requests

- Example tools:
    - VScode extension: **Rest Client** from Huachao Mao.
        - Installation guide: in extensions, search for **Rest Client** and install the tool on VScode.
        - https://marketplace.visualstudio.com/items?itemName=humao.rest-client
    - Postman:
        - https://www.postman.com/downloads/
        - Also as add-on in Edge Browser ([Postman Interceptor](https://microsoftedge.microsoft.com/addons/detail/postman-interceptor/nbjbemmokmdpdokpnbfpdfbikmhgilmc)).
    - Restman extension for Chrome:
        - https://chromewebstore.google.com/detail/restman
- View response:
    - Inspect mode in the browser, tab *Network*.

## Request Examples with Fetch

- HTTP GET: [Week06/fetch-http-examples/test-http-get-fetch.mjs][test-http-get-fetch]
- HTTP POST: [Week06/fetch-http-examples/test-http-post-fetch.mjs][test-http-post-fetch]
- HTTP requests for the Football API: [Week06/fetch-http-examples/test-api-football.mjs][test-api-football]

## Request Examples with Rest Client

- Rest Client is an VSCode extension.
- General request samples: [Week06/rest-client-examples/requests-samples.http][request-samples]
- Football API request samples: [Week06/rest-client-examples/resquests-footballAPI.http][resquests-footballAPI]
- Some examples of Status code: [Week06/rest-client-examples/request-status-code.http][request-status-code]

### Installing Key Token for an API

- Create the file `.vscode/settings.json` in the main project directory with the content:
    ```json
    {
        "rest-client.environmentVariables": {
            "sandbox": {
                "KEY": "your token key goes here"
            }
        }
    }
    ```
- `KEY` is the environment variable name (you can choose any name).
    - Use this env. variable in the headers of an HTTP request using the API, such as:
        ```http
        GET http://api.football-data.org/v4/matches
        X-Auth-Token: {{ KEY }}
        ```
- Avoiding pushing the KEY value in a GitHub repository:
    - Create the file `.vscode/.gitignore` with the content:
        ```text
        settings.json
        ```

---

[test-http-get-fetch]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/fetch-http-examples/test-http-get-fetch.mjs
[test-http-post-fetch]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/fetch-http-examples/test-http-post-fetch.mjs
[test-api-football]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/fetch-http-examples/test-api-football.mjs
[request-samples]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/rest-client-examples/request-samples.http
[resquests-footballAPI]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/rest-client-examples/resquests-footballAPI.http
[request-status-code]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC34D/blob/main/Week06/rest-client-examples/request-status-code.http