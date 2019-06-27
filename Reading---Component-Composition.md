## The Component Lifecycle

![Component Lifecycle Visualization](https://cdn-images-1.medium.com/max/800/1*U13Mlxz_ktcajaeJCyYkwg.png)

1. Mounting

- **componentDidMount** - Runs last in the mounting phase. **Asynchronous call go here or direct DOM manipulation**

2. Updating

- Triggered every time a prop or state changes

- **shouldComponentUpdate** - Compare old props/state with the new set of props/state. You can determine if your component should re-render or not by returning true or false.

- **componentDidUpdate** - Similar to componentDidMount

3. Unmounting

- **componentWillUnmount** - Clean up any open connections at this point


### Higher Order Components (HOCs)
- A higher-order component is a function that takes a component and returns a new component
- Allow us to do is abstract shared logic between components into a single overarching component

- A good example is **authorization**
- https://codepen.io/chrischuck/pen/yRwMeo

### Context
- Global state for components
- Allows you to share data without having to pass down props

Create the context object: 
`const ContextObject = React.createContext({ foo: "bar" })`

- Wrap the component with the Context.Consumer component and passing in context as a prop.