## 3 Ways to Work  With Async Data

1. Callbacks
2. Promises
3. Async/Await

### Async/Await
- An asynchronous function is a function which operates asynchronously via the event loop, using an implicit Promise to return its result
- Structured similarly to normal functions

An async function can contain an `await` expression that pauses the javascript execution and waits for the internal promise to resolve

- `await` can only be used inside of an async function

##### return await promiseValue vs. return promiseValue
- These two return expressions are very similar due to the return values being wrapped in `Promise.resolve` but they are not the exact same

- `return promiseValue` will return right away and it will never throw anything. Unlike when returning via `return await promiseValue`