# Namespaces
- Giving a socket a namespace, will assign it to an endpoint or specific path

- This is useful because it helps to minimize the number of resources as well as time separation of concerns

### Default Namespace

```
// the following two will emit to all the sockets connected to `/`
io.sockets.emit('hi', 'everyone');
io.emit('hi', 'everyone'); // short form
```

```
io.on('connection', function(socket){
  socket.on('disconnect', function(){ });
});
```

### Custom Namespaces
- To set up a custom namespace you can call the `of` function on the server-side

```
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```

- On the client side, you tell Socket.IO to connect to that namespace
```
const socket = io('/my-namespace');
```

