# Express

### Middleware

- Middleware functions have access to the **request** and **response** objects
- These functions are used to modify request and response objects for tasks like parsing request bodies, and adding response headers

- If you want a middleware function to run on every route you can put the function in a callback inside of an app.use() function

##### Order of Middleware

- One of the most important things about Express middleware is the order in which they are executed
- **then()** function for more control flow

##### Third-Party Middleware
- Body-Parser
  - This is used to parse the body of requests which have payloads attached to them
- Cookie-Parser
  - It parses Cookie header and populate req.cookies with an object keyed by cookie names