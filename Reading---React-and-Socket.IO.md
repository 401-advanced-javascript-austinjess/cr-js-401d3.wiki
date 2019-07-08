# Socket.IO with React

### Setup

1. Create a `server.js` file in the root of your react app directory
  - Here, we will import socket.io and construct the socket
  `const io = require('socket.io)();`

2. Handle the connection of the client so you can publish (emit) events to a client
  ```
  io.on('connection', (client) => {
    // start emitting events to client
  })
  ```

3. You can emit an event by using the `client` variable from the connection callback
```
io.on('connection', (client) => {
  client.on('subscribeToTimer', (interval) => {
    console.log('client is subscribing to timer with interval ', interval);

    // can emit an event here
  });
});
```

4. Now that the server is all setup, **we can start to wire up the client socket code that'll communicate with the server side socket to start a timer, by emitting subscribeToTimer, and consume and events emitted by the server**

5. Import `socket.io-client` and construct the socket
```
import openSocket from 'socket.io-client';
const socket = openSocket('http://localhost:8000');
```

6. Subscribe to any events being emitted on server and emit the subscribeToTimer event
```
import openSocket from 'socket.io-client';
const  socket = openSocket('http://localhost:8000');
function subscribeToTimer(cb) {
  socket.on('timer', 
timestamp => cb(null, timestamp));
  socket.emit('subscribeToTimer', 1000);
}
export { subscribeToTimer };
```

7. Now, in any React component we can import that function and use it to setState
```
constructor(props) {
  super(props);
  subscribeToTimer((err, timestamp) => this.setState({ 
    timestamp 
  }));
}
```

### Integrating Express into React and Socket.IO

- Inside the server repo, in app.js you can first create a server and then just pass that server into the socketIo function we imported

```
const express = require("express");
const http = require("http");
const socketIo = require("socket.io");

const server = http.createServer(app);
const io = socketIo(server);
```

