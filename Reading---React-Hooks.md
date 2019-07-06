# React Hooks

- React Hooks were created to help solve the 3 problems:
1. Big components (hard to refactor)
2. Duplicated logic (between components and lifecycle methods)
3. Complex Patterns (render-props/higher-order components)

- **Hooks are just javascript functions** that let you __hook into__ React state and lifecycle features while in functional components

There are a few different types:

### useState()
- Used if we want to add state to a functional component

- **Returns a pair** (__the current state value__ and __a function to update it__)

- Only arguments it takes in is the **initial state**

example: 
```
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

- You can use setState() as many times as you want in a functional component

example: 
```
function ExampleWithManyStates() {
  // Declare multiple state variables!
  const [age, setAge] = useState(42);
  const [fruit, setFruit] = useState('banana');
  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
  // ...
}
```

### useEffect()

- ##Side Effects##
Stuff like, _data fetching, subscriptions, or manually changing the DOM_ is called a side effect because they **can affect other components and cant be done during rendering**

- useEffect() adds the ability to perform side effects from a function component. Serves the same purpose as _componentDidMount, componentDidUpdate, and componentWillUnmount_

example: 
```
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

multiple useEffect()s:
```
function FriendStatusWithCounter(props) {
  const [count, setCount] = useState(0);
  useEffect(() => {
    document.title = `You clicked ${count} times`;
  });

  const [isOnline, setIsOnline] = useState(null);
  useEffect(() => {
    ChatAPI.subscribeToFriendStatus(props.friend.id, handleStatusChange);
    return () => {
      ChatAPI.unsubscribeFromFriendStatus(props.friend.id, handleStatusChange);
    };
  });
```

### Rules of Hooks
- Only call hooks **at the top level**. Not inside loops, conditions, or nested functions

- Only call hooks **from React function components**