# React - Props and State

### setState()
- the only real way to update state. you can only use setState() when inside a class because functional components don't have access to it

setup:
```
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}
```

- State can't be modified directly. So must always call setState() when updating state

`setState({ searchTerm: event.target.value })`

**Sometimes you may need the previous state in order to update it. For example, a counter component.** 
- You must pass a function into setState()

example (we pass an anonymous function here): 
```
handleIncrement = () => {
  this.setState((prevState) => ({ count: prevState.count + 1 }))
  this.setState((prevState) => ({ count: prevState.count + 1 }))
  this.setState((prevState) => ({ count: prevState.count + 1 }))
}
```

### Props
- arbitrary inputs that are passed into components 
- **cant be modified!**

**functional** component setup:
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

**class** component setup:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

passing in props: 
`const element = <Welcome name="Sara" />;
`