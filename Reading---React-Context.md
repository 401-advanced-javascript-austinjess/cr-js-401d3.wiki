# Context

- Context is used to share global state between **many** react components
- Usage examples: 
1. currently authenticated user
2. website theme
3. preferred language

### API

##### React.createContext()
- Creates a context object
- Looks for the closest matching provider above it in the tree

`const MyContext = React.createContext(defaultValue)`

##### Context.Provider
- Allows consuming components to subscribe to context changes
- Accepts a value prop to be passed to consuming components that are descendants of the provider

`<MyContext.Provider value={data you want to pass down}>`

##### Context.Consumer 
- Subscribe to context within a functional component
- **Requires a function as a child**

```
<MyContext.Consumer>
  { value => /* render based on context values */ }
</MyContext.Consumer>
```