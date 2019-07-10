## Combining React with Socket.io 
* If you haven't already, install node, npm, and create-react-app
* go ahead and make a react app ...  create-react-app your-app
* Install socket.io with npm i --save socket.io
* make a server.js and get the server started!
  * const io = require('socket.io)();
  * make sure to connect to a socket!
    * `io.on('connection, (client) => {
       //you can start emitting and subscribing to events to the client here
       })`
  *  listen to a socket
    * `const port = ####
       io.listen(port);
       console.log('listening on port', port);`
* onto the react app! First thing wire up the client socket
* then install and import socket.io-client
*create a function to listen and emit 
  * EXAMPLE `import openSocket from 'socket.io-client';
const  socket = openSocket('http://localhost:8000');
function subscribeToTimer(cb) {
  socket.on('timer', 
timestamp => cb(null, timestamp));
  socket.emit('subscribeToTimer', 1000);
}
export { subscribeToTimer };`
* import and use your function in the react app
