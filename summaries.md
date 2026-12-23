**Lessons:**
* _08-09-2026_ - [Lesson 01 - APQ intro; Web Architecture Overview; Technologies](#lesson-01)
* _09-09-2026_ - [Lesson 02 - Javascript Type System](#lesson-02)
* _15-09-2026_ - [Lesson 03 - Javascript Functions; Arrays;](#lesson-03)
* _16-09-2026_ - [Lesson 04 - Higher-order Functions](#lesson-04)
* _22-09-2026_ - [Lesson 05 - ESM; Sync versus Async;](#lesson-05)
* _23-09-2026_ - Lesson 06 - Lab03 
* _29-09-2026_ - Lesson 07 - Lab04 + Assignment 01
* _30-09-2026_ - [Lesson 08 - package; npm;](#lesson-08)
* _06-10-2026_ - [Lesson 09 - Promise.all](#lesson-09)
* _07-10-2026_ - Lesson 10 - Assignment 01 - Q&A and progress review
* _13-10-2026_ - Lesson 11 - Assignment 01 - Q&A and progress review
* _14-10-2026_ - [Lesson 12 - async/await; Concurrent vs Sequential Execution;](#lesson-12)
* _20-10-2026_ - [Lesson 13 - HTTP; Express;](#lesson-13)
* _21-10-2026_ - [Lesson 14 - Express; Routing; Argument Parser;](#lesson-14)
* _27-10-2026_ - [Lesson 15 - Design of an HTTP API;](#lesson-15)
* _28-10-2026_ - [Lesson 16 - Backend Organisation: api, services, data](#lesson-16)
* _03-11-2026_ - Lesson 17 - Labs Q&A and progress review
* _04-11-2026_ - [Lesson 18 - Shopping List API: Error Handling and User Authentication](#lesson-18)
* _11-10-2026_ - Lesson 19 - Assignment 02 - Q&A and progress review
* _12-11-2026_ - [Lesson 20 - Dependency Injection](#lesson-20)
* _17-10-2026_ - Lesson 21 - Assignment 02 - Q&A and progress review
* _18-11-2026_ - [Lesson 22 - HTML; CSS; Bootstrap;](#lesson-22)
* _24-11-2026_ - Lesson 23 - Assignment 02 - Q&A and progress review
* _25-11-2026_ - [Lesson 24 - Server-Side Rendering with Handlebars; Forms; Post/Redirect/Get](#lesson-24);
* _01-12-2026_ - Lesson 25 - Holiday
* _02-12-2026_ - [Lesson 26 - Elasticsearch; Assignment 03 - Q&A and progress review](#lesson-26)
* _08-12-2026_ - Lesson 27 - Holiday
* _09-12-2026_ - [Lesson 28 - Accessing Elasticsearch from JavaScript; Assignment 03 - Q&A and progress review](#lesson-28)
* _15-12-2026_ - [Lesson 29 - HTTP Cookies; Set-Cookie and Cookie headers; Max-Age; HttpOnly and SameSite; Lab15](#lesson-29)
* _16-12-2026_ - [Lesson 30 - Authentication; Token in Cookie; OTP; Client-side JavaScript; DOM and fetch](#lesson-30)

***

## <a name="lesson-01">Lesson 01 - APW intro; Web Architecture Overview; Technologies</a>

* Introduction to the Web Programming and Architecture (APW) course
* Assessment rules
* Overview of Web architecture: Client, Server, and the HTTP protocol.
* **Technologies:**
  * **Client:** HTML, CSS, JavaScript
  * **Protocol:** HTTP
  * **Server:** There are several programmable technology options available, using most programming languages, **including JavaScript**.
* **Historical evolution of JavaScript**:
  * from its inception in 1995, initially as a *scripting* language for the **browser**,
  * to its execution in the **Node.js** environment.

## <a name="lesson-02">Lesson 02 - Javascript Type System</a>

* Analysis of the characteristics of the JavaScript programming language, such as **dynamic**, **untyped**, and **interpreted**.
* **Dynamic** — Properties can be added and removed at runtime:
  * `obj.new_prop` — add a property that does not exist.
  * `delete obj.prop` — remove an existing property.
* **Development environment:**
  * Strict mode: `"use strict"`
  * Editor, e.g., Visual Studio Code
* **Scopes:**
  * `let` and `const` — variables that **cannot be accessed outside the block**
    in which they were declared. They are also subject to the *Temporal Dead
    Zone (TDZ)*.
  * `var` — function-scoped variable. **Not recommended** for use.
* **ECMAScript type system:** `Object` and **Primitives** (all types that are not `Object`).
* **Primitive types:** `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* `typeof` and `instanceof` operators: 
  * `typeof` - returns a string describing the type of a value.
  * `instanceof` -  checks whether an object is of a particular type.
* **Object literal:** `{ prop1: value1, prop: value2, … }`
* **Properties** are members of an object that store values.
  * A property that stores a function is called a **method**.
* Property accessors provide access to an object's properties:
  * dot notation e.g. `obj.propName`
  * bracket notation e.g. `obj["propName"]`

## <a name="lesson-03">Lesson 03 - Javascript Functions; Arrays;</a>

* **Functions** are **first-class objects** — functions have many of the same capabilities as other JavaScript objects:
  * They can be assigned to variables.
  * They can be passed as arguments.
  * They can have properties defined by the programmer (fields or methods).
* **Functions** have an additional capability compared with ordinary objects: they can be **invoked**.
* **Object introspection in JavaScript:**
  * Enumerating an object's property names — `for (let key in objRef)`
  * Accessing a **property** whose name is given by an expression — `obj[exp]`
  * Calling a method whose name is given by an expression — `obj[exp]()`
* **Arrays — Basics:**
  * Array literal e.g. `[10, 20, 30]`
  * May contain values of **different types**: `let values = [10, "hello", true, null]`
  * `numbers.push(40)` — adds an element to the end.
  * `numbers.unshift(5)` — adds an element to the beginning.
  * `numbers.pop()` — removes the last element.
  * `numbers.shift()` — removes the first element.
  * Iterating over an array: `for (let value of numbers) { ... }`

## <a name="lesson-04">Lesson 04 - Higher-order Functions</a>

* Functions can be created using **function expressions/declarations** or **arrow functions** (aka lambdas):
  * named function declaration, e.g. `function foo() {}`
  * anonymous function expression, e.g. `function () {}`
  * **arrow function**, e.g. `() => {}` (often anonymous)
* A function has a `name` property that represents its name.
* An **anonymous function does not necessarily have `name === ""`**. 
  * JavaScript can infer its name from the context, e.g. `const foo = function () {}` usually gives the function the name `"foo"`.
* The **variable that refers to a function** is separate from the function's `name` property. 
* The same function can be referenced by multiple variables without changing its `name`.
***
* Regular functions have access to `this` and `arguments`
* **arrow functions do not have their own `this` or `arguments`**;
  * they inherit them from the surrounding lexical scope.
* `arguments` is an **array-like object**, not an `Array`. 
  * It has indexed elements and a `length` property, but does not have standard `Array` methods such as `map()`, `filter()`, etc.
* The number of **arguments** passed to a function does not have to match the number of declared **parameters**.
* Ways to call a regular function:
  * As a function, e.g. `foo()` → `this` is `undefined` in **strict mode**; in non-strict mode it is usually the global object.
  * As an object method, e.g. `target.methodName()` → `this` refers to `target`.
  * Using `call()` or `apply()`


## <a name="lesson-05">Lesson 05 - ESM; Sync versus Async;</a>

* **Module** - Distributable and reusable software unit.
* **ECMAScript Modules (ESM)** - Standard JavaScript module system based on `export` and `import`.
* `export` - Makes variables, functions, or classes available to other modules. e.g. `export function sum(a, b) { return a + b; }`
* `import` - Imports exported values from another module. e.g. `import { sum } from './math.js';`
***
* Distinction between **synchronous** and **asynchronous** call models.
* **Synchronous** - The caller waits for an operation to complete before continuing. e.g. `const data = fs.readFileSync('file.txt', 'utf8');`
* **Asynchronous** - The caller can continue executing while the operation is being completed. e.g. `fs.readFile('file.txt', 'utf8', cb);`
* **Idiomatic Node.js callback convention** - `(err, data) => void`
* Characteristics of the Node.js *callback* model:
  * Signature: `(err, data) => void`
  * The *callback* is typically the last argument passed to an asynchronous function.
  * Error-first idiom: `if (err) return cb(err);`
  * On success: `cb(null, data);`
***
* Other ways of working with asynchronous calls (covered in the Concurrent Programming course):
  * *Promises*
  * `async`/`await`
* Implementation of an asynchronous callback-based API. Examples:
  * `function countCharsAsync(file, cb) { ... }`
  * `function printCountCharsAsync(folder, path, cb) { ... }`
***
* **Promise** - An object representing the eventual success or failure of an asynchronous operation.
* JavaScript `Promise`:
  * Three possible states: *Pending*, *Fulfilled* (success), or *Rejected* (failure).
  * Registering callbacks: `promise.then(onFulfilled)` and `promise.catch(onRejected)`.
  * `then()` and `catch()` return new `Promise` objects, enabling chaining.
* **Promise chaining** - The result returned by*
* New implementation of `countChars` with `printCountChars` with promises.

## <a name="lesson-08">Lesson 08 - package; npm;</a>

- `package.json`
- `npm init`
- `npm install <pkg> --save` — downloads the `<pkg>` module and updates `package.json`
- Local `node_modules` repository — add it to `.gitignore`
- `npm install` — downloads the libraries specified in `package.json`
- Example with `chalk` dependency

## <a name="lesson-09">Lesson 09 - Promise.all</a>

* Promises:
  * You cannot block while waiting for results.
  * You cannot change a promise.
* _Tell, don't ask_ — You cannot get the value of a promise; instead, tell the promise what to do next.
* [Continuation-passing_style](https://en.wikipedia.org/wiki/Continuation-passing_style)
* Chaining continuations;
  * e.g. `fetch(uri).then(resp => resp.text()).then(body => body.length)`
* Exercise:
  * `fetchAndSum(...urls)` - fetches multiple URLs and returns a promise for the sum of their body lengths.
```js
function fetchAndSum(...urls) {
  const bodies = urls
    .map((a) => fetch(a))
    .map((p) => p.then((resp) => resp.text()));

  // Assuming urls contains at least one element
  let prev = bodies[0].then((b) => b.length);
  for (let i = 1; i < bodies.length; i++) {
    const curr = bodies[i];
    prev = prev.then((size) => curr.then((body) => size + body.length));
  }
  return prev;
}
```
* Combining two promises by chaining their result:
  * e.g. `prev.then((size) => curr.then((body) => size + body.length));`
* `Promise.all()`:
  * takes an iterable of promises as input and returns a **single Promise**.
  * the returned promise fulfills **when all** of the input's promises fulfill.
  * it rejects if any of the input's promises rejects, with this first rejection reason.
* Alternative to the previous promise-chaining combination:

```js
Promise.all(bodies).then((arr) => {
  return arr.reduce((prev, curr) => prev + curr.length, 0)
});
```

## <a name="lesson-12">Lesson 12 - async/await; Concurrent vs Sequential Execution;</a>

- **Promises and `async/await`**: two approaches to handling asynchronous operations in JavaScript.
  - `.then()` → chains continuations to process the results of promises.
  - `async` → declares an asynchronous function that **always returns a Promise**.
  - `await` → obtains the fulfilled value of a Promise, **without blocking the program**.
- Implementation of `fetchBodySize` using both `.then()` chaining and `async/await`.
---
- **Creating a Promise using the `Promise` constructor**:
  - `new Promise((resolve, reject) => { ... })` → creates a new Promise, initially in the **pending** state.
  - The constructor receives an executor callback with two functions:
    - `resolve(value)` → fulfills the Promise with a result.
    - `reject(reason)` → rejects the Promise with an error.
  - The Promise remains **pending** until it is settled.
  - Example: accumulating asynchronous results and calling `resolve(sum)` when all responses have been received.
- **`fetchAndSum` example**: fetch multiple URIs and calculate the sum of the response body sizes.
  - Implementation using Promises, `.then()` continuations, and the `Promise` constructor.
  - Accumulation of results as responses arrive, **regardless of their completion order**.
- **Sequential vs Concurrent Execution**:
  - Using `await` inside a `for...of` loop → **sequential execution**, where each request starts only after the previous one completes.
  - Starting all requests before awaiting their results → **concurrent execution**.
  - `async/await` simplifies asynchronous code but **does NOT automatically guarantee concurrency**.
- Concurrent implementation of `fetchAndSum` using `async/await`:
  - Start all requests and collect their Promises in an array.
  - Iterate over the Promises using `await` to accumulate their results.
  - Preserve concurrency while benefiting from the readability of `async/await`.

## <a name="lesson-13">Lesson 13 - HTTP; Express;</a>

[Architecture of the World Wide Web](https://www.w3.org/TR/webarch/)
* **URI (Uniform Resource Identifier)**:
  - **Unambiguously** identifies a particular **resource**.
  - General format: `scheme:[//authority]path[?query][#fragment]`.
  - Scheme examples: `http://` → HTTP protocol.
* **HTTP Request**:
    ```http
    METHOD URI HTTP/VERSION
    Header-Name: Header-Value

    <Optional Request Body>
    ```
* Request methods:
  - `GET` → retrieve a resource.
  - `POST` → submit data for processing.
  - `PUT` → create or replace a resource.
  - `DELETE` → delete a resource.
* **HTTP Response**:
    ```http
    HTTP/VERSION STATUS-CODE REASON-PHRASE
    Header-Name: Header-Value

    <Optional Response Body>
    ```
* **Headers** - provide additional information about the request or response
* The **request body** is **optional** and depends on the method and request.
* The **response body** contains the representation of the resource or other
  returned data, when applicable.
* Status code → indicates the result of processing the request:
  * **1xx Informational** – the request was received, and processing is
    continuing.
  * **2xx Successful** – the request was successfully received, understood, and
    accepted.
  * **3xx Redirection** – further action is needed to complete the request.
  * **4xx Client Error** – the request contains invalid syntax or cannot be
    fulfilled.
  * **5xx Server Error** – the server failed to fulfill a valid request.
***
* Basic Node.js HTTP Server
  - `import http from "node:http";` — imports Node.js’s built-in HTTP module for
    an HTTP server.
  - `const server = http.createServer((req, res) => { /* Handling logic */ });`
  - `server.listen(3000);` — starts the server and listens for incoming
    connections on port `3000`.
  - `res.setHeader(name, value)` — sets an HTTP response header.
  - `res.write(chunk)` — sends a chunk of the response body.
  - `res.end([data])` — optionally sends a final chunk and signals that the
    response is complete.
- **Common HTTP headers:** `Host`, `Content-Type`, `Content-Length`.
- **Internet Media Types (MIME types)** 
  - define the format of the data exchanged over HTTP.
  - Examples: `text/html`, `image/png`, and `application/json` 
  - see RFC 2046 for the general media type framework
***
* Express - on top of Node.js’s built-in HTTP server simplifies **routing**,
  **middleware**, **request/response** handling, and **error handling**.
- Handler — a function that processes an HTTP request and produces a response.
- Middleware — a function that runs during the request–response cycle,
  potentially inspecting or modifying the request/response, executing logic, and
  passing control to the next middleware or handler.
- Middleware — e.g. `app.use(express.json())`

## <a name="lesson-14">Lesson 14 - Express; Routing; Argument Parser;</a>

* _Routing_ : `app.METHOD(PATH, HANDLER)`
  * `app` is an instance of express.
   * `METHOD` is an HTTP request method, in lowercase.
   * `PATH` is a path on the server.
   * `HANDLER` is the function executed when the route is matched.
* `HANDLER` - handling function - `function(req, resp, next)`
* Middleware:
  * `app.use(PATH, HANDLER)` - for any method.
  * `app.use(HANDLER)      ` - for any method and any path.
* _route parameters_ - `/path/:param1/`
* `req.params` - route parameters specified in path
* `req.query` - query string parameters
* `resp.send()` -- includes call to `end()` and `content-type` as HTML
* `resp.json()` -- serializes (`JSON.stringify`) to  JSON and `content-type` as JSON.

## <a name="lesson-15">Lesson 15 - Design of an HTTP API</a>

* **Reason about resources** — identify the resources exposed by the API (e.g.,
  `courses`, `students`, `enrollments`).
* **Resources ≠ Representations**:
  * **resource** is an abstract entity; 
  * **representation** is a description of its state in a particular format
(e.g., JSON, HTML).
* **One resource, multiple representations** — a resource may have
  representations in different media types, negotiated using HTTP headers such
  as `Accept`.
* **Map resources to URI paths**
  * use URIs to identify resources (e.g.,   `/courses/42`).
  * a URI identifies a resource;
  * it does not necessarily identify a specific representation.
* **Map operations to HTTP methods** — use methods according to their
  standardized semantics:
  * `GET` — retrieve a representation.
  * `POST` — submit data for processing or create a resource within a
    collection.
  * `PUT` — create or replace the state of a resource at a known URI.
  * `DELETE` — delete a resource.
* **Avoid verbs in paths when possible** — if a path contains an action (e.g.,
  `/createCourse`), consider whether an HTTP method already expresses that
  operation (e.g., `POST /courses`).
  * verbs are not forbidden in paths; 
  * some   operations do not map naturally to standard HTTP methods.
* **Prefer plural collection names** — use `/courses` rather than `/course` for
  a collection. This is a common convention, not an HTTP requirement.
  * **Consistency** is more important than singular versus plural.
* **Use resource nesting in URI paths when appropriate** — express **containment**
  or meaningful relationships by placing related resources in context (e.g.,
  `/courses/42/students`). 
  * Avoid excessive nesting.
  * Path structure does not imply class inheritance or automatically establish a
  formal parent–child relationship between resources.

## <a name="lesson-16">Lesson 16 - Backend Organisation: api, services, data</a>

* **OpenAPI**
  - A standard, language-independent description of an HTTP API.
  - Describes paths, HTTP methods, parameters, request bodies, responses, and data schemas.
  - Allows API documentation and tools to be generated from an API description.
* Translate the `shopping-list-api` routes into an **OpenAPI specification**.
* Create a **skeleton for an Express app**.
* Use `swagger-ui-express` to serve interactive API documentation and test API endpoints through Swagger UI.
* **Organising `shopping-list-api`:**
  - DB → **data** → **services** → **api** → 🌐
  - **data** — manages data persistence, with different implementations for different formats or storage systems (e.g., in-memory, SQL).
  - **services** — implements domain logic, independent of the API or UI, promoting:
    1. **Reusability**
    2. **Testability**
  - **api**:
    - Parses HTTP requests and invokes the appropriate services.
    - Translates service results into HTTP responses, including status codes, headers, and response bodies.
* Because **data** may involve asynchronous I/O operations, all layers above it must support a **Promises-based API**.

## <a name="lesson-18">Lesson 18 - Shopping List API: Error Handling and User Authentication</a>

* **HTTP Input Validation** — Validating request parameters at the API layer:
  - Checking for a required body: `if (!req.body) return res.status(400).json({message: "..." })`.
  - Type validation: `typeof name !== "string"`.
  - Number validation: `isNaN(quantity)`.
  - Checking for missing required route parameters: `req.params.listId`.
  - Returning **400 Bad Request** for input validation failures.
* **Error Handling Strategy — Mapping Domain Errors to HTTP Status Codes**:
  - Domain layer (`services`) throws structured error objects with a `code`
    property: `{ code: N, message: "..." }`.
  - API layer catches errors using `.catch(err => { ... })` and maps domain
    error codes to HTTP status codes:
    - **404 Not Found** (`code: 1`) — resource does not exist (e.g., list not
      found).
    - **400 Bad Request** (`code: 2`) — invalid domain state (e.g., quantity ≤
      0).
    - **401 Unauthorized** (`code: 4`) — user lacks authorization (e.g., list
      owned by another user).
    - **500 Internal Server Error** (default) — unhandled or unexpected errors.
  - Domain validations in `createListItem`:
    - Verify that the list exists: `if (list === undefined) throw { code: 1, ...}`.
    - Verify that quantity is greater than zero: `if (quantity <= 0) throw {code: 2, ... }`.
    - Verify user ownership: `if (list.userId != user.userId) throw { code: 4,... }`.
* **User Authentication with Bearer Scheme**:
  - HTTP **Authorization** header format: `Authorization: Bearer <token>`.
  - Authentication middleware checks:
    1. Header exists: `if (!req.headers.authorization) return
       res.status(401)...`.
    2. Scheme is Bearer: `req.headers.authorization.indexOf("Bearer") >= 0`.
    3. Token is valid: extract the token and verify it against registered users.
  - **WWW-Authenticate** response header: `res.header("WWW-Authenticate",
    "Bearer")` — indicates that Bearer authentication is required.
  - Returning **401 Unauthorized** when authentication fails or the token is
    invalid.
  - Token extraction: `const arr = req.headers.authorization.split("Bearer ");
    const token = arr[1];`.
* **User Authorization**:
  - Associating resources (lists) with users through the `userId` property.
  - Authentication middleware sets `req.user` after successful authentication,
    making user information available to route handlers.
  - Service layer checks resource ownership before modifying resources: `if
    (list.userId != user.userId) throw { code: 4, ... }`.
  - Preventing users from modifying resources they do not own.
  - Users stored with `name`, `token`, and `userId` properties.
  - `getUserByToken(token)` → retrieves a user by token.
* **Middleware Ordering in Express**:
  - Authentication middleware is applied after unprotected routes (e.g., `GET
    /lists`) using `app.use()`.
  - All routes defined after the middleware inherit its authentication
    requirements.
  - Routes defined before the middleware remain unprotected.
* **`.http` Files for API Testing**:
  - VSCode REST Client extension allows testing HTTP endpoints directly from
    `.http` files.
  - Test cases cover valid requests, input validation failures, and domain logic
    errors.
  - Examples include missing parameters, type mismatches, invalid domain states,
    and authorization checks.

## <a name="lesson-20">Lesson 20 - Dependency Injection</a>

* **Dependency Injection (DI)**:
  - A technique for providing a component with its dependencies instead of having them hard-coded inside its source code.
* Application dependency structure:
```
index ──→ api ──→ services ──┬──→ data-mem
                             │
                             └──→ unsplash-api.js
```
* **Unit Testing and External Dependencies**:
  - Unit tests are required for non-HTTP modules, particularly the **Domain** and **Services** layers.
  - Unit tests should NOT depend on external services (e.g., RAWG, Unsplash, or other APIs), because:
    - External services may impose rate limits.
    - External services may be unavailable or experience downtime.
    - etc
* **Fakes and Mocks**:
  - A **Fake** or **Mock** provides an alternative implementation of an external dependency for testing purposes.
  - `unsplash-fake.js` provides the same interface/functions as `unsplash-api.js`, allowing services to be tested without making real HTTP requests.
* `services` → `unsplash-api.js` → performs HTTP requests to the Unsplash API.
* `services` → `unsplash-fake.js` → provides the same interface/functions as the real implementation, but uses fake behavior.
* **Replacing Dependencies Without Changing Source Code**:
* **Avoid** hard-coding the dependency on a particular implementation inside the services:
  - `import { getImageUri } from "./unsplash-api.js";`
  - `import { getImageUri } from "./unsplash-fake.js";`
* **Goal**: use the appropriate implementation depending on the execution context, **without manually modifying** the services source code.
***
* **Dependency Injection with `createServices(getImageUri)`**:
* `createServices(getImageUri)` → a factory function that creates and returns the services object.
* `getImageUri` → an injected dependency responsible for obtaining an image URI for a given product.
* The dependency is provided as a function parameter rather than being hard-coded or imported directly inside the services module.
* Dependency validation:
  - `if (!getImageUri) throw Error(...)` → ensures that an implementation of `getImageUri` is provided.
  - Prevents creating the services object without the required dependency.
* The returned services object exposes the application operations:
  - `getUserByToken`
  - `getLists`, `getListItems`
  - `createList`, `updateList`, `deleteList`
  - `createListItem`, `deleteListItem`, `toggleListItemStatus`
- **Different implementations can be injected without changing the services source code**:
  - Running the application → **inject the real** implementation (`unsplash-api.js`).
  - Running unit tests → **inject the fake** implementation (`unsplash-fake.js`).

## <a name="lesson-22">Lesson 22 - HTML; CSS; Bootstrap;</a>

- **HTML (HyperText Markup Language)**
- Defines the **structure and content** of a web document.
- HTML elements and text nodes form a **document tree** (DOM structure).
- **Elements, tags and attributes**:
  - Tags define the beginning and end of HTML elements.
  - Attributes provide additional information about elements.
- Basic HTML document structure:
  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <meta charset="utf-8">
    </head>
    <body>
      <!-- Document content -->
    </body>
  </html>
  ```
- **Text nodes** → represent the text content inside HTML elements.
- **Semantic elements** → describe the meaning and purpose of their content, e.g. `<caption>`, `<thead>`, and `<nav>`.
- `<div>` and `<span>` → generic containers without specific semantic meaning.
- **Block elements** → start on a new line and typically occupy the available width.
- **Inline elements** → flow within the surrounding text without starting a new line.
- **Void elements** → cannot contain child elements or text nodes and do not require closing tags, e.g. `<img>`, `<br>`, and `<hr>`.
***
- **CSS (Cascading Style Sheets)**
- Defines the **presentation and styling** of HTML content.
- CSS rules consist of:
  - **Selector** → identifies the HTML elements to style.
  - **Properties and values** → define the styles to apply.
- CSS syntax:
  ```css
  selector {
    property: value;
  }
  ```
- **Types of CSS styles**:
  - Inline styles → defined directly in an HTML element using the `style` attribute.
  - Internal styles → defined inside a `<style>` element in the HTML document.
  - External styles → defined in separate `.css` files and included using `<link>`.
- **CSS Box Model**:
  - `content` → the actual content of the element.
  - `padding` → space between the content and the border.
  - `border` → surrounds the padding and content.
  - `margin` → space outside the border.
***
- **Bootstrap**
- A front-end framework providing ready-made CSS classes for styling HTML elements.
- Provides predefined styles, spacing utilities, and responsive layouts.
- Included using a stylesheet reference:
  ```html
  <link href="bootstrap.min.css" rel="stylesheet">
  ```
- Supports **responsive, mobile-first front-end web development**.

## <a name="lesson-24">Lesson 24 - Server-Side Rendering with Handlebars; Forms; Post/Redirect/Get;</a>

* **Server-Side Rendering (SSR)**:
  - HTML is generated on the server and sent to the browser.
  - Handlebars expressions are evaluated in Node.js, not in the browser.
* **Handlebars** — a templating engine that generates HTML from templates and a JavaScript object called the **context**.
  - `{{title}}` — accesses the `title` property of the current context.
  - `{{product.name}}` — accesses the `name` property of the object stored in the `product` property of the current context.
* **Compile a template**:
  - `const renderFunc = Handlebars.compile(template)` — compiles a `template` into a rendering function.
  - `renderFunc(context)` — generates HTML using the supplied `context`.
* **Configure Handlebars in Express** using `express-handlebars`:
  - `app.engine('hbs', engine({...}))` — registers Handlebars as the template engine.
  - `res.render('home', context)` — renders `views/home.hbs` using the supplied context and sends the resulting HTML response.
* **Layouts and views**:
  - **Layout** — defines the common HTML structure shared by multiple pages (e.g., `views/layouts/main.hbs`).
  - **View** — defines the page-specific content (e.g., `views/home.hbs`).
  - `{{{body}}}` — marks where the rendered view is inserted into the layout.
* **Handlebars block helpers**:
  - `{{#if value}} ... {{else}} ... {{/if}}` — conditionally renders content depending on whether a value is truthy.
  - `{{#each items}} ... {{/each}}` — iterates over an array. Inside the block, `this` refers to the current item, and its properties can be accessed directly (e.g., `{{name}}`).
* **HTML forms**:
  - `app.use(express.urlencoded({ extended: false }))` — middleware that parses URL-encoded request bodies.
  - `req.body` — contains the submitted form fields.
  - Form `action` specifies the destination path;
  - Form `method` specifies the HTTP method;
  - e.g. `method="post"` submits the form using HTTP POST.
  - `res.redirect('/')` — redirects the client to another URL after processing the form (Post/Redirect/Get pattern).
* [Post/Redirect/Get](https://en.wikipedia.org/wiki/Post/Redirect/Get)
  - **Post/Redirect/Get (PRG)** — a design pattern for handling form submissions:
    1. **POST** — the browser submits the form data to the server.
    2. **Redirect** — the server processes the submission and responds with a redirect (e.g., `res.redirect('/')`).
    3. **GET** — the browser follows the redirect and requests the resulting page.
  - PRG prevents a page refresh from directly resubmitting the original POST request, reducing accidental duplicate form submissions. It does not, by itself, guarantee that duplicate operations cannot occur.
* **Static assets**:
  - `app.use(express.static('public'))` — serves static files from the `public` directory.
  - Example: `<link rel="stylesheet" href="/style.css">` includes a CSS file served from `public/style.css`.

## <a name="lesson-26">Lesson 26 - Elasticsearch</a>

* **ElasticSearch**: 
  - Resources are JSON documents
  - _schema-free_ + RESTful + NoSQL
  - Stores and indexes JSON documents  via HTTP:
* RESTFull API: HTTP based + Resources by URI
  * HTTP GET - returns a resource
  * HTTP PUT - updates a resource identified by given URI
  * HTTP POST - inserts a new resources and generates a new URI
  * HTTP DELETE - removes a resource
* URI = `<elastic host>:<port>/index/type/<_id>`
* URI e.g. `localhost:9200/tasks/_doc_/t01`
* Use cases:
   * `curl http://localhost:9200/_cat           ` -- info about the _cluster_
   * `curl http://localhost:9200/tasks          ` -- details about a particular _index_, e.g. `tasks`
   * `curl http://localhost:9200/tasks/_search  ` -- listing documents of an _index_, e.g. `tasks`
   * `curl http://localhost:9200/tasks/_doc_/t01` -- details of a document with `_id` = `t01` and `type` = `_doc`
* Manipulate: 
   * `curl -X PUT http://localhost:9200/tasks             ` -- Creates an index e.g. `tasks`
   * `curl -X DELETE http://localhost:9200/tasks/_doc_/t01` -- Removes the document with `_id` = `t01`
   * `curl -X POST` versus `PUT` to create or update a document, e.g. `task1.json`:

## <a name="lesson-28">Lesson 28 - Accessing Elasticsearch from JavaScript</a>

- JavaScript can access Elasticsearch through its HTTP API using `fetch()`.
- A search request can be sent to the `_search` endpoint of an index.
- `fetch()` returns a `Response` object:
  - Use `response.json()` to parse the response body into a JavaScript object.
- The Elasticsearch search response contains metadata and the search results:
  - `hits.hits` is an array containing the matching documents.
  - Each result's `_source` property contains the original document.
  - Other properties, such as `_id`, `_index` and `_score`, provide metadata about the result.
- Access a document's data through `data.hits.hits[i]._source`. 
- Check whether the array is empty before accessing a result.
- Always check `response.ok` to detect HTTP errors, since `fetch()` does not reject its Promise for HTTP error status codes.
- Elasticsearch supports searching an index through the `_search` endpoint using HTTP GET.
- Example:
  ```http
  GET http://localhost:9200/tasks/_search?q=description:Monsanto
  ```
- Breakdown:
  - `localhost:9200`: Elasticsearch server address.
  - `tasks`: index to search.
  - `_search`: search endpoint.
  - `q=description:Monsanto`: query-string parameter that searches for documents matching `Monsanto` in the `description` field.
- Elasticsearch returns a JSON response containing the matching documents in `hits.hits`.
- Each matching document's original data is available in its `_source` property.

## <a name="lesson-29">Lesson 29 - HTTP Cookies; Set-Cookie and Cookie headers; Max-Age; HttpOnly and SameSite; Lab15</a>

* **HTTP is stateless**: each request is independent, so the server does not know which user preferences were chosen in previous requests.
* **Cookie**: a small `name=value` pair that the server asks the browser to store, and that the browser sends back on the following requests.
  - `Set-Cookie: theme=dark; Path=/` → **response** header, the server asks the browser to store the cookie.
  - `Cookie: theme=dark; visits=3` → **request** header, added automatically by the browser.
* Attributes (e.g. `Path`, `Max-Age`) are instructions to the browser. The server **only** receives `name=value` pairs, NEVER the attributes.
* `Path=/` → the cookie is sent with every request whose path starts with `/`.
* **Lab15**: Express application that remembers the theme of each user (`light`, `dark` or `mix`), storing nothing on the server.
  - Cookies handled directly through HTTP headers, WITHOUT `cookie-parser`, `req.cookies` or `res.cookie()`.
  - `req.headers.cookie` → reads the `Cookie` header (`undefined` when there are no cookies).
  - `res.setHeader('Set-Cookie', value)` → writes the cookie. An **array** of values sends one `Set-Cookie` header per cookie.
* Inspect headers with the **Network** tab of the developer tools, or with `curl -i` and `curl -v`.
***
* **Set a cookie** — `POST /theme` follows the Post/Redirect/Get pattern:
  1. **POST** — the browser submits the form, e.g. `theme=dark`, parsed by `express.urlencoded()` into `req.body`.
  2. **Redirect** — the server responds with `303 See Other`, `Location: /` and `Set-Cookie`.
  3. **GET** — the browser requests `/`, already with the `Cookie` header.
* **Read cookies** — split the header on `;`, and each pair at the **first** `=` only.
* **Cookie values are untrusted input**: the user can edit them in the browser or send any value with `curl -H "Cookie: theme=purple"`.
  - Always validate, e.g. check that the theme is a key of `THEMES`.
  - **DON'T** store permissions, prices or user IDs in plain cookies.
***
* **Session cookie** vs **persistent cookie**:
  - Session cookie → no expiry, deleted when the browsing session ends.
  - Persistent cookie → has a lifetime, given by `Max-Age` (seconds) or `Expires` (absolute date).
* The **browser** removes an expired cookie. The server is NOT notified.
* **Extend the lifetime**: the server must send the **complete** cookie again with a new `Max-Age`.
  - `visits` cookie counts the requests → `maxAge = BASE_AGE + STEP * visits`
  - e.g. `POST /theme` → `Max-Age=20`; following `GET /` → `25`, `30`, `35`, ...
  - Both `theme` and `visits` must be refreshed, otherwise `visits` expires first and the count restarts.
* **Delete a cookie**: there is no "delete cookie" header. Send it again with `Max-Age=0`, or with an expiry in the past.
  - `Set-Cookie: theme=; Max-Age=0; Path=/`
  - A cookie is identified by **name**, **domain** and **path**. All three must match.
  - Use `POST /reset` and NOT `GET /reset`: a `GET` should not change state, and browsers may prefetch links.
***
* **Protecting cookies**:
  - `HttpOnly` → the cookie is not accessible through `document.cookie`, but is still sent to the server. An injected script cannot read a session identifier.
  - `SameSite=Lax` → the cookie is NOT sent on a `POST` submitted from another site.

```js
function serializeCookie(name, value, maxAge) {
  return `${name}=${encodeURIComponent(value)}; Max-Age=${maxAge}; Path=/; HttpOnly; SameSite=Lax`
}
```

* Reference: [MDN - Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## <a name="lesson-30">Lesson 30 - Authentication; Token in Cookie; OTP; Client-side JavaScript; DOM and fetch</a>

* **Authentication** in two phases:
  1. Credentials → **Token** — performed **once**.
  2. Request + Token → Access — repeated on **every** request.
* **Classic flow (WITHOUT OTP)** — the credentials are a username and password:
  1. The browser submits the login form: `POST /login` with username and password.
  2. The server validates the credentials and responds with a redirect (`303`) and `Set-Cookie: auth-token=xxxx`.
  3. The browser sends `Cookie: auth-token=xxxx` on all the following requests.
* **OTP (One-Time Password)** — a temporary code replaces the password. Obtaining the token now takes **two** requests:
  1. `POST` with the username → the server validates the username, generates an OTP and stores it in the DB.
  2. `POST` with the username and the OTP → the server reads the OTP from the DB, validates it and responds with `Set-Cookie: auth-token=xxxx`.
  3. Request + Token → Access, as in the classic flow.
* The OTP is sent to the user by **email**. In development, print it with `console.log`.
***
* **JavaScript: from the browser to the server**
  - 1995 — JavaScript is created for the **Netscape** browser. Servers use other languages, e.g. C, Java, C#, Ruby.
  - Internet Explorer (Microsoft) has its own implementation, different from Netscape's → need for a standard: **ECMA** (ECMAScript).
  - 2008 — **Chrome**, focused on JavaScript performance, includes the **V8** engine.
  - 2009 — **Node.js** includes V8 and runs JavaScript **outside the browser**, later with `npm`.
* **Client-side JavaScript** — runs in the browser and can change the page WITHOUT reloading it.
* `<script src="index.js"></script>` → the browser downloads and runs the script.
* **DOM (Document Object Model)** — the page represented as objects, accessible through `document`:
  - `window.addEventListener("load", main)` → calls `main` only after the page is loaded.
  - `document.getElementById(id)` → returns the element with that `id`.
  - `document.querySelectorAll(selector)` → returns all elements that match a CSS selector.
  - `elem.addEventListener("click", handler)` → calls `handler` on each click.
  - `elem.insertAdjacentHTML(position, html)` → inserts HTML, e.g. `"afterbegin"` (first child) or `"beforeend"` (last child).
* **Example 1 — WITHOUT Express** (`lesson30-browser-javascript`): static `index.html` and `index.js`.
  - `addTask` → reads the `<input>` and appends a `<li>`. The task exists only in the page and is **lost on reload**.
  - `addJoke` → gets data from a Web API with `fetch` and updates only the list:

```js
async function addJoke() {
  const resp = await fetch("https://v2.jokeapi.dev/joke/Programming");
  const body = await resp.json();
  const elemTasks = document.getElementById("listOfTasks");
  elemTasks.insertAdjacentHTML("afterbegin", `<li>${body.joke}</li>`);
}
```

***
* **Example 2 — WITH Express** (`lesson30-browser-javascript-and-express`): tasks are kept on the server and rendered with Handlebars.
  - `app.use(express.static("public"))` → serves the client-side files, e.g. `public/index.js`.
  - Add a task → HTML form with `POST /tasks` and redirect (PRG).
* **HTML forms only support `GET` and `POST`**, NOT `PUT` or `DELETE`. Alternatives:
  - Workaround with `POST` routes, e.g. `POST /tasks/:id/delete`.
  - Client-side JavaScript with `fetch(url, { method: "DELETE" })`.
* Each `<li id="task{{id}}">` holds the task id, used by the click handler of its Delete button:

```js
// Browser: public/index.js
async function deleteTask(taskId) {
  const response = await fetch(`/tasks/${encodeURIComponent(taskId)}`, {
    method: "DELETE",
  });
  if (response.redirected) {
    window.location.assign(response.url);
  }
}

// Server: app.js
app.delete("/tasks/:id", (req, res) => {
  delete tasks[req.params.id];
  res.redirect(303, "/");
})
```

* `fetch` follows the redirect, but does NOT change the current page:
  - `response.redirected` → `true` if the response results from a redirect.
  - `window.location.assign(url)` → navigates the browser to `url`.
