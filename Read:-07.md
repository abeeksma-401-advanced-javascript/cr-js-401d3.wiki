# The Middle Man
* Express JS middleware
  * Middleware functions are functions that can snag the request object, the response object, and the next middleware function in a request response cycle. With these magic nets we can modify req and res for tasks such as parsing request bodies, adding head, adding properties and so forth.
  * One of the most important things about middleware (in express) is the order that they are written and included in the file. The order they are executed also requires attention. Remember the first function goes first then the route handler, then the function. 
# The ROUTER
* Using expressjs 4.0 router
  * The router is like a mini express application. It provides us with routing apis like .use .get .param andn route.
  * It power lies in the its ability to create multiple express.Routers()s and then apply them to our app. You could have a Router for basic routes, authenticated routers even API routes. 