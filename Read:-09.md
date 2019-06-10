## Express Router
* router objects are isolated instances of middleware and routes. All express application have the build in app router
* behave like middleware, so you can use it as an arugument to app.use()
* express have Router() method for creating a new router object
## Mongoose Middleware
* also called pre and post hooks
* 4 types of middleware
  * validate
  * save
  * remove
  * init
* query middleware
  * count
  * deletMany
  * deleteOne
  * find
  * findOne
  * findOneAndDelete
  * findOneAndRemove
  * findOneAndUpdate
  * remove
  * update
  * updateOne
  * updateMany
* Pre middleware functions are executed one after another when each calls next