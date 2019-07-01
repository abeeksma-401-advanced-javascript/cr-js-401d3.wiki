## Rooms and namespaces
* namespaces
  * namespaces are essentially different endpoints or paths
  * default namespace is called with / and is the one socket.io connects to by default, and the one the server listens to by default
  * this name space is identified by io.sockets or simply io
  * each name space emits a connection events that receives each Socket instance as a parameter
  * custom namespaces can be set up by calling the .of function on the server-side
  * on the client side you tell the Socket.IO client to connect to that namespace `const socket = io('/new-namespace')`
  * namespace is an implementation detail of the Socket.IO protocol, and is not related to the actual URL of the underlying transport, which defaults to /socket.io/....
* Rooms
  * you can define arbitrary channels that sockets can join and leave within namespaces
  * you can call .join to subscribe the socket a channel `socket.join('another room');`
  * use .to or .in to broadcast or emit to a room 
  * `io.to('another room').emit('something')`
  * to leave a channel you can call .leave in the same fashion as .join
  * each Socket in Socket.IO is identified by a random unique identifier Socket#id, each socket automatically joins a room identified by this id
  * this makes it easy to broadcast to other sockets `io.on('connection', function(socket){
  socket.on('say to someone', function(id, msg){
    socket.broadcast.to(id).emit('my message', msg);
  });
});`
  * on disconnection sockets leave all channels they were part of automatically

## Remote connection
* if you want to emit events to sockets in Socket.IO namespaces/rooms from outside the context of your Socket.IO processes you can implement your own channel to send messages into the process
  * socket.io-redis
    * `const io = require('socket.io')(3000);
const redis = require('socket.io-redis');
io.adapter(redis({ host: 'localhost', port: 6379 }));
`
  * socket.io-emitter
    * `const io = require('socket.io-emitter')({ host: '127.0.0.1', port: 6379 });
setInterval(function(){
  io.emit('time', new Date);
}, 5000);`