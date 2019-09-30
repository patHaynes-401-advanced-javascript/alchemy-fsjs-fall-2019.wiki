# Middleware# 

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware comes in 5 forms:

1. Application-level: this type of middleware that you define and use with app.use() so that it takes into effect for all methods
2. Router-level: this middleware you use with route.use()
3. Error-handling: middleware that deals with error's
4. Built-in: the following 3 functions are built-in: express.static, express.json, express.urlencoded
5. Third-party: needs to be installed and required as a Node.js module. Then it can be loaded at the application or router level.