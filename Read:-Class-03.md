* FS module Docs
  * require('fs)
  * asynchronous forms always take a completion callback as last argument
  * synchronous forms exceptions are immediately thrown, use try/catch or allow to bubble
  * In busy processes, is strongly encouraged to use asynchronous versions. 
  * don't introduce race conditions 

* Node.js way - understanding error-first callbacks
  * two rules for defining
    * the first argument of the callback is reserved for an error object
    * the second argument of the callback is reserved for any successful response data
  * Propagating errors
    * when a functions passes its errors to a callback it no longer has to make assumptions on how to handle the error
    * if consistent with this pattern, errors can  be propagated up as many times as you'd like
  * Control Flow
    * callbacks can be called in parallel, in queue, in serial, or any other combinations you can imagine. 
    * async library is great for advanced callback usage. 
    * `// Example taken from caolan/async README
async.parallel({
    one: function(callback){
        setTimeout(function(){
            callback(null, 1);
        }, 200);
    },
    two: function(callback){
        setTimeout(function(){
            callback(null, 2);
        }, 100);
    }
},
function(err, results) {
    // results is equal to: {one: 1, two: 2}
});`

* Eloquent JavaScript - Asynchronous Programming (chapter 11)
  * 

* 

* 

* 

* 

* 
  * 