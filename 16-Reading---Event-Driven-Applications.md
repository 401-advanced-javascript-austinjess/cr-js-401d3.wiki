# Event Driven Applications

## Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision

## Concepts
1. An **Event Handler** is a callback function that will be called when an event is triggered
2. A **Main Loop** listens for event triggers and calls the associated event handler for that event

### EventEmitter Module

`const EventEmitter = require('events').EventEmitter;`
`const myEventEmitter = new EventEmitter;`

`myEventEmitter.on('function', function)`

- In order to trigger an event, you can use the `emit` method

ex. `function login(username){chatRoomEvents.emit('userJoined', username)}`
