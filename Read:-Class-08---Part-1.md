Middleware: Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

-Execute any code.
-Make changes to the request and the response objects.
-End the request-response cycle.
-Call the next middleware function in the stack.

*Application-level middleware
-const app = express(); 
-  app.use   app.get


*Router-level middleware
-const router = express.router();
- router.use router.get


*Error-handling middleware
- error handling middleware always takes four arguments. (err, req, res, next)

*Built-in middleware
-Express has the following built-in middleware functions:

express.static serves static assets such as HTML files, images, and so on.
express.json parses incoming requests with JSON payloads. NOTE: Available with Express 4.16.0+
express.urlencoded parses incoming requests with URL-encoded payloads. NOTE: Available with Express 4.16.0+


*Third-party middleware
-third party middlware can be installed to add better functionality to the express app