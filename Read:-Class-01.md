* eloquent js - node (chapter 20)
  * what is node JS?
    * program to allow JavaScript to run outside of the browser
    * originally conceived to make asynchronous programming easier

  * The Node Command
    * node is a program used to run JS files (node filename.js)
    * `let message = "Hello world";
console.log(message);`
    * `$ node hello.js
Hello world`
    * in node console.log text output goes to process's strandar output stream
    * if you run node without a file, it provides a prompt where you can type in JS code and see the result

  * Modules
    * used to load anything from built-in modules to downloaded packages to files in your own program
    * when require is called Node has to resolve the given string
    * the .js extension may be ommitted
    * if required string does not look like path, it assumes it's a built in or module installed in node_modules directory

  * Installing with NPM
    * default npm installs packages under current dir

  * Package Files
    * npm install without naming package, install dependencies in package.json
    * npm i with package name adds to package.json

  * Versions
    * package.json lists both programs own and dependency version
    * way to deal with package evolution
    * 3 numbers, middle increments with functionality additions, first number increments with compatibility breaking
    * ^ indicates any version compatible with given number can be installed
    * npm publish, publishes a package with name and versions listed in package.json file to registry

  * The file system module
    * fs module exports functions for working with files and dirs
    *
 
  * HTTP module
    * provides functionality for running HTTP servers and making requests
    *`const {createServer} = require("http");
let server = createServer((request, response) => {
response.writeHead(200, {"Content-Type": "text/html"});
response.write(`
<h1>Hello!</h1>
<p>You asked for <code>${request.url}</code></p>`);
response.end();
});
server.listen(8000);
console.log("Listening! (port 8000)");` example for creating a server
    
  *Streams
    *writable streams have a write method that can write something to a stream
    *resume reading and note taking on page 359 eloquent js

* about nodejs
 
* just another guide to ES6
 
* a gentle into to tdd in js

* getting started with nodeJS on travisCI 